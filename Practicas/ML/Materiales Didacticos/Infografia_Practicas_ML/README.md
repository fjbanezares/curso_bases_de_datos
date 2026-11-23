# 🏠 Infografías de Prácticas ML: De PostgreSQL (Supabase) a los 11 Modelos de Machine Learning

👉 **[Abrir el Manual Visual Completo (`Manual_Visual_De_PostgreSQL_a_Machine_Learning.md`)](./Manual_Visual_De_PostgreSQL_a_Machine_Learning.md)**

---

## 🖼️ Índice de las 21 Láminas de esta Carpeta

| Estación | Archivo de Imagen | Tema Explicado en el Manual |
| :---: | :--- | :--- |
| **01/20** | [`1. De Supabase al modelo-4.png`](./1.%20De%20Supabase%20al%20modelo-4.png) | Los 5 engranajes del flujo desde Supabase/PostgreSQL hasta Scikit-Learn en memoria RAM. |
| **02/20** | [`2. Tres tablas, una vivienda-5.png`](./2.%20Tres%20tablas,%20una%20vivienda-5.png) | Creación jerárquica de `neighborhoods`, `properties` y `market_valuations` y restricción `UNIQUE`. |
| **03/20 (a)** | [`3. Lupa de métodos y atributos de Pandas-7.png`](./3.%20Lupa%20de%20métodos%20y%20atributos%20de%20Pandas-7.png) | Conexión con `.env` + `psycopg2` y diferencia entre métodos (`head()`, `isna().sum()`) y atributos (`shape`, `dtypes`). |
| **03/20 (b)** | [`3. La consulta se convierte en DataFrame-6.png`](./3.%20La%20consulta%20se%20convierte%20en%20DataFrame-6.png) | Versión preliminar de la lámina 03/20. |
| **04/20** | [`4. Dummies, X e y-1.png`](./4.%20Dummies,%20X%20e%20y-1.png) | Variables Dummy (`drop_first=True`), bandejas `X` e `y` y expulsión de `property_id`, `sale_price_eur` y `days_on_market`. |
| **05/20** | [`5. El examen que el modelo no ve-2.png`](./5.%20El%20examen%20que%20el%20modelo%20no%20ve-2.png) | División 80/20 (`280 / 70`), `fit` en `train` vs `transform` en `test` y `StandardScaler`. |
| **06/20** | [`6. Regresión lineal OLS en acción-10.png`](./6.%20Regresión%20lineal%20OLS%20en%20acción-10.png) | Regresión Lineal OLS: minimización de residuos al cuadrado, *ceteris paribus* y correlación $\neq$ causalidad. |
| **07/20** | [`7. Ridge_ regularización L2-3.png`](./7.%20Ridge_%20regularización%20L2-3.png) | Ridge (L2): el tensor elástico $\alpha \sum \beta^2$ frente a variables colineales (`m²` y `dormitorios`). |
| **08/20** | [`8. Lasso_ coeficientes a cero-8.png`](./8.%20Lasso_%20coeficientes%20a%20cero-8.png) | Lasso (L1): penalización $\alpha \sum \|\beta\|$, coeficientes a cero y selección ante variables correlacionadas. |
| **09/20** | [`9. ElasticNet_ tijeras L1 y tensor L2-9.png`](./9.%20ElasticNet_%20tijeras%20L1%20y%20tensor%20L2-9.png) | ElasticNet: combinación de tijeras L1 y tensor L2 mediante `alpha` y `l1_ratio`. |
| **10/20** | [`10. KNN_ ¿Cuánto valen los vecinos_-16.png`](./10.%20KNN_%20¿Cuánto%20valen%20los%20vecinos_-16.png) | KNN ($k=5$): vecinos en el plano de características escaladas vs mapa físico de la ciudad. |
| **11/20** | [`11. Preguntas que tasan viviendas-12.png`](./11.%20Preguntas%20que%20tasan%20viviendas-12.png) | Árbol de Decisión (`max_depth=6`): cortes que reducen el error cuadrático y riesgo de memorizar. |
| **12/20** | [`12. Random Forest_ un bosque que promedia-17.png`](./12.%20Random%20Forest_%20un%20bosque%20que%20promedia-17.png) | Random Forest: entrenamiento en paralelo con *Bagging* (`bootstrap`) y reducción de varianza al promediar. |
| **13/20** | [`13. Gradient boosting_ corregir lo que falta-20.png`](./13.%20Gradient%20boosting_%20corregir%20lo%20que%20falta-20.png) | Gradient Boosting (GBM): árboles secuenciales que aprenden residuos amortiguados por `learning_rate = 0.1`. |
| **14/20** | [`14. AdaBoost_ atención al error-11.png`](./14.%20AdaBoost_%20atención%20al%20error-11.png) | AdaBoost (`AdaBoost.R2`): mayor peso a las viviendas con más error y predicción por mediana ponderada. |
| **15/20** | [`15. SVR_ un tubo de tolerancia-13.png`](./15.%20SVR_%20un%20tubo%20de%20tolerancia-13.png) | SVR: tubo de tolerancia $\varepsilon = 5.000\text{ €}$, coste $C = 100.000$ y Kernel RBF no lineal. |
| **16/20** | [`16. Logística · ¿supera el umbral_-21.png`](./16.%20Logística%20·%20¿supera%20el%20umbral_-21.png) | Regresión Logística: umbral en euros (mediana de `train`) vs umbral de probabilidad (`0.50`) tras la sigmoide. |
| **17/20** | [`17. Cuatro métricas para los euros-19.png`](./17.%20Cuatro%20métricas%20para%20los%20euros-19.png) | Comparativa de `MAE`, `RMSE`, `R²` y `MAPE` y podio histórico de modelos (`1º GBM`). |
| **18/20** | [`18. Cómo saber si detectamos Premium-15.png`](./18.%20Cómo%20saber%20si%20detectamos%20Premium-15.png) | Matriz de Confusión sobre 70 viviendas (`35 TN, 3 FP, 2 FN, 30 TP`), `Accuracy`, `Precisión`, `Recall`, `F1` y `ROC-AUC`. |
| **19/20** | [`19. INNER, LEFT y valores ausentes-18.png`](./19.%20INNER,%20LEFT%20y%20valores%20ausentes-18.png) | `INNER JOIN` vs `LEFT JOIN`, `WHERE sale_price_eur IS NOT NULL` e imputación según significado semántico. |
| **20/20** | [`20. Dos scripts, dos clases-14.png`](./20.%20Dos%20scripts,%20dos%20clases-14.png) | Comparativa y auditoría técnica de `ml_pipeline.py` y `ml_pipeline_differentiated_imputation.py`. |
