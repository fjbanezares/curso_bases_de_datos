# 🖥️ Bitácora Técnica y Radiografía Didáctica de Tu Mac (`MacBookPro16,2`)
### Del Silicio de tu `Intel Core i7-1068NG7` al calor del Turbo Boost y cómo ejecutan código en tus 8 hilos las Máquinas Virtuales de JavaScript, Python y Java/Scala

---

## 📋 Parte 1: Cuadro de Mando y Bitácora de Diagnóstico Rápido

### 1.1. Ficha Técnica Real de tu Máquina (Extraída del Kernel `Darwin 25.6.0`)

| Componente / Métrica | Valor Medido en tu Mac | Qué significa en lenguaje llano |
| :--- | :--- | :--- |
| **Modelo de chasis** | `MacBookPro16,2` (13" 2020, 4 puertos Thunderbolt 3) | El último y más potente MacBook Pro de 13" con procesador Intel antes del salto a Apple Silicon (M1). |
| **Procesador (CPU)** | `Intel Core i7-1068NG7` @ **2.30 GHz** (Turbo hasta **4.10 GHz**) | Chip *Ice Lake* de 10 nanómetros diseñado a medida para Apple con un consumo térmico nominal (**TDP**) de **28 W**. |
| **Topología de Núcleos** | **4 Núcleos Físicos** (`#0, #2, #4, #6`) / **8 Hilos Lógicos** (`#0..#7`) | Tiene 4 "cerebros" de silicio reales, pero cada uno simula ser 2 gracias a *Hyper-Threading*. |
| **Memoria Caché interna** | **L1:** 32 KB (instr) + 48 KB (datos) por núcleo<br>**L2:** 512 KB por núcleo<br>**L3:** **8 MB** compartidos | La memoria ultrarrápida pegada dentro del propio procesador para no tener que ir hasta los 32 GB de RAM. |
| **Memoria RAM** | **32 GB** LPDDR4X (3733 MHz) | Capacidad excelente; te permite levantar contenedores, bases de datos y máquinas virtuales sin ahogar el disco. |
| **Estado de Batería (PMU)** | `Service Recommended` — **1.249 ciclos**<br>Capacidad actual: **3.734 mAh** (de **5.088 mAh** de fábrica = **~73.4%**) | Superado el umbral oficial de diseño (1.000 ciclos), pero aún retiene un ~73% útil. Usarlo enchufado en escritorio frena el desgaste químico. |
| **Termómetro CPU (`XCPM`)** | `machdep.xcpm.cpu_thermal_level`: **73 / 100**<br>`CPU_Speed_Limit`: **100%** (sin estrangulamiento aún) | El procesador trabaja caliente (73%), pero los ventiladores logran mantenerlo por debajo del punto donde recorta velocidad. |
| **Carga Media (`loadavg`)** | `{ 5.56, 5.10, 6.07 }` (a 1, 5 y 15 minutos) | De media hay ~5.5 tareas haciendo cola simultáneamente para usar tus 4 núcleos físicos. |

---

### 1.2. Registro Histórico de Incidentes y Procesos Vigilados

#### 🚨 Incidente registrado `[2026-11-01 23:41]` — Reinicio Inesperado en Reposo (*Kernel Panic*)
* **Firma del fallo:** `panic(cpu 0 caller)` $\rightarrow$ `Sleep transition timed out after 180 seconds`.
* **Culpable técnico:** `com.apple.iokit.IOGraphicsFamily` (el controlador de la tarjeta gráfica integrada *Intel Iris Plus Graphics* se quedó congelado esperando respuesta al apagar la pantalla para entrar en reposo, precedido por un micro-cuelgue `gpuRestart`).
* **Qué significa sin tecnicismos:** Cuando cierras la tapa o el Mac intenta dormirse, macOS le da **180 segundos** a todos los componentes para guardar su estado y apagarse. Si el driver gráfico no contesta en 3 minutos, el chip de seguridad **Apple T2** corta por lo sano y reinicia el Mac para que no se quede hirviendo dentro de tu mochila.

#### 🔋 Procesos "Vampiro" Detectados tras actualizar el Sistema Operativo
1. **`spotlightknowledged` / `knowledgeconstructiond`:** Demonios de indexación e inteligencia local de macOS. Tras actualizar el sistema operativo, re-escanean millones de archivos llegando al 90% de uso de 1 hilo.
2. **`CometUpdater` (`ai.perplexity.CometUpdater`):** Detectado escribiendo **2.15 GB en disco en solo 144 segundos** (~15 MB/s continuos). Las escrituras masivas en el SSD calientan el controlador del disco (`io_thermal_level: 23`) y drenan batería.
3. **Procesos *Helper* de navegadores y apps Electron (VS Code / Antigravity / Chrome):** Múltiples motores V8 despertando al procesador cientos de veces por segundo.

#### 🛠️ Presupuesto Orientativo de Cambio de Batería (Referencia futura)
* **Servicio Oficial Apple:** ~**249 € – 289 €** (en este modelo `MacBookPro16,2` la batería va pegada al chasis superior, por lo que Apple te cambia el *Top Case* entero: batería nueva + carcasa de aluminio nueva + teclado y altavoces nuevos).
* **Servicio Técnico Independiente:** ~**120 € – 160 €** (despegan solo las celdas antiguas e instalan batería compatible).
* **Kit para hacerlo tú mismo (iFixit):** ~**70 € – 90 €** (incluye líquido disolvente para el pegamento industrial, aunque es laborioso).
* **Regla práctica de uso:** Como sales a la calle un par de veces al día y el resto del tiempo estás con cargador, **mantenerlo enchufado cuando estás en mesa es lo mejor que puedes hacer**: con el cargador puesto, el chip SMC alimenta la placa directamente de la pared (*bypass*) y evita sumar ciclos a los 1.249 que ya tiene.

---

## 🧠 Parte 2: Explicación Didáctica Desde Cero — ¿Cómo Funciona tu Procesador por Dentro?

Para entender por qué tu Mac reparte el trabajo como lo hace y por qué se calienta, vamos a explicarlo **sin dar absolutamente nada por sabido**.

### 2.1. ¿Qué es un Núcleo Físico (*Physical Core*) frente a un Hilo Lógico (*Hyper-Threading*)?

Imagina que el procesador de tu Mac (`Intel Core i7-1068NG7`) es la **cocina de un restaurante**:

* **Los 4 Núcleos Físicos son 4 Cocineros de carne y hueso:**
  - Tu chip de silicio tiene exactamente **4 cocineros reales** dentro.
  - Cada cocinero tiene sus propios cuchillos, su propia sartén (las **Unidades Aritmético-Lógicas o ALU**, donde se suman y multiplican números) y su propia mesa de ingredientes pegada a la mano (la **Memoria Caché L1 y L2**).
* **¿Qué es entonces el *Hyper-Threading* (los 8 Hilos Lógicos que dice tener tu Mac)?**
  - Intel inventó un truco llamado **SMT (*Simultaneous Multithreading*)** o comercialmente **Hyper-Threading**.
  - Consiste en ponerle **dos bandejas de comandas (dos bocas de entrada)** a cada uno de los 4 cocineros.
  - Así, cuando macOS mira al procesador, ¡cree que hay **8 cocineros** (`CPU #0` a `CPU #7`)!
  - **Pero aquí está la verdad física:** No hay 8 cocineros, **sigue habiendo solo 4**. Lo único que hace un cocinero con sus dos bandejas es aprovechar los micro-huecos: si la Bandeja Par (`#0`) se queda parada 5 nanosegundos esperando a que traigan un dato desde la memoria RAM, ese mismo cocinero aprovecha esos 5 nanosegundos para ir cortando una cebolla de su Bandeja Impar (`#1`).

```mermaid
flowchart TD
    subgraph Chip["Procesador Intel Core i7-1068NG7 (8 MB Caché L3 Compartida)"]
        direction LR
        subgraph Core1["Cocinero Real 1 (Núcleo Físico 0)"]
            HT0["🟢 Hilo #0 (Principal)"]
            HT1["⚪ Hilo #1 (Hyper-Thread)"]
            ALU0["1 sola Sartén (ALU + Caché L1/L2)"]
            HT0 --> ALU0
            HT1 --> ALU0
        end
        subgraph Core2["Cocinero Real 2 (Núcleo Físico 1)"]
            HT2["🟢 Hilo #2 (Principal)"]
            HT3["⚪ Hilo #3 (Hyper-Thread)"]
            ALU1["1 sola Sartén (ALU + Caché L1/L2)"]
            HT2 --> ALU1
            HT3 --> ALU1
        end
        subgraph Core3["Cocinero Real 3 (Núcleo Físico 2)"]
            HT4["🟢 Hilo #4 (Principal)"]
            HT5["⚪ Hilo #5 (Hyper-Thread)"]
            ALU2["1 sola Sartén (ALU + Caché L1/L2)"]
            HT4 --> ALU2
            HT5 --> ALU2
        end
        subgraph Core4["Cocinero Real 4 (Núcleo Físico 3)"]
            HT6["🟢 Hilo #6 (Principal)"]
            HT7["⚪ Hilo #7 (Hyper-Thread)"]
            ALU3["1 sola Sartén (ALU + Caché L1/L2)"]
            HT6 --> ALU3
            HT7 --> ALU3
        end
    end
```

---

### 2.2. El Misterio Resuelto: Por qué ves 4 núcleos trabajando al ~58% y 4 "vagos" al ~5%

Cuando hemos medido directamente las tripas de tu Mac hoy, nos ha salido esta foto exacta:

* **Hilos Pares (`#0, #2, #4, #6` — las manos derechas de los 4 cocineros):** Trabajando todos al **62.7%**, **57.7%**, **51.7%** y **55.0%**.
* **Hilos Impares (`#1, #3, #5, #7` — las segundas bandejas *Hyper-Threading*):** Trabajando solo al **6.0%**, **6.6%**, **4.0%** y **5.3%**.

Si alguien no conoce cómo funciona el hardware por dentro y ve 4 barras altas y 4 barras vacías, piensa: *"¡Mi ordenador está roto o mal configurado! ¡Se está calentando porque solo usa la mitad de los núcleos y tiene los otros 4 apagados sin ayudar!"*.

**¡En realidad ocurre todo lo contrario! Tu Mac está funcionando con una inteligencia quirúrgica:**
1. Imagina que entran **4 pedidos** al restaurante y tienes **4 cocineros**.
2. ¿Qué sería más inteligente?:
   - **Opción Absurda:** Darle 2 pedidos al Cocinero 1 (usando su Hilo `#0` y su Hilo `#1`), 2 pedidos al Cocinero 2 (`#2` y `#3`), y dejar a los Cocineros 3 y 4 mirando al techo. Si hicieras eso, el Cocinero 1 estaría agobiado peleándose consigo mismo por usar su única sartén.
   - **Opción Inteligente (lo que hace el Kernel de tu Mac):** Darle **1 pedido a cada uno de los 4 cocineros reales** (usando los Hilos Pares `#0, #2, #4 y #6`). Así, cada cocinero tiene el **100% de su sartén y el 100% de su memoria Caché L1/L2 para él solo**, sin estorbarse con nadie.
3. **¿Cuándo usa macOS los hilos impares (`#1, #3, #5, #7`)?**
   - Únicamente cuando los **4 cocineros reales ya están ocupados al 100%** y entran un 5º, 6º, 7º y 8º pedido simultáneo.
   - Y ten en cuenta un dato físico: llenar los 4 hilos impares de *Hyper-Threading* **NO duplica la potencia de tu Mac (no te da un +100% más de velocidad)**; como comparten las mismas tripas del núcleo físico, los 4 hilos de *Hyper-Threading* solo aportan entre un **+15% y un +25% extra de rendimiento total**, a cambio de subir bastante la temperatura.

---

### 2.3. ¿Qué significan los otros números que hemos medido en tu Mac (`User`, `Kernel`, `Load Average`)?

Para que nunca más te suenen a chino cuando mires el estado de un servidor o de tu portátil:

1. **Tiempo `User` (~33%) vs Tiempo `Kernel / System` (~24%):**
   - **`User` (Espacio de Usuario):** Es el tiempo que tus cocineros pasan ejecutando **tus programas directos**: el código de tu navegador, tu editor, tus consultas de MySQL Workbench o tus scripts de Python/JavaScript.
   - **`Kernel / System` (Espacio del Sistema Operativo):** Es el tiempo que los cocineros pasan haciendo **"recados para el jefe de cocina (macOS)"**: abrir y cerrar archivos en el disco SSD, cifrar la memoria, enviar paquetes por el Wi-Fi, o cambiar un hilo por otro (*Context Switch*). Un ~20-30% de tiempo de Kernel significa que tu Mac está haciendo bastante trabajo de entrada/salida (disco y red) en segundo plano.
2. **`vm.loadavg: { 5.56, 5.10, 6.07 }` (La Cola del Supermercado):**
   - Estos tres números representan **cuántos clientes (hilos) de media había esperando o siendo atendidos en las cajas** durante el **último minuto (`5.56`)**, los **últimos 5 minutos (`5.10`)** y los **últimos 15 minutos (`6.07`)**.
   - Como tienes **4 núcleos físicos** (y hasta 8 bocas lógicas), un número alrededor de `4.0` significa que los 4 cocineros tienen trabajo continuo sin parar; un `5.56` significa que los 4 cocineros están a tope y hay `1.5` tareas haciendo un poquito de cola en las bandejas secundarias.

---

## 🔥 Parte 3: La Física del Calor — ¿Por Qué Hierve tu Mac aunque no estén los 8 Hilos al 100%?

Esta es una de las mayores paradojas de la informática moderna. Tú ves que el uso global del procesador ronda el 30% o el 50%, pero tocas la tira de aluminio encima del teclado y **quema**, y los ventiladores empiezan a bufar (tu sensor interno marca **`cpu_thermal_level = 73`**).

¿Por qué pasa esto? Por **tres leyes físicas y de diseño de tu procesador Intel**:

### 3.1. El culpable nº 1: El *Intel Turbo Boost* y la Ley Cuadrática del Voltaje ($P = C \cdot V^2 \cdot f$)

Tu procesador se vende como un **`Intel Core i7 a 2.30 GHz`**, pero tiene un arma secreta llamada **Turbo Boost 2.0 que llega hasta los 4.10 GHz** (¡casi el doble de velocidad!).

* **¿Cómo decide tu procesador a qué velocidad correr?**
  - Cuando los **4 núcleos** están trabajando suaves a la vez en tareas tranquilas, pueden ir a **2.30 GHz** gastando un voltaje bajito (por ejemplo, `0.85 Voltios`).
  - Pero en el instante en que **UN SOLO HILO** (por ejemplo, abres una web pesada en JavaScript, o el actualizador de una app se pone a comprimir un archivo en 1 hilo) pide la máxima velocidad posible, el procesador dice: *"¡Activar Turbo Boost a 4.10 GHz en el Núcleo #0!"*.
* **¿Qué pasa físicamente en el silicio para poder llegar a 4.10 GHz?**
  - Para que los millones de transistores conmuten a cuatro mil millones de veces por segundo (`4.1 GHz`) sin cometer errores, el procesador está obligado a **subir bruscamente el Voltaje ($V$)** (por ejemplo, de `0.85 V` a `1.25 V`).
  - Y según la ley física de disipación térmica en un procesador:
    $$\text{Potencia de Calor (Watios)} = \text{Capacidad} \times \mathbf{\text{Voltaje}^2} \times \text{Frecuencia}$$
  - Fíjate que el **Voltaje está elevado al cuadrado ($V^2$)** y además se multiplica por la **Frecuencia ($f$)**.
  - **Traducción sorprendente:** Subir un solo núcleo de `2.3 GHz` a `4.1 GHz` no multiplica su calor por `1.7`, **¡multiplica el calor de ese núcleo casi por 3.5 veces!**
  - Como todo ese calor se concentra en **unos pocos milímetros cuadrados de silicio** (el Núcleo Físico #0), se crea un **"punto caliente" (*Hotspot*)** instantáneo que dispara el termómetro interno a `73/100` aunque en el Monitor de Actividad parezca que el resto del procesador está tranquilo.

### 3.2. El culpable nº 2: Los Puertos USB-C del Lado Izquierdo vs Lado Derecho

Este es un secreto de hardware específico de tu modelo exacto (**MacBook Pro 13" de 4 puertos Thunderbolt**):
* Cuando enchufas el cargador (y encima conectas un monitor o disco externo) en los **dos puertos USB-C de la IZQUIERDA**, la corriente pasa por el chip controlador Thunderbolt izquierdo (`CD3217`), que está soldado en la placa base **justo al lado del procesador y de los sensores de temperatura de la palma izquierda**.
* Cuando ese chip controlador se calienta recibiendo los 61W del cargador y alimentando la batería, suma su calor al del procesador Intel.
* **💡 Truco de oro práctico:** Siempre que puedas, **enchufa el cable de carga USB-C en uno de los puertos de la DERECHA** y deja los de la izquierda para periféricos ligeros. Notarás cómo el lado izquierdo del teclado se mantiene varios grados más fresco y los ventiladores tardan mucho más en revolucionarse.

---

## 🚀 Parte 4: Poniéndolo Todo en Perspectiva — Cómo Usan tus 4 Núcleos (y 8 Hilos) Python, Java/Scala y JavaScript

Ahora vamos a conectar **todo lo que has aprendido hoy en clase sobre Promesas, Futuros, Mónadas y Máquinas Virtuales** con **el silicio real de tu MacBook Pro (`4 núcleos físicos / 8 hilos lógicos`)**.

Imagina que tú escribes un programa en tu Mac para procesar las temperaturas de **10.000 ciudades** y además hacer un cálculo matemático pesado (por ejemplo, entrenar un modelo de predicción climática). ¿Qué va a pasar **exactamente dentro de los núcleos `#0` al `#7` de tu Mac** según el lenguaje que elijas?

```mermaid
flowchart LR
    subgraph Programas["Tus Programas en el Mac"]
        JS["🟨 JavaScript (Node.js / V8)"]
        PY["🐍 Python (CPython VM)"]
        JV["☕ Java / Scala (JVM)"]
    end

    subgraph Silicio["Tu Intel Core i7-1068NG7 (4 Físicos / 8 Lógicos)"]
        C0["Núcleo Físico 1 (#0 y #1)"]
        C1["Núcleo Físico 2 (#2 y #3)"]
        C2["Núcleo Físico 3 (#4 y #5)"]
        C3["Núcleo Físico 4 (#6 y #7)"]
    end

    JS -->|"Usa SOLO 1 hilo (#0 a 4.1GHz Turbo)"| C0
    PY -->|"Con hilos normales: el candado GIL deja usar SOLO 1 núcleo a la vez"| C1
    JV -->|"Con Future / ThreadPool: reparte el trabajo en los 4 núcleos físicos y los 8 hilos a la vez"| C0 & C1 & C2 & C3
```

---

### 4.1. 🟨 Caso 1: Qué hace JavaScript (Node.js / V8 / Navegador) en tu Mac

Como vimos en el manual de asincronía, **JavaScript trabaja en un único hilo de ejecución (*Single-Threaded*)**.

1. **Si ejecutas un bucle pesado en JavaScript (`node calculo_clima.js`):**
   - La Máquina Virtual **V8** pide **1 solo hilo** al sistema operativo.
   - macOS se lo asigna a tu **Núcleo Físico 1 (`CPU #0`)**.
   - **¿Qué pasa en tu Mac?**
     * La barra de la **`CPU #0` se clava al 100%** y tu procesador Intel activa el **Turbo Boost a 4.10 GHz**, calentando ese núcleo al máximo y encendiendo el ventilador.
     * Mientras tanto, **tus otros 3 núcleos físicos (`#2, #4, #6`) y los 4 hilos Hyper-Threading se quedan al 0% mirando cómo suda el Núcleo #0**, porque JavaScript por sí solo es incapaz de repartir un bucle normal entre varios núcleos.
2. **Si en cambio lanzas 1.000 llamadas a la API del clima con `Promise.all` y `async/await` en JavaScript:**
   - Aquí brilla el **"ilusionismo artesanal" del *Event Loop***: tu único hilo en la **`CPU #0`** apenas gasta un **2% de CPU**. Dispara las 1.000 peticiones de red en pocos milisegundos, se las encarga al Kernel de macOS (`kqueue`), y se queda descansando fresquito hasta que llegan las respuestas.
3. **¿Cómo obligarías a JavaScript a usar los 4 núcleos físicos de tu Mac para un cálculo pesado?**
   - Tendrías que crear manualmente **4 `Web Workers`** (en el navegador) o levantar un clúster de **4 procesos con `worker_threads` / `PM2`** en Node.js (uno por cada uno de tus 4 núcleos físicos).

---

### 4.2. 🐍 Caso 2: Qué hace Python (`CPython VM`) en tu Mac

Python es el caso más curioso de todos cuando lo ejecutas en tu `Intel Core i7` de 4 núcleos y 8 hilos:

1. **La trampa de los Hilos en Python (`threading.Thread`) por culpa del GIL:**
   - Supón que dices: *"¡Tengo 8 hilos lógicos en mi Mac! Voy a crear 8 hilos con `threading.Thread` en Python para calcular el clima 8 veces más rápido"*.
   - **¡Chasco!** Como la Máquina Virtual de Python (`CPython`) tiene el **GIL (*Global Interpreter Lock*, el candado único)**, aunque macOS intente repartir tus 8 hilos de Python entre los núcleos `#0` al `#7`, **7 de ellos estarán bloqueados esperando la llave del candado** y solo **1 núcleo** podrá ejecutar Python en cada microsegundo.
   - Es más: como los 8 hilos se van pasando la llave del candado mil veces por segundo de un núcleo a otro, tu Mac gastará energía extra haciendo cambios de contexto y **tardará incluso un poco más que usando 1 solo hilo**.
2. **Cuándo SÍ funciona de maravilla un solo hilo en Python (`asyncio`):**
   - Si tu programa en Python solo espera a la red (pedir el clima de 500 ciudades con `await asyncio.gather(...)`) o espera a que **MySQL** le devuelva una consulta, `asyncio` hace exactamente el mismo truco artesanal que JavaScript en **1 solo núcleo (`CPU #0`)** sin calentar el Mac.
3. **Cómo desatar el poder real de los 4 núcleos / 8 hilos de tu Mac en Python:**
   - **Vía A (`multiprocessing` / `ProcessPoolExecutor`):** En vez de crear 8 hilos dentro de una misma Python VM, creas **4 u 8 procesos independientes de Python** (`ProcessPoolExecutor(max_workers=4)`). Así macOS coloca **una Python VM distinta (con su propio GIL) en cada uno de tus 4 núcleos físicos (`#0, #2, #4, #6`)** y ahora sí: ¡tu Mac multiplica la velocidad por 4!
   - **Vía B (Librerías científicas en C como `NumPy`, `Pandas`, `Scikit-Learn` o `PyTorch`):** Cuando en tus prácticas de Machine Learning haces una multiplicación de matrices con `NumPy` o entrenas un modelo con `Scikit-Learn`, esa librería **sale de la máquina virtual de Python, suelta el candado GIL y ejecuta código en C/Fortran multihilo (OpenBLAS / Apple Accelerate)** que pone inmediatamente tus **8 hilos lógicos al 100%** en paralelo real.

---

### 4.3. ☕ Caso 3: Qué hacen Java y Scala (`JVM`) en tu Mac

Aquí es donde ves por qué en el manual anterior estudiamos los **`Future` y `ExecutionContext` de Scala** y los **`CompletableFuture` de Java**:

1. **Cuando arrancas un programa en Scala o Java en tu Mac:**
   - La **JVM (*Java Virtual Machine*)** pregunta inmediatamente al Kernel de tu Mac: *"¿Cuántos procesadores lógicos tiene este `Intel Core i7-1068NG7`?"* (`Runtime.getRuntime().availableProcessors()`).
   - Tu Mac le responde: **`8`**.
   - Automáticamente, el `ExecutionContext.global` de Scala (o el `ForkJoinPool.commonPool()` de Java) crea una cuadrilla de **8 hilos reales del Sistema Operativo** listos para trabajar.
2. **Cuando lanzas múltiples `Future` en paralelo (`Future.sequence` o `.zip`):**
   - A diferencia de JavaScript (atrapado en 1 hilo) y de los hilos normales de Python (atrapados por el GIL), **la JVM NO tiene ningún candado global**.
   - Si lanzas 8 tareas de cálculo o procesamiento de datos envueltas en `Future`, **la JVM ocupa simultáneamente tus 4 núcleos físicos (`#0, #2, #4, #6`) y tus 4 ranuras Hyper-Threading (`#1, #3, #5, #7`)**.
   - **¿Qué hace tu procesador Intel en ese momento?**
     * Como detecta que **todos los núcleos están trabajando a la vez**, en lugar de poner 1 solo núcleo a `4.10 GHz` con voltaje altísimo, regula los **4 núcleos a una frecuencia equilibrada all-core (~3.2 - 3.6 GHz)** respetando el límite de **28 Watios**, terminando el trabajo en **una cuarta parte del tiempo** y aprovechando hasta el último milímetro de silicio de tu ordenador.

---

## 🎯 Resumen Final en una Tabla: Tu Mac (`i7-1068NG7`) frente a tus Lenguajes

| Qué haces en tu Mac | Qué núcleos de tu `i7` se usan | Temperatura / Turbo Boost | Cómo optimizarlo en tu equipo |
| :--- | :--- | :--- | :--- |
| **Código normal en JavaScript (Node.js / Web)** | Solo **1 hilo** (`CPU #0`), los otros 7 miran. | Si el código calcula mucho, dispara el **Turbo a 4.1 GHz** y calienta un punto fijo. | Usa siempre `async/await` y `Promise.all` para I/O; evita bucles pesados bloqueantes en el hilo principal. |
| **Hilos normales en Python (`threading`)** | Se turnan de 1 en 1 por culpa del **GIL** (rendimiento de **1 solo núcleo**). | Calor medio + gasto inútil cambiando de núcleo el candado GIL. | Usa `asyncio` para red/APIs, y **`multiprocessing` (`max_workers=4`)** o `NumPy/Pandas` cuando quieras exprimir los 4 núcleos físicos. |
| **Futuros en Scala / Java (`JVM`) o Goroutines en Go** | **Los 4 núcleos físicos (`#0,#2,#4,#6`) + los 4 Hyper-Threads (`#1,#3,#5,#7`) a la vez.** | Reparto térmico uniforme en todo el chip; máxima eficiencia trabajo/vatio. | Usa estructuras **inmutables y mónadas (`Future`, `map`, `flatMap`)** para que los 8 hilos corran a máxima velocidad sin pisarse la memoria (*Race Conditions*). |
| **Uso diario con cargador y varias apps abiertas** | Reparto equilibrado en los **4 núcleos físicos (~55%)** dejando los 4 HT en reserva (~5%). | Nivel térmico ~73/100 si hay demonios de fondo o carga por la izquierda. | **Enchufa el cargador en la derecha**, vigila demonios como `CometUpdater` y mantén el Mac enchufado en escritorio para no sumar ciclos a la batería. |
