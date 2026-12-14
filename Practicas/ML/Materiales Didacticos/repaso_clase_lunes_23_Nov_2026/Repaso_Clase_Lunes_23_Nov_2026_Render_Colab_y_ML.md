# 🎓 Repaso de la Última Clase del Curso (Lunes 23 de Noviembre de 2026)
### De Desplegar Aplicaciones Reales con Render, Express/EJS y MongoDB Atlas a la "Mega-Abstracción" Invisible entre Google Colab, Google Cloud, Supabase y el Machine Learning

> **La gran pregunta con la que abrimos nuestra última sesión:**
> ### *«¿Cuántas tecnologías están trabajando para vosotros cuando ejecutáis una sola línea de Python?»*

---

## 🌟 Prólogo: Cerrando el Círculo del Viaje del Dato

En la última clase del curso nos detuvimos a mirar con perspectiva todo el camino recorrido. Ya no vemos las bases de datos como piezas aisladas en nuestro ordenador local: hoy entendemos cómo los datos viajan por Internet, sobreviven en nubes distribuidas por todo el planeta, alimentan aplicaciones web vivas y terminan convirtiéndose en el combustible con el que entrenamos modelos de **Inteligencia Artificial y Machine Learning**.

En esta crónica de despedida vamos a revivir las **dos grandes películas** que protagonizaron nuestra sesión final:
1. **Primera Película (La Web Viva en la Nube):** Qué ocurre realmente entre bambalinas cuando nuestra aplicación *To-Do List* (`awcodeAtlas.js` del proyecto `express-mongo-hands-on`) cobra vida en **Render**, renderiza páginas dinámicas con **Express y EJS** y persiste tareas al instante en **MongoDB Atlas**.
2. **Segunda Película (La Catedral Invisible de la Mega-Abstracción y el Pipeline de ML):** Qué ocurre en el universo tecnológico cuando un estudiante abre un sencillo cuaderno de **Google Colab** en su **Google Drive**, pulsa el botón **▶** para consultar una base de datos **PostgreSQL en Supabase**, prepara las variables con **Pandas** y deja todo listo para que **11 algoritmos de Machine Learning** aprendan a tasar viviendas. *(Y como el reloj de la última clase se nos echó encima justo antes de lanzar el entrenamiento de los modelos, aquí os dejo también contada paso a paso esa recta final del código para que tengáis el placer de ejecutarla vosotros mismos en casa).*

---

## 🎬 Acto 1: La Película de nuestra App Web en la Nube (`Render` + `Express` + `EJS` + `MongoDB Atlas`)

Antes de sumergirnos en la ciencia de datos, repasamos por encima la magia arquitectónica que habéis logrado desplegar con la aplicación de lista de tareas (`awcodeAtlas.js` en `express-mongo-hands-on`). Cuando alguien entra desde su móvil o su ordenador a vuestra URL pública en Internet, se desencadena una coreografía preciosa entre tres actores separados por miles de kilómetros: **el Navegador del usuario**, **el Servidor de Aplicaciones en Render** y **el Clúster de Base de Datos en MongoDB Atlas**.

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Navegador del Usuario
    participant Render as Servidor Node.js en Render (Express + Motor EJS)
    participant Atlas as Nube MongoDB Atlas (Base de Datos NoSQL)

    Note over Render,Atlas: Al arrancar, Express escucha en el puerto que le asigna Render y conecta con Atlas
    Usuario->>Render: Petición HTTP GET / (Quiero ver mi lista de tareas)
    Render->>Atlas: Consulta asíncrona con Mongoose: Item.find()
    Atlas-->>Render: Devuelve los documentos JSON/BSON de tareas guardadas
    Note over Render: El motor de plantillas EJS inyecta las tareas dentro de list.ejs y fabrica HTML puro
    Render-->>Usuario: Respuesta HTTP 200 OK (Página HTML renderizada + CSS)

    Note over Usuario,Atlas: El usuario escribe una nueva tarea y pulsa el botón +
    Usuario->>Render: Petición HTTP POST / (Paquetes TCP/IP con newItem en el cuerpo)
    Note over Render: body-parser extrae el texto y Mongoose crea el nuevo documento Item
    Render->>Atlas: Guarda el documento en la nube: await item.save()
    Atlas-->>Render: Confirmación de escritura persistente en disco
    Render-->>Usuario: Redirección HTTP 302 hacia GET / para refrescar la lista actualizada
```

### 1.1. El Despertar en Render y el Puerto Dinámico
Cuando subimos nuestro código a GitHub y lo conectamos con **Render**, nuestro programa ya no vive en el cómodo `localhost:3000` de nuestra habitación. Render levanta un contenedor en sus centros de datos y **nos dice él a nosotros en qué puerto debemos escuchar** inyectando una variable de entorno (`process.env.PORT`). Por eso nuestro servidor termina con esa línea tan humilde pero tan importante: `const PORT = process.env.PORT || 3000; app.listen(PORT, ...)`.

Al mismo tiempo que Express abre esa ventanilla al mundo, **Mongoose** tiende un puente permanente y cifrado (`mongodb+srv://...`) hacia **MongoDB Atlas**, nuestra caja fuerte documental en la nube.

