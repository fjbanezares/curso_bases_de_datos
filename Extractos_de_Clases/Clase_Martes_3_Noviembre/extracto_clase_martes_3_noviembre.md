# 📚 Apuntes de Clase: El Viaje del Dato (Bases de Datos, APIs y Git)

¡Bienvenidos al resumen de nuestra intensa sesión de hoy! Hemos viajado desde las profundidades de las bases de datos y la optimización de memoria, pasando por cómo se comunican los programas (y los humanos), hasta cómo salvar nuestro código con Git cuando nos equivocamos de repositorio.

<p align="center">
  <img src="info_clase_martes3.jpeg" alt="Pizarra visual de la clase: La locura del primer JOIN, APIs y Git" width="800" style="border-radius: 8px; box-shadow: 0 4px 14px rgba(0,0,0,0.18);" />
</p>

---

## 🎬 Bloque 1: Bases de Datos — De los Grafos al temido `JOIN`

### 1. El punto de partida: Bases de Datos de Grafos (Neo4j) vs. Relacionales (MySQL)
En el mundo real, todo está conectado. Si queremos responder a la pregunta: *"¿En qué películas ha actuado Leonardo DiCaprio?"*, existen dos enfoques muy distintos:

*   **En una Base de Datos de Grafos (ej. Neo4j):** Los datos se guardan como **nodos** ("pelotitas") y **relaciones** (flechas). Los cruces de datos que en sistemas tradicionales complejos podrían llevar horas, aquí se hacen en **milisegundos** porque las conexiones ya están físicamente creadas.
    *   *Representación mental:* `(Leo:Actor) -[:ACTED_IN]-> (Pelicula:Movie)`
    *   *Query en Cypher (Neo4j):*
        ```cypher
        MATCH (p:Person {name: 'Leonardo DiCaprio'})-[:ACTED_IN]->(m:Movie)
        RETURN m.title
        ```

*   **En una Base de Datos Relacional (MySQL):** No tenemos flechas directas. Tenemos **tablas** (como hojas de Excel) y debemos construir los puentes nosotros mismos en el momento de hacer la consulta usando `JOIN`.

---

### 2. Diseñando el modelo en MySQL (Relación $N:M$)
Un actor puede actuar en muchas películas ($N$) y una película tiene muchos actores ($M$). Esto es una relación **Muchos a Muchos ($N:M$)**. 

En SQL no podemos conectar dos tablas $N:M$ directamente; necesitamos romper esa relación en dos relaciones de **Uno a Muchos ($1:N$)** utilizando una **tabla intermedia**.

1.  **Tabla `actores`**: Tiene su Clave Primaria simple (`id_actor`).
2.  **Tabla `peliculas`**: Tiene su Clave Primaria simple (`id_pelicula`).
3.  **Tabla intermedia `actores_peliculas`**: Es el lado de la "$N$" en ambas relaciones. Por tanto, es quien guarda las **Claves Foráneas (FK)** que apuntan a las tablas principales. Su Clave Primaria (PK) es **compuesta** (la suma de ambas FK para que un mismo actor no se registre dos veces en la misma película).

---

### 3. La Filosofía de la Optimización: Filtrar antes de Cruzar
Antes de lanzarnos a unir tablas a lo loco, debemos pensar en la memoria RAM y el procesador del servidor:

1.  **Filtrado Horizontal (`WHERE`):** Si tenemos $100,000$ actores y cruzamos todos contra todas las películas, el servidor sufrirá. Si primero filtramos con `WHERE nombre LIKE '%DiCaprio%'`, pasamos de $100,000$ filas a **solo $1$ fila**.
2.  **Filtrado Vertical / Proyección (`SELECT`):** Usar `SELECT *` es una mala práctica en producción porque carga todas las columnas en memoria (biografía, fecha de nacimiento, foto...). Si solo proyectamos `SELECT id_actor, nombre`, ahorramos memoria y tiempo.
3.  **El peligro del Producto Cartesiano ($N \times M$):** Un `JOIN` sin condición multiplica todas las filas de la tabla A por todas las de la tabla B ($N \times M$ tuplas). Al añadir la condición `ON PK = FK`, filtramos esa explosión de datos para quedarnos **solo con las combinaciones que tienen sentido real**.

---

### 4. 💻 Práctica en MySQL: Código paso a paso

Copia y pega este bloque en tu gestor de MySQL para recrear exactamente lo que hicimos en clase:

