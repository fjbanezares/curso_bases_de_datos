# 🧬 Manual Maestro de Bajo Nivel: Futuros, Promesas, Mónadas y la Arquitectura de Concurrencia en las Máquinas Virtuales (JVM, V8, Python VM, Ruby, Go y C)

> **Basado en la colección de 15 láminas técnicas de `futuros_y_promesas_bajo_nivel`**  
> *Hilo conductor:* El caso real de la **API Meteorológica (`ciudad` $\rightarrow$ `coordenadas` $\rightarrow$ `temperatura` $\rightarrow$ `alerta`)** diseccionado desde **Scala (`Future`, `Promise`, `map`, `flatMap`, `for...yield`, Mónadas e `IO`)** en espejo constante con **JavaScript (`Promise`, `async/await`)** y **Python (`Coroutine`, `Task`, `Future`)**, hasta bajar al **silicio del procesador (CPU, núcleos, hilos del Kernel y Máquinas Virtuales)**.

---

## 🧭 Prólogo: Del "Restaurante" a la Sala de Máquinas del Procesador

En el manual anterior comprendimos la metáfora del restaurante: qué es una API, por qué no debemos congelar la pantalla del usuario y cómo el *Event Loop* de JavaScript actúa como un camarero coordinador.

Pero cuando queremos pasar de "saber usar `async/await`" a **comprender de verdad la ingeniería de software a bajo nivel**, surgen preguntas mucho más profundas:
1. **¿Son lo mismo un `Future`, una `Promise` y un `Callback`?** (Spoiler: En JavaScript se mezclaron en un solo objeto, pero en lenguajes como **Scala** están quirúrgicamente separados y entender por qué te abre la mente).
2. **¿Qué es realmente una "Mónada" (*Monad*) y por qué su nombre intimida tanto si todos la usamos a diario en JavaScript, Python y Scala?**
3. **¿Cómo narices se ejecuta esto en el hardware real?** Cuando dices "lanzo una promesa" o "creo un futuro", ¿quién hace el trabajo?
   - Veremos por qué **JavaScript (V8 / Node.js)** vive en **un único hilo** y utiliza un **"truco de ilusionismo artesanal"** para darte **concurrencia sin paralelismo**.
   - Veremos cómo otras arquitecturas como la **JVM (Java / Scala)** o **Go** sí pueden repartir tu código en **hilos reales del Sistema Operativo corriendo físicamente a la vez en distintos núcleos (*cores*) de tu CPU**.
   - Compararemos las tripas de todas las grandes Máquinas Virtuales y Runtimes: **JVM (Java/Scala), V8/Node.js (JavaScript), CPython VM (Python), CRuby/YARV (Ruby), Go Runtime y C nativo**.
4. **¿Por qué programar con concurrencia es infinitamente más difícil que programar en secuencial?** Analizaremos los monstruos que despiertan cuando varias tareas avanzan a la vez (*Race Conditions*, *Interleaving Bugs*, *Deadlocks* y *Tareas Zombi*) con ejemplos reales en múltiples lenguajes.

---

## 📑 Índice de Contenidos

