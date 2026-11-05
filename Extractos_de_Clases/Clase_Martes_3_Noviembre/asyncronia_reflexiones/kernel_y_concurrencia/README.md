# ⚙️ Kernel, 4 Núcleos y Arquitecturas de Máquinas Virtuales (PVM, JVM y Node.js / V8)

Esta carpeta contiene la colección de **5 infografías** sobre cómo se relacionan el **Kernel del Sistema Operativo**, los **4 núcleos físicos de la CPU** y las tres grandes máquinas virtuales del desarrollo moderno: **Python (`PVM / CPython` y el `GIL`)**, **Java (`JVM HotSpot`)** y **JavaScript (`Node.js / V8`)**.

---

## 📘 Documento Maestro

👉 **[`Manual_Kernel_GIL_JVM_Node_y_PVM.md`](./Manual_Kernel_GIL_JVM_Node_y_PVM.md)**  
*(Guía didáctica desde cero con diccionario completo de siglas —GIL, PVM, JVM, V8, JIT, E/S, Kernel—, por qué cada arquitectura fue una decisión de diseño inteligente, por qué JavaScript trabaja de forma natural en un solo hilo con Event Loop aunque existan los Workers para casos puntuales de CPU, y tabla comparativa de ventajas e inconvenientes con ejemplos completos de código).*

---

## 🖼️ Índice de las 5 Láminas Incluidas

| Nº | Lámina | Concepto Clave |
| :---: | :--- | :--- |
| **1a** | [`1. Python_ cuatro núcleos y un GIL-2.png`](./1.%20Python_%20cuatro%20núcleos%20y%20un%20GIL-2.png) | Qué es el **GIL** (*Global Interpreter Lock*), por qué 1 hilo ejecuta bytecode cada vez, cómo se libera en E/S y cómo usar 4 procesos (`ProcessPoolExecutor`). |
| **1b** | [`1. Infografía con código Python paralelo-5.png`](./1.%20Infografía%20con%20código%20Python%20paralelo-5.png) | Variante detallada del esquema de Python en 4 núcleos con `ProcessPoolExecutor(4)`. |
| **2** | [`2. Java_ cuatro hilos pueden usar cuatro núcleos-1.png`](./2.%20Java_%20cuatro%20hilos%20pueden%20usar%20cuatro%20núcleos-1.png) | Cómo la **JVM** asigna 4 hilos de plataforma a 4 hilos del SO sobre los 4 núcleos en paralelo real (`Executors.newFixedThreadPool(4)`) y el papel de los Hilos Virtuales. |
| **3** | [`3. JavaScript_ bucle de eventos y cuatro workers-4.png`](./3.%20JavaScript_%20bucle%20de%20eventos%20y%20cuatro%20workers-4.png) | El **Hilo Principal + Bucle de Eventos** (concurrencia en 1 hilo para el 99% de los casos con `Promise`/`await`) frente a los `Web Workers` / `worker_threads` aislados para cálculo intensivo. |
| **4** | [`4. Interpretar, compilar y repartir trabajo-3.png`](./4.%20Interpretar,%20compilar%20y%20repartir%20trabajo-3.png) | Diferencia entre el **motor de ejecución** (Intérprete de Bytecode en CPython vs Compiladores **JIT** en Java HotSpot y JS V8) y el **reparto del trabajo** entre los 4 núcleos. |

