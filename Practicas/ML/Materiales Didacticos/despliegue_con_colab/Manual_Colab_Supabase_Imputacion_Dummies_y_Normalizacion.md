# ☁️ Guía Visual de Taller: De Google Colab a PostgreSQL (Supabase), Imputación de Nulos, Variables Dummies y Normalización sin Fugas
### Manual Didáctico de las 8 Láminas de `despliegue_con_colab` para Dominar el Preprocesado Profesional en Scikit-Learn

> **Basado en la colección de 10 láminas ilustradas de `despliegue_con_colab` ("El taller de datos 01/08 a 08/08")**  
> *Objetivo:* Explicar paso a paso y sin dar nada por sabido cómo conectar un cuaderno de **Google Colab** a una base de datos **PostgreSQL en la nube (Supabase)** protegiendo las contraseñas, y resolver de una vez por todas las dudas más importantes sobre **cómo tratar valores nulos (`SimpleImputer` e indicadores de ausencia)**, **por qué y cómo transformar categorías en `Dummies` (`get_dummies` vs `OneHotEncoder`)**, **cómo funciona la Normalización/Escalado (`StandardScaler`, `MinMaxScaler`, `RobustScaler`)** y cómo empaquetarlo todo en un **`Pipeline` repetible sin fuga de información (*Data Leakage*)**.

---

## 📑 Índice del Taller (Las 8 Estaciones)