### 1.2. La Petición `GET` y el Sastre `EJS` (*Motor de Plantillas*)
Imagina ahora que abres el navegador y visitas la dirección de tu app en Render:
1. Tu navegador envía a través de Internet una petición **HTTP `GET /`** pidiendo la página principal (o `GET /Trabajo` si quieres abrir una lista personalizada al vuelo).
2. Nuestro servidor **Express** recibe el toque en la puerta y, sin bloquear su único hilo gracias a `async / await`, le pide a **MongoDB Atlas** todas las tareas guardadas (`await Item.find({})`). *(Si es la primera vez que alguien entra y la colección está vacía, el servidor tiene el detalle de insertar las 3 tareas de bienvenida por defecto y redirigir para que nunca veamos una pantalla desierta).*
3. **Entra en acción `EJS` (*Embedded JavaScript*):** En `awcodeAtlas.js` declaramos `app.set('view engine', 'ejs')`. ¿Por qué necesitamos un motor de plantillas? Porque un archivo `.html` estático normal es como un cartel impreso en piedra: siempre muestra lo mismo. En cambio, la plantilla `views/list.ejs` es un **molde vivo**: contiene etiquetas especiales (`<%= listTitle %>` y un bucle `<% newListItems.forEach(...) %>`) donde **EJS actúa como un sastre en el servidor**, tomando las tareas recién llegadas de MongoDB Atlas y cosiéndolas una a una para fabricar en milisegundos una página **HTML estándar a medida**, que viaja de vuelta a tu navegador acompañada de la hoja de estilos de la carpeta `public/`.

### 1.3. El Intercambio de Paquetes en el `POST` y la Aparición "Mágica" en Atlas
Pero una aplicación de verdad no solo se mira: **se toca y recuerda lo que hacemos** (es un sistema *Stateful* con persistencia deslocalizada, como comentábamos hace unos días):
1. Escribes *"Terminar práctica de Machine Learning"* en la cajita de texto y pulsas el botón **`+`** (o haces clic en el *checkbox* de una tarea terminada para enviarla a `/delete`).
2. En ese instante, el formulario HTML empaqueta lo que has escrito dentro del cuerpo de una petición **HTTP `POST`** y la trocea en paquetes **TCP/IP** que viajan desde tu Wi-Fi hasta el servidor de Render.
3. En Render, el middleware **`body-parser`** abre ese sobre (`req.body.newItem`), Express envuelve el texto en un documento validado por el esquema de Mongoose (`new Item({ name: itemName })`) y ejecuta **`await item.save()`** (o `findByIdAndDelete` / `$pull` si estamos borrando).
4. **Y ahí sucede el momento mágico:** a miles de kilómetros de distancia, abres en otra pestaña el panel de control de **MongoDB Atlas**, refrescas tus colecciones y... **¡zas! Ahí está tu nueva tarea grabada en piedra en los discos de la nube**. Aunque Render reinicie tu servidor web diez segundos después, el dato permanece intacto. Finalmente, Express responde al navegador con un `res.redirect("/")`, pidiéndole que vuelva a hacer un `GET` limpio para pintar la página con tu nueva tarea reluciendo en la lista.

---

## 🌌 Acto 2: La Catedral Invisible — La Historia de la "Mega-Abstracción" entre Google Colab y Supabase

Y tras repasar cómo dos nubes hablaban entre sí en Node.js (Render $\leftrightarrow$ MongoDB Atlas), dimos el gran salto hacia nuestra última aventura del curso: ejecutar nuestro pipeline de Ciencia de Datos ([`ml_pipeline.py`](../../ml_pipeline.py)) desde un cuaderno de **Google Colab** en nuestro **Google Drive** conectándonos a **PostgreSQL en Supabase**.

Volvamos a hacernos despacio la pregunta con la que abrimos la clase:

> ### *«¿Cuántas tecnologías están trabajando para vosotros cuando ejecutáis una sola línea de Python?»*

Mirad con atención esta ilustración que resume todo lo que ocurre cuando estáis sentados en el aula frente a vuestro portátil:

<p align="center">
  <img src="mega_abstraccion_supabase_colab_gcp.jpg" alt="La Mega-Abstracción: Del portátil del alumno en el aula a las nubes de Supabase (PostgreSQL), PyPI y Google Cloud (Drive, Colab, Jupyter, Python, Linux, VM y Centros de Datos en Madrid y París)" width="860" style="border-radius: 10px; box-shadow: 0 6px 20px rgba(0,0,0,0.22);" />
</p>