```sql
-- 1. CREACIÓN DE LAS TABLAS
CREATE DATABASE IF NOT EXISTS cine_clase;
USE cine_clase;

CREATE TABLE actores (
    id_actor INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    nacionalidad VARCHAR(50)
);

CREATE TABLE peliculas (
    id_pelicula INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT
);

-- Tabla intermedia (Lado N de las dos relaciones 1:N)
CREATE TABLE actores_peliculas (
    id_actor INT,
    id_pelicula INT,
    papel VARCHAR(100),
    PRIMARY KEY (id_actor, id_pelicula), -- PK Compuesta
    FOREIGN KEY (id_actor) REFERENCES actores(id_actor),
    FOREIGN KEY (id_pelicula) REFERENCES peliculas(id_pelicula)
);

-- 2. INSERCIÓN DE DATOS DE PRUEBA
INSERT INTO actores (nombre, nacionalidad) VALUES 
('Leonardo DiCaprio', 'Estadounidense'),
('Cillian Murphy', 'Irlandés'),
('Margot Robbie', 'Australiana'),
('Kate Winslet', 'Británica');

INSERT INTO peliculas (titulo, anio) VALUES 
('Inception (Origen)', 2010),
('Titanic', 1997),
('The Wolf of Wall Street', 2013),
('Oppenheimer', 2023);

-- Relacionamos actores con películas (ID 1 es Leo)
INSERT INTO actores_peliculas (id_actor, id_pelicula, papel) VALUES 
(1, 1, 'Dom Cobb'),          -- Leo en Inception
(1, 2, 'Jack Dawson'),       -- Leo en Titanic
(1, 3, 'Jordan Belfort'),    -- Leo en Wolf of Wall Street
(2, 1, 'Robert Fischer'),    -- Cillian en Inception
(2, 4, 'J. Robert Oppenheimer'), -- Cillian en Oppenheimer
(3, 3, 'Naomi Lapaglia'),    -- Margot en Wolf of Wall Street
(4, 2, 'Rose DeWitt Bukater'); -- Kate en Titanic
```

#### La Consulta Definitiva (El enfoque por pasos de clase)
Siguiendo nuestra lógica de **filtrar primero a Leo**, ponerle el alias `Leo`, unirlo con la tabla intermedia y finalmente sacar el título de la película:

```sql
SELECT 
    Leo.nombre AS Actor,
    p.titulo AS Pelicula,
    p.anio AS Anio_Estreno,
    ap.papel AS Personaje
FROM 
    -- Paso 1: Filtramos y proyectamos SOLO lo que necesitamos (1 fila en lugar de miles)
    (SELECT id_actor, nombre 
     FROM actores 
     WHERE nombre LIKE '%DiCaprio%') AS Leo
-- Paso 2: Primer JOIN con la tabla intermedia usando PK = FK
INNER JOIN actores_peliculas ap ON Leo.id_actor = ap.id_actor
-- Paso 3: Segundo JOIN (puede ser INNER o LEFT) para obtener los datos de la película
LEFT JOIN peliculas p ON ap.id_pelicula = p.id_pelicula;
```

*(Nota: También podéis hacerlo con un `JOIN` directo tradicional poniendo el `WHERE` al final; el optimizador interno de MySQL intentará hacer exactamente este mismo truco por debajo).*

---

## 🍽️ Bloque 2: APIs, Sincronía, Asincronía y *Mindfulness*

### 1. ¿Qué es una API? (La metáfora del Restaurante)
Una **API** (*Application Programming Interface*) es el **camarero** de un restaurante:
*   **Tú (El Cliente / Frontend):** Miras la carta y haces un pedido. No necesitas saber cómo funciona el horno ni dónde guardan los tomates.
*   **El Camarero (La API):** Toma tu petición, la lleva a la cocina en un formato que ellos entienden y te devuelve el plato listo.
*   **La Cocina (El Servidor / Base de Datos):** Procesa el pedido y prepara los datos.

### 2. Comunicación Síncrona vs. Asíncrona
¿Qué pasa desde que pides el dato hasta que llega la respuesta?

| Característica | 📞 Comunicación Síncrona | 💬 Comunicación Asíncrona |
| :--- | :--- | :--- |
| **Ejemplo cotidiano** | **Una llamada telefónica** o hablar cara a cara. | **Un mensaje de WhatsApp** o un email. |
| **Comportamiento** | Te quedas bloqueado esperando la respuesta en tiempo real. | Envías el mensaje y sigues haciendo tu vida hasta que te contesten. |
| **En Programación** | El programa se **congela** (pantalla en blanco o *loading* infinito) hasta que el servidor responde. | Usamos `async / await` o *Promesas*. La web sigue funcionando mientras los datos viajan en segundo plano. |

### 3. Reflexión en clase: Tecnología vs. Humanidad 🧘‍♂️
*   **En el código (APIs):** Necesitamos la **asincronía**. Si llamamos a una API para pedir las películas de DiCaprio y el servidor tarda 3 segundos, no podemos congelar el navegador del usuario; debe ser asíncrono por eficiencia.
*   **En la vida real:** Nos hemos vuelto demasiado "asíncronos" (contestamos mensajes mientras hacemos otras tres cosas). Sin embargo, **la sincronía humana es sanadora**. Cuando hablas con alguien cara a cara y te mira a los ojos, ese canal síncrono te "bloquea" para que no puedas ponerte a mirar el móvil o hacer otra tarea. Te obliga a estar en el aquí y el ahora, generando un efecto de presencia plena (*mindfulness*) que ninguna tecnología asíncrona puede sustituir.

