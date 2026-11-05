# ⏳ Reflexiones sobre Asincronía, Promises, Event Loop y Presencia

En esta carpeta encontrarás la colección ilustrada de 20 láminas sobre **APIs, Tiempo, Asincronía y Presencia** junto con su manual técnico y didáctico completo:

- 📖 **[Guía Maestra de Asincronía, Promises, `async/await` y el Event Loop (`Manual_Asincronia_Promises_EventLoop_y_Lenguajes.md`)](./Manual_Asincronia_Promises_EventLoop_y_Lenguajes.md)**:
  - Ordena y explica paso a paso las **20 láminas** de la carpeta sin dar nada por sabido.
  - Desarrolla el caso práctico rector en **JavaScript**: consultar una API meteorológica pasando una **`ciudad`** (`"Murcia"`) y obteniendo su **`temperatura`** (`22 °C`) hasta pintarla en el **DOM**.
  - Aclara el matiz de la **Lámina 2** (*"API local o remota; no necesita Internet"*): diferencia entre APIs en memoria local, APIs en nuestra **Intranet / red local** y APIs en Internet público.
  - Muestra la evolución completa en código JavaScript: **Callbacks** (*Callback Hell*) $\rightarrow$ **Promises** (`pending`, `fulfilled`, `rejected`, `.then/.catch`) $\rightarrow$ **`async/await`** $\rightarrow$ **Event Loop** (*Call Stack*, *Web APIs*, *Microtareas VIP* vs *Macrotareas*) $\rightarrow$ **`Promise.all`** y **`Web Workers`**.
  - Compara cara a cara cómo se resuelve ese mismo problema frente a JavaScript en **Java (`CompletableFuture` e Hilos Virtuales), Scala (`Future`), Python (`asyncio`, hilos, procesos y GIL), C (`libuv`), C++20 (`std::future` y `co_await`), Go (`goroutines` y canales) y Rust (`Future` y Tokio)**.

- 🧬 **[Manual de Bajo Nivel: Futuros, Promesas, Mónadas y Concurrencia en las Máquinas Virtuales (`futuros_y_promesas_bajo_nivel/`)](./futuros_y_promesas_bajo_nivel/Manual_Monadas_Futuros_VMs_y_Concurrencia_Bajo_Nivel.md)**:
  - Basado en las **15 láminas de profundización** en Scala (`Future`, `Promise`, `Callback`, `map`, `flatMap`, `for...yield`, **Mónadas** y **Cats Effect `IO`**) en espejo con **JavaScript** y **Python (`Coroutine`, `Task`, `asyncio.Future`, `concurrent.futures.Future`)**.
  - Explica cómo las **Máquinas Virtuales y Runtimes (JVM, V8/Node.js, Python VM, Ruby VM, Go Runtime y C nativo)** gestionan la concurrencia sobre los núcleos físicos de la CPU, y analiza los peligros reales de programar con concurrencia (*Race Conditions* multihilo y monohilo con `await`, *Deadlocks* y *Tareas Zombi*).

- ⚙️ **[Guía Maestra: El Kernel, los 4 Núcleos y el Dilema de las Máquinas Virtuales (`kernel_y_concurrencia/`)](./kernel_y_concurrencia/Manual_Kernel_GIL_JVM_Node_y_PVM.md)**:
  - Basado en las **5 láminas** sobre **Python (PVM / CPython y el GIL)**, **Java (JVM HotSpot)** y **JavaScript (Node.js / V8)**.
  - Define todas las siglas desde cero (**GIL, PVM, JVM, V8, JIT, E/S, SO**), explica por qué cada arquitectura fue una decisión de diseño inteligente, aclara por qué JavaScript de forma general trabaja en **un solo hilo con Event Loop** (concurrencia inteligente con sensación de paralelismo, dejando los *Workers* solo para cálculos pesados puntuales) y compara ventajas e inconvenientes de las tres plataformas.