### 2.1. La Dulce Ilusión en la Pantalla del Estudiante (La Punta del Iceberg)
Mira al estudiante de sudadera terracota en primer plano, con su portátil abierto y su taza de café humeante con el logo de Python.
Desde su punto de vista, todo parece ridículamente sencillo y doméstico:
* Ha entrado en su **Google Drive** de toda la vida (donde guarda sus apuntes en PDF o sus hojas de cálculo).
* Ha abierto un archivo con extensión `.ipynb` en una interfaz gráfica web (**GUI**) limpísima llamada **Google Colab**.
* No ha tenido que instalar Python en su ordenador, ni pelearse con rutas del sistema, ni configurar tarjetas gráficas, ni abrir puertos en el router de su casa. Solo escribe `df = pd.read_sql("SELECT * FROM casas;", conn)` y pulsa un inocente botón de *"Play"* (**▶ Ejecutar celda**).

Parece que esa línea de código se estuviera ejecutando ahí mismo, dentro de la pestaña de su navegador. **¡Nada más lejos de la realidad!** Ese clic acaba de despertar una **torre colosal de abstracciones** que atraviesa océanos, sistemas operativos, hipervisores y centros de datos enteros. Vamos a bajar piso a piso por la nube derecha de la imagen (**Google Cloud**) hasta tocar el metal físico, y luego cruzaremos el cielo hacia la nube izquierda (**Supabase**).

---

### 2.2. Bajando a las Profundidades de la Nube Derecha (`Google Cloud`): Los 6 Pisos bajo tu Clic

#### 📓 Piso 1: De la Pestaña del Navegador a `Jupyter` y el `Kernel de IPython`
Arriba a la derecha, junto al triángulo de **Google Drive** y el logo naranja de **Colab**, aparece el logotipo de **Jupyter** rodeado de sus pequeñas lunas.
* **¿Qué es realmente Jupyter?** Su nombre nació de unir tres lenguajes científicos: **Ju**lia, **Pyt**hon y **R**. Un cuaderno de Jupyter (`.ipynb`, *IPython Notebook*) es en realidad un documento de texto en formato JSON que entrelaza explicaciones humanas (Markdown), bloques de código ejecutable y los resultados visuales (tablas y gráficas como la recta de regresión que ve el alumno en su pantalla).
* **El navegador NO ejecuta Python:** Los navegadores web solo entienden HTML, CSS y JavaScript. Cuando pulsas **▶ Ejecutar celda**, la interfaz web de Colab envía el texto de tu código Python por la red (mediante mensajes *WebSocket / HTTP*) hacia Google Cloud, donde lo recibe un proceso guardián llamado **Kernel de IPython**.
* **¿Qué hace el Kernel de IPython?** Es la "memoria viva" de tu cuaderno. Si en la Celda 1 creas la variable `df` y cinco minutos después en la Celda 2 escribes `df.head()`, `df` sigue existiendo porque el Kernel de IPython permanece encendido en segundo plano custodiando tus variables en la memoria RAM.

#### 🐍 Piso 2: La Máquina Virtual de Python (`PVM / CPython`) y el Puente Aéreo con `PyPI`
Bajamos un escalón en la terraza de la nube derecha y nos encontramos con la serpiente azul y amarilla de **Python**.
* El Kernel de IPython no habla directamente el idioma eléctrico de los microprocesadores; le entrega tu código al intérprete oficial **CPython (la PVM o *Python Virtual Machine*)**.
* Como estudiamos en los manuales anteriores de concurrencia, la **PVM** traduce tu código Python a un lenguaje intermedio llamado ***Bytecode*** y lo va ejecutando instrucción a instrucción, apoyándose en librerías compiladas en C ultrarrápido (`pandas`, `numpy`, `scikit-learn`, `psycopg`) para hacer el álgebra matricial a velocidad de vértigo.
* **¿Y de dónde salen esas librerías cuando escribimos `%pip install pandas sqlalchemy "psycopg[binary]"`?** ¡Mira hacia lo más alto del cielo en el centro de la ilustración! Allí flota otra nube independiente: **PyPI (*Python Package Index*)**, la gran biblioteca mundial de paquetes de Python. Al ejecutar `%pip install`, una hilera de cajas doradas viaja desde los servidores globales de PyPI hasta nuestra máquina en Google Cloud para instalar las herramientas que necesitamos en cuestión de segundos.

#### 🐧 Piso 3: El Sistema Operativo `Linux` (El Pingüino que todo lo sostiene)
Justo al lado del logo de Python está sentado **Tux, el pingüino de Linux**.
* Nuestra Máquina Virtual de Python (PVM) no sabe cómo hablar con una tarjeta de red física ni cómo repartir bloques de memoria RAM. Para todo eso depende del **Kernel de Linux** (concretamente una distribución *Ubuntu Linux* que Google prepara bajo el capó).
* Cada vez que Python pide memoria para guardar un `DataFrame` con miles de viviendas o pide abrir una conexión hacia Internet, es el **Kernel de Linux** quien ejecuta las llamadas al sistema (*syscalls*).
* *(Curiosidad que podéis probar en 5 segundos: si abrís una celda cualquiera de Google Colab y escribís con signo de exclamación `!uname -a` o `!lsb_release -a`, estaréis saltándoos a Python para hablarle directamente a ese pingüino Linux, que os responderá diciéndoos quién es y en qué arquitectura corre).*

