# ⏳ Guía Maestra de Asincronía, Promises, `async/await` y el Event Loop
### Del Restaurante a JavaScript (y otros lenguajes), y del Código al Aquí y Ahora

> **Basado en la colección de 20 láminas ilustradas de `asyncronia_reflexiones`**  
> *Hilo conductor práctico:* Consultando una API meteorológica (`ciudad` $\rightarrow$ `temperatura`) paso a paso en **JavaScript** (Callbacks, Promises, `async/await`, DOM, Event Loop, Microtareas y Web Workers), comparado con **Java, Scala, Python, C/C++, Go y Rust**.

---

## 🧭 Prólogo: Por qué la Asincronía parece caótica (y cómo ordenarla en tu mente)

Cuando alguien empieza a programar, su mente piensa de manera **secuencial y lineal**:
1. Pido la línea 1.
2. Cuando termina la línea 1, se ejecuta la línea 2.
3. Cuando termina la línea 2, se ejecuta la línea 3.

Este modelo mental funciona de maravilla cuando sumamos dos números en memoria (`2 + 2`), porque el procesador tarda **menos de un nanosegundo** en hacerlo. Pero en el momento en que nuestro programa necesita salir al exterior —por ejemplo, **pedir a una API meteorológica qué temperatura hace hoy en Murcia** o hacer una consulta SQL a una base de datos al otro lado del océano—, nos chocamos contra un muro físico: **el tiempo de espera**.

Para un procesador moderno que ejecuta miles de millones de ciclos por segundo, esperar **200 milisegundos** a que un servidor responda por red equivale, a escala humana, a quedarse mirando una puerta cerrada durante **6 años**. Si el navegador web se quedara bloqueado esperando esa respuesta sin hacer nada más:
* El cursor del ratón se congelaría.
* Los botones dejarían de responder a los clics.
* Las animaciones se detendrían en seco.
* El usuario pensaría que la página se ha colgado y cerraría la pestaña.

Para evitar este desastre nació la **programación asíncrona**. En este manual vamos a poner orden absoluto en esa aparente complejidad. No daremos **nada por sabido**: recorreremos las **20 láminas** de la presentación ordenadas en bloques lógicos, utilizaremos siempre un mismo ejemplo rector en **JavaScript** (pedir la temperatura de una ciudad a una API) evolucionándolo desde los antiguos *Callbacks* hasta las *Promises*, `async/await` y el funcionamiento interno del *Event Loop*, y finalmente veremos cómo resuelven este mismo reto otros lenguajes de la industria.

---

## 📑 Índice de Contenidos

