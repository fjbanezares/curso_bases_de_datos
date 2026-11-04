# 🎓 Extractos y Apuntes de Clases

Espacio centralizado con las notas, pizarras visuales, laboratorios SQL y resúmenes de las sesiones presenciales del curso.

---

## 📂 Sesiones Disponibles

### 1. [Clase Martes 3 de Noviembre: El Viaje del Dato (Bases de Datos, APIs y Git)](./Clase_Martes_3_Noviembre/extracto_clase_martes_3_noviembre.md)
- **Infografía integrada:** [Pizarra visual de la clase (`info_clase_martes3.jpeg`)](./Clase_Martes_3_Noviembre/info_clase_martes3.jpeg)
- **Temas tratados:**
  - **Bases de datos de Grafos (Neo4j / Cypher) vs Relacionales (MySQL):** El caso Leonardo DiCaprio.
  - **Relaciones Muchos a Muchos ($N:M$):** Descomposición en dos relaciones $1:N$ con tabla intermedia y PK compuesta.
  - **Optimización y álgebra de consultas:** Filtrar antes de cruzar (`WHERE` horizontal) y proyectar columnas (`SELECT` vertical) para evitar la explosión del producto cartesiano ($N \times M$).
  - **APIs y comunicación:** La metáfora del restaurante, llamadas síncronas vs asíncronas y reflexión sobre presencia plena (*mindfulness*).
  - **Supervivencia en Git:** `git add` y la metáfora del saco (deltas), cómo reaccionar al clon sin fork (`git remote remove/add origin`), filosofía de fuerza bruta (`git push --force`) vs integración colaborativa (`git pull --allow-unrelated-histories`).

---

### 2. [Clase 34: Persistencia, Arquitectura de Datos y Ecosistema Relacional & NoSQL](./Clase_34_Persistencia/clase_34_arquitectura_persistencia_maestra.md)
- **Documento maestro:** [`clase_34_arquitectura_persistencia_maestra.md`](./Clase_34_Persistencia/clase_34_arquitectura_persistencia_maestra.md)
- **Notas en bruto de la sesión:** [`clase34.txt`](./Clase_34_Persistencia/clase34.txt)
- **Laboratorio SQL ejecutable:** [`laboratorio_banco_relacional.sql`](./Clase_34_Persistencia/laboratorio_banco_relacional.sql)
- **Visualizadores interactivos HTML:** [`clase_34.html`](./Clase_34_Persistencia/clase_34.html) y [`clase_34_new.html`](./Clase_34_Persistencia/clase_34_new.html)
- **Temas tratados:**
  - De aplicaciones *stateless* a *stateful* y almacenamiento persistente.
  - Caso bancario real: gestión de domiciliaciones, direcciones históricas y flag de dirección principal.
  - Formas normales ($1NF$, $2NF$, $3NF$) vs desnormalización para lectura rápida (HBase, Cassandra, Mongo).