#### 💻 Piso 4: El Contenedor y la Máquina Virtual Temporal (`VM`)
A la derecha del pingüino brilla un chip luminoso con las letras **`VM` (*Virtual Machine*)**.
* Evidentemente, Google no tiene a un técnico enchufando un ordenador físico nuevo con un cable cada vez que un alumno de nuestra clase abre Google Colab.
* Tu sistema Linux vive encapsulado dentro de un **contenedor** y una **Máquina Virtual efímera** en **Google Cloud Platform (GCP)**. En el instante en que pulsas *"Conectar"* arriba a la derecha en Colab, el orquestador de Google reserva para ti un trozo aislado de procesador (CPU), unos **12 GB de memoria RAM**, disco duro temporal SSD (e incluso una tarjeta gráfica **GPU** NVIDIA Tesla/T4 si activas la aceleración por hardware para Deep Learning). Cuando cierras la pestaña o pasas unas horas inactivo, esa VM se destruye limpiamente y sus recursos vuelven a la piscina mundial.

#### 🎛️ Piso 5: La Magia del `Hipervisor`
¿Y quién hace posible que un gigantesco servidor industrial pueda dividirse en 30 o 50 Máquinas Virtuales temporales sin que el código de un alumno en Madrid pueda ver jamás la memoria RAM de otro usuario en Tokio que está compartiendo el mismo servidor físico?
* Esa pieza maestra de software de bajo nivel se llama **Hipervisor (*Hypervisor*, como KVM en la infraestructura de Google)**.
* El Hipervisor se sienta directamente sobre el hardware real y actúa como un **repartidor de ilusiones perfectas**: engaña a cada sistema operativo Linux invitado haciéndole creer que tiene un ordenador entero para él solo, repartiendo los ciclos de reloj de los núcleos físicos y blindando con candados criptográficos de hardware las fronteras de memoria entre una VM y otra.

#### 🏢 Piso 6: El Hierro Real — Un Servidor en un Rack dentro de un Armario (Madrid, París...)
Por fin bajamos a la base de la nube derecha y tocamos tierra firme. Porque **"la Nube" no es vapor de agua flotando en el aire: la Nube son ordenadores físicos muy reales en edificios hiper-protegidos**.
* Debajo del Hipervisor hay una **placa base real de silicio y cobre**, atornillada como una bandeja horizontal ("pizza box" o *blade*) dentro de un **rack metálico negro de dos metros de altura**, encerrado a su vez en un **armario refrigerado** con pasillos de aire frío y caliente en un **Centro de Datos de Google** (en **París, Bélgica, Madrid** o donde el enrutador global de Google tenga capacidad libre en ese minuto, tal como simbolizan en la imagen los pasillos de servidores iluminados bajo la Puerta de Alcalá y la Torre Eiffel).
* Desde ese armario salen cables de **fibra óptica** por los que viajan pulsos de láser a 200.000 kilómetros por segundo hasta llegar al aula universitaria, iluminando esa estela dorada de *"Ejecutar celda"* que conecta el teclado del alumno con el centro de datos.

---

### 2.3. Cruzando el Cielo por `TCP/IP`: La Otra Nube (`Supabase` y `PostgreSQL`)

¡Pero espera, que aún falta la mitad izquierda del cuadro!
Cuando en nuestra celda de Colab ejecutamos la consulta para traer las viviendas, **los datos no están en ese armario de Google Cloud**.

Mira la nube de la izquierda (**Supabase / PostgreSQL**) y el puente luminoso azul **`TCP/IP`** que cruza el cielo de nube a nube:
1. En un centro de datos completamente distinto (por ejemplo, en la infraestructura de AWS donde opera **Supabase** en Frankfurt o Irlanda), vive encendido las 24 horas nuestro motor relacional **PostgreSQL** (el gran cilindro con el elefante blanco).
2. Dentro de PostgreSQL residen nuestras tablas perfectamente estructuradas y relacionadas con sus claves primarias y foráneas (en la ilustración representadas conceptualmente con `casas`, `barrios` y su relación, y en nuestro script real de laboratorio con las 3 tablas `neighborhoods`, `properties` y `market_valuations`), custodiadas por el **Planificador de consultas**, los **Índices B-Tree**, el motor de **Transacciones ACID** y el registro **WAL (*Write-Ahead Log*)** que impide que se pierda un solo byte aunque se corte la luz.
3. Cuando el intérprete Python en la VM de Google Cloud ejecuta `pd.read_sql_query(query, conn)`, el Linux de Google abre un túnel cifrado **TLS sobre TCP/IP** a través de la red troncal de Internet hacia Supabase.
4. **PostgreSQL** recibe la sentencia SQL, cruza las tablas a toda velocidad en memoria, empaqueta las 350 viviendas resultantes y las dispara de vuelta por el puente **TCP/IP** hacia Google Cloud, donde **Pandas** las atrapa al vuelo para construir el `DataFrame` y dibujar en el portátil del alumno la gráfica azul y roja de metros cuadrados contra precio.

