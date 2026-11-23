# 🏠 Guía Visual Maestra: De PostgreSQL (Supabase) a Machine Learning con Python
### Recorrido Didáctico Paso a Paso por las 20 Láminas del Pipeline Inmobiliario (SQL JOIN, Pandas, Preprocesado y los 11 Algoritmos de Tasación y Clasificación)

> **Basado en la colección de 21 láminas ilustradas de `Infografia_Practicas_ML`**  
> *Objetivo:* Que cualquier estudiante o profesional pueda recorrer visualmente, desde cero y sin lagunas, el viaje completo de un dato inmobiliario: desde que vive normalizado en tres tablas de **PostgreSQL / Supabase**, pasando por su unión con **SQL `JOIN`**, su carga en memoria como **DataFrame de Pandas**, la ingeniería de variables (**Dummies, Escalado y División Train/Test sin fuga de datos**), hasta el funcionamiento interno y evaluación matemática de **10 algoritmos de Regresión** (para predecir el precio en euros) y **1 algoritmo de Clasificación** (Regresión Logística para detectar viviendas *Premium*).

---

## 📑 Índice del Viaje Visual (Las 20 Estaciones)

1. [**Estación 1 (Lámina 01/20):** De Supabase al Modelo — La Gran Fábrica en 5 Pasos](#estación-1-lámina-0120-de-supabase-al-modelo--la-gran-fábrica-en-5-pasos)
2. [**Estación 2 (Lámina 02/20):** Tres Tablas, Una Vivienda — El Modelo Relacional y el Escudo `UNIQUE`](#estación-2-lámina-0220-tres-tablas-una-vivienda--el-modelo-relacional-y-el-escudo-unique)
3. [**Estación 3 (Láminas 03/20 a y b):** La Consulta se Convierte en DataFrame y la Lupa de Pandas](#estación-3-láminas-0320-a-y-b-la-consulta-se-convierte-en-dataframe-y-la-lupa-de-pandas)
4. [**Estación 4 (Lámina 04/20):** Dummies, Bandejas `X` e `y`, y las 3 Columnas Prohibidas](#estación-4-lámina-0420-dummies-bandejas-x-e-y-y-las-3-columnas-prohibidas)
5. [**Estación 5 (Lámina 05/20):** El Examen que el Modelo No Ha Visto — `fit` en Train vs `transform` en Test](#estación-5-lámina-0520-el-examen-que-el-modelo-no-ha-visto--fit-en-train-vs-transform-en-test)
6. [**Estación 6 (Lámina 06/20):** Algoritmo 1 — Regresión Lineal OLS (Mínimos Cuadrados Ordinarios)](#estación-6-lámina-0620-algoritmo-1--regresión-lineal-ols-mínimos-cuadrados-ordinarios)
7. [**Estación 7 (Lámina 07/20):** Algoritmo 2 — Ridge y el Tensor Elástico (Regularización L2)](#estación-7-lámina-0720-algoritmo-2--ridge-y-el-tensor-elástico-regularización-l2)
8. [**Estación 8 (Lámina 08/20):** Algoritmo 3 — Lasso y el Arte de Descartar Variables (Regularización L1)](#estación-8-lámina-0820-algoritmo-3--lasso-y-el-arte-de-descartar-variables-regularización-l1)
9. [**Estación 9 (Lámina 09/20):** Algoritmo 4 — ElasticNet: Las Tijeras L1 y el Tensor L2 Juntos](#estación-9-lámina-0920-algoritmo-4--elasticnet-las-tijeras-l1-y-el-tensor-l2-juntos)
10. [**Estación 10 (Lámina 10/20):** Algoritmo 5 — KNN: ¿Cuánto Valen los Vecinos Matemáticos?](#estación-10-lámina-1020-algoritmo-5--knn-cuánto-valen-los-vecinos-matemáticos)
11. [**Estación 11 (Lámina 11/20):** Algoritmo 6 — Árbol de Decisión: Las Preguntas que Tasan Viviendas](#estación-11-lámina-1120-algoritmo-6--árbol-de-decisión-las-preguntas-que-tasan-viviendas)
12. [**Estación 12 (Lámina 12/20):** Algoritmo 7 — Random Forest: Un Bosque en Paralelo que Promedia (*Bagging*)](#estación-12-lámina-1220-algoritmo-7--random-forest-un-bosque-en-paralelo-que-promedia-bagging)
13. [**Estación 13 (Lámina 13/20):** Algoritmo 8 — Gradient Boosting (GBM): Corregir en Secuencia lo que Falta](#estación-13-lámina-1320-algoritmo-8--gradient-boosting-gbm-corregir-en-secuencia-lo-que-falta)
14. [**Estación 14 (Lámina 14/20):** Algoritmo 9 — AdaBoost: Prestar Más Atención a las Viviendas Difíciles](#estación-14-lámina-1420-algoritmo-9--adaboost-prestar-más-atención-a-las-viviendas-difíciles)
15. [**Estación 15 (Lámina 15/20):** Algoritmo 10 — SVR: El Tubo de Tolerancia $\varepsilon$ y el Kernel RBF](#estación-15-lámina-1520-algoritmo-10--svr-el-tubo-de-tolerancia-varepsilon-y-el-kernel-rbf)
16. [**Estación 16 (Lámina 16/20):** Algoritmo 11 — Regresión Logística y la Historia de los Dos Umbrales](#estación-16-lámina-1620-algoritmo-11--regresión-logística-y-la-historia-de-los-dos-umbrales)
17. [**Estación 17 (Lámina 17/20):** Cuatro Métricas para los Euros (`MAE`, `RMSE`, `R²` y `MAPE`) y el Podio Final](#estación-17-lámina-1720-cuatro-métricas-para-los-euros-mae-rmse-r²-y-mape-y-el-podio-final)
18. [**Estación 18 (Lámina 18/20):** Cómo Saber si Detectamos Viviendas *Premium* (Matriz de Confusión y `ROC-AUC`)](#estación-18-lámina-1820-cómo-saber-si-detectamos-viviendas-premium-matriz-de-confusión-y-roc-auc)
19. [**Estación 19 (Lámina 19/20):** `INNER JOIN`, `LEFT JOIN` y la Verdad Semántica de los Valores Ausentes](#estación-19-lámina-1920-inner-join-left-join-y-la-verdad-semántica-de-los-valores-ausentes)
20. [**Estación 20 (Lámina 20/20):** Dos Scripts, Dos Clases — Auditoría Crítica del Pipeline](#estación-20-lámina-2020-dos-scripts-dos-clases--auditoría-crítica-del-pipeline)

---

## Estación 1 (Lámina 01/20): De Supabase al Modelo — La Gran Fábrica en 5 Pasos

<p align="center">
  <img src="1. De Supabase al modelo-4.png" alt="01/20: De Supabase al modelo" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Cuando trabajamos con bases de datos relacionales (**PostgreSQL**, ya sea instalado en nuestro ordenador o alojado en la nube con **Supabase**) y queremos entrenar un modelo de Inteligencia Artificial (**Scikit-Learn**), nos encontramos con un choque cultural entre **dos mundos**:
1. **La Base de Datos Relacional organiza entidades separadas:** Guarda los barrios en una tabla, los pisos en otra y las ventas en otra para no repetir datos y garantizar la integridad transaccional.
2. **El Modelo de Machine Learning solo sabe leer una única tabla plana (una matriz matemática 2D):** Necesita que cada fila sea una vivienda completa y cada columna sea una característica numérica (*feature*).

La **Lámina 01/20** resume la cadena de montaje de nuestro script [`ml_pipeline.py`](../../ml_pipeline.py) en **5 engranajes conectados por la instrucción reina `df = pd.read_sql_query(query, conn)`**:

1. **Engranaje 1 (`Supabase · PostgreSQL`):** El almacén persistente en disco donde viven nuestras 3 tablas normalizadas.
2. **Engranaje 2 (`SQL · JOIN`):** El puente que cruza las claves primarias y foráneas dentro del servidor SQL para aplanar las 3 tablas en un único resultado.
3. **Engranaje 3 (`Pandas · DataFrame`):** La tabla que recibe Python y que **queda cargada directamente en la memoria RAM** de nuestro script (fíjate en la nota clave al pie de la lámina: *aquí no estamos haciendo un ETL para guardar los datos en otro almacén o Data Warehouse, sino cargándolos directamente en memoria RAM para entrenar*).
4. **Engranaje 4 (`X / y · train / test`):** La separación vertical (columnas predictoras `X` frente a la columna objetivo `y`) y horizontal (80% de filas para entrenar y 20% para examinar al modelo).
5. **Engranaje 5 (`scikit-learn · modelos y métricas`):** El laboratorio donde los algoritmos aprenden las fórmulas de tasación y compiten bajo métricas objetivas.

---

## Estación 2 (Lámina 02/20): Tres Tablas, Una Vivienda — El Modelo Relacional y el Escudo `UNIQUE`

<p align="center">
  <img src="2. Tres tablas, una vivienda-5.png" alt="02/20: Tres tablas, una vivienda" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Antes de poder extraer datos, la arquitecta de datos ejecuta el script [`setup_housing_db.sql`](../../setup_housing_db.sql) en el **SQL Editor de Supabase** (o con `psql`).

Observa por qué **el orden de creación e inserción (`1 -> 2 -> 3`) es sagrado** en una base de datos con integridad referencial (`FOREIGN KEY`):
1. **Paso 1 — `neighborhoods` (La tabla padre independiente):**
   - Tiene `neighborhood_id` como Clave Primaria (**`PK`**). Insertamos aquí primero los **6 barrios** (*Salamanca, Chamberí, Centro, Arganzuela, Carabanchel, Vallecas*) con su renta media, seguridad, distancia al centro y colegios.
2. **Paso 2 — `properties` (La tabla hija de barrios y padre de tasaciones):**
   - Tiene `property_id` como **`PK`** y `neighborhood_id` como Clave Foránea (**`FK`**) que apunta a `neighborhoods`. Insertamos aquí las **350 viviendas** con sus metros cuadrados, habitaciones, planta, año y extras.
   - **Relación `1 a Muchos (1:N)`:** Un barrio tiene muchas viviendas, pero cada vivienda está en un único barrio.
3. **Paso 3 — `market_valuations` (Las ventas cerradas):**
   - Contiene el precio de venta (`sale_price_eur`) y los días en el mercado (`days_on_market`).

> [!IMPORTANT]
> **🔒 El Secreto del Candado al Pie de la Lámina 2 (`FK` + `UNIQUE`):**
> Fíjate en que en la tabla `market_valuations`, la columna `property_id` no solo es **`FK`**, sino que además tiene la restricción **`UNIQUE`**.
> * **¿Por qué es tan importante para Machine Learning?** Porque garantiza que en esta práctica **cada vivienda tenga como máximo UNA valoración/venta (`Relación 1:1`)**.
> * Si no existiera ese `UNIQUE` y el piso `#42` se hubiera vendido tres veces en distintos años, al hacer el `JOIN` el piso `#42` aparecería **triplicado** en nuestro DataFrame de Pandas, distorsionando las medias y haciendo trampas en el examen si una venta del mismo piso cae en `train` y otra en `test`.

---

## Estación 3 (Láminas 03/20 a y b): La Consulta se Convierte en DataFrame y la Lupa de Pandas

<p align="center">
  <img src="3. Lupa de métodos y atributos de Pandas-7.png" alt="03/20: La consulta se convierte en DataFrame (Lupa corregida)" width="52%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15); margin-right: 1%;" />
  <img src="3. La consulta se convierte en DataFrame-6.png" alt="03/20: Variante inicial" width="45%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina (y por qué hay dos versiones)
En la **Lámina 03/20** vemos los 3 pasos técnicos con los que nuestro script de Python trae los datos desde PostgreSQL a la memoria RAM:

1. **Seguridad ante todo (El archivo `.env` fuera de Git):**
   - Nunca escribimos la contraseña de Supabase o PostgreSQL directamente en el archivo `.py` (*hardcoding*), porque al hacer `git push` a GitHub cualquier robot en internet robaría nuestras credenciales en segundos.
   - Guardamos `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` y `DB_DATABASE` en un archivo local `.env` (incluido en `.gitignore`), lo cargamos con `load_dotenv()` y abrimos la conexión cifrada (**TLS**) con `psycopg2.connect(...)`.
2. **El trabajo pesado lo hace PostgreSQL, no Python:**
   - Enviamos la consulta `SELECT ... FROM properties p JOIN neighborhoods n ... JOIN market_valuations m ...`.
   - Es el **motor de PostgreSQL** (escrito en C y optimizado con índices B-Tree) quien cruza las tres tablas y devuelve por la red las 350 filas ya unidas.
3. **`df = pd.read_sql_query(query, conn)`:**
   - Pandas recibe las filas que llegan por el socket de red y construye en la memoria RAM del proceso Python el objeto **`DataFrame`** (por ejemplo, la vivienda `42`, `90 m²`, `Chamberí`, `420.000 €`).

#### 🔎 El detalle de la Lupa (Por qué la lámina de la izquierda corrige a la de la derecha)
Mira la lupa azul en la parte inferior de ambas imágenes:
* En la versión preliminar (derecha) aparecían todos con paréntesis `df.shape()` y `df.dtypes()`.
* En la **versión corregida (`3. Lupa de métodos y atributos de Pandas-7.png`, a la izquierda)** se distingue con precisión quirúrgica en Python entre **Métodos** (acciones que calculan algo y **llevan paréntesis `()`**) y **Atributos** (propiedades ya guardadas en el objeto que **NO llevan paréntesis**):

```python
# ✅ MÉTODOS (son funciones que ejecutan una acción -> LLEVAN PARÉNTESIS):
df.head()          # Muestra las primeras 5 filas de la tabla
df.isna().sum()    # Detecta celdas vacías (NULL/NaN) y las suma por columna

# ✅ ATRIBUTOS (son datos descriptivos del objeto -> NO LLEVAN PARÉNTESIS):
df.shape           # Devuelve una tupla (350, 19) -> (filas, columnas)
df.dtypes          # Muestra el tipo de cada columna (int64, float64, object, bool)
```
*(Si en Python escribes `df.shape()` con paréntesis, te lanzará el famoso error `TypeError: 'tuple' object is not callable`).*

---

## Estación 4 (Lámina 04/20): Dummies, Bandejas `X` e `y`, y las 3 Columnas Prohibidas

<p align="center">
  <img src="4. Dummies, X e y-1.png" alt="04/20: Dummies, X e y" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Los algoritmos matemáticos de Machine Learning solo saben multiplicar y sumar números. No saben multiplicar `"Chamberí" * 2.5`. Por eso en la **Lámina 04/20** hacemos tres transformaciones críticas:

#### 1. ¿Por qué un Barrio NO se puede numerar como `1, 2, 3`? (Variables *Dummy*)
Si codificáramos `Centro = 1`, `Chamberí = 2` y `Vallecas = 3`, le estaríamos diciendo a la ecuación matemática que:
* *"Vallecas (`3`) es tres veces más barrio que Centro (`1`)"*, y que *"la mitad entre Centro (`1`) y Vallecas (`3`) es exactamente Chamberí (`2`)"*. ¡Eso es absurdo! Los barrios son **categorías nominales**, no un podio ordenado.
* **La solución (`pd.get_dummies(..., drop_first=True, dtype=int)`):** Creamos columnas interruptor (`0` o `1`).
  - Al poner `drop_first=True`, quitamos la primera categoría (`Centro`) para que actúe como **categoría base de referencia**:
    * Si `Chamberí = 0` y `Vallecas = 0` $\rightarrow$ el modelo ya sabe por descarte que el piso está en **`Centro`**.
    * Si `Chamberí = 1` y `Vallecas = 0` $\rightarrow$ está en **`Chamberí`**.
    * Si `Chamberí = 0` y `Vallecas = 1` $\rightarrow$ está en **`Vallecas`**.
* Del mismo modo, las columnas booleanas de PostgreSQL (`has_elevator`, `has_terrace`, `has_parking`, `has_pool`) se convierten de `True / False` a **`1 / 0`** con `.astype(int)`.

#### 2. Separar las dos bandejas (`X` e `y`) y expulsar las 3 Columnas Prohibidas
Dividimos nuestro DataFrame en:
* **Bandeja `y` (El Objetivo / *Target*):** Lo que queremos adivinar (`sale_price_eur`).
* **Bandeja `X` (Las Características / *Features*):** Las pistas que tendrá el tasador (`m²`, `dormitorios`, `barrio`, `ascensor`...).

Pero mira la parte inferior de la lámina. Al construir `X`, **debemos eliminar obligatoriamente tres columnas** por tres razones muy distintas:
1. ❌ **`property_id` (Identificador sin valor predictivo):** El número de matrícula en la base de datos (`piso #1`, `piso #2`) es arbitrario. Si lo dejas en `X`, un árbol de decisión podría memorizar *"el ID 245 es caro"* y fallará estrepitosamente con pisos nuevos.
2. ❌ **`sale_price_eur` (Es la propia respuesta `y`):** Si dejas el precio dentro de las pistas `X`, el modelo sacará un $100\%$ de acierto haciendo trampa (`Precio = 1.0 * Precio`) y no servirá para nada cuando quieras tasar un piso cuyo precio aún no conoces.
3. ❌ **`days_on_market` (Fuga de información del futuro / *Target Leakage*):** ¡Esta es la trampa más sutil de la vida real! En la tabla histórica de ventas tenemos cuántos días tardó en venderse el piso (`days_on_market`). Pero piénsalo: **cuando un cliente entra hoy a tu web para que le tases su piso ANTES de ponerlo a la venta, ¿sabes cuántos días va a tardar en venderse en el futuro? ¡NO!** Toda columna que solo se conozca *después* del evento que quieres predecir jamás puede incluirse en `X`.

---

## Estación 5 (Lámina 05/20): El Examen que el Modelo No Ha Visto — `fit` en Train vs `transform` en Test

<p align="center">
  <img src="5. El examen que el modelo no ve-2.png" alt="05/20: El examen que el modelo no ha visto" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Si un profesor de matemáticas les da a sus alumnos 350 problemas resueltos en clase, y el día del examen final les pone **exactamente dos de esos mismos problemas con los mismos números**, no está midiendo si los alumnos han aprendido a razonar; solo mide si tienen memoria fotográfica (*Overfitting* o Sobreajuste).

Por eso en la **Lámina 05/20**:
1. **Separamos las 350 viviendas en dos mesas independientes (`train_test_split`):**
   - **Mesa `Train` (80% = 280 viviendas):** Los apuntes de estudio con los que el modelo aprende.
   - **Mesa `Test` (20% = 70 viviendas):** El examen bajo llave que el modelo no verá hasta el final.
   - Usamos `random_state=42` (una semilla fija) para que el barajado aleatorio sea **100% reproducible** cada vez que ejecutemos el script.

#### 🚧 La Barrera Anti-Trampas: `fit` en Train, `transform` en Test
Mira la valla roja y blanca en el centro de la lámina: ***"El test no decide medianas, categorías ni escalas"***.
Cuando usamos `StandardScaler` para estandarizar las variables (restar la media y dividir por la desviación típica para que todas las columnas tengan media `0` y desviación `1`):

```python
scaler = StandardScaler()

# 1. En TRAIN usamos fit_transform():
#    - fit(): calcula la media y desviación típica SOLO de las 280 viviendas de train.
#    - transform(): escala las 280 viviendas usando esa media y desviación.
X_train_scaled = scaler.fit_transform(X_train)

# 2. En TEST usamos SOLO transform() (¡NUNCA fit_transform!):
#    Transforma las 70 viviendas del examen usando la media y desviación que aprendió en train.
X_test_scaled = scaler.transform(X_test)
```
* **¿Qué modelos necesitan datos escalados (`X_train_scaled`)?** Los que miden distancias geométricas (**KNN**, **SVR**) y los que penalizan el tamaño de los coeficientes (**Ridge**, **Lasso**, **ElasticNet**, **Regresión Logística**).
* **¿Qué modelos NO necesitan escalado (`X_train` original)?** Los basados en **Árboles** (**Decision Tree**, **Random Forest**, **Gradient Boosting**, **AdaBoost**), porque preguntar *"¿Tiene más de $75\text{ m}^2$?"* da exactamente la misma división que preguntar *"¿Su puntuación $z$ de metros es mayor que $-0.25$?"*.

---

## Estación 6 (Lámina 06/20): Algoritmo 1 — Regresión Lineal OLS (Mínimos Cuadrados Ordinarios)

<p align="center">
  <img src="6. Regresión lineal OLS en acción-10.png" alt="06/20: Regresión lineal OLS" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Empezamos nuestro torneo de los 10 algoritmos de regresión con el abuelo venerable de la estadística: la **Regresión Lineal por Mínimos Cuadrados Ordinarios (*OLS - Ordinary Least Squares*)**.

1. **La Receta Aditiva ($\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots$):**
   - El modelo busca una fórmula tipo:
     $$\text{Precio Estimado} = \underbrace{\beta_0}_{\text{Precio base}} + \underbrace{\beta_1}_{\text{€ por m}^2} \cdot (\text{m}^2) + \underbrace{\beta_2}_{\text{€ por hab.}} \cdot (\text{Dormitorios}) + \underbrace{\beta_3}_{\text{Plus barrio}} \cdot (\text{Barrio}) + \dots$$
2. **¿Cómo elige OLS los mejores valores de $\beta$?**
   - Mira la gráfica de la izquierda: cada punto azul es una vivienda real ($y_i$) y la línea roja es lo que dice nuestra recta ($\hat{y}_i$). La línea verde punteada vertical es el **error o residuo** ($e_i = y_i - \hat{y}_i$).
   - **OLS busca matemáticamente la única recta que hace mínima la suma de todos esos errores elevados al cuadrado:** $\min \sum (y_i - \hat{y}_i)^2$. (Se elevan al cuadrado para que los errores positivos de $+20.000\text{ €}$ no se anulen con los negativos de $-20.000\text{ €}$, y para castigar mucho más los fallos gordos).
3. **Dos lecciones de madurez científica (viñetas inferiores):**
   - **Interpretación *Ceteris Paribus* ("si todo lo demás queda fijo"):** El coeficiente $\beta_1$ mide cuánto sube el precio por cada $\text{m}^2$ adicional *suponiendo que no cambien ni el barrio, ni los baños, ni el año*.
   - **Asociación $\neq$ Causalidad:** Que en los datos veamos que los barrios con más colegios tienen pisos más caros no significa necesariamente que construir un colegio suba mágicamente el precio mañana; ambos pueden deberse a un tercer factor (como la renta o densidad del distrito).
   - **Punto débil:** Es una línea recta rígida; si el precio sube de forma curva o depende de combinaciones complejas (*"terraza solo vale mucho dinero si además está en una planta alta y en el centro"*), OLS se queda corta.

---

## Estación 7 (Lámina 07/20): Algoritmo 2 — Ridge y el Tensor Elástico (Regularización L2)

<p align="center">
  <img src="7. Ridge_ regularización L2-3.png" alt="07/20: Ridge regularización L2" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
¿Qué problema sufre la Regresión Lineal OLS cuando metemos dos variables muy parecidas (*multicolinealidad*), como **`metros cuadrados (m²)`** y **`número de dormitorios`**? (Al fin y al cabo, los pisos con más metros casi siempre tienen más dormitorios).

Mira el dibujo superior de la **Lámina 07/20**:
* En OLS puro, `m²` y `dormitorios` pueden ponerse a jugar al **tira y afloja**: el modelo le pone un coeficiente positivo descomunal a `m²` ($+50.000$) y lo compensa poniéndole un coeficiente negativo descomunal a `dormitorios` ($-48.000$). En `train` la suma cuadra por casualidad, pero en `test` la fórmula se vuelve loca e inestable.

#### 🛠️ ¿Cómo lo arregla Ridge (Regularización L2)?
Ridge le pone una **goma elástica (un tensor)** a todos los coeficientes $\beta$ cambiando la función que minimiza el modelo:
$$\text{Objetivo Ridge} = \underbrace{\sum (\text{error})^2}_{\text{Ajustar bien los precios}} + \underbrace{\alpha \cdot \sum \beta_j^2}_{\text{Multa por tener coeficientes grandes (L2)}}$$

* Como penaliza con la **suma de los cuadrados de los coeficientes ($\beta^2$)**, si un coeficiente intenta crecer demasiado, la multa cuadrática se dispara y la goma elástica lo **encoge suavemente hacia cero** (mira las gráficas de barras *Antes* vs *Después*), repartiendo el peso de forma equilibrada entre `m²` y `dormitorios` sin llegar a borrar ninguno del todo.
* **Por qué la balanza exige escalar antes:** Si no escalas antes con `StandardScaler`, un coeficiente multiplicado por miles de euros de renta es diminuto (`0.5`) y otro multiplicado por número de baños es grande (`15.000`), por lo que Ridge multaría injustamente a los baños.
* **El mando $\alpha$ (`alpha = 10.0` en el script):** Si $\alpha = 0$, tenemos OLS puro; si $\alpha$ es moderado (`10`), estabiliza el modelo; si $\alpha$ es gigantesco (`1.000.000`), aprieta tanto la goma que deja todos los coeficientes casi en `0` y el modelo subajusta (*underfitting*).

---

## Estación 8 (Lámina 08/20): Algoritmo 3 — Lasso y el Arte de Descartar Variables (Regularización L1)

<p align="center">
  <img src="8. Lasso_ coeficientes a cero-8.png" alt="08/20: Lasso regularización L1" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Mientras que Ridge (L2) encoge todos los coeficientes pero los deja todos vivos (con decimales pequeños como `0.004`), **Lasso (Regularización L1)** es una **editora implacable con papelera**:

$$\text{Objetivo Lasso} = \sum (\text{error})^2 + \alpha \cdot \sum |\beta_j|$$

* Al cambiar el cuadrado $\beta_j^2$ por el **valor absoluto $|\beta_j|$** (`alpha = 100.0` en el script), la geometría matemática de la penalización tiene "esquinas puntiagudas" en los ejes. Eso provoca que las variables que aportan poco o son redundantes **caigan exactamente a `0.0`** y queden eliminadas de la ecuación (van directas a la papelera de la lámina).

#### ⚠️ Dos advertencias de oro sobre Lasso (mitad inferior de la Lámina 08/20)
1. **¿Qué hace Lasso cuando dos variables están muy correlacionadas (ej. cercanía al `Metro` y cercanía al `Autobús`)?**
   - Mientras que Ridge repartía el peso mitad y mitad entre ambas, Lasso suele **elegir a una sola como ganadora (`Metro` $\checkmark$) y poner la otra a cero (`Autobús` $= 0$)**. Y si cambias ligeramente la muestra de entrenamiento, en la siguiente ejecución puede hacer lo contrario (`Metro` $= 0$, `Autobús` $\checkmark$).
2. **¡Cuidado al interpretar un cero en Lasso!**
   - Que Lasso le ponga un coeficiente `0` a `dormitorios` **NO demuestra que el número de dormitorios sea inútil para el valor de una casa**. Solo significa que, como ya tienes `metros cuadrados` en la ecuación, la información extra que aportaban los dormitorios ya estaba contada por los metros.

---

## Estación 9 (Lámina 09/20): Algoritmo 4 — ElasticNet: Las Tijeras L1 y el Tensor L2 Juntos

<p align="center">
  <img src="9. ElasticNet_ tijeras L1 y tensor L2-9.png" alt="09/20: ElasticNet L1 y L2" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
¿Y si no queremos elegir entre las **tijeras de Lasso (L1)** y el **tensor de estabilidad de Ridge (L2)**? Para eso nació **ElasticNet**, que combina ambas fuerzas en una sola fórmula controlada por **dos mandos giratorios** (centro de la **Lámina 09/20**):

1. **Mando 1 — `alpha` (Fuerza total de regularización, `1.0` en el script):** Decide cuánto frenamos a los coeficientes en total (`L1 + L2`).
2. **Mando 2 — `l1_ratio` (Proporción de mezcla entre `0` y `1`, `0.5` en el script):**
   - Si `l1_ratio = 0` $\rightarrow$ 100% Tensor **L2 (Ridge)**.
   - Si `l1_ratio = 1` $\rightarrow$ 100% Tijeras **L1 (Lasso)**.
   - Si `l1_ratio = 0.5` $\rightarrow$ **50% L1 + 50% L2**: aprovecha la capacidad de L1 para eliminar variables totalmente inútiles poniéndolas a cero, pero mantiene la estabilidad de L2 para que, cuando dos variables importantes están correlacionadas (`m²` y `dormitorios`), no elimine una al azar sino que conserve la señal agrupada.

---

## Estación 10 (Lámina 10/20): Algoritmo 5 — KNN: ¿Cuánto Valen los Vecinos Matemáticos?

<p align="center">
  <img src="10. KNN_ ¿Cuánto valen los vecinos_-16.png" alt="10/20: KNN ¿Cuánto valen los vecinos?" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Con **KNN (*K-Nearest Neighbors* / Los $K$ Vecinos Más Cercanos)** abandonamos las líneas rectas y aplicamos el método que usa cualquier ser humano cuando quiere vender su piso: **mirar a cuánto se han vendido los 5 pisos más parecidos al suyo**.

1. **El cálculo paso a paso en la Lámina 10/20 (`n_neighbors = 5`):**
   - Llega una nueva vivienda (el icono central verde).
   - El algoritmo busca en el **plano de características escaladas** las **5 viviendas de `train` más cercanas** a ella: valen `300 mil €`, `320 mil €`, `330 mil €`, `340 mil €` y `360 mil €`.
   - Con pesos uniformes, calcula simplemente su promedio:
     $$\hat{y} = \frac{300 + 320 + 330 + 340 + 360}{5} = \mathbf{330.000\text{ €}}$$
2. **¡La distinción genial de la franja central!**
   - **"Vecino cercano en $X$" NO significa "vecino de puerta en el mapa físico de la ciudad":** Dos pisos pueden estar a 4 kilómetros de distancia física, pero si ambos tienen `90 m²`, `3 habitaciones`, `ascensor`, `renta de barrio similar` y están a `1.5 km del centro`, en el **espacio matemático de características $X$** están pegados el uno al otro.
3. **Por qué escalar es de vida o muerte en KNN:**
   - Si mides distancias sin escalar entre `renta (40.000 €)` y `baños (2)`, una diferencia de 1 baño (`1`) es invisible frente a una diferencia de `500 €` de renta. Al escalar con `StandardScaler`, la balanza queda nivelada.
4. **El dilema del número $k$:**
   - **$k$ muy pequeño (ej. $k = 1$):** Haces caso a una sola vivienda; si esa vivienda se malvendió por una urgencia familiar (ruido), tu tasación será errónea.
   - **$k$ muy grande (ej. $k = 100$):** Promedias pisos tan distintos entre sí que suavizas demasiado y pierdes precisión local.

---

## Estación 11 (Lámina 11/20): Algoritmo 6 — Árbol de Decisión: Las Preguntas que Tasan Viviendas

<p align="center">
  <img src="11. Preguntas que tasan viviendas-12.png" alt="11/20: Árbol preguntas que tasan" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Un **Árbol de Decisión (`DecisionTreeRegressor`, `max_depth = 6` en el script)** funciona como el juego del *"¿Quién es quién?"*: divide las viviendas haciendo preguntas encadenadas (`Sí / No`) hasta formar grupos muy homogéneos.

#### 🏡 Sigue con el dedo el ejemplo de la Lámina 11/20 (`Vivienda de 90 m² a 2 km del centro`):
1. **Nodo Raíz (Pregunta 1):** `¿m² <= 75?`
   - Si fuera `Sí` (piso pequeño), iría a la hoja izquierda (`270.000 €`).
   - Como nuestra vivienda tiene **`90 m²`**, respondemos **`NO`** y bajamos por la rama derecha.
2. **Nodo Intermedio (Pregunta 2):** `¿distancia <= 3 km?`
   - Si estuviera lejos del centro (`NO`), iría a la hoja de `350.000 €`.
   - Como está a **`2 km`**, respondemos **`SÍ`** y aterrizamos en la **Hoja verde: `420.000 €`** (que es la media de precio de las viviendas de `train` que cayeron en esa hoja).

* **¿Cómo decide el árbol qué pregunta hacer en cada corte durante el entrenamiento?** Prueba todas las variables y puntos de corte posibles y elige aquel que **más reduce el error cuadrático (la varianza)** dentro de los dos grupos resultantes, logrando que los pisos de cada burbuja se parezcan mucho en precio entre sí.
* **Su gran virtud y su gran peligro:** Sus reglas son **100% transparentes y legibles por humanos** (y además capturan interacciones no lineales sin necesidad de escalar los datos). Pero si no limitas su profundidad (`max_depth`), el árbol seguirá haciendo preguntas hasta dejar 1 sola vivienda por hoja, **memorizando el entrenamiento (*overfitting*)** y fallando con viviendas nuevas.

---

## Estación 12 (Lámina 12/20): Algoritmo 7 — Random Forest: Un Bosque en Paralelo que Promedia (*Bagging*)

<p align="center">
  <img src="12. Random Forest_ un bosque que promedia-17.png" alt="12/20: Random Forest un bosque que promedia" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Si un solo Árbol de Decisión es como pedirle opinión a un único tasador nervioso (que puede obsesionarse con un detalle raro), **Random Forest (`n_estimators = 150` árboles en nuestro script)** reúne a **un comité de 150 tasadores independientes en paralelo** y hace la media de sus 150 valoraciones.

#### 🌲 ¿Cómo evitamos que los 150 árboles sean clones idénticos? (La doble aleatoriedad)
Si los 150 árboles vieran exactamente las mismas 280 viviendas y las mismas columnas, crearían 150 veces el mismo árbol. Para que cada árbol tenga una perspectiva distinta (**variación entre árboles**), Random Forest combina dos técnicas:
1. **Muestreo *Bootstrap* de filas (*Bagging*):** Cada árbol se entrena con una muestra aleatoria con reemplazo de las viviendas de `train` (ve unas viviendas sí y otras no).
2. **Subconjunto aleatorio de variables en cada corte (`max_features`):** Al decidir cada pregunta, se puede restringir qué columnas mira cada corte para que no todos los árboles empiecen siempre preguntando por la misma variable dominante.

Mira el ejemplo central de la **Lámina 12/20**:
* El `Árbol 1` tasa la vivienda en **`390 mil €`** (un poco pesimista).
* El `Árbol 2` la tasa en **`420 mil €`**.
* El `Árbol 3` la tasa en **`450 mil €`** (un poco optimista).
* **Predicción final del Bosque (Media):** $\frac{390 + 420 + 450}{3} = \mathbf{420.000\text{ €}}$. Los errores por exceso y por defecto se cancelan entre sí, **reduciendo drásticamente la varianza** frente a un árbol individual.

---

## Estación 13 (Lámina 13/20): Algoritmo 8 — Gradient Boosting (GBM): Corregir en Secuencia lo que Falta

<p align="center">
  <img src="13. Gradient boosting_ corregir lo que falta-20.png" alt="13/20: Gradient Boosting corregir lo que falta" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Llegamos al **campeón absoluto de nuestro torneo tabular**: **Gradient Boosting (`GradientBoostingRegressor`, `n_estimators = 150`, `learning_rate = 0.1`, `max_depth = 4`)**.

A diferencia de Random Forest (donde los árboles se entrenan **en paralelo** sin hablarse entre ellos y cada uno intenta predecir el precio completo), en **Gradient Boosting** los árboles son pequeñitos (`max_depth=4`) y trabajan **en fila india (en secuencia), donde cada nuevo árbol NO intenta predecir el precio de la casa, sino el ERROR (*residuo*) que dejaron pendiente los árboles anteriores**.

#### 🎯 Sigue la cuenta matemática de la Lámina 13/20 (¡es cristalina!):
1. **Situación inicial:** Tenemos una vivienda cuyo **Precio real verdadero es `420.000 €`**.
   - Nuestra predicción actual va por **`400.000 €`**.
   - ¿Cuánto nos falta para clavar el precio? El **Residuo (error pendiente)** es:
     $$\text{Residuo} = 420.000 - 400.000 = \mathbf{+20.000\text{ €}}$$
2. **Entra el siguiente Árbol de Corrección:**
   - Este nuevo árbol estudia las características del piso y predice que a ese tipo de piso le faltan **`+15.000 €`**.
3. **El Amortiguador Prudente (`learning_rate = 0.1`):**
   - Si sumáramos los `+15.000 €` de golpe, daríamos bandazos bruscos y memorizaríamos el ruido.
   - Por eso multiplicamos la predicción del árbol por la **Tasa de Aprendizaje (`0.1`)**:
     $$\text{Corrección aplicada} = +15.000\text{ €} \times 0,1 = \mathbf{+1.500\text{ €}}$$
4. **Nueva Predicción:** $400.000\text{ €} + 1.500\text{ €} = \mathbf{401.500\text{ €}}$. Y el residuo restante (`+18.500 €`) pasa al siguiente árbol de la cadena. Tras 150 pequeñas correcciones quirúrgicas, el modelo alcanza una precisión asombrosa ($R^2 = 0.978$).

---

## Estación 14 (Lámina 14/20): Algoritmo 9 — AdaBoost: Prestar Más Atención a las Viviendas Difíciles

<p align="center">
  <img src="14. AdaBoost_ atención al error-11.png" alt="14/20: AdaBoost prestar atención al error" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
**AdaBoost (*Adaptive Boosting*, `AdaBoostRegressor` con el algoritmo `AdaBoost.R2`)** también entrena árboles de forma **secuencial**, pero con una filosofía distinta a Gradient Boosting que la **Lámina 14/20** ilustra con tres fases muy intuitivas:

* **Fase 1:** El `Árbol 1` estudia todas las viviendas dándoles exactamente la misma importancia (círculos pequeños iguales debajo de cada casa). Acierta bien en las casas naranjas, pero **se equivoca muchísimo en la casa morada del centro ($\times$)**.
* **Fase 2:** AdaBoost toma nota del fallo y **engorda el peso de la casa morada** (el círculo naranja gigante debajo de ella). Cuando entrena al `Árbol 2`, le obliga a concentrarse prioritariamente en acertar esa casa difícil.
* **Fase 3:** El proceso se repite árbol tras árbol (`n_estimators = 80`) y, al final, `AdaBoostRegressor` combina las opiniones de todos los árboles calculando una **mediana ponderada** (dando más voz a los árboles que demostraron ser más fiables).

> **💡 Comparativa rápida del pie de la Lámina 14 (`GBM` vs `AdaBoost`):**
> * **GBM** mantiene el peso de las casas fijo y va **sumando correcciones matemáticas a los residuos**.
> * **AdaBoost** **redistribuye el peso de las filas** para obligar a los siguientes árboles a estudiar los casos más rebeldes. *(Por eso mismo, el robot de la esquina inferior izquierda advierte que si tienes una vivienda con un precio erróneo por un fallo de dedo al teclear en la base de datos —una observación ruidosa—, AdaBoost puede obsesionarse demasiado con ella).*

---

## Estación 15 (Lámina 15/20): Algoritmo 10 — SVR: El Tubo de Tolerancia $\varepsilon$ y el Kernel RBF

<p align="center">
  <img src="15. SVR_ un tubo de tolerancia-13.png" alt="15/20: SVR un tubo de tolerancia" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
El décimo algoritmo de regresión es **SVR (*Support Vector Regression*)**, configurado en nuestro script como `SVR(kernel='rbf', C=100000, epsilon=5000)`.

Imagina que en el mercado inmobiliario aceptamos que una variación de $\pm 5.000\text{ €}$ entra dentro del regateo normal entre comprador y vendedor y no queremos que el modelo se estrese por diferencias tan pequeñas:
1. **El Tubo de Tolerancia $\varepsilon$ (`epsilon = 5.000 €`):**
   - SVR dibuja una "autopista" o tubo de anchura $\pm \varepsilon$ alrededor de su curva de predicción $f(x)$.
   - **Puntos verdes (dentro del tubo):** Si el precio real de un piso queda a menos de $5.000\text{ €}$ de la curva, **su penalización por error es CERO**.
   - **Puntos rojos (fuera del tubo — los Vectores de Soporte):** Solo cuando un piso se sale fuera de los bordes punteados ($f(x) \pm \varepsilon$), el algoritmo empieza a contar y castigar esa distancia exterior.
2. **Los tres pilares inferiores de SVR:**
   - **La balanza de `C` (`C = 100.000`):** Regula el compromiso entre lo suave/simple que queremos que sea la curva y cuánto nos duele que un punto rojo se quede fuera del tubo. (Como los precios de los pisos están en cientos de miles de euros, `C` necesita un valor alto como `100.000` para tener fuerza suficiente).
   - **El Kernel `RBF` (*Radial Basis Function*):** Permite que el tubo se curve suavemente en múltiples dimensiones para capturar relaciones no lineales complejas.
   - **Escalado de $X$:** El Kernel RBF mide distancias entre vectores $X$, por lo que es obligatorio pasarle `X_train_scaled` (mientras `y` sigue expresado en euros reales).
   - **Aclaración de megáfono:** *El tubo $\varepsilon$ es un margen de holgura de la función de pérdida durante el entrenamiento, NO un intervalo de confianza estadístico del 95%*.

---

## Estación 16 (Lámina 16/20): Algoritmo 11 — Regresión Logística y la Historia de los Dos Umbrales

<p align="center">
  <img src="16. Logística · ¿supera el umbral_-21.png" alt="16/20: Logística ¿supera el umbral?" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
En el bloque 4 de nuestro script [`ml_pipeline.py`](../../ml_pipeline.py) cambiamos de pregunta de negocio: ya no queremos predecir el precio exacto en euros (*Regresión*), sino responder a una pregunta de **`Sí (1)` o `No (0)` (*Clasificación Binaria*)**:
> ***"¿Esta vivienda pertenece al segmento Premium?"***

Para ello usamos la **Regresión Logística (`LogisticRegression`)** (que, a pesar de llamarse "Regresión" por razones históricas, **es un algoritmo de Clasificación**).

La **Lámina 16/20** explica con una claridad maravillosa una duda que suele confundir a muchísimos estudiantes: **en este ejercicio intervienen DOS umbrales completamente distintos**:

1. **Umbral 1 — El Umbral en Euros (para fabricar la etiqueta real $y_{\text{class}}$ antes de entrenar):**
   - Como en PostgreSQL teníamos el precio en euros (`sale_price_eur`), calculamos la **mediana del precio en `train`** (`threshold = y_train.median()`).
   - Toda vivienda cuyo precio real supere esa mediana recibe la etiqueta **`y = 1` (Es Premium)**; las demás reciben **`y = 0` (No es Premium)**. *(Calculamos la mediana solo con `y_train` para no espiar el conjunto de test).*
2. **La Función Sigmoide (la curva en forma de "S"):**
   - La Regresión Logística calcula primero una suma lineal de las características ($z = \beta_0 + \beta_1 x_1 + \dots$) y la pasa por la **función sigmoide**:
     $$\sigma(z) = \frac{1}{1 + e^{-z}}$$
   - Esta curva aplasta cualquier número entre $-\infty$ y $+\infty$ y lo convierte en una **probabilidad limpia entre `0.0` y `1.0`** (`predict_proba`).
3. **Umbral 2 — El Umbral de Probabilidad (para decidir el veredicto final, por defecto `0.50`):**
   - Si para un piso nuevo la sigmoide escupe una probabilidad **`p = 0,72`** (72% de probabilidad de ser Premium), como `0,72 >= 0,50`, el clasificador predice **`Premium (1)`**.

---

## Estación 17 (Lámina 17/20): Cuatro Métricas para los Euros (`MAE`, `RMSE`, `R²` y `MAPE`) y el Podio Final

<p align="center">
  <img src="17. Cuatro métricas para los euros-19.png" alt="17/20: Cuatro métricas para los euros" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
¿Cómo decidimos cuál de los 10 algoritmos de regresión tasa mejor las 70 viviendas del examen (`test`)? La **Lámina 17/20** presenta a los **4 jueces oficiales**:

| Métrica | Fórmula Matemática | En qué unidad se mide | Cómo se interpreta en una inmobiliaria |
| :--- | :---: | :---: | :--- |
| **1. `MAE`**<br>*(Error Absoluto Medio)* | $\frac{1}{n}\sum \|y_i - \hat{y}_i\|$ | **Euros (€)** | Es la más intuitiva para hablar con un cliente: *"De media, nuestro tasador se desvía en $\pm 32.594\text{ €}$ del precio real"*. Trata todos los errores de forma proporcional. |
| **2. `RMSE`**<br>*(Raíz del Error Cuadrático Medio)* | $\sqrt{\frac{1}{n}\sum (y_i - \hat{y}_i)^2}$ | **Euros (€)** | Como eleva cada error al cuadrado antes de hacer la media, **castiga severamente los fallos grandes**. Siempre es $\text{RMSE} \ge \text{MAE}$. |
| **3. `R²`**<br>*(Coeficiente de Determinación)* | $1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y}_{\text{test}})^2}$ | **Sin unidad** *(hasta `1.0`)* | Compara nuestro modelo contra un "tasador tonto" que siempre dijera el precio medio para todos los pisos. `1.0` es perfección; `0.0` es igual de malo que decir la media; y **puede ser negativo (`< 0`)** si el modelo lo hace aún peor que decir siempre la media. |
| **4. `MAPE`**<br>*(Error Porcentual Absoluto Medio)* | $\frac{100\%}{n}\sum \left\|\frac{y_i - \hat{y}_i}{y_i}\right\|$ | **Porcentaje (%)** | Expresa el fallo en tanto por ciento respecto al valor del piso (ej. un error de $20.000\text{ €}$ es grave en un piso de $100.000\text{ €}$ [20%], pero leve en un palacio de $2.000.000\text{ €}$ [1%]). *(Peligro: explota si algún valor real $y_i$ es `0` o cercano a cero).* |

#### 🧮 Mira la calculadora del centro de la lámina (`MAE` vs `RMSE` con 2 errores):
Supón que tasamos 2 viviendas: en la primera nos equivocamos por **`10.000 €`** y en la segunda cometemos un fallo grande de **`30.000 €`**:
* **$\text{MAE}$:** $\frac{10.000 + 30.000}{2} = \mathbf{20.000\text{ €}}$.
* **$\text{RMSE}$:** $\sqrt{\frac{10.000^2 + 30.000^2}{2}} = \sqrt{\frac{100.000.000 + 900.000.000}{2}} = \sqrt{500.000.000} \approx \mathbf{22.361\text{ €}}$.
¡Ves cómo la lupa del `RMSE` sube a `22.361 €` para avisarte de que hubo un pico de error de `30.000 €`!

#### 🏆 El Podio de Nuestro Laboratorio (sobre las 70 viviendas de test):
1. 🥇 **1º Puesto — `Gradient Boosting (GBM)`:** **$R^2 = 0,978$** | **$\text{MAE} = 32.594\text{ €}$** (Explica el $97.8\%$ de la varianza del precio).
2. 🥈 **2º Puesto — `Random Forest`:** **$R^2 = 0,937$** | **$\text{MAE} = 57.151\text{ €}$**.
3. 🥉 **3º Puesto — `Árbol de Decisión`:** **$R^2 = 0,910$** | **$\text{MAE} = 68.744\text{ €}$**.

---

## Estación 18 (Lámina 18/20): Cómo Saber si Detectamos Viviendas *Premium* (Matriz de Confusión y `ROC-AUC`)

<p align="center">
  <img src="18. Cómo saber si detectamos Premium-15.png" alt="18/20: Cómo saber si detectamos Premium" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
Cuando evaluamos al Algoritmo 11 (**Regresión Logística** clasificando si las **70 viviendas del examen** son `Premium` o `No Premium`), ya no medimos euros, sino **recuentos de aciertos y falsas alarmas** mediante la **Matriz de Confusión**:

| Realidad \ Predicción del Modelo | Predicho: **No Premium (`0`)** | Predicho: **Premium (`1`)** | Total Real |
| :--- | :---: | :---: | :---: |
| **Real: No Premium (`0`)** | 🟢 **`35 TN`** *(Verdaderos Negativos)* | 🔴 **`3 FP`** *(Falsos Positivos / Falsa alarma)* | 38 pisos normales |
| **Real: Premium (`1`)** | 🔴 **`2 FN`** *(Falsos Negativos / Se nos escaparon)* | 🟢 **`30 TP`** *(Verdaderos Positivos)* | 32 pisos Premium |
| **Total Predicho** | 37 predichos normales | 33 predichos Premium | **70 pisos de Test** |

De estas 4 casillas salen todas las métricas de la **Lámina 18/20**:
1. 🎯 **`Accuracy` (Exactitud Global = `92,9%`):** ¿Cuántos pisos acertamos en total sobre los 70?
   $$\text{Accuracy} = \frac{35\text{ TN} + 30\text{ TP}}{70} = \frac{65}{70} \approx \mathbf{92,9\%}$$
2. 🌪️ **`Precisión` (`90,9%` — "Cuando digo que un piso es Premium, ¿cuántas veces tengo razón?"):**
   - El modelo señaló 33 pisos como Premium (`30 TP + 3 FP`), de los cuales 30 lo eran de verdad:
   $$\text{Precisión} = \frac{30\text{ TP}}{30\text{ TP} + 3\text{ FP}} = \frac{30}{33} \approx \mathbf{90,9\%}$$
3. 👥 **`Recall` o Sensibilidad (`93,8%` — "De todos los pisos Premium reales que existían, ¿a cuántos logré cazar?"):**
   - Había 32 pisos Premium reales en el examen (`30 TP + 2 FN` que se nos escaparon):
   $$\text{Recall} = \frac{30\text{ TP}}{30\text{ TP} + 2\text{ FN}} = \frac{30}{32} \approx \mathbf{93,8\%}$$
4. ⚖️ **`F1-Score` (`92,3%`):** La media armónica que resume en una sola nota el equilibrio entre **Precisión** y **Recall**.
5. 🏔️ **`ROC-AUC` (`0,984`):** Evalúa las probabilidades crudas antes de fijar el corte en `0.50`. Un `0.984` (casi `1.0`) indica que, si tomas al azar un piso Premium y uno No Premium, en el **98.4% de las veces** el modelo le habrá asignado una probabilidad más alta al piso Premium.

---

## Estación 19 (Lámina 19/20): `INNER JOIN`, `LEFT JOIN` y la Verdad Semántica de los Valores Ausentes

<p align="center">
  <img src="19. INNER, LEFT y valores ausentes-18.png" alt="19/20: INNER, LEFT y valores ausentes" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina
La **Lámina 19/20** conecta la segunda parte de nuestra práctica ([`ml_pipeline_differentiated_imputation.py`](../../ml_pipeline_differentiated_imputation.py)) con el mundo real donde las bases de datos tienen huecos (`NULL`):

1. **`INNER JOIN` vs `LEFT JOIN` (Vivienda A vs Vivienda B):**
   - La **Vivienda A (`101`)** tiene su barrio registrado (`Centro`). La **Vivienda B (`102`)** se vendió por `280.000 €`, pero le falta el dato del barrio (`NULL`).
   - Si haces **`INNER JOIN`**, **pierdes la Vivienda B entera** (desperdicias un piso real con su precio, sus metros y sus baños).
   - Si haces **`LEFT JOIN`**, **conservas la Vivienda B** trayendo `NULL` en las columnas del barrio para poder tratar ese hueco con inteligencia en Python.
2. **¿Y qué pasa con la Vivienda C que NO tiene precio (`sale_price_eur IS NULL`)?**
   - Como el precio es nuestra etiqueta objetivo `y`, un piso que aún no se ha vendido no puede usarse para enseñar al profesor en un entrenamiento supervisado. Por eso ponemos **`WHERE sale_price_eur IS NOT NULL`** para entrenar (y guardamos la Vivienda C para predecir su precio después).
3. **Imputación según el significado real de cada columna (y el matiz crítico del Garaje):**
   - **Año de construcción ausente:** Se rellena con la **mediana de `train`** (robusta frente a edificios históricos o extremos).
   - **Calificación energética ausente:** Se rellena con la categoría **`"Desconocido"`** y se codifica con *One-Hot*.
   - **Garaje sin declarar (`0 = No tiene` vs `No declarado != 0`):** Fíjate en la advertencia de la ingeniera con casco blanco abajo: en `ml_pipeline_differentiated_imputation.py` se rellenó `has_parking` nulo con `0.0` asumiendo que *"si el anuncio no menciona garaje es porque no lo tiene"*, pero en rigor estadístico **`0` significa "sabemos con certeza que NO tiene garaje"**, mientras que **`NULL` significa "no lo sabemos"**. Si hay pisos con garaje cuyo dueño simplemente olvidó marcar la casilla, es mejor usar una categoría `"Desconocido"` o añadir una columna indicadora de ausencia (`add_indicator=True`).
4. **Regla de oro al pie:** *Hacer un `LEFT JOIN` en SQL para conservar todas las viviendas y acto seguido hacer un `df.dropna()` general en Pandas destruye todo lo que habías salvado con el `LEFT JOIN`*.

---

## Estación 20 (Lámina 20/20): Dos Scripts, Dos Clases — Auditoría Crítica del Pipeline

<p align="center">
  <img src="20. Dos scripts, dos clases-14.png" alt="20/20: Dos scripts, dos clases" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 🔍 Qué nos enseña esta lámina de cierre
La **Lámina 20/20** compara nuestros dos scripts del repositorio y nos regala una lección de **auditoría de código de nivel Senior** (representada por el Inspector sacando tarjeta roja en la mitad inferior):

1. **Comparativa de los dos scripts:**
   - **Primera clase ([`ml_pipeline.py`](../../ml_pipeline.py)):** Datos íntegros extraídos con `JOIN`, codificación con `pd.get_dummies`, escalado `StandardScaler` ajustado en `train`, y comparativa de los **10 regresores + Regresión Logística**.
   - **Segunda clase ([`ml_pipeline_differentiated_imputation.py`](../../ml_pipeline_differentiated_imputation.py)):** Simulación controlada de nulos del mundo real (12% en año, 15% en garaje, 10% en eficiencia) y uso de `ColumnTransformer` para enfrentar el **Enfoque A (Casos completos / `dropna`)** contra el **Enfoque B (Imputación diferenciada)**.

2. **🕵️‍♂️ Las dos sutilezas que caza el Inspector en el script de la Segunda Clase (¡para aprender a auditar pipelines como un profesional!):**
   - **Tarjeta Roja 1 — *"El script evalúa A con el escalado de B"*:**
     * Si miras las líneas 224, 232 y 262 de [`ml_pipeline_differentiated_imputation.py`](../../ml_pipeline_differentiated_imputation.py#L224-L262), el modelo `A` se entrena con `X_train_A` (escalado con la media y desviación de **`preprocessor_A`** sobre las filas sin nulos), pero al predecir en la línea 262 se le pasa `X_test_prep = preprocessor_B.transform(test_df)` (que fue escalado con la media y desviación de **`preprocessor_B`**).
     * **Lección:** Cada modelo debe predecir siempre pasando los datos de test por **su propio preprocesador** (aquel con cuyos parámetros fue entrenado).
   - **Lupa 2 — *"El catálogo de categorías sale de todo el dataset"*:**
     * En las líneas 154-157 de [`ml_pipeline_differentiated_imputation.py`](../../ml_pipeline_differentiated_imputation.py#L154-L157), la lista de categorías posibles (`all_categories`) se extrajo de `df_full` antes de separar `train` y `test`.
     * **Lección:** Para evitar cualquier mínima fuga de información (*data leakage*), el `OneHotEncoder(handle_unknown='ignore')` debe descubrir las categorías mirando **únicamente `X_train`** (o recibir un catálogo oficial fijo definido por las reglas del negocio, como las letras oficiales `A..G` del certificado energético).

> **🌟 Moraleja Final de las 20 Láminas:**
> *"Lo artesanal en Machine Learning no es llamar a `.fit()` y `.predict()`: es decidir qué significa cada columna en el negocio real, qué información se puede conocer legítimamente antes de tasar una vivienda y cómo diseñar un examen limpio que demuestre sin trampas que el modelo funciona."*