> [!TIP]
> **📘 Monográficos Extendidos de Asincronía, Mónadas y Máquinas Virtuales:**
> 1. 👉 [**Manual Maestro (20 Infografías): APIs, Asincronía, Promises, Event Loop y Presencia Humana**](./asyncronia_reflexiones/Manual_Asincronia_Promises_EventLoop_y_Lenguajes.md) *(El caso de la API del Clima en JS desde Callbacks hasta `async/await`, Event Loop y comparativa en 7 lenguajes).*
> 2. 👉 [**Manual de Bajo Nivel (15 Infografías): Futuros, Promesas, Mónadas y Concurrencia en las VMs (Scala, JS, Python, JVM, Go, Ruby, C)**](./asyncronia_reflexiones/futuros_y_promesas_bajo_nivel/Manual_Monadas_Futuros_VMs_y_Concurrencia_Bajo_Nivel.md) *(Separación `Future`/`Promise`, `map`/`flatMap`, desmitificación de las Mónadas, cómo ejecutan la concurrencia las Máquinas Virtuales sobre el hardware y Condiciones de Carrera).*
> 3. 👉 [**Guía Maestra (5 Infografías): El Kernel, los 4 Núcleos y el Dilema de las VMs — GIL (PVM), JVM y Node.js (V8)**](./asyncronia_reflexiones/kernel_y_concurrencia/Manual_Kernel_GIL_JVM_Node_y_PVM.md) *(Diccionario de siglas, por qué se diseñó el GIL en Python, por qué JS usa 1 solo hilo con Event Loop frente a los Workers, intérpretes vs JIT y ventajas e inconvenientes de cada arquitectura).*

---

## 🎒 Bloque 3: Supervivencia en Git y Filosofías de Trabajo

Hoy resolvimos dos grandes dudas existenciales sobre cómo funciona Git por dentro.

### 1. ¿Qué hace realmente `git add`? (La metáfora del Saco)
Imagina que estás haciendo una mudanza o preparando una cápsula del tiempo:
*   Trabajas en tus archivos (están esparcidos por tu habitación).
*   Hacer **`git add`** es **meter en un saco** (el *Staging Area*) únicamente los archivos que quieres guardar en la siguiente foto (*commit*). Puedes dejar fuera del saco archivos de prueba que aún no quieres guardar.
*   **¡Importante!** Cuando cierras el saco con `git commit`, Git es muy eficiente: no guarda copias enteras repetidas como si hicieras *"Guardar como... proyecto_final_v2.zip"*, sino que calcula y gestiona los **diferenciales (deltas/cambios)** respecto a la versión anterior.

---

### 2. El Problema del Clon Equivocado: *"¡No me deja hacer push!"*
**El caso:** Una compañera hizo `git clone` directamente del repositorio del profesor en lugar de hacer primero un **Fork** a su cuenta y clonar el suyo. Al intentar hacer `git push`, GitHub le denegó el permiso (¡menos mal, si no cualquiera podría borrar el código del profesor!).

Una vez que la alumna crea su propio repositorio o *Fork* en su cuenta de GitHub, tiene que cambiar "la tubería" (`remote`) de su ordenador para que apunte a su propio repositorio y no al del profesor.

#### Paso previo común: Cambiar a dónde apunta nuestro Git local
```bash
# 1. Borramos el enlace al repositorio del profesor
git remote remove origin

# 2. Añadimos el enlace al repositorio de la alumna (podemos llamarlo origin o origin2)
git remote add origin https://github.com/tu-usuario/tu-repositorio.git
```

Pero, ¿qué pasa si el repositorio nuevo de la alumna en GitHub ya tenía algún archivo creado (por ejemplo, un `README.md` distinto) y choca con lo que ella tiene en su ordenador? Aquí surgen **dos filosofías**:

#### 🔨 Filosofía A: "Por la fuerza bruta" (Reescribir la historia)
*   **Comandos:**
    ```bash
    git push -u origin main --force
    ```
*   **¿Qué hace?:** Le dice a GitHub: *"No me importa lo que tengas ahí arriba ni los commits previos que existan en la nube. Destrúyelo y pon exactamente lo que tengo en mi ordenador"*.
*   **¿Cuándo usarla?:** Es la vía más rápida cuando estás trabajando **tú solo** en tu propio *fork* recién creado y sabes al 100% que lo que vale es lo que tienes en tu PC. **¡Peligro!** Nunca uses `--force` en un repositorio compartido en equipo o borrarás el trabajo de tus compañeros.

#### 🤝 Filosofía B: "Integración y respeto por los ancestros" (La vía colaborativa)
*   **Comandos:**
    ```bash
    # Traemos los cambios de la nube y los fusionamos con los nuestros
    git pull origin main --allow-unrelated-histories
    
    # Subimos el resultado combinado respetando toda la historia
    git push -u origin main
    ```
*   **¿Qué hace?:** Respeta los *commits* ancestros que hubiera en el servidor, los descarga a tu ordenador, los une con tu trabajo local (creando un *commit* de unión si hace falta) y luego sube todo limpio.
*   **¿Cuándo usarla?:** Es la filosofía estándar en el mundo laboral. Mantiene la trazabilidad histórica intacta y asegura que ningún cambio previo se pierda por accidente.