1. [Acto 1: Separando las Piezas — `Future`, `Promise`, `Callback` y `flatMap` (Láminas 1, 2 y 3)](#acto-1-separando-las-piezas--future-promise-callback-y-flatmap-láminas-1-2-y-3)
   - [1.1. Las 4 piezas que no son sinónimos (Lámina 1)](#11-las-4-piezas-que-no-son-sinónimos-lámina-1)
   - [1.2. Scala: `Promise` (el Chef que escribe) vs `Future` (el Comensal que lee) (Lámina 2)](#12-scala-promise-el-chef-que-escribe-vs-future-el-comensal-que-lee-lámina-2)
   - [1.3. Un Callback es solo una función, NO es un Futuro ni implica asincronía (Lámina 3)](#13-un-callback-es-solo-una-función-no-es-un-futuro-ni-implica-asincronía-lámina-3)
2. [Acto 2: El Arte de Transformar y Encadenar — `map`, `flatMap` y `for...yield` (Láminas 4, 5 y 6)](#acto-2-el-arte-de-transformar-y-encadenar--map-flatmap-y-foryield-láminas-4-5-y-6)
   - [2.1. `map`: Transformar el valor dentro del sobre sin abrir otro sobre (Lámina 4)](#21-map-transformar-el-valor-dentro-del-sobre-sin-abrir-otro-sobre-lámina-4)
   - [2.2. `flatMap`: El problema de los "sobres dentro de sobres" `Future[Future[B]]` (Láminas 5a y 5b)](#22-flatmap-el-problema-de-los-sobres-dentro-de-sobres-futurefutureb-láminas-5a-y-5b)
   - [2.3. `for...yield` en Scala vs `async/await` en JS y Python: La misma cadena más legible (Lámina 6)](#23-foryield-en-scala-vs-asyncawait-en-js-y-python-la-misma-cadena-más-legible-lámina-6)
3. [Acto 3: Desmitificando las Mónadas — Sin Miedo a la Palabra Maldita (Láminas 7 y 8)](#acto-3-desmitificando-las-mónadas--sin-miedo-a-la-palabra-maldita-láminas-7-y-8)
   - [3.1. ¿Qué es una Mónada explicada para mortales? Contexto (`M[A]`), `pure` y `flatMap` (Lámina 7)](#31-qué-es-una-mónada-explicada-para-mortales-contexto-ma-pure-y-flatmap-lámina-7)
   - [3.2. Las 3 Leyes de las Mónadas demostradas con la API del Clima](#32-las-3-leyes-de-las-mónadas-demostradas-con-la-api-del-clima)
   - [3.3. ¡Bombazo Conceptual! `Future` ya está cocinando vs `Cats Effect IO` que solo escribe la receta (Lámina 8)](#33-bombazo-conceptual-future-ya-está-cocinando-vs-cats-effect-io-que-solo-escribe-la-receta-lámina-8)
4. [Acto 4: Cómo se Traduce Todo esto a JavaScript y Python (Láminas 9, 10, 11 y 12)](#acto-4-cómo-se-traduce-todo-esto-a-javascript-y-python-láminas-9-10-11-y-12)
   - [4.1. JavaScript: Cómo `Promise` fusionó todo y por qué `.then()` es un camaleón (`map` + `flatMap`) (Lámina 9)](#41-javascript-cómo-promise-fusionó-todo-y-por-qué-then-es-un-camaleón-map--flatmap-lámina-9)
   - [4.2. Python al microscopio: Las 4 piezas (`Coroutine`, `Task`, `asyncio.Future` y `concurrent.futures.Future`) (Láminas 10 y 12b)](#42-python-al-microscopio-las-4-piezas-coroutine-task-asynciofuture-y-concurrentfuturesfuture-láminas-10-y-12b)
   - [4.3. ¡Cuidado! Encadenar (`flatMap` / `await`) NO es ejecutar en paralelo (Láminas 11a y 11b)](#43-cuidado-encadenar-flatmap--await-no-es-ejecutar-en-paralelo-láminas-11a-y-11b)
   - [4.4. El Mapa Completo: Recuperación de Errores y Cancelación en Scala, JS y Python (Lámina 12a)](#44-el-mapa-completo-recuperación-de-errores-y-cancelación-en-scala-js-y-python-lámina-12a)
5. [Acto 5: La Sala de Máquinas — Cómo Gestionan la Concurrencia las Máquinas Virtuales (JVM, V8, Python VM, Ruby VM, Go y C)](#acto-5-la-sala-de-máquinas--cómo-gestionan-la-concurrencia-las-máquinas-virtuales-jvm-v8-python-vm-ruby-vm-go-y-c)
   - [5.1. El Hardware primero: Núcleos físicos (Cores), Hilos del Kernel (OS Threads) y Cambios de Contexto](#51-el-hardware-primero-núcleos-físicos-cores-hilos-del-kernel-os-threads-y-cambios-de-contexto)
   - [5.2. La Gran Ilusión Artesanal de JavaScript (V8 / Node.js): Un solo hilo fingiendo hacer mil cosas a la vez](#52-la-gran-ilusión-artesanal-de-javascript-v8--nodejs-un-solo-hilo-fingiendo-hacer-mil-cosas-a-la-vez)
   - [5.3. La Potencia Industrial de la JVM (Java y Scala): Hilos Reales Multinúcleo, Thread Pools e Hilos Virtuales](#53-la-potencia-industrial-de-la-jvm-java-y-scala-hilos-reales-multinúcleo-thread-pools-e-hilos-virtuales)
   - [5.4. Python VM (CPython) y Ruby VM (CRuby / YARV): El Candado Gigante (GIL / GVL), Procesos, Fibers y Ractors](#54-python-vm-cpython-y-ruby-vm-cruby--yarv-el-candado-gigante-gil--gvl-procesos-fibers-y-ractors)
   - [5.5. Go Runtime (Modelo GMP) y C Nativo (Kernel Pthreads & `epoll`/`kqueue`): Maquinaria sin VM pesada](#55-go-runtime-modelo-gmp-y-c-nativo-kernel-pthreads--epollkqueue-maquinaria-sin-vm-pesada)
   - [5.6. Tabla Maestra de Arquitecturas de Máquinas Virtuales y Runtimes](#56-tabla-maestra-de-arquitecturas-de-máquinas-virtuales-y-runtimes)
6. [Acto 6: Por qué Programar con Concurrencia es Infinitamente Más Complejo (El Lado Oscuro y Cómo Sobrevivir)](#acto-6-por-qué-programar-con-concurrencia-es-infinitamente-más-complejo-el-lado-oscuro-y-cómo-sobrevivir)
   - [6.1. Pesadilla 1: Condición de Carrera Real en Hardware Multinúcleo (Java / Scala / Go / C)](#61-pesadilla-1-condición-de-carrera-real-en-hardware-multinúcleo-java--scala--go--c)
   - [6.2. Pesadilla 2: ¡El Bug Fantasma en un Solo Hilo! Condición de Carrera Lógica en JavaScript y Python por culpa de `await`](#62-pesadilla-2-el-bug-fantasma-en-un-solo-hilo-condición-de-carrera-lógica-en-javascript-y-python-por-culpa-de-await)
   - [6.3. Pesadilla 3: El Abrazo Mortal (*Deadlock*) y las Tareas Zombi](#63-pesadilla-3-el-abrazo-mortal-deadlock-y-las-tareas-zombi)
   - [6.4. ¿Por qué las Mónadas y la Inmutabilidad de Scala nos salvan la vida frente al caos concurrente?](#64-por-qué-las-mónadas-y-la-inmutabilidad-de-scala-nos-salvan-la-vida-frente-al-caos-concurrente)

---

## Acto 1: Separando las Piezas — `Future`, `Promise`, `Callback` y `flatMap` (Láminas 1, 2 y 3)

Uno de los mayores problemas cuando aprendemos asincronía en JavaScript es que el lenguaje usa una única palabra (`Promise`) para mezclarlo todo. En cambio, **Scala** separa los conceptos con bisturí quirúrgico. Entender cómo lo divide Scala hará que entiendas JavaScript y Python diez veces mejor.

### 1.1. Las 4 piezas que no son sinónimos (Lámina 1)

<p align="center">
  <img src="1. Future, Promise y flatMap en acción-1.png" alt="1. Future, Promise y flatMap en acción" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Imagina que en nuestro proyecto meteorológico pedimos a una estación remota la **temperatura de `"Murcia"`**. En esta operación intervienen **cuatro conceptos distintos** que jamás debemos confundir:

1. **`Future[A]` (El Ticket de lectura del Comensal):** Representa un **resultado de solo lectura** (por ejemplo, `Future[Double]` con los `22.5` grados de Murcia) que todavía no está listo, pero que llegará en algún momento. Quien tiene el `Future` **solo puede mirar y esperar**, no puede rellenar el dato.
2. **`Promise[A]` (La Pantalla táctil del Chef en cocina):** Es el **control de escritura única**. Permite al productor (la estación meteorológica o el hilo que descarga de la red) decir: *"¡Ya tengo el dato! Completo la promesa con `22.5 °C`"*.
3. **`Callback` (El Timbre de aviso):** Es simplemente **una función normal y corriente** (`temp => println(s"Hace $temp °C")`) que dejamos registrada para que alguien la ejecute cuando suene la campana.
4. **`flatMap` (El Conector de estaciones):** Es el pegamento que nos permite decir: *"Cuando llegue el `Future` con las coordenadas de Murcia, pásale esas coordenadas a esta otra función que devuelve un segundo `Future` con la temperatura, y fúndelos en un único flujo"*.

---

### 1.2. Scala: `Promise` (el Chef que escribe) vs `Future` (el Comensal que lee) (Lámina 2)

<p align="center">
  <img src="2. Scala_ Promise y Future, dos perspectivas-4.png" alt="2. Scala: Promise y Future, dos perspectivas" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Observa la **Lámina 2**. ¿Por qué Scala separa `Promise[A]` y `Future[A]` en dos objetos distintos mientras que JavaScript solo tiene `Promise`?

Por un principio sagrado de ingeniería de software: **separar quién produce el dato de quién lo consume (Seguridad por Capacidades)**.
* Si tú eres la función `obtenerTemperatura("Murcia")`, tú creas un `Promise[Double]` dentro de tu cocina privada.
* Al cliente que te llamó **NO le entregas el `Promise`** (¡porque si le dieras el `Promise`, un programador despistado en el frontend podría llamar a `p.success(999.0)` y falsificar la temperatura para todos los demás observadores!).
* Al cliente le entregas únicamente **`p.future` (`Future[Double]`)**, que es la **cara de solo lectura**.

#### Propiedades críticas del `Promise` y `Future` en Scala (Lámina 2):
1. **Crear un `Promise[A]()` NO inicia ningún trabajo ni crea ningún hilo:** Es solo crear una pizarra vacía en estado `Pendiente...`.
2. **Transición única e inmutable (*Write-Once*):** Un `Promise` nace en estado **Pendiente** y solo puede cambiar de estado **una única vez en toda su vida**:
   - O pasa a **`Éxito(valor)`** mediante `p.success(22.5)`.
   - O pasa a **`Fallo(excepción)`** mediante `p.failure(new Exception(" Caída de red"))`.
   - Si intentas llamar a `p.success(...)` una segunda vez, Scala lanza una excepción (`IllegalStateException: Promise already completed`), o si usas `p.trySuccess(...)` devuelve `false` educadamente ignorando el segundo intento.
3. **Un resultado, múltiples observadores:** Una vez que el Chef escribe `22.5 °C` en la pizarra, pueden mirar esa pizarra 1, 10 o 1.000 comensales (`Future` observers). Todos verán exactamente el mismo `22.5 °C`.

#### 💻 Ejemplo Comparativo: El Chef (`Promise`) y el Comensal (`Future`) con la API del Clima

Veamos cómo se escribe exactamente esta separación Productor/Consumidor en **Scala**, **JavaScript** y **Python**:

```scala
// ============================================================================
// 1. SCALA: Separación total entre Promise (Escritura/Chef) y Future (Lectura/Comensal)
// ============================================================================
import scala.concurrent.{Future, Promise}
import scala.concurrent.ExecutionContext.Implicits.global
import scala.util.{Success, Failure}

def pedirTemperaturaAlSatelite(ciudad: String): Future[Double] = {
  // 1. El Chef crea la pizarra vacía (Promise). ¡Esto NO lanza ningún hilo todavía!
  val p = Promise[Double]()

  // 2. Simulamos que el satélite tarda en responder en otro hilo
  Future {
    Thread.sleep(200) // Latencia de red simulada
    if (ciudad == "Murcia") {
      p.success(22.5) // <-- El Chef escribe el éxito en el Promise
    } else {
      p.failure(new RuntimeException(s"Ciudad $ciudad sin sensor")) // <-- O escribe el fallo
    }
  }

  // 3. Al comensal le devolvemos SOLO el Future (solo lectura, no puede trucarlo)
  p.future
}

// El comensal observa el Future:
val futuroTemp: Future[Double] = pedirTemperaturaAlSatelite("Murcia")
futuroTemp.onComplete {
  case Success(temp)  => println(s"[Scala] Temperatura recibida: $temp °C")
  case Failure(error) => println(s"[Scala] Error: ${error.getMessage}")
}
```

```javascript
// ============================================================================
// 2. JAVASCRIPT: El constructor new Promise() encierra el control del Chef
//    dentro del callback ejecutor (resolve, reject) y devuelve el objeto Promise.
// ============================================================================
function pedirTemperaturaAlSatelite(ciudad) {
  // En JS, "resolve" y "reject" hacen el papel del Promise[A] de Scala (el Chef),
  // y el objeto devuelto por "new Promise" hace el papel del Future[A] (el Comensal).
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (ciudad === "Murcia") {
        resolve(22.5); // Completa con éxito (una sola vez; llamadas posteriores se ignoran)
      } else {
        reject(new Error(`Ciudad ${ciudad} sin sensor`));
      }
    }, 200);
  });
}

// El comensal observa:
const promesaTemp = pedirTemperaturaAlSatelite("Murcia");
promesaTemp
  .then((temp) => console.log(`[JS] Temperatura recibida: ${temp} °C`))
  .catch((err) => console.error(`[JS] Error: ${err.message}`));
```

```python
# ============================================================================
# 3. PYTHON (asyncio): asyncio.Future tiene AMBOS poderes (leer y escribir)
# ============================================================================
import asyncio

async def main():
    loop = asyncio.get_running_loop()
    # En Python estándar no hay un tipo Promise separado:
    # asyncio.Future permite tanto esperar (await) como completar (set_result)
    futuro_temp = loop.create_future()

    def respuesta_del_satelite():
        # El Chef completa el futuro directamente:
        futuro_temp.set_result(22.5)

    # Simulamos que a los 0.2 segundos el satélite responde en el Event Loop
    loop.call_later(0.2, respuesta_del_satelite)

    # El Comensal espera el resultado:
    temp = await futuro_temp
    print(f"[Python] Temperatura recibida: {temp} °C")

# asyncio.run(main())
```

---

### 1.3. Un Callback es solo una función, NO es un Futuro ni implica asincronía (Lámina 3)

<p align="center">
  <img src="3. Un callback es función, no futuro-3.png" alt="3. Un callback es función, no futuro" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Mucha gente escucha la palabra *Callback* y piensa automáticamente: *"¡Ah, asincronía antigua!"*. **¡Falso!** La **Lámina 3** desmonta este mito con una claridad meridiana:

* **¿Qué es un Callback?** Es literalmente **cualquier función que le pasas como argumento a otra función** para que esa otra función la invoque cuando le parezca oportuno.
  - **Callback 100% Síncrono (Escena 1 de la lámina):** Cuando tienes una lista de temperaturas en Celsius `[10, 20, 30]` y haces:
    - En Scala: `List(10, 20, 30).map(c => c * 1.8 + 32)`
    - En JS: `[10, 20, 30].map(c => c * 1.8 + 32)`
    La función `c => c * 1.8 + 32` **es un callback**, y se ejecuta **en el acto, síncronamente y en el mismo hilo**, sin esperar a nada ni usar red.
  - **Callback Diferido / Asíncrono (Escena 2 de la lámina):** Cuando registras una función en `futuroTemp.onComplete(...)` (Scala), `promesaTemp.then(...)` (JS) o `futuro.add_done_callback(...)` (Python). Ahí el callback se guarda en una lista de espera y se invoca más tarde cuando el futuro termina.

#### ¿Por qué un `Future` es infinitamente superior a un `Callback` suelto?
Fíjate en lo que devuelve `f.onComplete { ... }` en Scala: **devuelve `Unit` (vacío / nada)**.
* Si trabajas solo con callbacks puros al estilo antiguo, cuando registras un callback no obtienes ningún objeto en tus manos que represente el nuevo resultado transformado. Por eso acabas metiendo un callback dentro de otro callback (*Callback Hell*).
* En cambio, un **`Future` (o `Promise` en JS) es un objeto de primera clase (una "caja" observable y componible)**: puedes guardarlo en una variable, pasarlo a otra función, combinarlo con otros futuros y aplicarle transformaciones matemáticas (`map` y `flatMap`).
* **Detalle vital de bajo nivel en Scala (Lámina 3):** En Scala, cuando un `Future` se completa y tiene 3 callbacks registrados con `onComplete`, esos callbacks los ejecuta un **`ExecutionContext`** (un pool de hilos), ¡y **su orden de ejecución entre observadores NO está garantizado** (incluso pueden correr en paralelo en distintos núcleos de la CPU)! En cambio, en JavaScript (un solo hilo), los callbacks registrados con `.then()` sobre una misma promesa se encolan en la *Microtask Queue* y se ejecutan estrictamente en el orden FIFO en que fueron registrados.

---

## Acto 2: El Arte de Transformar y Encadenar — `map`, `flatMap` y `for...yield` (Láminas 4, 5 y 6)

Supongamos que nuestra aplicación del clima necesita hacer un viaje de **tres pasos encadenados**:
1. **Paso 1 (`obtenerCoordenadas`):** Pasamos el nombre de la ciudad (`"Murcia"`) a una API de geocodificación y nos devuelve en el futuro sus coordenadas (`LatLon(37.98, -1.13)`).
2. **Paso 2 (`obtenerTemperatura`):** Con esas coordenadas, llamamos a la API del satélite meteorológico y nos devuelve en el futuro la temperatura en Celsius (`22.5`).
3. **Paso 3 (`formatearMensaje`):** Con ese número `22.5`, construimos en memoria (sin llamar a ninguna API externa) el texto `"En Murcia hace 22.5 °C (72.5 °F)"`.

Fíjate bien en la diferencia entre el **Paso 3** y el **Paso 2**:
* El **Paso 3** recibe un `Double` normal (`22.5`) y devuelve un `String` normal **al instante (síncrono)**. Para esto sirve **`map`**.
* El **Paso 2** recibe unas `Coordenadas` normales, pero necesita ir a otra API por red, así que **devuelve otro `Future[Double]` (asíncrono)**. Para esto sirve **`flatMap`**.

Veámoslo lámina por lámina.

---

### 2.1. `map`: Transformar el valor dentro del sobre sin abrir otro sobre (Lámina 4)

<p align="center">
  <img src="4. Map_ transformar valores en Future-2.png" alt="4. map: transformar el valor" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Observa la **Lámina 4**. Tenemos un sobre cerrado (`Future[Double]`) que dentro traerá la temperatura en grados Celsius (`22.5`). Queremos convertirla a Fahrenheit o a un texto bonito, usando una función normal y síncrona: `c => c * 1.8 + 32`.

```text
Firma matemática de map sobre Future[A]:
map: (A => B) => Future[B]
```

* **¿Qué hace `map`?** No bloquea tu hilo esperando a que llegue el sobre. En su lugar, le pega una nota adhesiva al sobre diciendo: *"En cuanto llegue el valor `A` (`22.5`), aplícale la receta `A => B` y mete el resultado en un nuevo sobre `Future[B]` (`72.5`)"*.
* **¿Qué pasa si el sobre original venía con un error (por ejemplo, se cortó el Wi-Fi)?** Como muestra la esquina inferior derecha de la lámina, **la función de transformación ni siquiera llega a ejecutarse**, y el nuevo `Future[B]` hereda automáticamente el fallo original.
* **Regla de oro:** **`map` devuelve siempre otro `Future`, NUNCA "saca" el valor al mundo exterior síncrono.** Una vez que entras en el mundo asíncrono (dentro del sobre `Future`), las transformaciones siguen viviendo dentro de un `Future`.

---

### 2.2. `flatMap`: El problema de los "sobres dentro de sobres" `Future[Future[B]]` (Láminas 5a y 5b)

<p align="center">
  <img src="5. flatMap_ conecta futuros en un solo nivel-6.png" alt="5a. flatMap conecta futuros en un solo nivel" width="48%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15); margin-right: 1%;" />
  <img src="5. Resumen de map y flatMap-13.png" alt="5b. Resumen de map y flatMap" width="48%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Ahora viene el momento "¡Ajá!" más importante de toda la programación funcional y asíncrona (observa las **Láminas 5a y 5b**).

Imagina que tenemos nuestras dos funciones que llaman a internet (ambas devuelven un `Future`):
1. `obtenerCoordenadas(ciudad: String): Future[Coordenadas]`
2. `obtenerTemperatura(coords: Coordenadas): Future[Double]`

¿Qué pasa si intentamos encadenarlas usando **`map`**?
```scala
// ¡ERROR DE PRINCIPIANTE CON MAP!
val resultadoAnidado: Future[Future[Double]] =
  obtenerCoordenadas("Murcia").map(coords => obtenerTemperatura(coords))
```
¡Mira el tipo que nos ha quedado!: **`Future[Future[Double]]`**.
¿Por qué? Porque `map` siempre envuelve en un sobre `Future` lo que sea que devuelva tu función. Y como `obtenerTemperatura(coords)` **ya devolvía un sobre `Future[Double]`**, ¡acabamos con **un sobre metido dentro de otro sobre**! Si encadenáramos 4 llamadas a APIs con `map`, tendríamos `Future[Future[Future[Future[Datos]]]]` (una muñeca rusa imposible de manejar).

Para evitar los sobres anidados existe **`flatMap`** (*mapear y aplanar* = `map(f).flatten`):

```text
Firma matemática de flatMap sobre Future[A]:
flatMap: (A => Future[B]) => Future[B]
```

```scala
// ¡SOLUCIÓN ELEGANTE CON FLATMAP!
val resultadoPlano: Future[Double] =
  obtenerCoordenadas("Murcia").flatMap(coords => obtenerTemperatura(coords))
```
`flatMap` espera a que se abra el primer sobre (`coords`), ejecuta la segunda operación asíncrona (`obtenerTemperatura(coords)`) y **funde ambos sobres en un único ticket plano `Future[Double]`**.

---

### 2.3. `for...yield` en Scala vs `async/await` en JS y Python: La misma cadena más legible (Lámina 6)

<p align="center">
  <img src="6. for…yield_ la misma cadena, más legible-8.png" alt="6. for...yield: la misma cadena, más legible" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Cuando encadenas 3 o 4 pasos con `flatMap` y al final un `map`, el código empieza a llenarse de paréntesis y flechas `=>`.
Por eso Scala inventó la estructura **`for ... yield`** (*for-comprehension*), que ves en la **Lámina 6**.

¡Aquí está el secreto mejor guardado!:
* En **Scala**, escribir un bloque `for { a <- f1; b <- f2(a) } yield transformar(a, b)` **es exactamente el equivalente a escribir `async / await` en JavaScript o Python**.
* De hecho, el compilador de Scala traduce (*desugars*) automáticamente tu `for ... yield` en llamadas a **`flatMap`** (para todas las flechas `<-` excepto la última) y una llamada final a **`map`** (para el `yield` acompañado de la última flecha `<-`).
* Y tal como advierte el robot en la parte inferior de la Lámina 6: **`for...yield` NO crea hilos mágicamente**. Solo escribe `flatMap` y `map` por ti de forma bonita y vertical.

#### 💻 Código Comparativo de las 3 Estaciones del Clima (`Scala` vs `JavaScript` vs `Python`)

Mira cómo el mismo problema de las 3 estaciones (1. `obtenerCoordenadas`, 2. `obtenerTemperatura`, 3. `crearResumen`) es **idéntico en estructura mental** en los tres lenguajes:

```scala
// ============================================================================
// 1. SCALA: De la cadena explícita (flatMap + map) al azúcar sintáctico (for...yield)
// ============================================================================
case class Coordenadas(lat: Double, lon: Double)

def obtenerCoordenadas(ciudad: String): Future[Coordenadas] =
  Future.successful(Coordenadas(37.98, -1.13))

def obtenerTemperatura(coords: Coordenadas): Future[Double] =
  Future.successful(22.5)

def crearResumen(ciudad: String, coords: Coordenadas, temp: Double): String =
  s"En $ciudad (${coords.lat}, ${coords.lon}) hace $temp °C"

// FORMA A: Explícita con flatMap (para pasos asíncronos) y map (para el paso final síncrono)
val resumenExplicito: Future[String] =
  obtenerCoordenadas("Murcia").flatMap { coords =>
    obtenerTemperatura(coords).map { temp =>
      crearResumen("Murcia", coords, temp)
    }
  }

// FORMA B: Con for...yield (El compilador de Scala lo traduce EXACTAMENTE a la Forma A)
val resumenLegible: Future[String] = for {
  coords <- obtenerCoordenadas("Murcia") // <-- Traducido a .flatMap
  temp   <- obtenerTemperatura(coords)   // <-- Traducido a .map
} yield crearResumen("Murcia", coords, temp)
```

```javascript
// ============================================================================
// 2. JAVASCRIPT: De la cadena .then() al azúcar sintáctico (async / await)
// ============================================================================
const obtenerCoordenadas = (ciudad) => Promise.resolve({ lat: 37.98, lon: -1.13 });
const obtenerTemperatura = (coords) => Promise.resolve(22.5);
const crearResumen = (ciudad, coords, temp) =>
  `En ${ciudad} (${coords.lat}, ${coords.lon}) hace ${temp} °C`;

// FORMA A: Explícita encadenando .then()
const resumenPromesa = obtenerCoordenadas("Murcia").then((coords) =>
  obtenerTemperatura(coords).then((temp) =>
    crearResumen("Murcia", coords, temp)
  )
);

// FORMA B: Con async / await (Misma lectura vertical que el for...yield de Scala)
async function obtenerResumenClima(ciudad) {
  const coords = await obtenerCoordenadas(ciudad); // Equivalente a coords <- ...
  const temp   = await obtenerTemperatura(coords); // Equivalente a temp   <- ...
  return crearResumen(ciudad, coords, temp);       // Equivalente a yield  ...
}
```

```python
# ============================================================================
# 3. PYTHON (asyncio): Composición vertical directa con async / await
# ============================================================================
import asyncio

async def obtener_coordenadas(ciudad: str) -> dict:
    return {"lat": 37.98, "lon": -1.13}

async def obtener_temperatura(coords: dict) -> float:
    return 22.5

def crear_resumen(ciudad: str, coords: dict, temp: float) -> str:
    return f"En {ciudad} ({coords['lat']}, {coords['lon']}) hace {temp} °C"

async def obtener_resumen_clima(ciudad: str) -> str:
    coords = await obtener_coordenadas(ciudad) # Paso 1 asíncrono
    temp   = await obtener_temperatura(coords) # Paso 2 asíncrono dependiente del 1
    return crear_resumen(ciudad, coords, temp) # Paso 3 síncrono final
```

---

## Acto 3: Desmitificando las Mónadas — Sin Miedo a la Palabra Maldita (Láminas 7 y 8)

Cuando alguien escucha la palabra **"Mónada" (*Monad*)**, suele salir corriendo porque en muchos libros académicos la explican diciendo *"una mónada es un monoide en la categoría de los endofuntores"*. ¡Olvida esa frase para siempre!

Vamos a mirar la **Lámina 7** y a entender por qué **tú ya usas mónadas todos los días en JavaScript, Python y Scala**, y por qué es una de las abstracciones más bellas y útiles de la informática.

---

### 3.1. ¿Qué es una Mónada explicada para mortales? Contexto (`M[A]`), `pure` y `flatMap` (Lámina 7)

<p align="center">
  <img src="7. Mónadas_ composición, contexto y leyes-5.png" alt="7. Mónadas: composición, contexto y leyes" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

En la vida real (y en la API del clima), las funciones rara vez devuelven un dato "desnudo" `A` sin más. Casi siempre el dato viene envuelto en un **"Contexto" o "Efecto" (`M[A]`)**:

1. **Contexto de Posible Ausencia (`Option[A]` en Scala / `Optional` en Java):**
   - Buscas la ciudad `"Atlántida"` en la base de datos. Puede que exista (`Some(ciudad)`) o que no exista (`None`). El contexto `Option` te protege del temido `NullPointerException` / `undefined is not a function`.
2. **Contexto de Éxito o Error Tipado (`Either[Error, A]` en Scala / `Result<A, E>` en Rust):**
   - Pides parsear el JSON del clima. Puede salir bien (`Right(22.5)`) o devolver un error detallado (`Left("JSON corrupto en línea 3")`).
3. **Contexto de Múltiples Alternativas (`List[A]` en Scala / `Array` en JS):**
   - Pides las estaciones meteorológicas de una provincia y pueden venir 0, 1 o 50 estaciones (`List(est1, est2, est3)`).
4. **Contexto de Tiempo / Latencia Asíncrona (`Future[A]` en Scala / `Promise<A>` en JS):**
   - Pides la temperatura por internet y el valor **todavía no está aquí**, llegará más tarde o fallará.

#### ¡Aquí está la magia de la Mónada!
Sin importar cuál de esos 4 contextos (`M[A]`) estés usando, **todos ellos comparten exactamente el mismo problema**: *¿Cómo encadeno el Paso 1 (que devuelve un valor envuelto en el contexto `M[A]`) con el Paso 2 (que necesita el valor `A` desnudo y devuelve otro contexto `M[B]`) sin tener que escribir `if (x != null)`, `try/catch`, bucles `for` anidados o callbacks infinitos?*

Una **Mónada** es simplemente cualquier contenedor o contexto `M[A]` que ofrece **dos operaciones básicas** y cumple **tres leyes de sentido común**:

1. **`pure` (también llamado `unit` o `return`):** Toma un valor normal `a: A` (ej. `22.5`) y lo mete dentro del contexto mínimo `M[A]`:
   - En Scala `Option`: `Some(22.5)`
   - En Scala `Future`: `Future.successful(22.5)`
   - En JavaScript `Promise`: `Promise.resolve(22.5)`
   - En JavaScript `Array`: `[22.5]`
2. **`flatMap` (también llamado `bind` o `>>=`):** Toma tu caja `M[A]` y una función `A => M[B]`, abre el contexto por ti detrás del telón (si había `None` o error o estaba pendiente, él se encarga de gestionarlo), aplica la función y te devuelve un único contexto plano `M[B]` (sin anidar `M[M[B]]`).

> [!IMPORTANT]
> **La Verdad Fundamental de las Láminas 1 y 7:**
> **¡Una mónada NO exige asincronía ni concurrencia!**
> `Option(3).flatMap(x => Option(x + 1))` devuelve `Option(4)` de forma **100% síncrona e instantánea** en tu mismo hilo.
> La mónada es el **patrón de diseño universal para enchufar tuberías con contexto**. Y gracias a que `Option`, `Either`, `List` y `Future` son mónadas, en Scala puedes usar exactamente la misma sintaxis `for ... yield` para todos ellos:

```scala
// 1. for...yield con Option (Contexto: ¿Y si falta algún dato? 100% SÍNCRONO)
val tempOption: Option[Double] = for {
  ciudad <- buscarCiudadEnDiccionario("Murcia") // Devuelve Option[Ciudad]
  sensor <- obtenerSensorPrincipal(ciudad)      // Devuelve Option[Sensor]
  temp   <- leerUltimaMedicionCache(sensor)     // Devuelve Option[Double]
} yield temp // Si cualquiera de los 3 pasos devuelve None, todo el bloque cortocircuita a None limpiamente!

// 2. for...yield con Either (Contexto: ¿Y si falla con un mensaje de error? 100% SÍNCRONO)
val tempEither: Either[String, Double] = for {
  json   <- validarFormatoJson(textoBruto)      // Devuelve Either[String, Json]
  temp   <- extraerCampoTemperatura(json)       // Devuelve Either[String, Double]
} yield temp // Si falla el paso 1, devuelve Left("Error JSON") sin ejecutar el paso 2!

// 3. for...yield con Future (Contexto: El dato llegará por red más tarde. ASÍNCRONO)
val tempFuture: Future[Double] = for {
  coords <- pedirCoordsPorHttp("Murcia")        // Devuelve Future[Coordenadas]
  temp   <- pedirClimaPorHttp(coords)           // Devuelve Future[Double]
} yield temp
```
¿Ves por qué dicen que en el fondo **"en todos los lenguajes son lo mismo"**?
* En **JavaScript**, `[1, 2].flatMap(...)` es la mónada Lista, y `Promise.resolve(x).then(...)` (o `async/await`) actúa como la mónada de Asincronía.
* En **Python**, las *List Comprehensions* (`[y for x in lista for y in f(x)]`) son la mónada Lista, y `async/await` es la sintaxis monádica para `Coroutine`/`Future`.

---

### 3.2. Las 3 Leyes de las Mónadas demostradas con la API del Clima

Como destaca la pizarra inferior de la **Lámina 7**: *"No basta con tener un método llamado `flatMap`; la abstracción exige leyes"*. ¿Por qué existen estas 3 leyes? Para garantizarte que **puedes refactorizar tu código con total tranquilidad sin que cambie el resultado**:

1. **Ley 1 — Identidad Izquierda (`pure(a).flatMap(f) == f(a)`):**
   - Meter `"Murcia"` en una caja (`Future.successful("Murcia")`) y hacerle Inmediatamente `.flatMap(ciudad => pedirClima(ciudad))` debe dar el mismo resultado que llamar directamente a `pedirClima("Murcia")`.
2. **Ley 2 — Identidad Derecha (`m.flatMap(pure) == m`):**
   - Si ya tienes el futuro del clima `m = pedirClima("Murcia")` y le haces `.flatMap(temp => Future.successful(temp))` (abrir la caja solo para volver a meter el mismo dato en una caja igual sin tocarlo), el resultado equivale a no haber hecho nada (`m`).
3. **Ley 3 — Asociatividad (`m.flatMap(f).flatMap(g) == m.flatMap(x => f(x).flatMap(g))`):**
   - Da igual cómo agrupes los paréntesis al encadenar `obtenerCiudad` $\rightarrow$ `obtenerCoords` (`f`) $\rightarrow$ `obtenerTemp` (`g`). Hacer `(ciudad -> coords) -> temp` produce exactamente el mismo resultado que hacer `ciudad -> (coords -> temp)`. ¡Sin esta ley, no existirían ni el `for...yield` de Scala ni el `async/await` de JS y Python!

---

### 3.3. ¡Bombazo Conceptual! `Future` ya está cocinando vs `Cats Effect IO` que solo escribe la receta (Lámina 8)

<p align="center">
  <img src="8. Future cocina; IO describe la receta-7.png" alt="8. Future cocina; IO describe la receta" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

La **Lámina 8** explica una sutileza de nivel Senior que diferencia a `Future` (Scala) y `Promise` (JavaScript) de las mónadas puras como **`IO` (Cats Effect / ZIO en Scala)** o los **`Future` de Rust** y **`Coroutine` de Python**:

#### 🍲 1. `Scala Future` y `JS Promise` son *Eager* (Impacientes / Ya están cocinando)
En el instante mismo en que escribes:
```scala
// SCALA: ¡En cuanto se ejecuta esta línea, el fuego se enciende y la petición HTTP sale por la tarjeta de red!
val f = Future {
  println("Llamando al satélite de Murcia...")
  22.5
}
```
```javascript
// JAVASCRIPT: ¡Igual! El callback dentro de new Promise() o fetch() se dispara INMEDIATAMENTE al crearse.
const p = new Promise((resolve) => {
  console.log("Llamando al satélite de Murcia...");
  resolve(22.5);
});
```
¿Qué consecuencia tiene que `Future` ya esté cocinando y guarde (*memoice*) su plato hecho?
Que **rompe la Transparencia Referencial (el razonamiento por sustitución)**. Mira qué pasa si comparas estos dos programas en Scala:

```scala
def pedirClimaImpuro(): Future[Double] = Future {
  println("📡 [HTTP GET] Cobrando 0.01€ por llamar a la API del satélite...")
  22.5
}

// PROGRAMA 1: Guardamos el Future en una variable 'f' y lo usamos dos veces
val f = pedirClimaImpuro()
val par1 = for {
  t1 <- f
  t2 <- f
} yield (t1, t2)
// Resultado: ¡Solo imprime "📡 [HTTP GET]..." UNA VEZ! Porque 'f' ya cocinó el plato y reutiliza el resultado 22.5.

// PROGRAMA 2: Sustituimos 'f' por su definición 'pedirClimaImpuro()'
val par2 = for {
  t1 <- pedirClimaImpuro()
  t2 <- pedirClimaImpuro()
} yield (t1, t2)
// Resultado: ¡Imprime "📡 [HTTP GET]..." DOS VECES y te cobran el doble!
```

#### 📜 2. `Cats Effect IO` (Scala) es *Lazy* (Perezoso / Es solo la Receta en papel)
Por eso en arquitecturas funcionales puras en Scala se utiliza la biblioteca **Cats Effect (`IO[A]`)** (o **ZIO**).
Un `IO[Double]` **NO ejecuta absolutamente nada al crearse**. Es un plano inmutable, una **receta escrita en un cuaderno**:

```scala
import cats.effect.IO

// Crear 'recetaClima' NO llama a internet ni imprime nada. Es un simple valor descriptivo (100% puro).
val recetaClima: IO[Double] = IO {
  println("📡 [HTTP GET] Llamando a la API del satélite...")
  22.5
}

// Puedes sustituir 'recetaClima' en cualquier parte con total seguridad matemática:
// Si encadenas recetaClima dos veces en un for...yield, estás describiendo una receta de "llamar dos veces":
val pedirDosVeces: IO[(Double, Double)] = for {
  t1 <- recetaClima
  t2 <- recetaClima
} yield (t1, t2)
// ¡En este punto SIGUE SIN HABERSE EJECUTADO NADA!
// Solo al final del mundo (en el 'main' de tu aplicación), el Runtime de Cats Effect ejecuta la receta.
```

> **💡 ¿Cómo harías una "Receta Perezosa (*Lazy*)" equivalente en JavaScript?**
> En JavaScript, una `Promise` suelta ya está cocinando (`fetch(...)`), pero **una función que devuelve una Promise (`() => fetch(...)`, un *thunk*)** es exactamente una receta: hasta que no la invocas con `()`, no empieza a cocinar. Y en **Python**, llamar a una función `async def pedir_clima(): ...` (`coro = pedir_clima()`) devuelve un objeto `coroutine` que **tampoco empieza a cocinar** hasta que lo pasas a `await` o a `asyncio.create_task(coro)`.

---

## Acto 4: Cómo se Traduce Todo esto a JavaScript y Python (Láminas 9, 10, 11 y 12)

Ahora que dominamos el modelo mental de Scala, las **Láminas 9, 10, 11 y 12** nos muestran cómo encajan exactamente estas piezas en **JavaScript** y en **Python**.

---

### 4.1. JavaScript: Cómo `Promise` fusionó todo y por qué `.then()` es un camaleón (`map` + `flatMap`) (Lámina 9)

<p align="center">
  <img src="9. JavaScript_ Promise reúne piezas distintas-10.png" alt="9. JavaScript: Promise reúne piezas distintas" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Observa la **Lámina 9**. Cuando los diseñadores de JavaScript estandarizaron `Promise` en ES6 (2015), tomaron dos decisiones pragmáticas para simplificarle la vida al desarrollador web:

1. **Unieron el constructor y el futuro en `new Promise((resolve, reject) => { ... })`:**
   - El **Productor** recibe las llaves `resolve` y `reject` (que equivalen al `Promise` de Scala).
   - El **Observador** recibe el objeto devuelto por `new Promise(...)` (que equivale al `Future` de Scala).
   - **Detalle de bajo nivel importantísimo (pie de la Lámina 9):** La función ejecutora `(resolve, reject) => { ... }` que pasas a `new Promise` **se ejecuta de forma 100% SÍNCRONA e INMEDIATA** en ese mismo instante en el Call Stack. En cambio, los callbacks que pasas a `.then(...)` **SIEMPRE se ejecutan de forma ASÍNCRONA** pasando por la **Cola de Microtareas (*Microtask Queue*)**, incluso si la promesa ya estaba resuelta con `Promise.resolve(22.5)`.
2. **Hicieron que `.then(fn)` funcione a la vez como `map` y como `flatMap`:**
   - En Scala tienes que elegir: ¿mi función devuelve un valor normal `B` (uso `.map`) o devuelve otro `Future[B]` (uso `.flatMap`)?
   - En JavaScript solo existe **`.then(fn)`**, y actúa como un camaleón inspeccionando en tiempo de ejecución qué ha devuelto tu `fn`:
     * **Modo `map`:** Si `fn` devuelve un valor normal (ej. `22.5 * 1.8 + 32`), `.then()` lo envuelve en una `Promise` con ese número.
     * **Modo `flatMap`:** Si `fn` devuelve otra `Promise` (ej. `obtenerTemperatura(coords)`), `.then()` **desenvuelve automáticamente (*auto-unwraps*) todas las promesas anidadas** para que **NUNCA** pueda existir una `Promise<Promise<Double>>` en JavaScript.

*(Nota curiosa para puristas de las Mónadas: Precisamente porque `.then()` en JS desenvuelve recursivamente cualquier promesa anidada de forma automática, técnicamente `Promise` en JS viola la ley monádica cuando intentas meter deliberadamente una promesa dentro de otra, aunque en el 99.9% del código práctico diario ese auto-aplanado es comodísimo).*

---

### 4.2. Python al microscopio: Las 4 piezas (`Coroutine`, `Task`, `asyncio.Future` y `concurrent.futures.Future`) (Láminas 10 y 12b)

<p align="center">
  <img src="10. Python_ coroutine, Task y dos Future-11.png" alt="10. Python: coroutine, Task y dos Future" width="48%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15); margin-right: 1%;" />
  <img src="12. Comparativa asyncio_ Future y Task-14.png" alt="12b. Comparativa asyncio: Future y Task" width="48%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Muchos programadores de Python vienen de JavaScript y se llevan un susto enorme porque en Python existen **cuatro objetos distintos** relacionados con la asincronía (mira las **Láminas 10 y 12b**). Vamos a distinguirlos para siempre con el ejemplo del clima:

1. **Estación 1 — `Coroutine` (El objeto Corrutina = La Orden escrita en papel):**
   - Cuando defines `async def pedir_clima(ciudad): ...` y la llamas haciendo `coro = pedir_clima("Murcia")`, **¡Python NO ejecuta ni una sola línea de esa función todavía!** (A diferencia de JS, donde llamar a una función `async` sí empieza a ejecutarla hasta el primer `await`).
   - En Python, `pedir_clima("Murcia")` solo crea un **objeto `coroutine` pasivo** (como la receta `IO` de Scala). Si te olvidas de hacerle `await coro` o meterlo en un `Task`, Python te lanzará un famoso aviso amarillo: `RuntimeWarning: coroutine 'pedir_clima' was never awaited`.
2. **Estación 2 — `asyncio.Task` (La Orden ya metida en el fogón del Event Loop):**
   - Cuando envuelves una corrutina con **`t = asyncio.create_task(pedir_clima("Murcia"))`**, ahora sí: agendas esa corrutina en el *Event Loop* de Python para que empiece a ejecutarse en segundo plano inmediatamente (ahora ya se comporta como una `Promise` de JS o un `Future` de Scala).
   - Un `Task` es una subclase de `asyncio.Future`, pero se completa **automáticamente** cuando su corrutina interna hace `return` (por eso **NO** admite que nadie llame manualmente a `t.set_result(...)`).
3. **Estación 3 — `asyncio.Future` (La Caja de bajo nivel del Event Loop):**
   - Es un marcador de posición de bajo nivel dentro del hilo único de `asyncio` que alguien completará desde fuera llamando a `fut.set_result(22.5)` o `fut.set_exception(err)`.
   - **¡Trampa mortal de `asyncio.Future.result()`!** Como avisa la alerta roja de la Lámina 10: en `asyncio`, llamar a `fut.result()` **NO espera ni bloquea**; si el resultado aún no está listo, lanza inmediatamente la excepción `asyncio.InvalidStateError`. Para esperar sin bloquear en `asyncio`, debes usar siempre **`await fut`**.
4. **Estación 4 — `concurrent.futures.Future` (El Repartidor en Moto de otro Hilo o Proceso real):**
   - ¡No lo confundas con `asyncio.Future`! Este otro `Future` pertenece al módulo `concurrent.futures` (usado con `ThreadPoolExecutor` o `ProcessPoolExecutor` cuando lanzas hilos del sistema operativo o procesos paralelos).
   - Aquí, llamar a **`fut.result()` SÍ BLOQUEA el hilo actual** esperando a que el otro hilo o proceso termine su trabajo.

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

async def demo_cuatro_piezas_python():
    # 1. COROUTINE: Solo crea la receta en papel, ¡aún NO ha salido la petición!
    receta_coro = obtener_temperatura({"lat": 37.98, "lon": -1.13})

    # 2. TASK: Mete la corrutina en el Event Loop (ya empieza a trabajar en segundo plano)
    tarea_en_marcha: asyncio.Task = asyncio.create_task(receta_coro)
    temp = await tarea_en_marcha  # Esperamos cooperativamente sin bloquear el hilo

    # 3. asyncio.Future: Caja manual dentro del Event Loop (un solo hilo)
    loop = asyncio.get_running_loop()
    caja_asyncio: asyncio.Future = loop.create_future()
    caja_asyncio.set_result(temp + 1.0)
    print("Desde asyncio.Future:", await caja_asyncio)

    # 4. concurrent.futures.Future: Trabajo pesado en un Pool de Hilos del SO
    with ThreadPoolExecutor(max_workers=2) as pool:
        futuro_hilo = pool.submit( lambda: 22.5 * 1.8 + 32 )
        # En un hilo normal haríamos futuro_hilo.result() (que bloquea el hilo),
        # o desde asyncio lo envolvemos con asyncio.wrap_future(futuro_hilo):
        fahrenheit = await asyncio.wrap_future(futuro_hilo)
        print(f"Desde concurrent.futures.Future: {fahrenheit} °F")
```

---

### 4.3. ¡Cuidado! Encadenar (`flatMap` / `await`) NO es ejecutar en paralelo (Láminas 11a y 11b)

<p align="center">
  <img src="11. Encadenar no es ejecutar en paralelo-9.png" alt="11a. Encadenar no significa ejecutar en paralelo" width="48%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15); margin-right: 1%;" />
  <img src="11. Panel técnico sobre platos concurrentes-15.png" alt="11b. Platos independientes concurrentes" width="48%" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Las **Láminas 11a y 11b** señalan el error de rendimiento más frecuente en entrevistas técnicas y código de producción:

* **Escenario A — Platos Dependientes (Curso por curso / Secuencial):**
  - Para pedir la `temperatura(coords)` de Murcia, **necesito obligatoriamente** que antes haya terminado `obtenerCoordenadas("Murcia")`. Aquí **hay dependencia de datos** (`A -> B`), así que debemos encadenar con `flatMap` / `await` secuencial. Si cada llamada tarda `200 ms`, tardaremos **`400 ms`**.
* **Escenario B — Platos Independientes (Concurrentes):**
  - Imagina que para pintar el panel de usuario necesitamos pedir el **Clima de Murcia (`200 ms`)** y el **Clima de Tokio (`200 ms`)**. ¡Tokio NO depende de Murcia!
  - Si los pones en un `flatMap` o haces dos `await` seguidos sin haber iniciado antes ambas tareas, **los estarás ejecutando en fila india (`400 ms`) sin ninguna necesidad**.

Mira la diferencia crítica en código en **Scala**, **JavaScript** y **Python**:

```scala
// ============================================================================
// SCALA: ¡El peligro de meter funciones dentro de un for...yield!
// ============================================================================
// ❌ MAL (SECUENCIAL - 400 ms): Como pedirClima("Tokio") se llama DENTRO del flatMap
// generado por el for, Tokio NO empieza a descargarse hasta que Murcia ha terminado.
val secuencial: Future[(Double, Double)] = for {
  murcia <- pedirClima("Murcia") // Tarda 200 ms...
  tokio  <- pedirClima("Tokio")  // ...y SOLO ENTONCES empieza Tokio (otros 200 ms) = 400 ms
} yield (murcia, tokio)

// ✅ BIEN (CONCURRENTE - 200 ms): Iniciamos ambos Futures ANTES o usamos .zip()
val fMurcia = pedirClima("Murcia") // ¡Sale la petición 1 ya!
val fTokio  = pedirClima("Tokio")  // ¡Sale la petición 2 ya (solapada en el tiempo)!
val concurrente: Future[(Double, Double)] = fMurcia.zip(fTokio) // Tarda 200 ms en total
```

```javascript
// ============================================================================
// JAVASCRIPT: Dos await en serie vs Promise.all
// ============================================================================
// ❌ MAL (SECUENCIAL - 400 ms):
const murcia = await pedirClima("Murcia"); // Espera 200 ms parado...
const tokio  = await pedirClima("Tokio");  // Espera otros 200 ms = 400 ms

// ✅ BIEN (CONCURRENTE - 200 ms):
const [murciaConc, tokioConc] = await Promise.all([
  pedirClima("Murcia"),
  pedirClima("Tokio")
]); // Ambas peticiones viajan a la vez por la red = 200 ms
```

```python
# ============================================================================
# PYTHON (asyncio): Dos await de corrutinas vs asyncio.gather
# ============================================================================
# ❌ MAL (SECUENCIAL - 400 ms):
murcia = await pedir_clima("Murcia") # 200 ms
tokio  = await pedir_clima("Tokio")  # + 200 ms = 400 ms

# ✅ BIEN (CONCURRENTE - 200 ms):
murcia_c, tokio_c = await asyncio.gather(
    pedir_clima("Murcia"),
    pedir_clima("Tokio")
) # Ambas corrutinas se agendan a la vez en el Event Loop = 200 ms
```

---

### 4.4. El Mapa Completo: Recuperación de Errores y Cancelación en Scala, JS y Python (Lámina 12a)

<p align="center">
  <img src="12. Futuros, promesas y composición_ guía final-12.png" alt="12a. El mapa completo: qué recordar" width="720" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

La **Lámina 12a** cierra el bloque con una tabla de equivalencias magistral y dos detalles de producción vitales:

#### 1. ¿Cómo nos recuperamos si falla la API del Clima (por ejemplo, si el satélite principal se cae)?
Cuando un `Future` o `Promise` entra en estado de **Fallo**, podemos **convertir ese fallo de nuevo en un Éxito** (por ejemplo, devolviendo una temperatura por defecto de la caché o llamando a un satélite secundario de respaldo):

* **En Scala (`recover` vs `recoverWith`):**
  - de la misma forma que tenemos `map` (valor normal) y `flatMap` (otro `Future`), para los errores Scala tiene:
    * **`recover`** (el "`map`" de los errores): Sustituye el error por un valor normal inmediato:
      ```scala
      val tempSegura: Future[Double] = pedirClima("Murcia").recover {
        case _: TimeoutException => 20.0 // Valor por defecto inmediato
      }
      ```
    * **`recoverWith`** (el "`flatMap`" de los errores): Sustituye el error llamando a **otro `Future` de respaldo**:
      ```scala
      val tempConBackup: Future[Double] = pedirClima("Murcia").recoverWith {
        case _: TimeoutException => pedirClimaSateliteSecundario("Murcia") // Devuelve otro Future[Double]
      }
      ```
* **En JavaScript (`.catch()` o `try / catch`):**
  - igual que `.then()` fusiona `map` y `flatMap`, **`.catch()` en JS fusiona `recover` y `recoverWith`**: si dentro de `.catch(err => ...)` devuelves `20.0` (o devuelves otra promesa `pedirClimaBackup("Murcia")`), la cadena se recupera y pasa a estado `fulfilled` (éxito). Si quieres que siga fallando, debes hacer `throw err`.
* **En Python (`try / except` alrededor de `await`):**
  ```python
  try:
      temp = await pedir_clima("Murcia")
  except TimeoutError:
      temp = await pedir_clima_satelite_secundario("Murcia")
  ```

#### 2. ¿Se puede cancelar una tarea que ya está en marcha?
* **`Scala Future` y `JS Promise` estándar NO tienen cancelación incorporada** en el propio objeto (en JS para cancelar un `fetch` tienes que pasar desde fuera una señal lateral llamada `AbortController`, y en Scala por eso muchas empresas usan `Cats Effect IO` o `ZIO`, cuyas fibras sí son cancelables de serie).
* **`Python asyncio.Task` SÍ tiene cancelación cooperativa incorporada:** puedes llamar a `tarea.cancel()`, lo cual inyecta una excepción `asyncio.CancelledError` en el punto exacto donde la corrutina estaba haciendo `await`, permitiéndole limpiar recursos con un bloque `finally:` antes de detenerse.

---

## Acto 5: La Sala de Máquinas — Cómo Gestionan la Concurrencia las Máquinas Virtuales (JVM, V8, Python VM, Ruby VM, Go y C)

Hasta aquí hemos visto el "guion teatral" (las Mónadas, los Futuros, las Promesas). Pero ha llegado el momento de abrir el capó del motor y responder a la gran pregunta de arquitectura:

> **Cuando escribimos código concurrente o asíncrono, ¿cómo lo ejecuta realmente cada Máquina Virtual (VM) o Runtime sobre el silicio de nuestro procesador?**

Porque aquí está la clave de todo: **la concurrencia y el paralelismo son un poder directo del Hardware y del Sistema Operativo**, y cada lenguaje de programación ha tenido que inventar una **maquinaria artesanal distinta** dentro de su Máquina Virtual para domar ese poder.

---

### 5.1. El Hardware primero: Núcleos físicos (Cores), Hilos del Kernel (OS Threads) y Cambios de Contexto

Antes de hablar de cualquier lenguaje, bajemos al metal de tu ordenador (por ejemplo, un procesador de 8 núcleos):

1. **El Núcleo Físico de CPU (*CPU Core*):**
   - Un núcleo de CPU es un chip físico de silicio que solo sabe hacer **una única cosa en un nanosegundo dado**: leer la siguiente instrucción de máquina a la que apunta su registro `PC` (*Program Counter*) y ejecutarla.
   - Si tu procesador tiene **8 núcleos**, tu ordenador solo puede ejecutar físicamente **8 instrucciones en paralelo en el mismo instante exacto del universo**. ¡Ni una más!
2. **El Hilo del Sistema Operativo (*OS Kernel Thread* / Hilo Nativo `1:1`):**
   - Entonces, ¿cómo es posible que tu Mac o Linux tenga abiertos el navegador, Spotify, la terminal y MySQL con **2.000 hilos activos** si solo tienes 8 núcleos?
   - Porque el **Planificador del Kernel del Sistema Operativo (*OS Scheduler*)** reparte el tiempo de esos 8 núcleos en rodajas diminutas (*time slices* de unos pocos milisegundos).
   - Cuando se acaba el turno del Hilo A, el Kernel da un golpe de silbato (interrupción de reloj hardware), **congela al Hilo A** (guarda sus registros de CPU y su pila de memoria *Stack* de ~1 MB en RAM) y **carga al Hilo B** en ese núcleo. Esto se llama **Cambio de Contexto Preemptivo (*Preemptive Context Switch*)**.
   - **El coste oculto:** Un hilo real del Sistema Operativo es **caro**: reserva alrededor de **1 MB a 2 MB de memoria RAM** para su pila (*Call Stack*) y cada cambio de contexto del Kernel cuesta miles de ciclos de CPU y ensucia la caché L1/L2 del procesador. Si intentas crear **100.000 hilos reales del Sistema Operativo**, tu servidor se quedará sin memoria RAM y colapsará solo cambiando de un hilo a otro (*thrashing*).

Ante esta realidad física del hardware, **¿qué decisión arquitectónica tomó cada lenguaje y cada Máquina Virtual?** Vamos a ver las **6 arquitecturas** una por una.

```mermaid
flowchart TD
    subgraph HW["1. Hardware Físico (Silicio)"]
        C1["Núcleo CPU 1"]
        C2["Núcleo CPU 2"]
        C3["Núcleo CPU 3"]
        C4["Núcleo CPU 4"]
    end

    subgraph OS["2. Kernel del Sistema Operativo (Planificador + epoll / kqueue)"]
        T1["OS Thread 1 (~1MB Stack)"]
        T2["OS Thread 2 (~1MB Stack)"]
        T3["OS Thread 3 (~1MB Stack)"]
        IO["Subsistema I/O No Bloqueante (epoll / kqueue / IOCP)"]
    end

    subgraph VMs["3. Las Estrategias Artesanales de cada Máquina Virtual / Runtime"]
        JS["V8 / Node.js: 1 Solo OS Thread + Event Loop artesanal (Concurrencia sin Paralelismo)"]
        PY["Python VM (CPython) / Ruby VM (CRuby): OS Threads atados por el candado GIL/GVL + Event Loop"]
        JVM["JVM (Java / Scala): Pool de OS Threads en múltiples núcleos (Paralelismo real) + Hilos Virtuales"]
        GO["Go Runtime: Planificador M:N (Millones de Goroutines de 2KB sobre pocos OS Threads en todos los núcleos)"]
        CNAT["C Nativo: Control directo manual sobre pthreads (OS Threads) y epoll/kqueue"]
    end

    VMs --> OS
    OS --> HW
```

---

### 5.2. La Gran Ilusión Artesanal de JavaScript (V8 / Node.js): Un solo hilo fingiendo hacer mil cosas a la vez

Cuando ejecutas JavaScript en el navegador o en **Node.js (motor V8 de Google + biblioteca `libuv` en C)**:

* **Tu código JavaScript corre en UN ÚNICO HILO del Sistema Operativo (*Single-Threaded*).**
* **¿Qué significa esto a nivel de hardware?** Que tu código JavaScript solo puede ocupar **1 único núcleo de tu CPU**. Aunque te compres un servidor con 64 núcleos, un proceso estándar de Node.js solo usará **1 núcleo** para ejecutar tus funciones JS.
* **Por tanto, el motor principal de JavaScript NO tiene paralelismo de CPU, pero SÍ tiene una enorme concurrencia.**

#### 🎩 ¿Cómo logra JavaScript esa "apariencia artesanal" de que muchos hilos corren a la vez?
Piensa en un **maestro de ajedrez jugando simultáneamente contra 50 personas**:
1. El maestro es **una sola persona (1 solo hilo de ejecución)**. No se puede clonar físicamente (no hay paralelismo).
2. El maestro se acerca a la Mesa 1 ("Petición del clima de Murcia"), mueve su pieza en 1 milisegundo (`fetch(".../murcia")`) y le dice al sistema operativo: *"Oye tarjeta de red ( a través de `epoll` en Linux o `kqueue` en macOS), avísame cuando el servidor de Murcia conteste"*.
3. **En lugar de quedarse de brazos cruzados frente a la Mesa 1 esperando 200 ms**, el maestro da un paso lateral a la Mesa 2 ("Petición del clima de Tokio") y hace su jugada en otro milisegundo. Luego pasa a la Mesa 3 ("Pintar animación del botón").
4. Como el maestro se mueve en **microsegundos** y los jugadores humanos (la red, el disco duro, la base de datos MySQL) tardan ** cientos de milisegundos** en responder, para un espectador externo **parece que las 50 partidas se están jugando a la vez**.

¡Eso es una `Promise` y el `Event Loop` en JavaScript! **No hay hilos ejecutándose en paralelo para tu código JS**. Es una coreografía artesanal donde tus funciones se trocean en pedacitos (`await` / `.then()`), se meten en una cola (*Microtask Queue*), y el único hilo las va sacando de una en una tan rápido que da la **ilusión óptica de multitarea**.

*(Nota técnica de las tripas de Node.js: Aunque tu JS corre en 1 solo hilo, la biblioteca `libuv` escrita en C debajo de Node.js sí mantiene un pequeño **Thread Pool oculto de 4 hilos en C** exclusivamente para tareas que el Kernel del sistema operativo no sabe hacer de forma asíncrona, como leer archivos del disco `fs.readFile`, resolver DNS o comprimir con `zlib`/criptografía).*

---

### 5.3. La Potencia Industrial de la JVM (Java y Scala): Hilos Reales Multinúcleo, Thread Pools e Hilos Virtuales

Ahora cambiamos radicalmente de mundo y entramos en la **JVM (*Java Virtual Machine*)**, donde viven **Java** y **Scala**.

La JVM se diseñó desde el día uno para grandes servidores empresariales con muchos procesadores. Por eso, en la JVM:
* **Un `java.lang.Thread` es un Hilo Real `1:1` del Kernel del Sistema Operativo.**
* Si tu ordenador tiene **8 núcleos**, y en Scala o Java lanzas 8 tareas en un `ExecutionContext` (un *Thread Pool* como `ForkJoinPool`), **la JVM coloca físicamente cada hilo en un núcleo distinto de tu procesador**.
* Aquí **NO es una ilusión de un solo camarero saltando de mesa en mesa**: ¡tienes literalmente a **8 cocineros reales cortando verdura en 8 fogones físicos en el mismo nanosegundo**! Esto es **Paralelismo Real de Hardware**.

#### ¿Cómo funciona por dentro el `ExecutionContext` de los `Future` en Scala?
Como crear y destruir hilos del Sistema Operativo en cada petición es carísimo (~1 MB de RAM por hilo), en Scala nunca haces `new Thread()` a mano para cada `Future`. En su lugar:
1. Al arrancar la JVM, el **`ExecutionContext.global`** crea una piscina fija de hilos del Sistema Operativo igual al **número de núcleos de tu CPU** (por ejemplo, 8 hilos reales llamados *Workers*, gestionados por un algoritmo brillante llamado **Work-Stealing ForkJoinPool**).
2. Cuando tú creas 10.000 `Future { ... }` o encadenas `.map` y `.flatMap`, cada pedacito de código es una **tarea ligera (*Runnable*)** en memoria que se mete en las colas de esos 8 hilos reales.
3. Los 8 hilos reales de la JVM van devorando tareas en paralelo en los 8 núcleos. Y si el Hilo #3 termina su cola antes que los demás, **"le roba trabajo" (*work-stealing*)** de la cola al Hilo #4 para que ningún núcleo de tu CPU se quede ocioso jamás.
4. **La revolución moderna (Java 21+ Virtual Threads / Fibras de Cats Effect y ZIO):** Hoy en día, tanto la JVM moderna con **Project Loom (`Virtual Threads`)** como los runtimes de Scala (**Cats Effect / ZIO**) han llevado esto aún más lejos: montan un **planificador `M:N` dentro de la propia JVM**. Crean millones de **"Hilos Virtuales" o "Fibras"** ultraligeros (que ocupan apenas unos pocos bytes en el Heap de la JVM en vez de 1 MB) y los montan a caballo sobre los 8 hilos reales del procesador. En el instante en que un hilo virtual hace una llamada de red o base de datos, **la JVM lo desmonta del hilo real en nanosegundos** y monta a otro hilo virtual, combinando lo mejor de Node.js (millones de conexiones sin gastar RAM) con lo mejor de Java (ejecución paralela real en todos los núcleos de la CPU).

---

### 5.4. Python VM (CPython) y Ruby VM (CRuby / YARV): El Candado Gigante (GIL / GVL), Procesos, Fibers y Ractors

¿Y qué pasa en las Máquinas Virtuales de **Python (`CPython`)** y **Ruby (`CRuby / MRI - YARV`)**? Ambas tienen una historia arquitectónica casi gemela que todo ingeniero debe conocer:

#### 🐍 1. La Máquina Virtual de Python (`CPython`) y el famoso GIL (*Global Interpreter Lock*)
* En Python tú puedes importar `import threading` y crear 10 hilos reales del Sistema Operativo (`threading.Thread`). El sistema operativo los ve como hilos reales de verdad.
* **¡PERO HAY UN TRUCO!** Para simplificar la gestión de memoria interna de la máquina virtual de Python (que cuenta referencias a cada objeto con un contador `ob_refcnt`), los creadores de CPython pusieron un **Candado Mundial Gigante llamado GIL (*Global Interpreter Lock*)**.
* **Regla del GIL:** Para poder ejecutar **bytecode de Python**, un hilo tiene que tener la llave del GIL en la mano. Y **solo existe UNA llave para todo el proceso de Python**.
* **Consecuencia dramática:**
  - Si lanzas **8 hilos en Python** a hacer un cálculo matemático pesado en una CPU de 8 núcleos, **7 hilos estarán parados haciendo cola** esperando la llave del GIL y solo **1 hilo** ejecutará Python en cada instante. ¡Tus 8 hilos de Python para CPU rinden igual (o peor, por la pelea del candado) que 1 solo hilo!
  - **¿Cuándo suelta un hilo de Python el GIL?** ¡Cuando hace **Entrada/Salida (I/O)**! En cuanto un hilo de Python pide el clima por la tarjeta de red o lee un archivo en C, **suelta la llave del GIL** antes de quedarse esperando a la red, permitiendo que otro hilo de Python coja la llave.
  - Por eso en Python tienes **3 caminos artesanales**:
    1. **`asyncio` (1 solo hilo + Event Loop):** Exactamente el mismo modelo artesanal que JavaScript/Node.js. Ideal para miles de peticiones de red (APIs).
    2. **`threading` (Varios hilos del SO turnándose el GIL):** Útil para I/O bloqueante antiguo (librerías que no soportan `async/await`).
    3. **`multiprocessing` (Varios procesos independientes del SO):** Como el GIL vive dentro de una Máquina Virtual de Python, si quieres **paralelismo real en 8 núcleos**, lanzas **8 procesos del Sistema Operativo**, cada uno con su propia Python VM y su propio GIL independiente. *(Nota: En Python 3.13+ se ha introducido experimentalmente el modo "Free-Threaded / No-GIL" (PEP 703) para empezar a eliminar esta barrera histórica).*

#### 💎 2. La Máquina Virtual de Ruby (`CRuby / YARV`): GVL, Threads, Fibers y Ractors
Ruby funciona bajo el capó de forma muy parecida a Python:
* Su máquina virtual oficial (**YARV**) tiene el **GVL (*Giant VM Lock*)**, que es el hermano gemelo del GIL de Python: aunque `Thread.new` en Ruby crea hilos reales del Sistema Operativo, **solo un hilo puede ejecutar código Ruby a la vez por proceso**, liberando el GVL únicamente cuando un hilo espera por operaciones de red o disco (I/O). (Por eso servidores web de Ruby como *Puma* usan un modelo híbrido de **Procesos *Workers* + Hilos**).
* Además, Ruby ofrece dos herramientas artesanales preciosas:
  - **`Fiber` (Fibras cooperativas):** Hilos ultraligeros dentro de un único hilo donde el programador cede el turno explícitamente (`Fiber.yield` / `Fiber.resume`), base de los schedulers asíncronos modernos de Ruby 3.
  - **`Ractor` (Ruby Actor, introducido en Ruby 3):** Para lograr **paralelismo real multinúcleo sin lanzar procesos separados**, Ruby creó los *Ractors*: unidades de ejecución aisladas donde cada *Ractor* tiene **su propio cerrojo GVL independiente**, pudiendo correr en paralelo en distintos núcleos de la CPU, con la condición estricta de que **no pueden compartir objetos mutables** (solo se comunican pasándose mensajes o objetos inmutables).

---

### 5.5. Go Runtime (Modelo GMP) y C Nativo (Kernel Pthreads & `epoll`/`kqueue`): Maquinaria sin VM pesada

Por último, ¿qué ocurre en los lenguajes que **compilan directamente a código máquina nativo** sin una Máquina Virtual de bytecode como la JVM o Python VM?

#### 🐹 1. Go (Golang): El Runtime empotrado en el binario y el Planificador GMP (`M:N`)
Go compila directamente a código máquina nativo, pero dentro de tu archivo ejecutable mete un **pequeño Runtime ultraligero** que es una obra de arte de la ingeniería concurrente: **el Planificador GMP**:
* **`G` (*Goroutine*):** Cuando escribes `go pedirClima("Murcia")`, NO creas un hilo del sistema operativo (de 1 MB). Creas una **Goroutine** que ocupa apenas **2 KB de memoria RAM**. Puedes crear **1 millón de Goroutines** en un portátil normal sin despeinarte.
* **`M` (*Machine* = OS Thread):** Son los hilos reales del Sistema Operativo.
* **`P` (*Processor* = Contexto lógico de núcleo, regulado por `GOMAXPROCS`):** Si tu CPU tiene 8 núcleos, Go crea 8 `P` conectados a 8 hilos reales `M`.
* **¿Cómo funciona la magia?** El propio Runtime de Go (en espacio de usuario, sin molestar al Kernel del SO) reparte y turna ese millón de Goroutines `G` sobre los 8 hilos reales `M` corriendo **en paralelo real en los 8 núcleos**. Si la Goroutine #42 hace una llamada HTTP a la API del clima, el Runtime de Go usa su *Netpoller* interno, aparta a la Goroutine #42 a una sala de espera sin bloquear el hilo real `M`, y en **menos de 200 nanosegundos** pone a la Goroutine #43 a usar ese núcleo de la CPU.

#### ⚙️ 2. C (El Metal Puro): Donde se construyen las Máquinas Virtuales de los demás
¿Por qué es tan importante entender **C**? ¡Porque la **JVM (HotSpot)**, el motor **V8 / `libuv` de Node.js**, la **CPython VM** y la **CRuby VM** están escritos en **C y C++**!
En **C** no hay trucos ni red de seguridad. Tienes acceso crudo a las dos herramientas que ofrece el Kernel del Sistema Operativo:
1. **Multihilo Hardware con `pthreads` (`POSIX Threads`):** Llamas a `pthread_create(...)` y el Kernel de Linux/macOS te da un hilo real `1:1` que corre en otro núcleo de la CPU. Tú eres 100% responsable de proteger cada byte de memoria RAM con `pthread_mutex_lock(...)` o tu programa explotará con un `Segmentation Fault` o corromperá datos en silencio.
2. **Multiplexación Asíncrona de Eventos del Kernel (`epoll` en Linux / `kqueue` en macOS / `io_uring`):** En lugar de crear mil hilos para mil sockets de red, abres los sockets en modo no-bloqueante (`O_NONBLOCK`) y usas un único hilo con un bucle infinito `while(1)` que llama a `epoll_wait(...)`. El Kernel te despierta pasándote solo la lista de sockets a los que ya les han llegado bytes de temperatura. **¡Esto es literalmente lo que hacen `libuv` (Node.js) y `asyncio` (Python) por debajo!**

---

### 5.6. Tabla Maestra de Arquitecturas de Máquinas Virtuales y Runtimes

| Lenguaje / Entorno | Máquina Virtual / Runtime | ¿Cuántos hilos de código de usuario corren a la vez? | ¿Hay Paralelismo Real de CPU por defecto? | Herramienta Artesanal para la Concurrencia |
| :--- | :--- | :--- | :--- | :--- |
| **JavaScript** *(Navegador / Node.js)* | **V8** (C++) + **`libuv`** (C) | **1 único hilo** (*Call Stack* único). | ❌ **No** en el hilo principal (solo con *Web Workers* / `worker_threads`). | **Event Loop + `Promise` + `async/await`:** Un solo hilo saltando entre tareas mientras el SO (`epoll`/`kqueue`) hace el I/O. |
| **Java / Scala** | **JVM** (*HotSpot*) | **Múltiples hilos reales del SO (`1:1`)** + **Millones de Hilos Virtuales / Fibras (`M:N`)**. | ✅ **Sí, total** (usa todos los núcleos físicos de la CPU a la vez). | **`ThreadPool` / `ExecutionContext`**, `CompletableFuture`, Scala **`Future` / `Promise`**, **`Cats Effect IO`** y **`Virtual Threads`**. |
| **Python** | **CPython VM** | **1 hilo ejecutando bytecode Python a la vez** (por culpa del **GIL**). | ❌ **No con hilos** (sí lanzando múltiples procesos VMs con `multiprocessing`). | **`asyncio` Event Loop** (`Coroutine`, `Task`, `Future`), `ThreadPoolExecutor` (para I/O) y `ProcessPoolExecutor` (para CPU). |
| **Ruby** | **CRuby / MRI (YARV VM)** | **1 hilo ejecutando bytecode Ruby a la vez** por Ractor (por culpa del **GVL**). | ❌ **No con `Thread` estándar** (✅ **Sí con `Ractor`** en Ruby 3+ o multi-proceso). | **`Thread`** (libera GVL en I/O), **`Fiber`** (corrutinas cooperativas ligeras) y **`Ractor`** (actores aislados en paralelo). |
| **Go** *(Golang)* | **Go Runtime** *(Empotrado en binario nativo)* | **Millones de Goroutines (`M`)** repartidas sobre **$N$ hilos reales del SO**. | ✅ **Sí, total** (Planificador **GMP** usa todos los núcleos físicos). | **`go` (Goroutines de 2 KB)** + **Canales (`chan`)** (filosofía CSP: *"No compartas memoria para comunicarte; comunícate para compartir memoria"*). |
| **C** | **Ninguna (Nativo sobre el Kernel del SO)** | Tantos **OS Threads (`pthreads`)** como crees manualmente. | ✅ **Sí, total** (acceso directo al silicio y núcleos de la CPU). | **`pthread_create` + `pthread_mutex_t`** (multihilo manual) o **`epoll` / `kqueue` / `libuv`** (bucle de eventos manual). |

---

## Acto 6: Por qué Programar con Concurrencia es Infinitamente Más Complejo (El Lado Oscuro y Cómo Sobrevivir)

Cuando programas de forma **secuencial y síncrona**, eres el rey absoluto del tiempo:
* La línea 10 se ejecuta **siempre** después de la línea 9.
* Nadie puede cambiar el valor de una variable mientras estás en mitad de una función.
* Si ejecutas el programa 1.000 veces con los mismos datos, hace exactamente lo mismo las 1.000 veces (**determinismo**).

En el momento en que introduces **concurrencia** —ya sea con **hilos reales en paralelo** (Java, Scala, Go, C) o con la **ilusión artesanal de promesas y `await` en un solo hilo** (JavaScript, Python `asyncio`)—, **el tiempo deja de ser una línea recta y se convierte en una autopista de varios carriles donde el orden de llegada es impredecible**.

Veamos con código real los **tres grandes monstruos de la concurrencia** aplicados a nuestra **Estación Meteorológica** y cómo evitarlos.

---

### 6.1. Pesadilla 1: Condición de Carrera Real en Hardware Multinúcleo (Java / Scala / Go / C)

Imagina que en nuestro servidor meteorológico queremos llevar un contador `totalConsultasClima` para estadísticas, o actualizar el balance de alertas.
La operación `contador = contador + 1` (`contador++`) parece una sola línea inocente, pero a nivel de procesador (CPU) son **tres pasos separados en el hardware**:
1. **Leer (`LOAD`):** El núcleo de la CPU lee el valor actual de la memoria RAM (supongamos `100`) y lo copia en su registro interno.
2. **Sumar (`ADD`):** El núcleo calcula `100 + 1 = 101` en su registro.
3. **Escribir (`STORE`):** El núcleo guarda `101` de vuelta en la memoria RAM.

¿Qué pasa en **Java, Scala, Go o C** cuando dos peticiones de clima corren a la vez en el **Núcleo 1** y el **Núcleo 2** sobre la misma variable mutable?

```mermaid
sequenceDiagram
    autonumber
    participant N1 as Núcleo CPU 1 (Hilo Murcia)
    participant RAM as Memoria RAM (contador = 100)
    participant N2 as Núcleo CPU 2 (Hilo Tokio)

    N1->>RAM: 1. Lee contador (obtiene 100)
    N2->>RAM: 2. Lee contador al mismo tiempo (¡también obtiene 100!)
    Note over N1: 3. Calcula 100 + 1 = 101
    Note over N2: 4. Calcula 100 + 1 = 101
    N1->>RAM: 5. Escribe 101 en RAM
    N2->>RAM: 6. Escribe 101 en RAM (¡Machaca la suma del Hilo 1!)
    Note over RAM: ¡Desastre! Se hicieron 2 consultas pero el contador vale 101 en vez de 102
```

#### 💻 Demostración del Bug y su Solución en Java, Go y C:

```java
// ============================================================================
// 1. JAVA (JVM): Condición de Carrera entre Hilos Reales vs AtomicInteger
// ============================================================================
import java.util.concurrent.atomic.AtomicInteger;

public class EstacionClima {
    // ❌ PELIGRO MORTAL: Variable mutable compartida sin protección entre núcleos
    static int consultasInseguras = 0;

    // ✅ SOLUCIÓN JVM: Instrucción atómica a nivel de hardware (CAS - Compare-And-Swap)
    static AtomicInteger consultasSeguras = new AtomicInteger(0);

    public static void registrarConsulta() {
        consultasInseguras++;               // ¡Perderá miles de sumas bajo carga concurrente!
        consultasSeguras.incrementAndGet(); // 100% seguro aunque 64 núcleos sumen a la vez
    }
}
```

```go
// ============================================================================
// 2. GO: Condición de Carrera entre Goroutines vs Mutex / Canales
// ============================================================================
package main

import "sync"

type CacheClima struct {
    mu           sync.Mutex // Cerrojo (Mutex) para que solo 1 Goroutine toque el mapa a la vez
    temperaturas map[string]float64
}

func (c *CacheClima) GuardarTemperatura(ciudad string, temp float64) {
    // Si dos goroutines escriben en un map de Go a la vez sin Mutex,
    // el runtime de Go aborta el programa con: "fatal error: concurrent map writes"
    c.mu.Lock()         // 🔒 Echamos el cerrojo antes de tocar la memoria compartida
    defer c.mu.Unlock() // 🔓 Garantizamos abrir el cerrojo al salir de la función
    c.temperaturas[ciudad] = temp
}
```

---

### 6.2. Pesadilla 2: ¡El Bug Fantasma en un Solo Hilo! Condición de Carrera Lógica en JavaScript y Python por culpa de `await`

Aquí viene la mayor sorpresa para los programadores de **JavaScript (Node.js)** y **Python (`asyncio`)**.
Mucha gente piensa: *"¡Como JavaScript trabaja en un solo hilo y no tiene paralelismo, en JavaScript es imposible tener Condiciones de Carrera (*Race Conditions*)!"*.

**¡ERROR GRAVÍSIMO!**
Es cierto que en JavaScript dos líneas no se ejecutan en el mismo nanosegundo físico, **PERO cada vez que pones la palabra `await` (o `.then()`), tu función se congela y cede el hilo principal a cualquier otra función que quiera ejecutarse entre medias**.

Si dos funciones asíncronas leen y modifican un mismo objeto global (o una fila de base de datos) con un `await` en medio, **sufres exactamente la misma Condición de Carrera lógica (*Interleaving Race Condition*) que en C o Java**:

```javascript
// ============================================================================
// JAVASCRIPT (Un solo hilo, ¡pero con Condición de Carrera por culpa de await!)
// ============================================================================
let registroEstacion = {
  historialCiudades: "",
  totalGradosAcumulados: 0
};

// ❌ FUNCIÓN CON BUG SUTIL DE CONCURRENCIA:
async function agregarCiudadAlInformeMal(ciudad) {
  // 1. Leemos el estado actual ANTES del await:
  const acumuladoActual = registroEstacion.totalGradosAcumulados;

  // 2. ¡PELIGRO! Aquí pausamos esta función durante 200 ms para ir a la API.
  //    Mientras estamos pausados aquí, el Event Loop ejecuta la OTRA llamada ("Tokio"),
  //    que TAMBIÉN lee 'acumuladoActual = 0' antes de que "Murcia" haya vuelto!
  const temp = await pedirTemperaturaAlSatelite(ciudad); // Murcia devuelve 22.5, Tokio devuelve 15.0

  // 3. Cuando vuelven del await, ambas suman sobre el '0' viejo que habían leído en el paso 1:
  registroEstacion.totalGradosAcumulados = acumuladoActual + temp;
}

// Si lanzamos ambas concurrentemente:
await Promise.all([
  agregarCiudadAlInformeMal("Murcia"), // Lee 0 -> espera 200ms -> escribe 0 + 22.5 = 22.5
  agregarCiudadAlInformeMal("Tokio")   // Lee 0 -> espera 200ms -> escribe 0 + 15.0 = 15.0 (¡Borró los 22.5 de Murcia!)
]);
// Resultado final en registroEstacion.totalGradosAcumulados: 15.0 en vez de 37.5 😱
```

#### ✅ ¿Cómo se corrige esto en JavaScript y Python?
**Nunca guardes en una variable local antes de un `await` un estado compartido que vayas a sobrescribir después del `await`**, o mucho mejor: **no uses estado mutable compartido; haz que cada promesa devuelva su propio dato inmutable y combínalos al final**:

```javascript
// ✅ SOLUCIÓN LIMPIA E INMUTABLE EN JAVASCRIPT:
// Cada promesa devuelve su valor sin tocar variables globales, y sumamos al final:
const temperaturas = await Promise.all([
  pedirTemperaturaAlSatelite("Murcia"),
  pedirTemperaturaAlSatelite("Tokio")
]);
const totalSeguro = temperaturas.reduce((acc, t) => acc + t, 0); // 22.5 + 15.0 = 37.5 (¡100% libre de bugs!)
```

---

### 6.3. Pesadilla 3: El Abrazo Mortal (*Deadlock*) y las Tareas Zombi

Cuando programas con concurrencia, aparecen otros dos peligros silenciosos:

1. **El Abrazo Mortal (*Deadlock*):**
   - **En Hilos con Cerrozos (Java / C / Go):** El Hilo 1 bloquea la `Tabla_Ciudades` y espera a que quede libre la `Tabla_Alertas`. Al mismo tiempo, el Hilo 2 ha bloqueado la `Tabla_Alertas` y espera a que quede libre la `Tabla_Ciudades` (¡exactamente igual que vimos en MySQL InnoDB con las transacciones!). Ambos se quedan esperando el uno al otro hasta el fin de los tiempos.
   - **En Promesas / Futuros (Scala / JS / Python):** Creas la `Promesa A` que dentro de su código hace `await Promesa B`, y la `Promesa B` hace `await Promesa A`. Ninguna de las dos se resolverá jamás y tu petición se quedará colgada en silencio sin dar ningún error de sintaxis.
2. **Las Tareas Zombi (*Orphaned / Zombie Tasks* — Aviso de la Lámina 11):**
   - Recuerda lo que advierte el robot al pie de la **Lámina 11**: *"Un trabajo ya iniciado puede continuar aunque otra rama falle"*.
   - Si en JavaScript haces `await Promise.all([subirFotoSatelite(), guardarEnBaseDeDatos()])` y `subirFotoSatelite()` falla al milisegundo 10, `Promise.all` lanza el error inmediatamente hacia tu `catch`, **¡pero `guardarEnBaseDeDatos()` YA HABÍA EMPEZADO y sigue corriendo como un zombi en segundo plano hasta terminar!** Si no tienes esto en mente, puedes creer que toda la operación se abortó cuando en realidad la segunda mitad sí escribió en la base de datos.

---

### 6.4. ¿Por qué las Mónadas y la Inmutabilidad de Scala nos salvan la vida frente al caos concurrente?

Ahora todo el rompecabezas encaja y cobra sentido por qué las **15 láminas de esta carpeta** están centradas en **Scala, sus `Future` inmutables y las Mónadas**:

1. **Cuando trabajas con variables mutables compartidas (`var`, objetos globales modificados desde distintos hilos o callbacks)**, la concurrencia es un campo de minas lleno de *Race Conditions* difíciles de reproducir.
2. **Cuando trabajas con el modelo Funcional y Monádico de Scala (`Future`, `map`, `flatMap`, `for...yield`, `IO`)**:
   - **Ningún hilo modifica variables de otro hilo.**
   - La Estación 1 produce un valor **inmutable** (`Coordenadas`) dentro de un `Future` y se lo entrega por tubería (`flatMap`) a la Estación 2, que produce otro valor **inmutable** (`Temperatura`), y al final `zip` / `Promise.all` recoge los resultados sin que nadie haya pisado la memoria de nadie.

---

## 🎓 Resumen Ejecutivo: Las 5 Reglas de Oro para llevarte a Casa

1. **`Future` $\neq$ `Promise` $\neq$ `Callback` $\neq$ `flatMap`:**
   - **`Future`** es el ticket de lectura del resultado que llegará.
   - **`Promise`** (en Scala) o `resolve/reject` (en JS) es el bolígrafo del Chef que completa ese resultado una única vez.
   - **`Callback`** es cualquier función que pasas como argumento (puede ser 100% síncrona como `List(1,2).map(...)` o asíncrona como `onComplete`).
   - **`flatMap`** (o `await` / `.then`) es el enchufe que conecta dos operaciones con contexto sin crear cajas anidadas `Future[Future[B]]`.
2. **Una Mónada NO tiene nada de misterioso ni exige asincronía:**
   - Es simplemente un contenedor con contexto (`Option`, `Either`, `List`, `Future`, `Promise`) que sabe meter un valor (`pure`) y encadenar pasos que devuelven otro contenedor del mismo tipo (`flatMap`) cumpliendo 3 leyes de sentido común.
   - **La mónada define cómo se componen los pasos; el Runtime/VM decide cómo se ejecutan.**
3. **Cocinar ya (*Eager*) vs Describir la receta (*Lazy*):**
   - `Scala Future` y `JS Promise` **empiezan a trabajar en el instante en que se crean**.
   - `Cats Effect IO` (en Scala) y los objetos `Coroutine` (en Python) **son solo recetas en papel** que no hacen nada hasta que el runtime las ejecuta o les haces `await`.
4. **La Concurrencia depende de las tripas de la Máquina Virtual (VM) y del Hardware:**
   - **JavaScript (V8 / Node.js)** tiene **1 solo hilo**: no da paralelismo de CPU, sino un **ilusionismo artesanal** (*Event Loop* + I/O del sistema operativo) donde el único hilo salta de tarea en tarea en cada `await`.
   - **Python (CPython) y Ruby (CRuby)** tienen hilos reales del SO pero atados por un candado global (**GIL / GVL**) que impide usar varios núcleos a la vez con hilos normales (necesitan multiproceso o *Ractors*).
   - **La JVM (Java / Scala), Go y C** sí desatan el **Paralelismo Real de Hardware**, ejecutando tus tareas simultáneamente en todos los núcleos físicos del procesador.
5. **Pensar en Concurrente exige disciplina:**
   - Encadenar con `flatMap` / `await` ejecuta **en serie (uno detrás de otro)**; para ejecutar tareas independientes a la vez debes lanzarlas antes y agruparlas con **`Future.zip` (Scala)**, **`Promise.all` (JS)** o **`asyncio.gather` (Python)**.
   - Incluso en un solo hilo (JS/Python), **un `await` es un punto de suspensión donde el mundo exterior puede cambiar debajo de tus pies**: prefiere siempre datos inmutables devueltos por promesas antes que mutar variables compartidas.

