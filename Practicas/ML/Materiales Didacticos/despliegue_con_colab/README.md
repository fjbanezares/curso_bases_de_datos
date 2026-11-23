# ☁️ Taller Visual: De Google Colab a PostgreSQL (Supabase), Imputación, Dummies y Normalización

👉 **[Abrir el Manual Visual del Taller (`Manual_Colab_Supabase_Imputacion_Dummies_y_Normalizacion.md`)](./Manual_Colab_Supabase_Imputacion_Dummies_y_Normalizacion.md)**

---

## 🖼️ Índice de las 10 Láminas de esta Carpeta

| Estación | Archivo de Imagen | Tema Explicado en el Manual |
| :---: | :--- | :--- |
| **01/08** | [`1. De Colab a PostgreSQL-2.png`](./1.%20De%20Colab%20a%20PostgreSQL-2.png) | Conexión desde Google Colab a Supabase (`Session pooler` IPv4), `Colab Secrets` y `"psycopg[binary]"` (Psycopg 3). |
| **02/08** | [`2. Del SELECT al DataFrame-10.png`](./2.%20Del%20SELECT%20al%20DataFrame-10.png) | `create_engine` con `sslmode=require`, `pd.read_sql_query(text(query), conn)` y checklist de calidad del dato. |
| **03/08** | [`3. ¿Borrar, completar o conservar_-6.png`](./3.%20¿Borrar,%20completar%20o%20conservar_-6.png) | Árbol de decisiones ante valores nulos, sesgo al usar `dropna` y estimadores compatibles con `NaN` (`HistGradientBoostingRegressor`). |
| **04/08 (a)** | [`4. SimpleImputer_ cuatro estrategias de imputación-1.png`](./4.%20SimpleImputer_%20cuatro%20estrategias%20de%20imputación-1.png) | Las 4 estrategias de `SimpleImputer` (`median`, `mean`, `most_frequent`, `constant`) con el caso `[50, 60, 70, 400] m²`. |
| **04/08 (b)** | [`4. SimpleImputer_ cuatro estrategias de imputación-7.png`](./4.%20SimpleImputer_%20cuatro%20estrategias%20de%20imputación-7.png) | Edición revisada visual de las 4 estrategias de `SimpleImputer`. |
| **04/08 (c)** | [`4. SimpleImputer_ cuatro estrategias-3.png`](./4.%20SimpleImputer_%20cuatro%20estrategias-3.png) | Variante adicional de la lámina 04/08. |
| **05/08** | [`5. Lo que falta también informa-9.png`](./5.%20Lo%20que%20falta%20también%20informa-9.png) | Diferencia entre ausencia real (`0 = No tiene garaje`) y dato faltante (`add_indicator=True` / `parking_missing`), `KNNImputer` e `IterativeImputer`. |
| **06/08** | [`6. Un barrio no es un número-5.png`](./6.%20Un%20barrio%20no%20es%20un%20número-5.png) | Variables Dummy: `pd.get_dummies` vs `OneHotEncoder(handle_unknown='ignore')` ante barrios nuevos (`Retiro`) y uso de `drop_first=True`. |
| **07/08** | [`7. Escalar sin mirar el examen-8.png`](./7.%20Escalar%20sin%20mirar%20el%20examen-8.png) | Por qué escalar (`Metros` vs `Renta`), comparativa `StandardScaler` vs `MinMaxScaler` vs `RobustScaler`, y por qué estandarizar no normaliza la forma. |
| **08/08** | [`8. El pipeline que se puede repetir-4.png`](./8.%20El%20pipeline%20que%20se%20puede%20repetir-4.png) | Arquitectura completa con `ColumnTransformer` + `Pipeline` y Validación Cruzada sin fuga de información (*Data Leakage*). |