*(Si queréis ver también el desglose esquemático bloque por bloque de toda esta pila vertical desde el botón ▶ hasta el rack físico y el motor WAL de PostgreSQL, tenéis guardado en esta misma carpeta el diagrama técnico auxiliar [`colab.png`](./colab.png) como chuleta de arquitectura).*

---

### 🙏 2.4. Una Pausa para la Gratitud Tecnológica

Antes de pasar al código Python, merece la pena detenerse diez segundos a reflexionar sobre lo que acabamos de describir.

A veces nos frustramos cuando falla un `%pip install` o nos falta una coma en una URI de conexión. Pero pensadlo con perspectiva: **cuando ejecutáis una sola línea de Python en Colab contra Supabase, tenéis trabajando a vuestro servicio de forma gratuita e instantánea**:
* El navegador web y el motor V8 que renderiza la interfaz de Google Drive y Colab.
* El protocolo Jupyter y el Kernel interactivo de IPython.
* El ecosistema mundial de PyPI sirviendo código abierto revisado por miles de científicos.
* La Máquina Virtual CPython y librerías en C/Fortran optimizadas durante décadas (`NumPy`, `Pandas`, `Scikit-Learn`).
* El Kernel de Linux creado por Linus Torvalds y miles de ingenieros.
* Contenedores, redes virtuales definidas por software, Hipervisores y racks multimillonarios en centros de datos transnacionales.
* Los protocolos TCP/IP, DNS y criptografía TLS que sostienen Internet.
* Y al otro lado, un motor PostgreSQL empresarial gestionado por Supabase.

**Ser conscientes de toda esta "magia" que ocurre bajo nuestros dedos no solo nos convierte en ingenieros muchísimo más sólidos** (capaces de diagnosticar en qué piso de la torre ha ocurrido un fallo cuando algo se rompe), sino que **nos enseña a ser profundamente agradecidos**: estamos subidos a hombros de gigantes que han construido toda esta catedral de abstracción para que nosotros estemos cómodos en nuestro pupitre y podamos dedicar nuestra mente a crear, analizar y aprender.

---

## 🧪 Acto 3: El Storytelling Paso a Paso de Nuestro Código Python ([`ml_pipeline.py`](../../ml_pipeline.py)) — ¡Para que lo Ejecutéis en Casa!

En la clase del lunes nos lo pasamos tan bien desgranando la arquitectura entre las dos nubes, conectando con la base de datos y viendo cómo nacía el `DataFrame` y se transformaban las variables, que **el reloj nos dio la hora antes de poder lanzar en directo el entrenamiento de los 11 modelos de Machine Learning**.

¡Pero no os podéis quedar sin ver el final de la película! Vamos a recorrer juntos, con calma y como una historia continua, qué hace exactamente cada bloque del script [`ml_pipeline.py`](../../ml_pipeline.py) para que entendáis cada línea y **os animéis a ejecutarlo completo hoy mismo en vuestra casa o en vuestro cuaderno de Google Colab**.

---

### 📖 Capítulo 1: El Puente `SQL JOIN` que Aplana las Tres Tablas (`load_data_from_postgres`)