1. [**Lámina 01/08:** De Google Colab a PostgreSQL (Supabase Connect, Secrets y Psycopg 3)](#1-lámina-0108-de-google-colab-a-postgresql-supabase-connect-secrets-y-psycopg-3)
2. [**Lámina 02/08:** Del `SELECT` al DataFrame en Memoria y el Control de Calidad del Dato](#2-lámina-0208-del-select-al-dataframe-en-memoria-y-el-control-de-calidad-del-dato)
3. [**Lámina 03/08:** El Árbol de Decisiones ante los Nulos — ¿Borrar, Completar o Conservar?](#3-lámina-0308-el-árbol-de-decisiones-ante-los-nulos--borrar-completar-o-conservar)
4. [**Lámina 04/08 (y ediciones revisadas):** `SimpleImputer` al Microscopio — Las 4 Estrategias y por qué la Mansión de $400\text{ m}^2$ Destroza la Media](#4-lámina-0408-y-ediciones-revisadas-simpleimputer-al-microscopio--las-4-estrategias-y-por-qué-la-mansión-de-400text-m2-destroza-la-media)
5. [**Lámina 05/08:** Lo que Falta También Informa — Ausencia Real (`0`) vs Dato No Declarado (`add_indicator=True`)](#5-lámina-0508-lo-que-falta-también-informa--ausencia-real-0-vs-dato-no-declarado-add_indicatortrue)
6. [**Lámina 06/08:** Dummies a Fondo — Por qué un Barrio No es un Número y `pd.get_dummies` vs `OneHotEncoder`](#6-lámina-0608-dummies-a-fondo--por-qué-un-barrio-no-es-un-número-y-pdget_dummies-vs-onehotencoder)
7. [**Lámina 07/08:** Normalización y Escalado sin Mirar el Examen — `StandardScaler`, `MinMaxScaler` y `RobustScaler`](#7-lámina-0708-normalización-y-escalado-sin-mirar-el-examen--standardscaler-minmaxscaler-y-robustscaler)
8. [**Lámina 08/08:** El Pipeline que se Puede Repetir — `ColumnTransformer`, Validación Cruzada y Cero Fuga de Información](#8-lámina-0808-el-pipeline-que-se-puede-repetir--columntransformer-validación-cruzada-y-cero-fuga-de-información)

---

## 1. Lámina 01/08: De Google Colab a PostgreSQL (Supabase Connect, Secrets y Psycopg 3)

<p align="center">
  <img src="1. De Colab a PostgreSQL-2.png" alt="01/08: De Colab a PostgreSQL" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Explicación Didáctica Paso a Paso
Cuando trabajas en **Google Colab**, tu código Python no se ejecuta en tu portátil, sino en una máquina virtual gratuita de Google en la nube. Por tanto, esa máquina de Google no puede conectarse a un `localhost` de tu ordenador: necesita conectarse a una base de datos PostgreSQL accesible por Internet, como **Supabase**.

La **Lámina 01/08** te guía por los **4 pasos exactos** (y resuelve los tropiezos más frecuentes de conexión):

#### Paso 1️⃣: Obtener la URI correcta en Supabase (`Session Pooler` para IPv4)
* Dentro de tu proyecto en Supabase, pulsa el botón **`Connect`** arriba.
* **¡Truco vital!** En *Connection type*, selecciona **`Session pooler`** (puerto `5432`, versión **`IPv4`**).
  - *¿Por qué `Session pooler` y no conexión directa?* Porque las conexiones directas gratuitas de Supabase usan direcciones modernas **IPv6**, pero los contenedores de Google Colab salen a Internet solo por **IPv4**. El *Session pooler* de Supabase te da una pasarela compatible con **IPv4** para que Colab conecte a la primera sin dar error `Network is unreachable`.
* Ajusta el inicio de la URI para que empiece por **`postgresql+psycopg://...`** (ese `+psycopg` le indica a SQLAlchemy que utilice el controlador moderno **Psycopg 3**).

#### Paso 2️⃣: Guardar la URI en `Colab Secrets` (El icono de la llave 🔑)
* Nunca pegues tu URI con contraseña en una celda de código porque cualquiera con quien compartas el enlace de Colab o GitHub verá tu clave.
* En la barra lateral izquierda de Colab, haz clic en el **icono de la llave (Secrets / Secretos)**:
  - **Nombre:** `SUPABASE_DB_URL`
  - **Valor:** Pega ahí tu URI `postgresql+psycopg://usuario:password@host:5432/postgres`
  - **Acceso:** Activa el interruptor **`Notebook access` ($\checkmark$)**.

#### Paso 3️⃣: Instalar las dependencias con `%pip` (y la diferencia entre `psycopg2` y `psycopg` 3)
En la primera celda de tu cuaderno Colab ejecutamos:
```python
%pip -q install sqlalchemy "psycopg[binary]"
```
Observa las **tres aclaraciones magistrales** de la lámina:
1. **`%pip` vs `import`:**
   - **`%pip install ...`** descarga e instala la librería en el disco duro del entorno virtual de Colab conectado a tu sesión actual.
   - **`import ...`** carga esa librería ya instalada dentro de la memoria RAM del kernel de Python para poder usarla en tu código.
2. **`psycopg2-binary` (❌ Antiguo) vs `psycopg[binary]` (✅ Moderno):**
   - `psycopg2-binary` instala la versión 2 (cuya URI en SQLAlchemy es `postgresql+psycopg2://`).
   - `"psycopg[binary]"` instala **Psycopg 3**, la nueva generación del driver oficial de PostgreSQL para Python (cuya URI es `postgresql+psycopg://`).
3. **Paso 4️⃣ — ¿Qué pasa si reinicias o vuelves mañana a Colab?**
   - Las máquinas virtuales de Google Colab son **efímeras**: cuando se desconectan por inactividad o reinicias el entorno, Google te da una máquina limpia desde cero. Tus *Secrets* (la llave 🔑) sí se quedan guardados en tu cuenta, pero **debes volver a ejecutar la celda de `%pip install`**.

---

## 2. Lámina 02/08: Del `SELECT` al DataFrame en Memoria y el Control de Calidad del Dato

<p align="center">
  <img src="2. Del SELECT al DataFrame-10.png" alt="02/08: Del SELECT al DataFrame" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Explicación Didáctica Paso a Paso
Una vez instalado el driver en Colab, la **Lámina 02/08** nos muestra cómo abrir el canal cifrado, traer las 3 tablas unidas y pasar la **ITV de Calidad del Dato** antes de tocar un solo algoritmo de Machine Learning:

#### 💻 El Código Completo para tu Celda de Colab:
```python
import pandas as pd
from google.colab import userdata
from sqlalchemy import create_engine, text

# 1. CONEXIÓN SEGURA: Leemos el secreto sin exponer la contraseña y exigimos cifrado SSL/TLS
db_url = userdata.get("SUPABASE_DB_URL")
engine = create_engine(db_url, connect_args={"sslmode": "require"})

# 2. PRUEBA DE HUMO (SELECT 1): Comprobamos que el túnel hasta Supabase responde
with engine.connect() as conn:
    prueba = conn.execute(text("SELECT 1")).scalar()
    print("Conexión verificada con Supabase -> Resultado:", prueba)

    # 3. CONSULTA DEL MODELO DE DATOS (Uniendo properties, neighborhoods y market_valuations)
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
    df = pd.read_sql_query(text(query), conn)

# 4. LA LUPA DE INSPECCIÓN RÁPIDA EN PANDAS:
print(df.head())         # Primeras 5 filas
print(df.shape)          # (Filas, Columnas) -> (350, 19)
print(df.dtypes)         # Tipos de datos de cada columna
print(df.isna().sum())   # Conteo de nulos (NULL / NaN) por columna
```

#### 📋 El Control de Calidad (Esquina inferior de la Lámina 02/08)
Un científico de datos profesional **jamás confía a ciegas en la tabla recién descargada**. Comprueba siempre estos 5 puntos:
1. **Una sola fila por vivienda (Sin IDs duplicados):** Mira el dibujo *Antes ($\times$)* vs *Después ($\checkmark$)*. Si al hacer un `JOIN` con una tabla de ventas o reformas aparece dos veces el `property_id = 101`, tienes duplicados (`df['property_id'].duplicated().sum()`). Hay que deduplicar o agregar antes de seguir.
2. **Tipos de datos coherentes:** Que los números sean `int64`/`float64` y no textos `"320.000 €"` con el símbolo del euro pegado.
3. **Rangos razonables:** ¿Hay algún piso con `-15 m²`, en la planta `999` o construido en el año `3025`?
4. **Unidades claras:** Saber si el precio está en euros (`320000`) o en miles de euros (`320`), y la superficie en metros cuadrados (`m²`) o pies cuadrados (`sqft`).
5. **Nulos verdaderos vs "Nulos disfrazados" (Bocadillo del robot abajo a la derecha):**
   - `df.isna().sum()` detecta automáticamente `NULL` de SQL convertidos a `NaN`, `None` o `pd.NA`.
   - **¡Pero cuidado!** A veces en bases de datos antiguas alguien puso un **`0`** en el año de construcción o una **cadena vacía `""`** o **`"N/A"`** en el certificado energético para salir del paso. Para Pandas, `0` y `""` **NO son `NaN`**, así que debes investigarlos aparte con `df.describe()` y `df['col'].value_counts()`.

---

## 3. Lámina 03/08: El Árbol de Decisiones ante los Nulos — ¿Borrar, Completar o Conservar?

<p align="center">
  <img src="3. ¿Borrar, completar o conservar_-6.png" alt="03/08: ¿Borrar, completar o conservar?" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Explicación Didáctica Paso a Paso
Te encuentras con valores nulos (`NaN`) en tu DataFrame. ¿Qué haces? ¿Borras las filas con `dropna()`? ¿Borras la columna entera? ¿O rellenas los huecos (*imputas*)?

La **Lámina 03/08** te da una brújula de ingeniería en **4 escenarios reales**:

1. **Escenario 1 — Falta el Precio (`sale_price_eur` es nulo, la etiqueta objetivo `y`):**
   - Si estás entrenando un modelo supervisado de regresión, una fila sin precio es como un examen de prueba sin hoja de respuestas: **no sirve para entrenar ni para evaluar**.
   - **¿Qué hacemos?** La apartamos del conjunto de entrenamiento (`WHERE sale_price_eur IS NOT NULL`), **¡pero NO la borramos de la base de datos!**, porque esa vivienda sin precio es precisamente una vivienda en venta que nuestro modelo **podrá tasar en inferencia** una vez entrenado.
2. **Escenario 2 — Hay muy pocos nulos en una columna `X` y descartar esas filas es defendible:**
   - Puedes usar `df.dropna(subset=['columna'])`, pero con una obligación científica: **medir cuántas filas eliminas y qué perfiles estás perdiendo**.
   - *Mira la reflexión de la chica abajo a la izquierda:* **"¿Falta al azar o faltan más datos en viviendas antiguas?"**. Si los pisos sin año de construcción registrado en el catastro son casi todos pisos históricos del centro de antes de 1920, y haces `dropna()`, **habrás borrado del mapa todas las viviendas antiguas**, provocando un **Sesgo de Selección (*Selection / Survivorship Bias*)** gravísimo en tu modelo.
3. **Escenario 3 — Una columna está casi vacía (ej. 95% de nulos) y no aporta señal al objetivo:**
   - Considera eliminar esa columna de `X` y comprobar en validación si el modelo rinde igual o mejor sin ella.
4. **Escenario 4 — La columna es útil para tasar pero tiene huecos:**
   - Tienes dos caminos excelentes:
     * **Camino A:** **Imputar** el valor faltante según su significado real (mediana, moda, constante `"Desconocido"`...).
     * **Camino B:** Usar un algoritmo moderno de árboles que acepta `NaN` directamente sin necesidad de imputar, como **`HistGradientBoostingRegressor`** de Scikit-Learn (que aprende durante el entrenamiento por qué rama del árbol conviene enviar a las viviendas que tienen `NaN`).

---

## 4. Lámina 04/08 (y ediciones revisadas): `SimpleImputer` al Microscopio — Las 4 Estrategias y por qué la Mansión de $400\text{ m}^2$ Destroza la Media

<p align="center">
  <img src="4. SimpleImputer_ cuatro estrategias de imputación-1.png" alt="04/08 a: SimpleImputer cuatro estrategias" width="32%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15); margin-right: 1%;" />
  <img src="4. SimpleImputer_ cuatro estrategias de imputación-7.png" alt="04/08 b: Edición revisada SimpleImputer" width="32%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15); margin-right: 1%;" />
  <img src="4. SimpleImputer_ cuatro estrategias-3.png" alt="04/08 c: Variante SimpleImputer" width="32%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Explicación Didáctica Paso a Paso
Cuando decidimos rellenar los huecos con la herramienta **`SimpleImputer`** de Scikit-Learn, disponemos de **4 estrategias**. Las **Láminas 04/08** demuestran con un ejemplo numérico inolvidable por qué en datos inmobiliarios (y salariales o bancarios) **casi siempre preferimos la Mediana frente a la Media**:

#### 🏠 El Experimento de los 4 Pisos en `TRAIN`: `[50, 60, 70, 400] m²`
Imagina que en nuestro conjunto de entrenamiento tenemos tres pisos normales de barrio (`50 m²`, `60 m²` y `70 m²`) y un ático palaciego de lujo de **`400 m²`**. Y llega un quinto piso cuyos metros cuadrados vienen como **`NULL`**.

1. **¿Qué pasa si rellenas con la Media (`SimpleImputer(strategy='mean')`)?**
   $$\text{Media} = \frac{50 + 60 + 70 + 400}{4} = \frac{580}{4} = \mathbf{145\text{ m}^2}$$
   * **¡Desastre!** La mansión extrema de `400 m²` ha arrastrado a la media hacia arriba. Al piso sin dato le adjudicas **`145 m²`** (un tamaño enorme que no se parece en nada a la inmensa mayoría de pisos normales de `50–70 m²`).
   * *¿Cuándo se usa `strategy='mean'`?* Solo cuando la variable numérica tiene una distribución **razonablemente simétrica (tipo campana) y sin valores extremos (*outliers*)**.
2. **¿Qué pasa si rellenas con la Mediana (`SimpleImputer(strategy='median')`)?**
   * Ordenamos los valores de menor a mayor: `50`, **`60`, `70`**, `400`.
   * La **Mediana** es el valor que queda justo en el centro (el promedio de los dos centrales `60` y `70`):
     $$\text{Mediana} = \frac{60 + 70}{2} = \mathbf{65\text{ m}^2}$$
   * **¡Perfecto!** Aunque el ático de lujo midiera `400 m²` o `4.000 m²`, la mediana sigue siendo **`65 m²`**, un valor totalmente representativo de un piso típico.
3. **¿Y para variables Categóricas (de texto, como Tipo de Vivienda o Certificado Energético)?**
   - **`strategy='most_frequent'` (La Moda / Categoría más común):** Si en tus datos hay tres `"Piso"` y una `"Casa"`, rellena el hueco con `"Piso"`. Es útil si hay poquísimos nulos, pero tiene una pega: **oculta el hecho de que ese dato faltaba**.
   - **`strategy='constant', fill_value='Desconocido'` (Marca explícita):** En lugar de inventarte que el certificado energético era `"C"`, lo rellenas con la palabra **`"Desconocido"`**. Así el modelo distingue perfectamente los pisos que no han presentado certificado.

> [!WARNING]
> **Regla Sagrada al pie de la Lámina 04/08:**
> ***"El valor se aprende con `train`. En `test` repito el `65 m²`, aunque cambien los datos."***
> Jamás calcules la mediana sobre los pisos de `test`. Llamas a `imputer.fit(X_train)` (aprende `65 m²`) y cuando haces `imputer.transform(X_test)` rellena cualquier hueco de `test` con ese `65 m²` aprendido en `train`.

---

## 5. Lámina 05/08: Lo que Falta También Informa — Ausencia Real (`0`) vs Dato No Declarado (`add_indicator=True`)

<p align="center">
  <img src="5. Lo que falta también informa-9.png" alt="05/08: Lo que falta también informa" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Explicación Didáctica Paso a Paso
En el sector inmobiliario (igual que en medicina o banca), **el hecho de que un dato no esté relleno muchas veces es una pista valiosísima en sí misma**:
* Si un vendedor pone un anuncio en un portal inmobiliario y **no rellena la Calificación Energética**, suele ser porque el edificio es antiguo o tiene una letra mala (`F` o `G`).
* Si no rellena si tiene **Garaje (`has_parking`)**, nos encontramos ante **tres estados lógicos distintos** (panel 3 de la **Lámina 05/08**):
  1. 🟢 **`Sí (1)`:** Sabemos que tiene plaza de garaje.
  2. 🔴 **`No (0)`:** Sabemos con certeza que la vivienda **NO** tiene garaje.
  3. 🟣 **`No informado (NULL)`:** No lo sabemos (el vendedor dejó la casilla en blanco).

#### 💡 ¿Cómo diferenciamos un `0` real ("No tiene garaje") de un `0` imputado ("No sabemos si tiene")?
Mira la tabla central de la **Lámina 05/08** (**Alternativa con indicador**):
* En Scikit-Learn, si configuras `SimpleImputer(..., add_indicator=True)`, el imputador rellena el hueco con `0` para que las ecuaciones matemáticas puedan multiplicar sin romperse con `NaN`, **pero añade automáticamente una columna hermana llamada `parking_missing` (`0` o `1`)**:

| ID Vivienda | Realidad del anuncio | `has_parking` (tras imputar) | `parking_missing` (indicador) | Qué entiende el modelo de ML |
| :---: | :--- | :---: | :---: | :--- |
| **`v001`** | Tiene garaje | **`1`** | **`0`** | ✅ Sí tiene garaje (dato confirmado) |
| **`v002`** | Confirmado SIN garaje | **`0`** | **`0`** | ❌ No tiene garaje (ausencia real confirmada) |
| **`v003`** | Casilla en blanco (`NULL`) | **`0`** | **`1`** | ❓ Dato desconocido / faltante (el modelo puede darle un ajuste propio a esa incertidumbre) |

*(Al pie de la lámina también se mencionan dos imputadores multivariantes avanzados de Scikit-Learn para cuando quieres ir más allá de la mediana simple: **`KNNImputer`**, que rellena el hueco mirando cuánto miden los pisos vecinos más parecidos, e **`IterativeImputer`**, que entrena un pequeño modelo de regresión con el resto de columnas para estimar el dato faltante).*

---

## 6. Lámina 06/08: Dummies a Fondo — Por qué un Barrio No es un Número y `pd.get_dummies` vs `OneHotEncoder`

<p align="center">
  <img src="6. Un barrio no es un número-5.png" alt="06/08: Dummies: un barrio no es un número" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Explicación Didáctica Paso a Paso
Esta **Lámina 06/08** aclara una de las dudas más repetidas en clase sobre **Variables Dummies (*One-Hot Encoding*)**:

#### 1. ¿Qué hace exactamente la codificación *One-Hot / Dummy*?
Toma una columna de texto con $K$ categorías (por ejemplo, `Barrio` con `Centro`, `Chamberí`, `Vallecas`) y la sustituye por columnas binarias (`0` o `1`) donde solo se enciende (`1`, *"One-Hot"*) el interruptor del barrio al que pertenece esa fila:

| Fila | Columna Original (`Barrio`) | $\longrightarrow$ | `Barrio_Centro` | `Barrio_Chamberí` | `Barrio_Vallecas` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `Centro` | $\longrightarrow$ | **`1`** | `0` | `0` |
| 2 | `Chamberí` | $\longrightarrow$ | `0` | **`1`** | `0` |
| 3 | `Vallecas` | $\longrightarrow$ | `0` | `0` | **`1`** |

#### 2. La Gran Pregunta: ¿Cuándo uso `pd.get_dummies()` y cuándo `OneHotEncoder` de Scikit-Learn?
En los dos scripts de la práctica hemos visto ambos. ¿Por qué en producción es mucho más seguro **`OneHotEncoder(handle_unknown='ignore')`**?

* **`pd.get_dummies(df)` (En Pandas — Ideal para exploración rápida):**
  - Mira únicamente las palabras que aparecen en el DataFrame que le pasas en ese instante.
  - **¿Qué problema tiene si lo aplicas por separado en `train` y en `test` (o cuando un cliente entra a la web a tasar un piso)?**
    * Imagina que en `train` había pisos de `Centro`, `Chamberí` y `Vallecas` (3 columnas).
    * Pero el día del examen (`test`) o en producción entra un cliente con un piso de un **barrio nuevo que no estaba en `train`: `"Retiro"`**, o en el test solo hay pisos de `Centro`.
    * Si usas `pd.get_dummies`, el DataFrame nuevo tendrá **columnas distintas o en distinto orden** que las que espera el modelo, y Scikit-Learn explotará con un `ValueError: Feature names unseen at fit time`.
* **`OneHotEncoder(handle_unknown='ignore')` (En Scikit-Learn — El estándar para Pipelines):**
  - Se ajusta **solo con `train` (`encoder.fit(X_train)`)** y memoriza la plantilla exacta de columnas: `[Centro, Chamberí, Vallecas]`.
  - Si en `test` o en producción aparece un barrio nunca visto (**`Retiro`**), gracias a `handle_unknown='ignore'` **no se rompe ni cambia el número de columnas**: simplemente codifica `Retiro` poniendo **ceros en las tres columnas (`[0, 0, 0]`)** y el modelo sigue funcionando sin caerse.

#### 3. ¿Para qué sirve `drop_first=True`? (La trampa de la multicolinealidad)
* Si sabemos que solo existen 3 barrios (`Centro`, `Chamberí`, `Vallecas`), tener 3 columnas es **redundante**: si un piso tiene `0` en `Chamberí` y `0` en `Vallecas`, por fuerza tiene que ser de `Centro` ($\text{Centro} = 1 - \text{Chamberí} - \text{Vallecas}$).
* En una **Regresión Lineal OLS clásica con intercepto ($\beta_0$)**, poner las 3 columnas crea una dependencia lineal exacta (*Dummy Variable Trap*). Al activar **`drop_first=True`** (en `get_dummies`) o **`drop='first'`** (en `OneHotEncoder`), eliminamos la primera columna (`Centro`), que pasa a ser el **precio base del intercepto $\beta_0$**, y los coeficientes de `Chamberí` y `Vallecas` miden simplemente *"cuántos euros más o menos cuesta ese barrio respecto a Centro"*.
* *(En cambio, en árboles de decisión o modelos con regularización Ridge/Lasso o cuando usamos `handle_unknown='ignore'` para capturar barrios nuevos como `[0,0,0]`, suele dejarse sin `drop_first`).*

---

## 7. Lámina 07/08: Normalización y Escalado sin Mirar el Examen — `StandardScaler`, `MinMaxScaler` y `RobustScaler`

<p align="center">
  <img src="7. Escalar sin mirar el examen-8.png" alt="07/08: Escalar sin mirar el examen" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Explicación Didáctica Paso a Paso
En clase a menudo se usa la palabra **"Normalización"** de forma general para referirse a **poner todas las variables numéricas en una escala comparable (Escalado)**. La **Lámina 07/08** lo explica visualmente con una claridad total:

#### 1. ¿Por qué es obligatorio escalar cuando mezclamos `Metros (m²)` y `Renta (€)`?
Mira la gráfica superior izquierda (*Antes, sin escalar*):
* El eje horizontal (`Metros`) se mueve en **decenas** (de `60` a `120 m²`: una diferencia de `60` unidades).
* El eje vertical (`Renta`) se mueve en **miles** (de `1.000` a `4.000 €`: una diferencia de `3.000` unidades).
* Si un algoritmo como **KNN** o **SVR** calcula la distancia entre dos viviendas ($\sqrt{(\Delta \text{metros})^2 + (\Delta \text{renta})^2}$), el término de la renta elevado al cuadrado ($3.000^2 = 9.000.000$) **aplasta por completo** al de los metros ($60^2 = 3.600$). ¡El modelo ignoraría los metros cuadrados del piso y miraría casi exclusivamente la renta!
* Al **escalar** (gráfica derecha: *Después*), ambos ejes se mueven entre `-2` y `+2`, y las dos variables aportan de forma justa.

#### 2. Los 3 Escaladores de Scikit-Learn (Cuándo elegir cada uno):

| Escalador | Fórmula Matemática (calculada SOLO en `train`) | Ejemplo Práctico | Cuándo usarlo y Precauciones |
| :--- | :---: | :--- | :--- |
| **1. `StandardScaler`**<br>*(Estandarización Z-score)* | $z = \frac{x - \text{media}_{\text{train}}}{\text{desviación}_{\text{train}}}$ | Si en `train` la media es $80\text{ m}^2$ y la desviación es $20\text{ m}^2$, un piso de $100\text{ m}^2$ pasa a valer $z = \frac{100-80}{20} = \mathbf{+1.0}$. | **El más usado por defecto** (deja media `0` y desviación `1`). Sensible si hay valores extremos gigantes que distorsionen la media. |
| **2. `MinMaxScaler`**<br>*(Escalado a rango $[0, 1]$)* | $x' = \frac{x - \min_{\text{train}}}{\max_{\text{train}} - \min_{\text{train}}}$ | El piso más pequeño de `train` pasa a valer `0.0` y el más grande pasa a valer `1.0`. | Útil cuando necesitas números acotados entre `0` y `1` (ej. píxeles de imágenes). **¡Ojo!** Si en `test` aparece un piso más grande que el máximo de `train`, dará un número **mayor que `1.0`** (o menor que `0.0`). |
| **3. `RobustScaler`**<br>*(Escalado robusto con Mediana e IQR)* | $x' = \frac{x - \text{Mediana}_{\text{train}}}{\text{IQR}_{\text{train}}}$<br>*(donde $\text{IQR} = Q_{75} - Q_{25}$)* | Resta la mediana y divide por la anchura de la caja central del 50% de los pisos. | **El mejor cuando tienes *outliers* (mansiones extremas)**, porque ni la mediana ni el rango intercuartílico ($\text{IQR}$) se dejan arrastrar por los extremos. |

#### 💡 El Mito Desmontado (Esquina inferior derecha de la Lámina 07/08)
> ***"Importante: estandarizar NO vuelve normal (campana de Gauss) la distribución."***
Mira los dos histogramas abajo a la derecha (morado *Antes* vs verde *Después*): si la variable original `x` estaba sesgada hacia la izquierda con una cola larga a la derecha (como ocurre siempre con los precios o superficies de las viviendas), al aplicarle `StandardScaler` cambias los números del eje horizontal para que estén centrados en el `0`, **pero la silueta del histograma sigue teniendo exactamente la misma forma asimétrica**. *(Para cambiar la forma de una distribución sesgada hacia una campana haría falta una transformación no lineal como el logaritmo `np.log1p(x)` o `PowerTransformer`).*

---

## 8. Lámina 08/08: El Pipeline que se Puede Repetir — `ColumnTransformer`, Validación Cruzada y Cero Fuga de Información

<p align="center">
  <img src="8. El pipeline que se puede repetir-4.png" alt="08/08: El pipeline que se puede repetir" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Explicación Didáctica Paso a Paso
La **Lámina 08/08** cierra el taller enseñándonos a construir la arquitectura limpia, profesional y libre de errores que se usa en la industria: empaquetar todo el preprocesamiento y el modelo dentro de un **`Pipeline` con `ColumnTransformer`**.

#### ❌ El Error Típico que provoca Fuga de Información (*Data Leakage* — Viñeta inferior izquierda)
Muchos principiantes hacen esto:
1. Toman el DataFrame completo `df` (las 350 viviendas).
2. Calculan la mediana, rellenan los nulos, hacen `get_dummies` y escalan **sobre las 350 viviendas juntas**.
3. Y *después* hacen el `train_test_split`.
* **¿Por qué está mal?** Porque al calcular la mediana o la media sobre las 350 viviendas, **las 70 viviendas del examen (`test`) ya han influido en los números con los que entrenas**. Has "espiado" el examen antes de empezar.

#### ✅ La Arquitectura Profesional con `ColumnTransformer` + `Pipeline` (Viñeta inferior derecha)
Mira cómo el código que resume la **Lámina 08/08** garantiza que **jamás haya fuga de datos**, ni siquiera cuando haces **Validación Cruzada (*Cross-Validation*)**:

```python
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.ensemble import GradientBoostingRegressor

# 1. PRIMERO separamos X (quitando target, ID y datos post-venta) e y:
y = df["sale_price_eur"]
X = df.drop(columns=["sale_price_eur", "property_id", "days_on_market"])

# 2. SEGUNDO hacemos el split en train y test ANTES de calcular ninguna mediana o escala:
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.20, random_state=42)

# 3. Definimos qué columnas van por el carril numérico y cuáles por el categórico:
cols_numericas   = ["square_meters", "bedrooms", "bathrooms", "floor", "construction_year",
                    "avg_income_eur", "safety_score", "distance_center_km", "schools_count",
                    "has_elevator", "has_terrace", "has_parking", "has_pool"]
cols_categoricas = ["energy_rating", "condition", "neighborhood_name"]

# 4. Construimos el ColumnTransformer (cada tipo de columna recibe su receta a medida):
preprocesador = ColumnTransformer(transformers=[
    ("num", Pipeline([
        ("imputador_mediana", SimpleImputer(strategy="median")),
        ("escalador", StandardScaler())
    ]), cols_numericas),
    ("cat", Pipeline([
        ("imputador_desc", SimpleImputer(strategy="constant", fill_value="Desconocido")),
        ("dummies_seguras", OneHotEncoder(handle_unknown="ignore", sparse_output=False))
    ]), cols_categoricas)
])

# 5. Unimos el Preprocesador + el Modelo en un único Pipeline repetible:
pipeline_tasador = Pipeline([
    ("preprocesado", preprocesador),
    ("modelo", GradientBoostingRegressor(n_estimators=150, learning_rate=0.1, max_depth=4, random_state=42))
])

# 6. En Validación Cruzada (k-Fold), cada fold reajusta sus medianas y escalas SOLO en su sub-train:
scores_cv = cross_val_score(pipeline_tasador, X_train, y_train, cv=5, scoring="r2")
print(f"R² medio en Validación Cruzada (5 Folds sin fuga): {scores_cv.mean():.3f}")

# 7. Ajuste final en todo X_train y evaluación limpia en X_test:
pipeline_tasador.fit(X_train, y_train)        # Aprende medianas, categorías, escalas y árboles SOLO de train
predicciones_test = pipeline_tasador.predict(X_test)  # Aplica exactamente esos pasos a test
```

---

## 🎓 Resumen de Bolsillo: Las 6 Ideas Clave del Taller

1. **En Google Colab usa `Colab Secrets` (`userdata.get`) + `Session Pooler (IPv4)` + `"psycopg[binary]"`:** Proteges tus contraseñas de Supabase y evitas fallos de red IPv6.
2. **Inspecciona antes de entrenar:** Verifica que haya **1 fila por vivienda** (sin IDs duplicados tras el `JOIN`), y recuerda que `.isna()` detecta `NULL`/`NaN`, pero los `0` o `""` sospechosos debes auditarlos tú.
3. **Mediana vs Media en `SimpleImputer`:** En variables con asimetría o valores extremos (como una mansión de $400\text{ m}^2$), la **Mediana (`65 m²`)** es robusta mientras que la **Media (`145 m²`)** se deforma.
4. **Ausencia confirmada (`0`) $\neq$ Dato desconocido (`NULL`):** Usa la categoría `"Desconocido"` en variables categóricas o un indicador de ausencia (`add_indicator=True`) cuando el hecho de que falte el dato también aporte información.
5. **`OneHotEncoder(handle_unknown='ignore')` para producción:** A diferencia de `pd.get_dummies()`, garantiza que tu modelo no se rompa si mañana aparece un barrio nuevo (`Retiro` $\rightarrow$ `[0, 0, 0]`).
6. **Escala y preprocesa SIEMPRE dentro de un `Pipeline` después del split:** `StandardScaler`, `SimpleImputer` y `OneHotEncoder` hacen `.fit()` **exclusivamente en `train`** y `.transform()` en `test`.
