# 📚 Materiales Didácticos Visuales: De PostgreSQL y Google Colab a Machine Learning

En esta carpeta encontrarás las **dos colecciones de infografías ilustradas** del módulo de Machine Learning junto con sus **dos manuales didácticos explicados lámina por lámina**:

---

## 🏠 1. Colección Principal: De PostgreSQL (Supabase) a los 11 Modelos de Machine Learning (`Infografia_Practicas_ML/`)

* 📖 **[Manual Visual: De PostgreSQL a Machine Learning (`Manual_Visual_De_PostgreSQL_a_Machine_Learning.md`)](./Infografia_Practicas_ML/Manual_Visual_De_PostgreSQL_a_Machine_Learning.md)**
* **Contenido (20 Estaciones / 21 Láminas):**
  - El flujo completo desde las 3 tablas relacionales (`neighborhoods`, `properties`, `market_valuations`) en Supabase/PostgreSQL hasta el DataFrame de Pandas mediante `SQL JOIN`.
  - La lupa de métodos (`df.head()`, `df.isna().sum()`) vs atributos (`df.shape`, `df.dtypes`) de Pandas.
  - Codificación de variables *Dummy*, separación de `X` e `y`, expulsión de columnas con fuga del futuro (`days_on_market`), y división `Train (80%) / Test (20%)`.
  - Explicación visual y matemática de los **10 algoritmos de Regresión** (`OLS`, `Ridge L2`, `Lasso L1`, `ElasticNet`, `KNN`, `Árbol de Decisión`, `Random Forest`, `Gradient Boosting`, `AdaBoost`, `SVR`) y **1 de Clasificación** (`Regresión Logística` con sus dos umbrales: en euros y en probabilidad).
  - Evaluación con las 4 métricas en euros (`MAE`, `RMSE`, `R²`, `MAPE`), Matriz de Confusión (`Accuracy`, `Precisión`, `Recall`, `F1`, `ROC-AUC`), dilema `INNER JOIN` vs `LEFT JOIN` y auditoría de los dos scripts Python de la práctica.

---

## ☁️ 2. Colección Complementaria de Taller: Conexión desde Google Colab, Imputación de Nulos, Dummies y Normalización (`despliegue_con_colab/`)

* 📖 **[Guía Visual de Taller: De Colab a PostgreSQL, Imputación, Dummies y Normalización (`Manual_Colab_Supabase_Imputacion_Dummies_y_Normalizacion.md`)](./despliegue_con_colab/Manual_Colab_Supabase_Imputacion_Dummies_y_Normalizacion.md)**
* **Contenido (8 Estaciones / 10 Láminas):**
  - Cómo conectar **Google Colab** a **Supabase (PostgreSQL)** paso a paso usando `Session pooler (IPv4)`, **Colab Secrets** (`SUPABASE_DB_URL`), SQLAlchemy y **Psycopg 3 (`"psycopg[binary]"`)**.
  - Control de calidad tras el `SELECT` (1 fila por vivienda, detección de IDs duplicados y diferencia entre `NaN` y ceros/cadenas vacías).
  - Árbol de decisiones ante valores nulos (`¿Borrar, completar o conservar?`) y por qué un `LEFT JOIN` seguido de `dropna` anula lo ganado.
  - Las 4 estrategias de **`SimpleImputer`** (`median`, `mean`, `most_frequent`, `constant='Desconocido'`) demostradas con el ejemplo de la mansión de $400\text{ m}^2$.
  - Por qué *"lo que falta también informa"*: diferencia entre ausencia confirmada (`0 = No tiene garaje`) y dato desconocido (`add_indicator=True`).
  - Clarificación profunda de **Dummies** (`pd.get_dummies` para explorar vs `OneHotEncoder(handle_unknown='ignore')` para que no falle ante un barrio nuevo como `Retiro`) y **Normalización/Escalado** (`StandardScaler`, `MinMaxScaler`, `RobustScaler`, y por qué estandarizar no vuelve normal una distribución sesgada).
  - Construcción del **`ColumnTransformer` + `Pipeline` repetible** con Validación Cruzada sin fuga de información (*Data Leakage*).

---

## 🎓 3. Crónica de Cierre del Curso: Repaso de la Última Clase (`repaso_clase_lunes_23_Nov_2026/`)

* 📖 **[Repaso de la Última Clase: De Render y MongoDB Atlas a la Mega-Abstracción de Google Colab, Supabase y Machine Learning (`Repaso_Clase_Lunes_23_Nov_2026_Render_Colab_y_ML.md`)](./repaso_clase_lunes_23_Nov_2026/Repaso_Clase_Lunes_23_Nov_2026_Render_Colab_y_ML.md)**
* **Contenido:**
  - **Storytelling 1 (`awcodeAtlas.js` en Render):** El viaje de los paquetes HTTP `GET` y `POST` hacia Express en el puerto dinámico de Render, el renderizado dinámico de vistas HTML con el motor de plantillas **EJS** y la persistencia instantánea en **MongoDB Atlas**.
  - **Storytelling 2 (La Catedral Invisible tras una línea de Python):** Respuesta detallada a *«¿Cuántas tecnologías están trabajando para vosotros cuando ejecutáis una sola línea de Python?»*, bajando desde la pestaña de **Google Drive / Colab** por **Jupyter**, el **Kernel de IPython**, la **PVM (`CPython`)** + **PyPI**, **Linux**, la **VM en Google Cloud**, el **Hipervisor** y el **rack físico en un armario del centro de datos**, cruzando por **TCP/IP + TLS** hasta **PostgreSQL en Supabase**.
  - **Recorrido guiado por `ml_pipeline.py` para ejecutar en casa:** Desde el `SQL JOIN` y la escultura de variables en Pandas hasta el torneo final de los **10 modelos de Regresión + Regresión Logística** que quedó listo para lanzar tras la sesión.
