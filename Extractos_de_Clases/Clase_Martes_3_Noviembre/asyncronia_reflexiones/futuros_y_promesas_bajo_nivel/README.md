# 🧬 Futuros, Promesas, Mónadas y Máquinas Virtuales (Bajo Nivel)

Esta carpeta profundiza a bajo nivel en la composición funcional y asíncrona tomando **Scala** (`Future`, `Promise`, `map`, `flatMap`, `for...yield`, **Mónadas** y **Cats Effect `IO`**) como modelo de referencia y comparándolo paso a paso con **JavaScript (`Promise`, `async/await`)**, **Python (`Coroutine`, `Task`, `asyncio.Future`, `concurrent.futures.Future`)** y la arquitectura interna de concurrencia de las principales **Máquinas Virtuales y Runtimes (JVM, V8/Node.js, CPython, CRuby/YARV, Go Runtime y C nativo)**.

---

## 📘 Documento Maestro

👉 **[`Manual_Monadas_Futuros_VMs_y_Concurrencia_Bajo_Nivel.md`](./Manual_Monadas_Futuros_VMs_y_Concurrencia_Bajo_Nivel.md)**  
*(Guía didáctica completa en 6 Actos con el caso práctico de la API del Clima en Scala, JavaScript y Python, desmitificación de las Mónadas, arquitectura hardware de las VMs y análisis de Condiciones de Carrera en entornos multihilo y monohilo).*

---

## 🖼️ Índice de las 15 Láminas Incluidas

| Nº | Lámina | Concepto Clave |
| :---: | :--- | :--- |
| **1** | [`1. Future, Promise y flatMap en acción-1.png`](./1.%20Future,%20Promise%20y%20flatMap%20en%20acción-1.png) | Diferencia entre `Future[A]`, `Promise[A]`, `Callback` y `flatMap`. |
| **2** | [`2. Scala_ Promise y Future, dos perspectivas-4.png`](./2.%20Scala_%20Promise%20y%20Future,%20dos%20perspectivas-4.png) | Productor (`Promise`: permiso para completar una vez) vs Consumidor (`Future`: permiso para observar). |
| **3** | [`3. Un callback es función, no futuro-3.png`](./3.%20Un%20callback%20es%20función,%20no%20futuro-3.png) | Callbacks síncronos (`List.map`) vs diferidos (`onComplete` + `ExecutionContext`). |
| **4** | [`4. Map_ transformar valores en Future-2.png`](./4.%20Map_%20transformar%20valores%20en%20Future-2.png) | `map: (A => B) => Future[B]`: transformar el interior del sobre conservando el contexto. |
| **5a** | [`5. flatMap_ conecta futuros en un solo nivel-6.png`](./5.%20flatMap_%20conecta%20futuros%20en%20un%20solo%20nivel-6.png) | Por qué `map` crea sobres anidados `Future[Future[B]]` y cómo `flatMap` los aplana en un único nivel. |
| **5b** | [`5. Resumen de map y flatMap-13.png`](./5.%20Resumen%20de%20map%20y%20flatMap-13.png) | Síntesis visual de `map` vs `flatMap` (`map(f).flatten`). |
| **6** | [`6. for…yield_ la misma cadena, más legible-8.png`](./6.%20for…yield_%20la%20misma%20cadena,%20más%20legible-8.png) | Cómo `for ... yield` en Scala se traduce en `flatMap` + `map` (equivalente a `async/await`). |
| **7** | [`7. Mónadas_ composición, contexto y leyes-5.png`](./7.%20Mónadas_%20composición,%20contexto%20y%20leyes-5.png) | Qué es una Mónada (`Option`, `Either`, `List`, `Future`), operaciones `pure`/`flatMap` y las 3 leyes. |
| **8** | [`8. Future cocina; IO describe la receta-7.png`](./8.%20Future%20cocina;%20IO%20describe%20la%20receta-7.png) | Evaluación impaciente (*Eager* en `Scala Future`) vs descripción pura de efectos (*Lazy* en `Cats Effect IO`). |
| **9** | [`9. JavaScript_ Promise reúne piezas distintas-10.png`](./9.%20JavaScript_%20Promise%20reúne%20piezas%20distintas-10.png) | Cómo JavaScript une Productor, Constructor y Observador en `Promise` y cómo `.then()` combina `map` y `flatMap`. |
| **10** | [`10. Python_ coroutine, Task y dos Future-11.png`](./10.%20Python_%20coroutine,%20Task%20y%20dos%20Future-11.png) | Las 4 piezas de Python: `Coroutine`, `asyncio.Task`, `asyncio.Future` y `concurrent.futures.Future`. |
| **11a** | [`11. Encadenar no es ejecutar en paralelo-9.png`](./11.%20Encadenar%20no%20es%20ejecutar%20en%20paralelo-9.png) | Pasos dependientes en serie (`flatMap`) vs independientes (`zip`, `Promise.all`, `asyncio.gather`). |
| **11b** | [`11. Panel técnico sobre platos concurrentes-15.png`](./11.%20Panel%20técnico%20sobre%20platos%20concurrentes-15.png) | Concurrencia (solapamiento de esperas) vs Paralelismo (ejecución simultánea en varios núcleos). |
| **12a** | [`12. Futuros, promesas y composición_ guía final-12.png`](./12.%20Futuros,%20promesas%20y%20composición_%20guía%20final-12.png) | Mapa comparativo global (Scala vs JS vs Python), recuperación de errores (`recover`/`catch`/`try`) y cancelación. |
| **12b** | [`12. Comparativa asyncio_ Future y Task-14.png`](./12.%20Comparativa%20asyncio_%20Future%20y%20Task-14.png) | Tabla final de síntesis y recordatorio: *"Las mónadas explican la composición; el runtime decide cómo se ejecuta"*. |