1. [Acto 1: ¿Qué es realmente una API? El Contrato, la Cocina y el Mito de Internet (Láminas 1 y 2)](#acto-1-qué-es-realmente-una-api-el-contrato-la-cocina-y-el-mito-de-internet-láminas-1-y-2)
2. [Acto 2: El Caso Rector — De la Web a los Datos del Clima y al DOM (Lámina 3)](#acto-2-el-caso-rector--de-la-web-a-los-datos-del-clima-y-al-dom-lámina-3)
3. [Acto 3: Mientras llega el Plato, la Vida Continúa — De los Callbacks a las Promises (Láminas 4 y 5)](#acto-3-mientras-llega-el-plato-la-vida-continúa--de-los-callbacks-a-las-promises-láminas-4-y-5)
   - [3.1. Nivel 1: La era de los Callbacks y el "Callback Hell"](#31-nivel-1-la-era-de-los-callbacks-y-el-callback-hell)
   - [3.2. Nivel 2: Nace la Promise (El ticket del restaurante)](#32-nivel-2-nace-la-promise-el-ticket-del-restaurante)
4. [Acto 4: `async` y `await` al Desnudo — Esperar sin Bloquear y Pintar el DOM (Láminas 6 y 7)](#acto-4-async-y-await-al-desnudo--esperar-sin-bloquear-y-pintar-el-dom-láminas-6-y-7)
   - [4.1. ¿Qué hace exactamente la palabra `async`?](#41-qué-hace-exactamente-la-palabra-async)
   - [4.2. ¿Qué se pausa realmente cuando ponemos `await`?](#42-qué-se-pausa-realmente-cuando-ponemos-await)
   - [4.3. Las dos trampas mortales de `fetch` y `async/await`](#43-las-dos-trampas-mortales-de-fetch-y-asyncawait)
5. [Acto 5: El Motor Oculto de JavaScript — El Event Loop, Call Stack y Microtareas (Lámina 8)](#acto-5-el-motor-oculto-de-javascript--el-event-loop-call-stack-y-microtareas-lámina-8)
   - [5.1. Las 4 piezas de la maquinaria del navegador](#51-las-4-piezas-de-la-maquinaria-del-navegador)
   - [5.2. El reto mental del orden de ejecución (Traza paso a paso)](#52-el-reto-mental-del-orden-de-ejecución-traza-paso-a-paso)
6. [Acto 6: Paréntesis Humano — Presencia, Sincronía y Escucha Reparadora (Láminas 9 y 10)](#acto-6-paréntesis-humano--presencia-sincronía-y-escucha-reparadora-láminas-9-y-10)
7. [Acto 7: Desmontando Mitos — APIs Síncronas, Bloqueo y Tiempo Real (Láminas 11 y 12)](#acto-7-desmontando-mitos--apis-síncronas-bloqueo-y-tiempo-real-láminas-11-y-12)
8. [Acto 8: Las Cuatro Dimensiones — Asincronía, Concurrencia, Paralelismo y Multithread (Lámina 13)](#acto-8-las-cuatro-dimensiones--asincronía-concurrencia-paralelismo-y-multithread-lámina-13)
9. [Acto 9: JavaScript Avanzado — Concurrencia con `Promise.all` y Paralelismo con Web Workers (Lámina 16)](#acto-9-javascript-avanzado--concurrencia-con-promiseall-y-paralelismo-con-web-workers-lámina-16)
10. [Acto 10: La Gran Comparativa Políglota — El Caso del Clima en otros Lenguajes vs JavaScript (Láminas 14, 15, 17 y 18)](#acto-10-la-gran-comparativa-políglota--el-caso-del-clima-en-otros-lenguajes-vs-javascript-láminas-14-15-17-y-18)
    - [10.1. Java (`CompletableFuture` e Hilos Virtuales) y Scala (`Future`) vs JS](#101-java-completablefuture-e-hilos-virtuales-y-scala-future-vs-js)
    - [10.2. Python (`asyncio`, `threading`, `multiprocessing` y el GIL) vs JS](#102-python-asyncio-threading-multiprocessing-y-el-gil-vs-js)
    - [10.3. C (`libuv`) y C++20 (`std::future` y `co_await`) vs JS](#103-c-libuv-y-c20-stdfuture-y-co_await-vs-js)
    - [10.4. Go (`goroutines` y canales) y Rust (`Future` y Tokio) vs JS](#104-go-goroutines-y-canales-y-rust-future-y-tokio-vs-js)
11. [Acto 11: Arquitectura en Producción y Cierre Filosófico (Láminas 19 y 20)](#acto-11-arquitectura-en-producción-y-cierre-filosófico-láminas-19-y-20)

---

## Acto 1: ¿Qué es realmente una API? El Contrato, la Cocina y el Mito de Internet (Láminas 1 y 2)

<p align="center">
  <img src="1. APIs, tiempo y presencia-1.png" alt="1. APIs, tiempo y presencia" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

<p align="center">
  <img src="2. La API_ una puerta con contrato-4.png" alt="2. La API: una puerta con contrato" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 1.1. La metáfora del restaurante y el contrato
Una **API** (*Application Programming Interface* o Interfaz de Programación de Aplicaciones) no es un servidor mágico en la nube: **es una puerta con un contrato**.

Imagina que entras en un restaurante:
* **La Cocina (Complejidad interna):** Dentro hay hornos industriales, cuchillos, recetas secretas, proveedores de suministros y cocineros trabajando bajo presión. Como cliente, **tú no tienes permiso para entrar en la cocina, ni necesitas saber a qué temperatura hierve el caldo**.
* **La Carta y el Camarero (La API):** Es la interfaz pública. El contrato define tres reglas estrictas:
  1. **Qué puedes pedir** (ej. *"Dame la temperatura actual de una ciudad"*).
  2. **Cómo debes pedirlo** (ej. *"Pásame el nombre de la ciudad en texto: `ciudad=Murcia`"*).
  3. **Qué respuesta puedes recibir** (ej. *"Te devolveré un objeto con los grados centígrados: `22 °C`, o un mensaje de error si esa ciudad no existe"*).

### 1.2. Aclaración crítica sobre la Lámina 2: ¿Por qué dice *"Puede ser local o remota; no necesita Internet"*?

En la esquina inferior izquierda de la Lámina 2 aparece una frase con un icono de Wi-Fi tachado que suele desconcertar a primera vista:
> *"API = interfaz de programación de aplicaciones. Puede ser local o remota; no necesita Internet."*

**¿Está mal la lámina o a qué se refiere exactamente?**  
En el lenguaje coloquial, hoy en día casi todo el mundo llama "API" a una **Web API remota** (un servidor al otro lado de Internet al que llamamos por HTTP). Sin embargo, en ingeniería informática, el concepto de **API es mucho más amplio** y abarca tres escenarios donde **no hace falta salir a Internet público**:

1. **Escenario A — Una API en nuestra Intranet o Red Local (LAN):**
   * Tal y como bien intuías, puedes tener un servidor de API corriendo en la red privada de tu empresa o universidad (tu **Intranet**, por ejemplo en `http://192.168.1.50:8080/api/clima`), o incluso levantado en tu propio ordenador (`http://localhost:3000/api/clima`).
   * Si se corta el cable de fibra óptica de tu calle y te quedas sin Internet hacia el exterior, tu aplicación **sigue comunicándose perfectamente con esa API** a través del router local o la red interna.
2. **Escenario B — Las APIs internas del Navegador o del Sistema Operativo (APIs locales):**
   * Cuando en JavaScript escribes `document.querySelector("#clima")` (la **API del DOM**), o `localStorage.setItem("ciudad", "Murcia")` (la **Web Storage API**), o `Math.max(3, 8)`, **estás llamando a una API**.
   * Son puertas con contrato que el navegador te ofrece dentro de la memoria RAM de tu propia máquina. No viajan por ningún cable de red.
3. **Escenario C — Una API pública en Internet:**
   * Cuando llamas a `https://api.open-meteo.com/...`, ahí **sí** estás consumiendo una API remota a través de Internet público y necesitas conexión exterior.

```mermaid
flowchart TD
    API["¿Qué es una API?\n(Puerta con Contrato: Entrada -> Operación -> Resultado)"]
    
    API --> Local["1. API Local en Memoria\n(Sin red alguna)\nEj: DOM API, Math.max, FileSystem API"]
    API --> Intranet["2. API Remota en Intranet / Localhost\n(Con red local, SIN Internet exterior)\nEj: http://192.168.1.10/api/clima"]
    API --> Internet["3. API Remota en Internet\n(Necesita salida a Internet público)\nEj: https://api.weather.com/v1/clima"]
```

En nuestro código JavaScript, así se ven los tres tipos de contrato:

```javascript
// 1. API Local en memoria (No usa red en absoluto):
const temperaturaMaxima = Math.max(18, 22, 24); // Devuelve 24 al instante

// 2. API en tu propia máquina o Intranet de la empresa (Usa red local, no requiere Internet exterior):
// fetch("http://192.168.1.50:3000/api/clima?ciudad=Murcia");

// 3. API Remota en Internet público (Requiere conexión a Internet):
// fetch("https://api.ejemplo-meteorologia.com/clima?ciudad=Murcia");
```

---

## Acto 2: El Caso Rector — De la Web a los Datos del Clima y al DOM (Lámina 3)

<p align="center">
  <img src="3. Del clic a los datos en pantalla-2.png" alt="3. Del clic a los datos en pantalla" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 2.1. El viaje completo de nuestra consulta meteorológica
A partir de aquí, todo nuestro manual girará en torno al ejemplo exacto de la Lámina 3: **queremos pasarle el nombre de una ciudad (`"Murcia"`) a una API y mostrar su temperatura (`22 °C`) en la pantalla del usuario.**

Observa los **5 pasos** que ocurren desde que el usuario hace clic hasta que ve el número en pantalla:

1. **Interacción en la Web:** El usuario elige la ciudad *"Murcia"* y pulsa el botón **Consultar**.
2. **Petición desde JavaScript (`fetch`):** Nuestro código JavaScript invoca la función `fetch(...)`, que construye una petición HTTP y la envía hacia el servidor de la API.
3. **Procesamiento en la API:** El servidor de la API recibe `"Murcia"`, consulta su base de datos o estación meteorológica y prepara la respuesta.
4. **Llegada de los datos en formato JSON:** La API no nos devuelve una página web bonita ni colores; nos devuelve **datos puros estructurados en texto JSON** (*JavaScript Object Notation*):
   ```json
   {
     "ciudad": "Murcia",
     "temperatura": 22
   }
   ```
5. **Actualización del DOM:** Nuestro código JavaScript recibe ese JSON, extrae el número `22` y modifica el **DOM** (*Document Object Model*).

> [!NOTE]
> **¿Qué es exactamente el DOM?**  
> Cuando el navegador lee tu archivo `.html`, construye en la memoria RAM un árbol de objetos vivos llamado **DOM**. Si desde JavaScript cambias una rama de ese árbol en memoria (por ejemplo, cambiando el texto de una etiqueta `<p id="clima">`), el motor gráfico del navegador redibuja automáticamente la pantalla en una fracción de segundo sin tener que recargar toda la página web.

---

## Acto 3: Mientras llega el Plato, la Vida Continúa — De los Callbacks a las Promises (Láminas 4 y 5)

<p align="center">
  <img src="4. Mientras llega el plato, sigue la vida-3.png" alt="4. Mientras llega el plato, sigue la vida" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

<p align="center">
  <img src="5. Teléfono, WhatsApp y correo-7.png" alt="5. Teléfono, WhatsApp y correo" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 3.1. La intuición humana: Teléfono vs WhatsApp
Como ilustran las láminas 4 y 5, cuando pides un plato de espaguetis en un restaurante (o pides la temperatura de Murcia a una API), **el plato no aparece por arte de magia en 0 segundos**. Tarda un tiempo en cocinarse.

Si la comunicación fuera **síncrona bloqueante**, sería como quedarte **congelado mirando fijamente al camarero sin poder pestañear, beber agua ni leer un libro** hasta que vuelva de la cocina con el plato.  
Con la **asincronía** (como cuando envías un WhatsApp o un correo electrónico), haces el pedido, el camarero se marcha a la cocina y **tú sigues haciendo tu vida** (lees un libro, conversas, haces scroll en la página web) hasta que el camarero te avisa: *"¡Tu plato ya está listo!"*.

En JavaScript, la forma de gestionar este *"avísame cuando el plato esté listo"* ha evolucionado en **tres grandes etapas históricas**. Vamos a programar exactamente la misma petición de temperatura de una ciudad en las tres etapas para que entiendas por qué existe cada una.

---

### 3.2. Nivel 1: La era de los Callbacks (y por qué acababa en el "Callback Hell")

Un **Callback** (función de retorno) es literalmente darle tu número de teléfono al camarero: le pasas **una función como argumento** a otra función para que la ejecute en el futuro cuando los datos lleguen.

```javascript
// ============================================================================
// ETAPA 1: CON CALLBACKS (Estilo clásico de JavaScript antes de 2015)
// ============================================================================

// Simulamos una función que pide la temperatura a la API y recibe un callback
function pedirTemperaturaConCallback(ciudad, callbackExito, callbackError) {
  console.log(`1. [Camarero] Pidiendo a la cocina el clima de ${ciudad}...`);

  // setTimeout simula los 1.5 segundos que tarda la red en responder
  setTimeout(() => {
    if (ciudad === "CiudadFantasma") {
      callbackError(new Error("404: Ciudad no encontrada en el mapa"));
    } else {
      const respuestaJSON = { ciudad: ciudad, temperatura: 22 };
      callbackExito(respuestaJSON); // ¡Llamamos de vuelta cuando el plato está listo!
    }
  }, 1500);
}

// --- ¿Cómo se usa? ---
console.log("A. Antes de pedir el clima");

pedirTemperaturaConCallback(
  "Murcia",
  function (datos) {
    console.log(`3. [Aviso recibido] En ${datos.ciudad} hace ${datos.temperatura} °C`);
  },
  function (error) {
    console.error("Error:", error.message);
  }
);

console.log("2. Mientras llega el clima de Murcia, el navegador sigue vivo y libre.");
```

**¿Cuál era el problema de los Callbacks?**  
Imagina que primero quieres pedir la temperatura de **Murcia**, y cuando llegue, usar ese dato para pedir la de **Madrid**, y cuando llegue, pedir la de **Valencia**. Tus funciones empiezan a anidarse unas dentro de otras formando una pirámide hacia la derecha conocida como el **Callback Hell (El Infierno de los Callbacks)**:

```javascript
// ❌ EL TEMIDO CALLBACK HELL (Difícil de leer, mantener y capturar errores)
pedirTemperaturaConCallback("Murcia", (datosMurcia) => {
  pedirTemperaturaConCallback("Madrid", (datosMadrid) => {
    pedirTemperaturaConCallback("Valencia", (datosValencia) => {
      console.log(`Murcia: ${datosMurcia.temperatura}, Madrid: ${datosMadrid.temperatura}, Valencia: ${datosValencia.temperatura}`);
    }, manejarError3);
  }, manejarError2);
}, manejarError1);
```

---

### 3.3. Nivel 2: Nace la `Promise` (El ticket o recibo del pedido)

Para solucionar el caos de los callbacks, JavaScript introdujo el objeto **`Promise` (Promesa)**.

Volvamos a la Lámina 4:
$$\text{Pedido} \approx \text{Petición} \quad \longrightarrow \quad \text{Plato pendiente} \approx \mathbf{\text{Promise}} \quad \longrightarrow \quad \text{Llegada} \approx \text{Resultado disponible}$$

Una **Promise** es como ese **buscador electrónico o ticket** que te dan en un restaurante cuando pides comida:
* En el instante en que llamas a `fetch("/api/clima?ciudad=Murcia")`, el navegador **no tiene la temperatura todavía**, pero te entrega **al instante** un objeto `Promise`.
* Esa promesa es un contenedor para un valor futuro que atraviesa **3 estados posibles**:

```mermaid
stateDiagram-v2
    [*] --> Pending: Llamamos a fetch('...ciudad=Murcia')
    
    state "Pending (Pendiente)\nLa cocina está preparando el dato" as Pending
    state "Fulfilled / Resolved (Cumplida)\nLlegó el JSON: { ciudad: 'Murcia', temperatura: 22 }" as Fulfilled
    state "Rejected (Rechazada)\nSe cayó la red o hubo un fallo" as Rejected

    Pending --> Fulfilled: Éxito -> Se ejecuta .then() o continúa el await
    Pending --> Rejected: Fallo -> Se ejecuta .catch()
```

1. **`pending` (Pendiente):** Estado inicial. La petición está viajando por la red.
2. **`fulfilled` (Cumplida / Resuelta):** La API respondió con éxito. El plato está en la mesa.
3. **`rejected` (Rechazada):** Algo falló (el servidor se apagó o se cortó el Wi-Fi).

Veamos en código cómo se construye una Promesa por dentro y cómo se consume con `.then()` y `.catch()`:

```javascript
// ============================================================================
// ETAPA 2: CON PROMISES (.then / .catch)
// ============================================================================

function pedirTemperaturaConPromesa(ciudad) {
  // Devolvemos un objeto Promise inmediatamente (el "ticket" del pedido)
  return new Promise((resolve, reject) => {
    console.log(`[Promesa en estado PENDING] Consultando API para ${ciudad}...`);

    setTimeout(() => {
      if (!ciudad) {
        // Si algo falla, pasamos la promesa a estado REJECTED
        reject(new Error("Debes indicar el nombre de una ciudad"));
      } else {
        // Si todo va bien, pasamos la promesa a estado FULFILLED con el dato
        resolve({ ciudad: ciudad, temperatura: 22, estado: "Parcialmente nublado" });
      }
    }, 1000);
  });
}

// Consumiendo la promesa con encadenamiento limpio (.then y .catch):
pedirTemperaturaConPromesa("Murcia")
  .then((datos) => {
    console.log(`¡Promesa cumplida! En ${datos.ciudad} hace ${datos.temperatura} °C`);
  })
  .catch((error) => {
    console.error("La promesa fue rechazada:", error.message);
  })
  .finally(() => {
    console.log("Operación finalizada (ocultamos la ruleta de 'Cargando...')");
  });
```

---

## Acto 4: `async` y `await` al Desnudo — Esperar sin Bloquear y Pintar el DOM (Láminas 6 y 7)

<p align="center">
  <img src="6. Async y await_ esperar sin bloquear-6.png" alt="6. Async y await: esperar sin bloquear" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

<p align="center">
  <img src="7. Del resultado al DOM_ un ejemplo mínimo-8.png" alt="7. Del resultado al DOM: un ejemplo mínimo" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 4.1. ¿Qué son realmente `async` y `await`?
Aunque las Promesas con `.then()` eran mucho mejores que los callbacks, leer cadenas largas de `.then().then().then()` seguía siendo menos natural para el cerebro humano que leer código de arriba abajo.

Por eso se crearon las palabras clave **`async`** y **`await`**.  
> [!IMPORTANT]
> **Verdad fundamental:** `async` y `await` **NO sustituyen a las Promesas**. Por debajo siguen siendo 100% Promesas. Son lo que llamamos *azúcar sintáctico* (*syntactic sugar*): una forma de **escribir código asíncrono basado en Promesas con la apariencia limpia y legible de código síncrono de toda la vida**.

Desglosemos las **3 reglas de oro** de la Lámina 6:

1. **Qué hace `async`:** Al colocar la palabra `async` delante de una función (`async function cargarClima(ciudad)`), obligas a que esa función **devuelva siempre una `Promise` automáticamente**.
2. **Qué hace `await`:** Cuando el motor de JavaScript llega a la palabra `await` delante de una Promesa (`const r = await fetch(...)`), **congela y suspende la ejecución DE ESA FUNCIÓN concreta** hasta que la Promesa se resuelva o se rechace.
3. **La magia del no-bloqueo:**  
   **¡Solo se pausa esa función `async`, NO todo el hilo principal del navegador!**  
   Como se ve en la parada de autobús de la Lámina 6, mientras la función `async` está sentada en el banco esperando el autobús de la API, el robot del navegador (el hilo principal) sigue atendiendo clics del ratón, reproduciendo animaciones y respondiendo al teclado del usuario.

---

### 4.2. El Ejemplo Completo comentado línea a línea (Lámina 7 ampliada con `ciudad`)

Veamos el código de la Lámina 7 adaptado exactamente a nuestro caso donde pasamos la **`ciudad`** por parámetro y actualizamos el DOM:

```html
<!-- HTML previo en nuestra página web -->
<div class="tarjeta-clima">
  <input id="input-ciudad" type="text" value="Murcia" />
  <button id="btn-consultar">Consultar Temperatura</button>
  <p id="clima">Pulsa consultar para ver la temperatura</p>
</div>
```

```javascript
// ============================================================================
// ETAPA 3: ASYNC / AWAIT + FETCH + ACTUALIZACIÓN DEL DOM
// ============================================================================

async function cargarTemperatura(ciudad) {
  // 1. Seleccionamos el elemento <p id="clima"> del DOM
  const salida = document.querySelector("#clima");

  // 2. Damos feedback visual inmediato al usuario antes de salir a la red
  salida.textContent = `Cargando temperatura de ${ciudad}...`;

  try {
    // 3. PRIMER AWAIT: Enviamos la petición HTTP con fetch()
    // encodeURIComponent protege si la ciudad tiene espacios o tildes (ej. "San Sebastián")
    const url = `/api/clima?ciudad=${encodeURIComponent(ciudad)}`;
    const r = await fetch(url);

    // 4. VALIDACIÓN DE ESTADO HTTP (¡Imprescindible!)
    if (!r.ok) {
      throw new Error("Error HTTP " + r.status);
    }

    // 5. SEGUNDO AWAIT: Leemos y convertimos el cuerpo de la respuesta de texto JSON a objeto JS
    // Espera recibir: { "ciudad": "Murcia", "temperatura": 22 }
    const d = await r.json();

    // 6. Actualizamos el DOM con el dato real recibido
    salida.textContent = `${d.ciudad} · ${d.temperatura} °C`;

  } catch (e) {
    // 7. Si se cortó la red, si hubo un HTTP 404/500 o si el JSON era inválido, caemos aquí:
    console.error("Fallo al obtener el clima:", e);
    salida.textContent = `No se pudo cargar la temperatura de ${ciudad}`;
  }
}

// Conectamos el botón del HTML con nuestra función asíncrona:
document.querySelector("#btn-consultar").addEventListener("click", () => {
  const ciudadElegida = document.querySelector("#input-ciudad").value;
  cargarTemperatura(ciudadElegida);
});
```

---

### 4.3. Las 3 preguntas que todo buen estudiante se hace al ver este código

#### Pregunta 1: ¿Por qué hay DOS `await` seguidos (`await fetch` y luego `await r.json()`)?
Porque una respuesta HTTP a través de la red llega en **dos fases**:
1. **`await fetch(url)`** se resuelve en cuanto llegan las **cabeceras HTTP** (*headers*) y el código de estado (`200 OK`, `404 Not Found`), **antes** de que haya terminado de descargarse todo el cuerpo de datos.
2. **`await r.json()`** lee el flujo de bytes del cuerpo a medida que termina de llegar por el cable y lo transforma en un objeto de JavaScript. Como leer esos bytes lleva tiempo, `r.json()` también devuelve una Promesa y necesita su propio `await`.

#### Pregunta 2: ¿Por qué hace falta `if (!r.ok) throw new Error(...)` si ya tenemos un `try / catch`?
Fíjate en la nota de la esquina inferior de la Lámina 7:
> *"fetch no rechaza automáticamente por un HTTP 404 o 500."*

Para `fetch`, si el servidor responde con un error `404 (Ciudad no encontrada)` o `500 (Fallo interno del servidor)`, **la comunicación por red ha sido un éxito** (el servidor contestó), por lo que la Promesa de `fetch` **NO se rechaza** y no salta al `catch`.  
Solo comprobando `if (!r.ok)` (que es `true` únicamente cuando el código HTTP está entre `200` y `299`) podemos lanzar el error manualmente para que salte al bloque `catch`.

#### Pregunta 3: Si pongo `async` delante de una función que hace un cálculo matemático gigante, ¿se vuelve no bloqueante?
**¡NO!** Como advierte la viñeta de la roca pesada en la Lámina 6:
> ⚠️ *"async no vuelve no bloqueante un cálculo pesado: el código síncrono sigue ocupando el hilo."*

```javascript
// ❌ TRAMPA MORTAL: Aunque tenga la palabra 'async', dentro NO hay espera de red,
// sino un bucle síncrono de 5.000 millones de vueltas que CONGELARÁ la página web entera:
async function calculoFalsoAsincrono() {
  let suma = 0;
  for (let i = 0; i < 5_000_000_000; i++) {
    suma += i; // El hilo principal está secuestrado empujando la roca
  }
  return suma;
}
```

---

## Acto 5: El Motor Oculto de JavaScript — El Event Loop, Call Stack y Microtareas (Lámina 8)

<p align="center">
  <img src="8. El event loop_ un camarero que coordina-5.png" alt="8. El event loop: un camarero que coordina" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 5.1. ¿Cómo puede JavaScript hacer varias cosas si tiene UN SOLO hilo principal?
Esta es la joya de la corona de las entrevistas técnicas de JavaScript.  
Si el motor de JavaScript en el hilo principal solo puede ejecutar **una instrucción cada vez**, ¿quién vigila la red mientras tanto y cómo sabe cuándo retomar la función después del `await`?

La respuesta está en la arquitectura del navegador ilustrada en la Lámina 8, compuesta por **4 piezas clave** coordinadas por un director de orquesta llamado **Event Loop (Bucle de Eventos)**:

```mermaid
flowchart TD
    subgraph Navegador["Entorno del Navegador / Runtime"]
        CS["1. Pila de Ejecución (Call Stack)\nAquí corre tu código JS línea a línea\n(Una sola cosa a la vez)"]
        WebAPIs["2. APIs del Navegador (Hilos en C++)\nGestionan la red (fetch), temporizadores (setTimeout)\ny eventos del DOM fuera de JS"]
        Micro["3. Cola de Microtareas (VIP)\nContinuaciones de Promises (.then y código tras await)"]
        Macro["4. Cola de Tareas / Macrotareas\nEventos de clic, setTimeout, setInterval"]
        EL(("EVENT LOOP\nEl Camarero Coordinador"))
        Render["Motor de Renderizado\nRepintar el DOM en pantalla"]
    end

    CS -->|"1. Llama a fetch('/api/clima')"| WebAPIs
    WebAPIs -->|"2. Al llegar el JSON de la red,\nencola la continuación"| Micro
    EL -->|"3. ¿Está vacía la Pila (Call Stack)?\nPaso 1: Vacía TODAS las Microtareas"| Micro
    Micro --> CS
    EL -->|"Paso 2: Oportunidad de Renderizar"| Render
    EL -->|"Paso 3: Toma 1 Tarea normal"| Macro
    Macro --> CS
```

1. **La Pila de Ejecución (*Call Stack*):** Es la mesa de trabajo de JavaScript. Allí se colocan las funciones que se están ejecutando ahora mismo.
2. **Las APIs del Navegador (*Web APIs*):** El navegador (Chrome, Firefox, Safari) está escrito en C++ y **sí tiene otros hilos internos**. Cuando JavaScript llama a `fetch("/api/clima?ciudad=Murcia")`, le delega ese trabajo al subsistema de red del navegador y se desentiende.
3. **La Cola de Microtareas (*Microtask Queue* - La fila VIP):** Cuando la red termina de descargar la temperatura de Murcia, el navegador **no puede interrumpir a lo bruto** lo que JavaScript esté haciendo en la Pila. En su lugar, mete "lo que había debajo del `await`" en una bandeja VIP llamada **Cola de Microtareas**.
4. **La Cola de Tareas (*Task Queue / Macrotasks*):** Una bandeja normal donde esperan los eventos de clic del ratón o los `setTimeout`.
5. **El Event Loop (El Camarero Coordinador):** Es un vigilante en bucle infinito con una regla estricta:
   * **Regla 1:** Mientras la Pila de Ejecución (*Call Stack*) tenga código síncrono corriendo, **nadie entra**.
   * **Regla 2:** En el milisegundo exacto en que la Pila queda vacía, el Event Loop mira primero la **Cola de Microtareas (Promises / `await`)** y las ejecuta **todas** hasta vaciar la bandeja VIP.
   * **Regla 3:** Le da oportunidad al navegador de **renderizar** los cambios visuales en el DOM.
   * **Regla 4:** Toma la siguiente tarea de la **Cola de Tareas normales** (ej. un clic o un `setTimeout`) y vuelve a empezar.

---

### 5.2. El reto mental del orden de ejecución (Traza paso a paso)

Observa este pequeño fragmento de código con nuestra API del clima. **Intenta adivinar en qué orden exacto saldrán los números del 1 al 5 en la consola**:

```javascript
async function consultarMurcia() {
  console.log("2. [Dentro de async] Justo antes del await");

  // Simulamos que fetch devuelve una promesa resuelta con 22 °C
  const datos = await Promise.resolve({ ciudad: "Murcia", temperatura: 22 });

  // ¡ATENCIÓN! Todo lo que está debajo de un 'await' se convierte en una MICROTAREA
  console.log(`4. [Tras el await - Microtarea] Clima recibido: ${datos.ciudad} tiene ${datos.temperatura} °C`);
}

console.log("1. [Síncrono] Inicio del script");

setTimeout(() => {
  console.log("5. [Macrotarea - setTimeout] Temporizador de 0 ms ejecutado");
}, 0);

consultarMurcia();

console.log("3. [Síncrono] Fin del script principal (el hilo no se detuvo)");
```

**¿Por qué sale exactamente `1 -> 2 -> 3 -> 4 -> 5`?**
1. Sale el **`1`** porque es código síncrono directo en la pila.
2. El `setTimeout(..., 0)` se envía a la **Cola de Tareas normales** (para después).
3. Entramos en `consultarMurcia()` y sale el **`2`** de forma síncrona, porque hasta llegar a la palabra `await` la función corre normalmente.
4. Llegamos al **`await`**. La función `consultarMurcia` **se suspende y sale de la pila**, permitiendo que el programa principal continúe en la línea siguiente.
5. Sale el **`3`** (*"Fin del script principal"*).
6. Ahora la Pila de Ejecución ha quedado **totalmente vacía**. El **Event Loop** entra en acción:
   * Mira la bandeja VIP (**Microtareas**, donde espera la continuación del `await`) y la bandeja normal (**Tareas**, donde espera el `setTimeout`).
   * Como las **Microtareas de Promises tienen prioridad absoluta** sobre las tareas normales, ejecuta la continuación de `consultarMurcia` y sale el **`4`**.
   * Finalmente, atiende la cola de tareas normales y sale el **`5`**.

---

## Acto 6: Paréntesis Humano — Presencia, Sincronía y Escucha Reparadora (Láminas 9 y 10)

<p align="center">
  <img src="9. Estar en la conversación-12.png" alt="9. Estar en la conversación" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

<p align="center">
  <img src="10. Tecnología, presencia y escucha reparadora-10.png" alt="10. Tecnología, presencia y escucha reparadora" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### La paradoja entre el buen software y la buena vida
Las láminas 9 y 10 introducen la reflexión filosófica que vimos en clase:
* **En el software:** La asincronía es una bendición. Queremos que nuestro navegador lance una petición a la API y, mientras espera esos 300 milisegundos, aproveche para hacer otras diez tareas en segundo plano.
* **En las relaciones humanas:** Hemos trasladado por error el patrón del *Event Loop* a nuestra vida diaria. Hablamos con alguien mientras miramos notificaciones del móvil, preparamos mentalmente la siguiente respuesta antes de que el otro termine de hablar o dividimos la atención en cinco pestañas mentales abiertas.
* **El valor de la sincronía consciente (*Mindfulness*):** Cuando estás frente a otra persona tomando un café, aquí **no esperamos un dato JSON: nos encontramos con alguien**. Elegir voluntariamente "bloquear nuestro hilo de atención" para escuchar con apertura, dejar espacio para el silencio y estar en el aquí y el ahora convierte la conversación en un acto reparador.

---

## Acto 7: Desmontando Mitos — APIs Síncronas, Bloqueo y Tiempo Real (Láminas 11 y 12)

<p align="center">
  <img src="11. Ejemplos cotidianos de APIs síncronas-11.png" alt="11. Ejemplos cotidianos de APIs síncronas" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

<p align="center">
  <img src="12. Sincronía, bloqueo y tiempo real-9.png" alt="12. Sincronía, bloqueo y tiempo real" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 7.1. ¿Todas las APIs son asíncronas? ¡Por supuesto que no!
Como muestra la Lámina 11, utilizamos **APIs síncronas** constantemente en nuestro día a día. "Síncrono" simplemente significa que **quien hace la llamada espera y obtiene el resultado (o el error) antes de pasar a la siguiente línea de código**:

```javascript
// 1. JavaScript en memoria (API síncrona instantánea):
const maximo = Math.max(3, 8); // Devuelve 8 antes de pasar a la siguiente línea

// 2. Node.js leyendo un archivo de configuración al arrancar (API síncrona bloqueante):
const fs = require("node:fs");
// El hilo de Node se detiene aquí hasta que el disco duro entrega el archivo:
const configTexto = fs.readFileSync("./ciudades.json", "utf-8");
console.log("Archivo leído:", configTexto);
```

### 7.2. Diferencia entre Sincronía, Bloqueo y Tiempo Real (Lámina 12)
Es muy común confundir estos tres términos en ingeniería:

| Concepto | ¿Qué significa realmente? | Ejemplo práctico |
| :--- | :--- | :--- |
| **Sincronía** | Orden lógico: la instrucción siguiente no empieza hasta que la llamada actual entrega su resultado. | `const temp = convertirAFahrenheit(22);` |
| **Bloqueo (*Blocking*)** | Estado del hilo de ejecución: el hilo queda dormido/detenido esperando una operación externa (red o disco) sin poder hacer otro trabajo. | `fs.readFileSync(...)` en Node.js o `requests.get(...)` en Python. |
| **Tiempo Real (*Real-Time*)** | Garantía de **cumplir un plazo temporal estricto (*deadline*)**. Si el resultado llega tarde, el sistema falla (ej. frenos ABS de un coche, brazo robótico en fábrica o control de vuelo de un avión). | Leer sensor $\rightarrow$ calcular $\rightarrow$ mover brazo robótico en $< 5 \text{ ms}$ garantizados. |

> [!WARNING]
> **Una API síncrona NO garantiza tiempo real ni baja latencia.**  
> Que hagas una llamada síncrona bloqueante a un servidor no hace que el servidor responda rápido; de hecho, si el servidor tarda 30 segundos, tu hilo quedará bloqueado y muerto durante 30 segundos enteros.

---

## Acto 8: Las Cuatro Dimensiones — Asincronía, Concurrencia, Paralelismo y Multithread (Lámina 13)

<p align="center">
  <img src="13. Asincronía, concurrencia y paralelismo-13.png" alt="13. Asincronía, concurrencia y paralelismo" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Para dominar tanto JavaScript como cualquier otro lenguaje moderno, necesitas distinguir con precisión quirúrgica los cuatro conceptos del restaurante de la Lámina 13:

1. **Asincronía (Cómo esperamos):**  
   Inicias una operación cuyo resultado llegará más tarde (ej. pedir la temperatura de Murcia) y registras una continuación (`await` / callback) para cuando esté lista, sin detener el programa.
2. **Concurrencia (Cómo organizamos varias tareas en el tiempo):**  
   **UN solo camarero (un solo hilo)** atiende la **Mesa 1** y la **Mesa 2** en el mismo periodo de tiempo: toma nota a la Mesa 1, mientras la cocina prepara el plato va a tomar nota a la Mesa 2, luego sirve el agua a la Mesa 1... Las tareas **progresan solapándose y alternándose**.  
   *¡Gran revelación!* **Puede haber concurrencia con un solo hilo** (así es exactamente como trabaja JavaScript con su Event Loop).
3. **Paralelismo (Ejecución física simultánea):**  
   **DOS cocineros distintos (dos núcleos físicos de CPU: Núcleo 1 y Núcleo 2)** cocinando dos sartenes **exactamente en el mismo instante físico**. Requiere hardware con múltiples núcleos.
4. **Multithread (Múltiples hilos de ejecución):**  
   Un mismo proceso de software abre varios hilos (*threads*: Hilo 1, Hilo 2, Hilo 3) para repartir trabajo. Si hay varios núcleos libres en la CPU, esos hilos se ejecutarán en paralelo.

---

## Acto 9: JavaScript Avanzado — Concurrencia con `Promise.all` y Paralelismo con Web Workers (Lámina 16)

<p align="center">
  <img src="16. JavaScript_ concurrencia y trabajo pesado-14.png" alt="16. JavaScript: concurrencia y trabajo pesado" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 9.1. Secuencial vs Concurrente en JavaScript: El caso de consultar 3 ciudades

Supongamos que nuestra API meteorológica tarda **1 segundo (1000 ms)** en devolver la temperatura de una ciudad. Queremos mostrar en pantalla la temperatura de **Murcia**, **Madrid** y **Tokio**.

Observa la diferencia abismal entre estos dos códigos en JavaScript (parte inferior de la Lámina 16):

```javascript
// Función auxiliar que consulta la temperatura de una ciudad (tarda 1 segundo)
async function pedirClima(ciudad) {
  const r = await fetch(`/api/clima?ciudad=${encodeURIComponent(ciudad)}`);
  if (!r.ok) throw new Error(`Fallo HTTP ${r.status} en ${ciudad}`);
  return await r.json();
}

// ============================================================================
// OPCIÓN A: SECUENCIAL (Uno detrás de otro -> Tarda 1s + 1s + 1s = 3 SEGUNDOS)
// ============================================================================
async function cargarCiudadesSecuencial() {
  console.time("Tiempo Secuencial");

  // ❌ Esperamos a que vuelva Murcia antes de siquiera pedir Madrid:
  const murcia = await pedirClima("Murcia"); // 1 segundo...
  const madrid = await pedirClima("Madrid"); // + 1 segundo...
  const tokio  = await pedirClima("Tokio");  // + 1 segundo...

  console.timeEnd("Tiempo Secuencial"); // ~3000 ms
  console.log(murcia.temperatura, madrid.temperatura, tokio.temperatura);
}

// ============================================================================
// OPCIÓN B: CONCURRENTE CON Promise.all (Las 3 a la vez -> Tarda SOLO 1 SEGUNDO)
// ============================================================================
async function cargarCiudadesConcurrente() {
  console.time("Tiempo Concurrente");

  // ✅ Lanzamos las 3 peticiones HTTP al mismo tiempo y esperamos a que estén las 3:
  const [murcia, madrid, tokio] = await Promise.all([
    pedirClima("Murcia"),
    pedirClima("Madrid"),
    pedirClima("Tokio")
  ]);

  console.timeEnd("Tiempo Concurrente"); // ~1000 ms (¡3 veces más rápido!)
  console.log(murcia.temperatura, madrid.temperatura, tokio.temperatura);
}
```

> [!TIP]
> **¿Cuándo usar `await` secuencial y cuándo `Promise.all`?**  
> * Usa **`await` secuencial** cuando la petición B **depende del resultado** de la petición A (por ejemplo: primero pido a una API de geolocalización en qué ciudad está el usuario, y *cuando me devuelve `"Murcia"`*, pido la temperatura de `"Murcia"`).
> * Usa **`Promise.all([...])`** cuando las peticiones son **independientes entre sí** (ya sabes que quieres `"Murcia"`, `"Madrid"` y `"Tokio"`).

---

### 9.2. ¿Y si en JavaScript necesito hacer un cálculo matemático pesado? (`Web Workers`)
Como vimos en la Lámina 16 (punto 3), `Promise.all` coordina esperas de red, pero **no crea hilos nuevos ni acelera cálculos síncronos**.  
Si después de recibir las temperaturas de 10.000 estaciones meteorológicas necesitas ejecutar un modelo estadístico pesado en JavaScript sin congelar la pantalla del usuario, debes abrir **"otra cocina" (otro hilo real del sistema operativo)** usando un **Web Worker**:

```javascript
// --- ARCHIVO 1: main.js (Cocina Principal / Hilo del DOM) ---
const worker = new Worker("calculo_meteorologico_worker.js");

// Enviamos las 10.000 temperaturas al otro hilo mediante un mensaje:
worker.postMessage({ ciudad: "Murcia", historicoTemperaturas: [22, 24, 19, 25, 31] });

// Escuchamos cuándo el otro hilo termina el trabajo pesado:
worker.onmessage = (evento) => {
  const media = evento.data.promedio;
  // El hilo principal es el ÚNICO que puede tocar el DOM:
  document.querySelector("#clima").textContent = `Media histórica: ${media} °C`;
};
```

```javascript
// --- ARCHIVO 2: calculo_meteorologico_worker.js (Otra Cocina / Hilo Secundario) ---
// ⚠️ Un Web Worker NO tiene acceso a 'document' ni puede tocar el DOM directamente.
self.onmessage = (evento) => {
  const { historicoTemperaturas } = evento.data;

  // Aquí podemos hacer un cálculo intensivo de CPU sin congelar la página web:
  const suma = historicoTemperaturas.reduce((acc, t) => acc + t, 0);
  const promedio = suma / historicoTemperaturas.length;

  // Devolvemos el resultado al hilo principal:
  self.postMessage({ promedio });
};
```

---

## Acto 10: La Gran Comparativa Políglota — El Caso del Clima en otros Lenguajes vs JavaScript (Láminas 14, 15, 17 y 18)

Las láminas 14, 15, 17 y 18 nos muestran cómo abordan la asincronía, los futuros, las corutinas y los hilos otros grandes lenguajes de programación. Para que la comparación sea cristalina, **vamos a resolver exactamente nuestro mismo problema (`ciudad` $\rightarrow$ `temperatura`) en cada uno de ellos y a compararlo cara a cara con JavaScript.**

---

### 10.1. Java y Scala vs JavaScript (Lámina 14)

<p align="center">
  <img src="14. Java y Scala_ varias formas de coordinar-15.png" alt="14. Java y Scala: varias formas de coordinar" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

* **En JavaScript:** Tenemos un solo hilo principal con el Event Loop y objetos `Promise` + `async/await`.
* **En Java:** Históricamente cada petición usaba un hilo del sistema operativo (`Thread` / `ExecutorService`). Para componer resultados asíncronos sin bloquear (el equivalente a la `Promise` de JS), Java introdujo **`CompletableFuture<T>`**. Y desde **Java 21**, introdujo los **Hilos Virtuales (*Virtual Threads*)**: millones de hilos ultraligeros que te permiten escribir código con estilo bloqueante sencillo pero que por debajo liberan el hilo físico del sistema operativo cuando esperan red (¡lo mejor de ambos mundos!).
* **En Scala:** Utiliza **`Future[T]`**, que requiere un **`ExecutionContext`** (un pool de hilos que decide dónde se ejecuta el trabajo) y encadena transformaciones funcionales con `.map` y `.flatMap` (el equivalente al `.then()` de las Promesas de JS).

```java
// ============================================================================
// JAVA (Java 21+): CompletableFuture (como Promise en JS) vs Hilos Virtuales
// ============================================================================
import java.net.URI;
import java.net.http.*;
import java.util.concurrent.CompletableFuture;

public class ClimaJava {
    public static void main(String[] args) {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest req = HttpRequest.newBuilder()
                .uri(URI.create("https://api.ejemplo.com/clima?ciudad=Murcia"))
                .build();

        // 1. Estilo CompletableFuture (Equivalente a Promise.then() en JavaScript):
        CompletableFuture<Void> futuro = client.sendAsync(req, HttpResponse.BodyHandlers.ofString())
                .thenApply(HttpResponse::body)       // Equivalente a .then(r => r.text())
                .thenAccept(json -> System.out.println("Clima en Java: " + json))
                .exceptionally(err -> {              // Equivalente a .catch(e => ...)
                    System.err.println("Error: " + err.getMessage());
                    return null;
                });

        // 2. Estilo Hilos Virtuales (Java 21+): Parece síncrono bloqueante, pero es ultraligero:
        Thread.startVirtualThread(() -> {
            try {
                HttpResponse<String> resp = client.send(req, HttpResponse.BodyHandlers.ofString());
                System.out.println("Respuesta en Hilo Virtual: " + resp.body());
            } catch (Exception e) {
                e.printStackTrace();
            }
        });
    }
}
```

```scala
// ============================================================================
// SCALA: Future + ExecutionContext + map (Equivalente a Promise en JS)
// ============================================================================
import scala.concurrent.{Future, ExecutionContext}
import scala.util.{Success, Failure}

implicit val ec: ExecutionContext = ExecutionContext.global // Decide en qué pool corre

def pedirTemperatura(ciudad: String): Future[Int] = Future {
  // ⚠️ Como avisa la Lámina 14: si aquí dentro haces una lectura bloqueante,
  // estarás ocupando un hilo del ExecutionContext mientras espera.
  22 // Simulamos respuesta de 22 °C para Murcia
}

// Encadenamos con .map (equivalente a .then en JS):
val mensajeFuturo: Future[String] = pedirTemperatura("Murcia").map { temp =>
  s"En Murcia hace $temp °C"
}
```

---

### 10.2. Python vs JavaScript (Lámina 15)

<p align="center">
  <img src="15. Python_ corutinas, hilos y procesos-16.png" alt="15. Python: corutinas, hilos y procesos" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Python es el lenguaje que más se parece visualmente a JavaScript cuando usamos **`asyncio`**, porque también utiliza las palabras clave **`async`** y **`await`** y un **Event Loop** cooperativo, pero tiene tres matices cruciales:

1. **En JavaScript** una función `async` arranca en cuanto la llamas (`cargarTemperatura("Murcia")`). **En Python**, llamar a una función `async def` devuelve un objeto *corutina* que no empieza a ejecutarse hasta que le haces `await` o lo agendas en el bucle de eventos con `asyncio.run(...)` o `asyncio.gather(...)`.
2. **`asyncio.gather(tarea_a(), tarea_b())`** en Python es el hermano gemelo exacto de **`Promise.all([tareaA(), tareaB()])`** en JavaScript.
3. **La trampa de librerías bloqueantes en Python (`requests.get`):**  
   Si dentro de un `async def` de Python usas la famosa librería `requests.get(...)` (que es síncrona bloqueante, como vimos en la Lámina 11), **congelarás todo el Event Loop de Python**. Para evitarlo, debes usar un cliente asíncrono como `httpx` / `aiohttp`, o enviar la llamada bloqueante a un hilo separado con **`asyncio.to_thread(...)`**.
4. **Cálculo intensivo y el GIL:** En la implementación estándar CPython existe el **GIL (*Global Interpreter Lock*)**, un cerrojo que impide que dos hilos del mismo proceso ejecuten bytecode de Python a la vez en varios núcleos. Por eso, para cálculo pesado en Python se usan **Procesos separados (`multiprocessing` / `ProcessPoolExecutor`)**.

```python
# ============================================================================
# PYTHON: asyncio + async/await (Comparado con JavaScript)
# ============================================================================
import asyncio

# Equivalente a: async function pedir_temperatura(ciudad) en JS
async def pedir_temperatura(ciudad: str) -> dict:
    print(f"Pidiendo clima de {ciudad}...")
    # asyncio.sleep(1) simula una espera de red NO bloqueante (como fetch en JS)
    await asyncio.sleep(1)
    return {"ciudad": ciudad, "temperatura": 22}

async def main():
    # Equivalente exacto a Promise.all([pedirClima("Murcia"), pedirClima("Madrid")]) en JS:
    murcia, madrid = await asyncio.gather(
        pedir_temperatura("Murcia"),
        pedir_temperatura("Madrid")
    )
    print(f"{murcia['ciudad']}: {murcia['temperatura']} °C")
    print(f"{madrid['ciudad']}: {madrid['temperatura']} °C")

# Arrancamos el Event Loop de Python:
asyncio.run(main())
```

---

### 10.3. C y C++ vs JavaScript (Lámina 17)

<p align="center">
  <img src="17. C y C++_ construir la maquinaria-18.png" alt="17. C y C++: construir la maquinaria" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

¿Sabías que **Node.js** (el entorno que ejecuta JavaScript en servidores) está construido por dentro en **C y C++**?
* **En C:** No existe `async/await` en el lenguaje. La asincronía se construye a mano con **callbacks y bibliotecas de bucle de eventos como `libuv`** (¡que es literalmente el motor en C que hace funcionar el Event Loop de Node.js!).
* **En C++ (C++11 a C++20):** Dispone de hilos nativos (`std::thread` / `std::jthread`), futuros (`std::future`, cuyo método `.get()` bloquea el hilo hasta que el dato está listo) y, desde **C++20**, corutinas sin pila con la palabra clave **`co_await`**. Eso sí, como advierte la Lámina 17, `co_await` solo define el mecanismo de suspensión en el lenguaje; necesitas apoyarte en un runtime de red como **Boost.Asio** para que gestione los sockets.

```cpp
// ============================================================================
// C++: std::future y std::async (Comparado con las Promises de JavaScript)
// ============================================================================
#include <iostream>
#include <future>
#include <string>
#include <chrono>
#include <thread>

int consultarApiClima(std::string ciudad) {
    // Simulamos espera de red en otro hilo
    std::this_thread::sleep_for(std::chrono::seconds(1));
    return 22; // 22 °C para Murcia
}

int main() {
    // Lanzamos la tarea asíncrona; obtenemos un std::future (parecido a una Promise)
    std::future<int> futuroTemperatura = std::async(std::launch::async, consultarApiClima, "Murcia");

    std::cout << "Mientras se consulta Murcia, el hilo principal sigue trabajando...\n";

    // ⚠️ Diferencia clave con JS: futuroTemperatura.get() BLOQUEA este hilo hasta que el valor esté listo:
    int temp = futuroTemperatura.get();
    std::cout << "Murcia: " << temp << " C\n";
    return 0;
}
```

---

### 10.4. Go y Rust vs JavaScript (Lámina 18)

<p align="center">
  <img src="18. Go y Rust_ tareas ligeras y coordinación-19.png" alt="18. Go y Rust: tareas ligeras y coordinación" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

Go y Rust representan las dos grandes escuelas modernas de sistemas de alto rendimiento:

1. **La Cocina de Go (`goroutines` + canales):**
   * En Go **no existen las palabras `async` ni `await`**.
   * Cualquier función se puede lanzar como una tarea ultraligera (**goroutine**, que ocupa apenas ~2 KB de memoria) poniendo delante la palabra **`go`**.
   * El propio *runtime* de Go reparte miles de *goroutines* entre los hilos reales de tu procesador. Para comunicarse entre ellas sin corromper memoria, utilizan **Canales (`chan`)**: tuberías por donde una goroutine envía la temperatura de Murcia y otra la recibe.
2. **La Cocina de Rust (`async/await` + `Future` + `Tokio`):**
   * Rust sí tiene sintaxis **`async` / `.await`**, muy parecida a JavaScript, pero con una diferencia de diseño crucial que subraya la Lámina 18:
     > ❗ *"En Rust, un Future no avanza solo: necesita ser ejecutado (sondeado) por un ejecutor como Tokio."*
   * **En JavaScript**, los Promises son *calientes (eager)*: en cuanto llamas a `pedirClima("Murcia")`, la petición de red sale disparada inmediatamente aunque todavía no hayas escrito `await`.
   * **En Rust**, los `Future` son *fríos/perezosos (lazy)*: llamar a `pedir_clima("Murcia")` no hace absolutamente nada hasta que le aplicas `.await` dentro de un ejecutor como **Tokio**.

```go
// ============================================================================
// GO: Goroutines y Canales (Sin async/await, concurrencia gestionada por el runtime)
// ============================================================================
package main

import (
	"fmt"
	"time"
)

func pedirTemperatura(ciudad string, canal chan string) {
	time.Sleep(1 * time.Second) // Simula espera de red; el runtime de Go no bloquea el hilo físico
	canal <- fmt.Sprintf("%s · 22 °C", ciudad) // Enviamos el resultado por el canal
}

func main() {
	canalClima := make(chan string)

	// 'go' lanza una goroutine ultraligera en segundo plano:
	go pedirTemperatura("Murcia", canalClima)

	fmt.Println("Haciendo otras tareas mientras responde la API...")

	// Recibimos el dato del canal cuando esté listo:
	resultado := <-canalClima
	fmt.Println("Recibido:", resultado)
}
```

```rust
// ============================================================================
// RUST: async / .await con el ejecutor Tokio
// ============================================================================
async fn pedir_temperatura(ciudad: &str) -> i32 {
    // En Rust, este Future es perezoso: no se ejecuta hasta que alguien haga .await
    println!("Consultando clima para {}...", ciudad);
    22
}

#[tokio::main] // Tokio actúa como el Event Loop / Ejecutor de Rust
async fn main() {
    // En Rust el await se escribe con punto al final: .await
    let temp = pedir_temperatura("Murcia").await;
    println!("Murcia · {} °C", temp);
}
```

---

### 📊 Tabla Resumen Comparativa: Todos los Lenguajes frente a JavaScript

| Lenguaje | Pieza que representa el valor futuro | ¿Cómo se espera sin bloquear? | ¿Quién coordina por debajo? | Diferencia clave frente a JavaScript |
| :--- | :--- | :--- | :--- | :--- |
| **JavaScript** | `Promise` *(Eager / Caliente)* | `await promesa` o `.then()` | **Event Loop** del navegador / Node (`libuv`) | Un solo hilo principal; usa `Web Workers` para CPU pesada. |
| **Java** | `CompletableFuture<T>` | `.thenApply()` o **Hilos Virtuales** (Java 21+) | `ForkJoinPool` / JVM Scheduler | Multihilo real nativo; los Hilos Virtuales evitan escribir `async/await`. |
| **Scala** | `Future[T]` | `.map()`, `.flatMap()`, `for-comprehension` | `ExecutionContext` | Enfoque funcional inmutable sobre la JVM. |
| **Python** | `Coroutine` / `Task` | `await corutina` | `asyncio` Event Loop | Las corutinas no arrancan sin `await`; el GIL limita hilos en CPU (requiere `multiprocessing`). |
| **C / C++20** | Callback (`C`) / `std::future` o Task (`C++20`) | `co_await` (C++20) | Biblioteca externa (`libuv`, `Boost.Asio`) | El lenguaje no trae un Event Loop de red de serie; tú eliges la maquinaria. |
| **Go** | Canales (`chan T`) | Lectura de canal `x := <-ch` | **Go Runtime Scheduler** (M:N) | No usa `async/await`; las `goroutines` parecen síncronas pero son asíncronas bajo el capó. |
| **Rust** | `Future` *(Lazy / Perezoso)* | `futuro.await` | Ejecutor externo (**Tokio**, `async-std`) | Un `Future` en Rust es inerte hasta que se le hace `.await` (coste cero de abstracción). |

---

## Acto 11: Arquitectura en Producción y Cierre Filosófico (Láminas 19 y 20)

<p align="center">
  <img src="19. ¿Qué herramienta elijo_-20.png" alt="19. ¿Qué herramienta elijo?" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

<p align="center">
  <img src="20. Esperar mejor, escuchar mejor-17.png" alt="20. Esperar mejor, escuchar mejor" width="700" style="border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" />
</p>

### 11.1. Las 4 Reglas Prácticas de Supervivencia en Producción (Lámina 19)
Como advierte la Lámina 19: **"Más tareas no siempre significa más velocidad"**. Si lanzas 50.000 peticiones `fetch` de golpe con `Promise.all`, tumbarás al servidor o saturarás la memoria del navegador.

En código JavaScript profesional, siempre debemos aplicar las **4 reglas de la Lámina 19**:
1. **Gestionar errores (`try / catch` + `r.ok`).**
2. **Fijar tiempos máximos de espera (*Timeouts*).**
3. **Cancelar lo innecesario (`AbortController`):** Por ejemplo, si el usuario pidió el clima de `"Murcia"`, pero antes de que responda cambia de opinión y escribe `"Madrid"`, debemos cancelar la petición de Murcia en vuelo.
4. **Limitar tareas simultáneas (Cola acotada / *Concurrency Limiter*).**

Aquí tienes la plantilla definitiva en **JavaScript** que aplica estas 4 reglas de ingeniería:

```javascript
// ============================================================================
// PLANTILLA PROFESIONAL EN JAVASCRIPT: Timeout + Cancelación + Gestión de Errores
// ============================================================================

let controladorActual = null; // Nos permitirá cancelar la petición anterior si el usuario vuelve a pulsar

async function consultarClimaProfesional(ciudad, timeoutMs = 4000) {
  // Regla 3: Si había una consulta anterior todavía viajando, la cancelamos:
  if (controladorActual) {
    controladorActual.abort();
  }

  controladorActual = new AbortController();
  const { signal } = controladorActual;

  // Regla 2: Fijamos un tiempo máximo de espera (Timeout de 4 segundos)
  const idTemporizador = setTimeout(() => controladorActual.abort(), timeoutMs);

  try {
    const r = await fetch(`/api/clima?ciudad=${encodeURIComponent(ciudad)}`, { signal });
    clearTimeout(idTemporizador);

    // Regla 1: Gestionar errores HTTP
    if (!r.ok) {
      throw new Error(`El servidor respondió con estado ${r.status}`);
    }

    const datos = await r.json();
    return `${datos.ciudad} · ${datos.temperatura} °C`;

  } catch (error) {
    if (error.name === "AbortError") {
      console.warn(`La petición para ${ciudad} fue cancelada (por timeout o por una nueva búsqueda).`);
      return "Consulta cancelada o tiempo agotado";
    }
    console.error("Error de red:", error);
    return "No se pudo conectar con el servicio meteorológico";
  }
}
```

---

### 11.2. Epílogo y Respuestas a la Pizarra Final (Lámina 20)

Cerramos con el lema que une las 20 láminas:
> ***"Que el código sepa esperar. Que nosotros sepamos estar."***

Repasemos las tres preguntas de examen de la pizarra final para comprobar que todo ha encajado a la perfección:

1. **¿Qué se pausa cuando aparece `await` en JavaScript?**
   * Se pausa **exclusivamente la continuación de esa función `async`**. El hilo principal del navegador queda libre inmediatamente para seguir atendiendo eventos, animaciones y al usuario.
2. **¿Puede haber concurrencia con un solo hilo?**
   * **Sí, rotundamente.** Concurrencia es que varias tareas progresen alternándose en un mismo periodo de tiempo (como un único camarero atendiendo varias mesas mientras la cocina hornea los platos). Así funciona el Event Loop de JavaScript.
3. **¿Cuándo elegirías dedicar toda tu atención?**
   * En el código, reservamos el trabajo dedicado (Workers/hilos) para el cálculo intensivo. En la vida humana, elegimos conscientemente la **presencia plena** cuando dejamos de tratar a las personas como tareas en una cola y les regalamos una escucha sin prisas ni interrupciones.

---

> [!IMPORTANT]
> **🧬 Siguiente Nivel (Bajo Nivel, Mónadas en Scala y Máquinas Virtuales):**
> Si quieres bajar un escalón más hacia el silicio para entender la separación entre `Future` y `Promise` en **Scala**, `map` vs `flatMap`, `for...yield`, **qué es realmente una Mónada** (y por qué en el fondo funciona igual en todos los lenguajes), cómo ejecutan la concurrencia las **Máquinas Virtuales (JVM, V8/Node.js, Python VM, Ruby VM, Go y C)** y por qué programar con concurrencia nos obliga a protegernos de las *Condiciones de Carrera*, continúa con la segunda parte en la subcarpeta:
> 👉 **[`Manual_Monadas_Futuros_VMs_y_Concurrencia_Bajo_Nivel.md`](./futuros_y_promesas_bajo_nivel/Manual_Monadas_Futuros_VMs_y_Concurrencia_Bajo_Nivel.md)**