Nuestra historia en el código comienza en la función `load_data_from_postgres()` (líneas 60 a 94 de [`ml_pipeline.py`](../../ml_pipeline.py#L60-L94)).

En PostgreSQL (Supabase), nuestros datos inmobiliarios de Madrid viven ordenados en **tres tablas separadas** (creadas con [`setup_housing_db.sql`](../../setup_housing_db.sql)) para respetar las reglas del buen modelado relacional:
* **`neighborhoods` (6 barrios):** Guarda una sola vez la renta media, seguridad, distancia al centro y colegios de *Salamanca, Chamberí, Centro Histórico, Arganzuela, Carabanchel y Vallecas*.
* **`properties` (350 viviendas):** Guarda las características físicas de cada piso (`square_meters`, `bedrooms`, `bathrooms`, `floor`, `construction_year`, `energy_rating`, si tiene ascensor, terraza, parking o piscina, y su estado `condition`).
* **`market_valuations` (350 tasaciones/ventas):** Guarda por cuánto se vendió realmente cada piso (`sale_price_eur`) y cuántos días estuvo en venta (`days_on_market`).

Pero un algoritmo de Machine Learning en Scikit-Learn **no sabe navegar por claves foráneas**: exige una **única matriz plana 2D**. Por eso lanzamos nuestro `SQL JOIN` maestro:

```python
query = """
SELECT 
    p.property_id, p.square_meters, p.bedrooms, p.bathrooms, p.floor,
    p.construction_year, p.energy_rating, p.has_elevator, p.has_terrace,
    p.has_parking, p.has_pool, p.condition,
    n.name AS neighborhood_name, n.avg_income_eur, n.safety_score,
    n.distance_center_km, n.schools_count,
    m.sale_price_eur, m.days_on_market
FROM properties p
JOIN neighborhoods n ON p.neighborhood_id = n.neighborhood_id
JOIN market_valuations m ON p.property_id = m.property_id;
"""

df = pd.read_sql_query(query, conn)
```
En ese instante ocurre el milagro de la ilustración: los paquetes cruzan desde Supabase por TCP/IP y aterrizan en la memoria RAM de Python convertidos en `df`, un **DataFrame de Pandas de `350 filas x 19 columnas`** donde cada fila es el retrato robot completo de una vivienda.

---

### 🧹 Capítulo 2: Esculpiendo las Variables en Pandas (`preprocess_features`)

Una vez tenemos `df` en memoria RAM, entramos en el taller de escultura de datos: la función `preprocess_features(df)` (líneas 96 a 142 de [`ml_pipeline.py`](../../ml_pipeline.py#L96-L142)). Los algoritmos de Machine Learning son puras ecuaciones algebraicas: **solo comen números limpios y bien escalados**. Mira los **6 pasos quirúrgicos** que aplicamos en Pandas:

#### Paso 2.1: De `True / False` a Interruptores Numéricos (`1` y `0`)
PostgreSQL nos entrega las comodidades de la vivienda como booleanos lógicos (`True` si tiene ascensor, `False` si no tiene). Con tres líneas convertimos esas cuatro columnas en ceros y unos matemáticos:
```python
bool_cols = ['has_elevator', 'has_terrace', 'has_parking', 'has_pool']
for col in bool_cols:
    df[col] = df[col].astype(int)  # True -> 1, False -> 0
```

#### Paso 2.2: El Arte de las Variables *Dummies* (`pd.get_dummies`)
¿Qué hacemos con las columnas que contienen palabras en texto, como `neighborhood_name` (`"Chamberí"`, `"Vallecas"`...), `energy_rating` (`"A"`..`"G"`) y `condition` (`"Reformado"`, `"Obra nueva"`...)?
* Como vimos en los materiales visuales, **jamás debemos numerar los barrios como `1, 2, 3, 4`**, porque engañaríamos a la ecuación haciéndole creer que el Barrio 4 "vale cuatro veces más" o es cuatro veces mayor que el Barrio 1.
* En su lugar, usamos **One-Hot Encoding con `pd.get_dummies`**:
```python
cat_cols = ['energy_rating', 'condition', 'neighborhood_name']
df_encoded = pd.get_dummies(df, columns=cat_cols, drop_first=True, dtype=int)
```
Cada categoría se desdobla en su propia columna interruptor (`0` o `1`), dejando la primera categoría como referencia base (`drop_first=True`) para evitar información redundante en las regresiones lineales. De golpe, nuestra tabla pasa de 19 columnas a una matriz puramente numérica lista para el álgebra lineal.

#### Paso 2.3: Separando las Pistas (`X`) del Objetivo (`y`) — ¡Sin Trampas!
Ahora dividimos verticalmente nuestra tabla en dos bandejas:
* **`y` (La Variable Objetivo / *Target*):** La columna `sale_price_eur` (el precio real en euros que queremos que la IA aprenda a predecir).
* **`X` (La Matriz de Características / *Features*):** Todas las pistas descriptivas de la vivienda, **quitando explícitamente tres columnas prohibidas**:
```python
drop_cols = ['property_id', 'sale_price_eur', 'days_on_market']
X = df_encoded.drop(columns=drop_cols)
y = df_encoded['sale_price_eur']
```
Recordad siempre por qué expulsamos esas tres columnas:
1. `property_id`: Es solo el número de carné del piso en la base de datos; no tiene ningún sentido físico.
2. `sale_price_eur`: ¡Es la propia respuesta `y`! Dejarla en `X` sería darle al alumno el examen con las soluciones impresas al lado.
3. `days_on_market`: **Trampa mortal de fuga del futuro (*Data Leakage*)**. Solo sabemos cuántos días tardó en venderse un piso *después* de haberse vendido; cuando un cliente nos pida tasar su casa antes de sacarla a la venta, ese dato no existirá.

#### Paso 2.4: Escudo contra Nulos (`SimpleImputer`)
Por si hubiéramos extraído datos incompletos con un `LEFT JOIN`, el código verifica `X.isnull().sum().sum()`. Si encontrara algún hueco (`NaN`), lo rellenaría con la **mediana** (`SimpleImputer(strategy='median')`), protegiendo a Scikit-Learn de colapsar ante valores vacíos sin dejarse arrastrar por mansiones extremas.

#### Paso 2.5: Guardar el Examen Bajo Llave (`train_test_split`)
Separamos nuestras 350 viviendas horizontalmente en dos grupos con semilla fija (`random_state=42`) para que a todos en clase y en casa nos salgan exactamente los mismos números:
```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```
* **280 viviendas (`80%` — `Train`):** Serán los libros de estudio con los que entrenaremos a los algoritmos.
* **70 viviendas (`20%` — `Test`):** Se guardan en un sobre cerrado. Ningún modelo las verá hasta la hora de ponerle nota.

#### Paso 2.6: Nivelar la Balanza con `StandardScaler` (Ajustando SOLO en `Train`)
En `X` conviven el número de baños (`1` a `4`) con la renta media anual del barrio (`22.000 €` a `75.000 €`). Para que los algoritmos que miden distancias o penalizan pesos no crean que la renta es 20.000 veces más importante que los baños solo por sus unidades, estandarizamos a media `0` y desviación típica `1`:
```python
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)  # Aprende media y desviación SOLO de las 280 casas de train
X_test_scaled  = scaler.transform(X_test)       # Escala las 70 casas del examen con la regla de train
```

---

### 🤖 Capítulo 3: Lo que No Nos Dio Tiempo a Ver en Directo (¡El Gran Torneo de los 11 Modelos!)

Y justo aquí, con las bandejas `X_train`, `X_test`, `X_train_scaled` y `X_test_scaled` relucientes encima de la mesa, es donde empieza la función **`evaluate_regression_models(...)`** (líneas 144 a 192 de [`ml_pipeline.py`](../../ml_pipeline.py#L144-L192)) seguida de **`evaluate_classification_model(...)`** (líneas 194 a 233).

Cuando lo ejecutéis en casa, vais a presenciar en menos de **3 segundos** cómo vuestra máquina virtual entrena y hace competir a **11 cerebros matemáticos distintos**:

#### 🏆 Parte A: La Competición de los 10 Tasadores de Precios (Regresión Continua)
Fijaos en qué elegante es el diseño del diccionario `models` en el código: cada algoritmo va acompañado de un interruptor booleano (`True` o `False`) que indica si ese algoritmo necesita la matriz escalada (`X_train_scaled`) o prefiere los datos en sus unidades naturales (`X_train`):

```python
models = {
    "1. Linear Regression (OLS)":        (LinearRegression(), False),
    "2. Ridge Regression (L2)":          (Ridge(alpha=10.0), True),
    "3. Lasso Regression (L1)":          (Lasso(alpha=100.0, max_iter=5000), True),
    "4. ElasticNet (L1 + L2)":           (ElasticNet(alpha=1.0, l1_ratio=0.5, max_iter=5000), True),
    "5. K-Nearest Neighbors (KNN)":      (KNeighborsRegressor(n_neighbors=5), True),
    "6. Decision Tree Regressor":        (DecisionTreeRegressor(max_depth=6, random_state=42), False),
    "7. Random Forest Regressor":        (RandomForestRegressor(n_estimators=150, max_depth=10, random_state=42), False),
    "8. Gradient Boosting (GBM)":        (GradientBoostingRegressor(n_estimators=150, learning_rate=0.1, max_depth=4, random_state=42), False),
    "9. AdaBoost Regressor":             (AdaBoostRegressor(n_estimators=80, random_state=42), False),
    "10. Support Vector Regressor (SVR)":(SVR(kernel='rbf', C=100000, epsilon=5000), True)
}
```

A continuación, un único bucle `for` recorre los 10 algoritmos aplicando la **interfaz universal de Scikit-Learn** (una de las APIs mejor diseñadas de la historia del software):
1. **`model.fit(X_tr, y_train)`:** El algoritmo estudia las 280 viviendas de entrenamiento y ajusta internamente sus pendientes $\beta$, sus distancias de vecinos, sus preguntas de árbol o su tubo de soporte.
2. **`y_pred = model.predict(X_te)`:** Le entregamos las **70 viviendas secretas del examen (`X_te`)** sin decirle cuánto valen, y el modelo emite sus 70 tasaciones en euros (`y_pred`).
3. **El Veredicto de las 4 Métricas:** Comparamos las 70 tasaciones del modelo (`y_pred`) contra los 70 precios reales de notaría (`y_test`) calculando:
   - **`R² Score`:** Qué porcentaje de la variación de precios logra explicar (cuanto más cerca de `1.0`, mejor).
   - **`MAE (€)`:** Cuántos euros de media se desvía en una tasación normal.
   - **`RMSE (€)`:** El error cuadrático en euros (que castiga con lupa si algún piso tuvo un fallo grave).
   - **`MAPE (%)`:** El porcentaje medio de error relativo.

Al terminar el bucle, Pandas ordena los 10 modelos de mayor a menor `R²` e imprime la **Tabla Clasificatoria Final**, donde veréis cómo los modelos de ensamble de árboles no lineales —encabezados por **Gradient Boosting (`GBM`, con un $R^2 \approx 0.978$)** y **Random Forest**— superan a las rectas rígidas tradicionales al capturar que, en el mundo real, un metro cuadrado extra en el barrio de Salamanca con terraza no suma lo mismo que un metro cuadrado sin ascensor lejos del centro.

#### 🎯 Parte B: El Algoritmo 11 — ¿Es una Vivienda *Premium*? (`LogisticRegression`)
Para cerrar con broche de oro, la función `evaluate_classification_model` os muestra cómo con **exactamente las mismas características `X`** podemos pasar de un problema de **Regresión** (predecir euros) a uno de **Clasificación Binaria** (predecir una categoría `Sí / No`):
1. Calculamos la mediana de precio en `train` (`threshold = y_train.median()`). Todo piso por encima de ese umbral se etiqueta como **`1` (*Vivienda Premium*)** y el resto como **`0` (*Estándar*)**.
2. Entrenamos `LogisticRegression()`, que pasa la combinación de variables por una curva **Sigmoide** para estimar la **probabilidad de ser Premium** (`0%` a `100%`).
3. Al ejecutarlo veréis aparecer en pantalla su **Exactitud (`Accuracy` > 92%)**, su **Precisión**, su **Recall**, su **`ROC-AUC` (~0.984)** y su **Matriz de Confusión**, desglosando cuántos pisos normales y cuántos pisos Premium de los 70 del examen clavó a la perfección.

*(Y recordad que para profundizar visualmente en la intuición matemática de cada uno de estos 11 algoritmos y métricas tenéis justo al lado los dos manuales ilustrados que subimos al repositorio: la [Guía Visual de PostgreSQL a los 11 Modelos de ML](../Infografia_Practicas_ML/Manual_Visual_De_PostgreSQL_a_Machine_Learning.md) y el [Taller de Colab, Imputación, Dummies y Normalización](../despliegue_con_colab/Manual_Colab_Supabase_Imputacion_Dummies_y_Normalizacion.md)).*

---

## 🚀 ¡Ahora os Toca a Vosotros! Guía Rápida para Ejecutarlo en Casa

No dejéis este código solo leído en papel: **la verdadera satisfacción llega cuando pulsáis ▶ y veis la tabla comparativa de los 11 algoritmos aparecer frente a vuestros ojos**. Podéis hacerlo en 5 minutos de dos formas:

### Opción A: Desde vuestro Cuaderno de Google Colab en Google Drive (100% en la Nube)
1. Abrid **Supabase**, aseguraos de haber ejecutado en el *SQL Editor* el script [`setup_housing_db.sql`](../../setup_housing_db.sql) (que crea las 3 tablas e inserta los 6 barrios y las 350 viviendas) y copiad vuestra URI del **Session Pooler (IPv4, puerto 5432)**.
2. En un cuaderno nuevo de **Google Colab**, guardad esa URI en el icono de la llave 🔑 (**Secrets**) con el nombre `SUPABASE_DB_URL` e instalad el conector en la primera celda:
   ```python
   %pip -q install sqlalchemy "psycopg[binary]" scikit-learn pandas numpy
   ```
3. En la segunda celda, sustituid la función de conexión por `create_engine(userdata.get("SUPABASE_DB_URL"))` (tal como vimos en la [Lámina 02/08 del Taller de Colab](../despliegue_con_colab/Manual_Colab_Supabase_Imputacion_Dummies_y_Normalizacion.md)) y pegad las funciones `preprocess_features`, `evaluate_regression_models` y `evaluate_classification_model` de [`ml_pipeline.py`](../../ml_pipeline.py).
4. Pulsad **▶ Ejecutar**... ¡y mientras veis entrenarse los 11 modelos en tres segundos, pensad en el servidor físico en un rack de París o Madrid, en el Hipervisor, en la VM, en el pingüino Linux, en la PVM de Python y en el puente TCP/IP hasta Supabase trabajando en equipo solo para vosotros!

### Opción B: En vuestro propio Ordenador Local
1. Cread un archivo `.env` en la carpeta `Practicas/ML/` con las credenciales de vuestro PostgreSQL local o de Supabase (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_DATABASE`).
2. Ejecutad en vuestra terminal:
   ```bash
   python3 ml_pipeline.py
   ```
3. Y si después os quedáis con ganas de más, lanzad también el segundo experimento:
   ```bash
   python3 ml_pipeline_differentiated_imputation.py
   ```
   para ver en directo qué ocurre cuando simulamos datos ausentes del mundo real y enfrentamos un `INNER JOIN` estricto contra un `LEFT JOIN` con imputación inteligente.

---

> **💬 Nota Final de Fin de Curso:**  
> Ha sido un placer enorme compartir este viaje con vosotros: desde modelar nuestras primeras tablas y pelearnos con las claves foráneas, los `JOINs` y Git, pasando por desplegar servidores reales en Render conectados a MongoDB Atlas con asincronía en Node.js, hasta terminar cruzando dos nubes mundiales para entrenar Inteligencia Artificial sobre PostgreSQL.  
> **Nunca perdáis la curiosidad por mirar qué hay debajo del capó. ¡Muchísimo éxito en todo lo que construyáis a partir de hoy!** 🚀
