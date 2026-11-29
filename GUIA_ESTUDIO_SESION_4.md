# Mis Apuntes: Sesión 4 · Memoria y Contexto en Agentes

Máster en IA · Bloque 4: Agentes y LLMs  
Caso práctico: Tostadero Retiro S.L.

---

## 1. Ideas principales

* **Los modelos no recuerdan nada entre llamadas.**  
  Cada vez que llamas a Claude, GPT o Gemini, es como si empezaran de cero. Si quieres que recuerden algo de antes, tienes que mandarles tú toda la conversación anterior en cada petición.

* **Memoria a corto plazo = el historial de la conversación.**  
  Es la lista de mensajes que se va acumulando durante una charla. Sirve para que el diálogo tenga sentido (que el asistente sepa de qué estáis hablando).

* **Compactación = resumir lo viejo para no pasarnos de tokens.**  
  Cuando la conversación se hace larga, en vez de mandar toda la transcripción literal, un LLM resume los turnos antiguos quedándose con lo importante (nombres, fechas, cantidades) y los mensajes más recientes se dejan tal cual.

* **Memoria a largo plazo = preferencias guardadas del cliente.**  
  Datos que sobreviven entre conversaciones distintas. Por ejemplo, que al cliente 1 le gusta recibir los pedidos los martes por la mañana. No es el texto de la charla, sino hechos concretos que se guardan aparte.

* **Checkpointer (`SqliteSaver`, en `hilos.db`):**  
  Componente de LangGraph que graba el estado de cada conversación. Gracias a esto puedes cerrar el programa, volver a abrirlo y retomar justo donde lo dejaste.

* **Store (`SqliteStore`, en `memoria.db`):**  
  Almacén clave-valor de LangGraph donde guardamos las preferencias del cliente. Se organiza por espacios de nombres (namespaces) para que cada cliente tenga su zona aislada.

* **Namespace (espacio de nombres):**  
  La carpeta lógica que separa los datos de cada cliente: `("clientes", "1")`, `("clientes", "2")`, etc. Lo fija el programa por detrás, no el modelo, así que un cliente no puede cotillear los datos de otro.

---

## 2. Por qué hay que compactar (el problema del coste)

Si en cada turno reenvías toda la conversación acumulada, el coste crece muy rápido:
- Turno 1: 80 tokens
- Turno 5: 1.000 tokens
- Turno 20: 5.000 tokens
- Turno 50: 15.000 tokens

El total acumulado crece de forma cuadrática (O(N²) respecto al número de turnos). Aparte de la factura, aumenta la latencia y te puedes pasar del límite de contexto del modelo. La compactación corta ese crecimiento y lo deja más o menos plano.

---

## 3. P1 — Compactación desde cero (`s4_compactar.py`)

### Cómo funciona
Usa solo el SDK de Anthropic, sin frameworks:
- Tiene dos constantes: `UMBRAL_TOKENS = 1000` y `MANTENER = 6`.
- Tras cada respuesta, suma los tokens de entrada y salida (`r.usage`).
- Cuando supera el umbral y hay más de 6 mensajes acumulados, llama a `compactar()`:
  1. Separa mensajes viejos (`mensajes[:-6]`) de los 6 recientes (`mensajes[-6:]`).
  2. Manda los viejos a Claude con un prompt especial: *"Resume esta conversación. Conserva nombres, ids, cantidades, fechas, compromisos y temas pendientes"*.
  3. Sustituye todos los viejos por dos mensajes: el resumen (como `user`) y un "Entendido" (como `assistant`), seguidos de los 6 recientes intactos.

### Lo que observé en mi prueba de 11 turnos
- Los tokens crecen linealmente hasta el turno 4 (88 → 287 → 570 → 842).
- En el turno 5 salta la compactación y los tokens se estabilizan entre 1050-1400 en vez de dispararse.
- En el turno 10 le pregunté si recordaba mi nombre, mi código de cliente, mi local y la muestra que pedí. Recordaba todo perfectamente porque el prompt del resumen le obliga a conservar esos datos concretos.

### Por qué MANTENER debe ser par
La API de Anthropic obliga a que los mensajes se alternen: user, assistant, user, assistant...

La compactación salta justo después de que el asistente haya respondido, o sea que el último mensaje siempre es `assistant`. Si cogemos los 6 últimos (par), empiezan por `user`. La función mete delante un resumen (`user`) y un "Entendido" (`assistant`). Todo encaja: user → assistant → user → assistant...

Si MANTENER fuera impar (tipo 5), el primer reciente sería `assistant`, y al juntarlo con el "Entendido" (también `assistant`) habría dos seguidos del mismo rol → error 400 de la API.

### Efecto de tocar las constantes
- **UMBRAL_TOKENS bajo (400):** compacta todo el rato, hace llamadas dobles y se van perdiendo detalles al resumir sobre resúmenes.
- **UMBRAL_TOKENS alto (8000):** casi nunca compacta, el coste por turno crece mucho en conversaciones largas.
- **MANTENER pequeño (2):** máximo ahorro pero pierde el contexto inmediato.
- **MANTENER grande (16):** muy buena coherencia pero ahorra poco porque arrastra muchos mensajes fijos.

---

## 4. P2 — Hilos persistentes y memoria por cliente (`s4_memoria_langchain.py`)

### Dos almacenes, dos papeles
| | Checkpointer (`hilos.db`) | Store (`memoria.db`) |
| :--- | :--- | :--- |
| **Clase** | `SqliteSaver` | `SqliteStore` |
| **Qué guarda** | Conversación (mensajes textuales) | Preferencias estables del cliente |
| **Duración** | Mientras dure ese hilo | Permanente entre hilos y sesiones |
| **Identificador** | `thread_id` = `<cliente>-<hilo>` | namespace = `("clientes", <id>)` |
| **Quién accede** | Automático al reabrir el hilo | El modelo vía herramientas |

### Las 5 pruebas
1. **Cliente 1, hilo "lunes":** le dije que prefiero entregas los martes por la mañana. Guardó la preferencia en `memoria.db`.
2. **Cliente 1, hilo "lunes" (reabro):** recordaba la charla anterior gracias a `hilos.db`.
3. **Cliente 1, hilo "martes":** no veía los mensajes del lunes, pero sí consultó `ver_preferencias` y sabía lo de la entrega.
4. **Cliente 2, hilo "lunes":** preguntó por las preferencias del cliente 1, pero no las ve porque su namespace es diferente.
5. **Cliente 1 pide "olvidad mis datos":** se borraron sus preferencias y todos sus hilos. Los datos del cliente 2 quedaron intactos.

---

## 5. La ampliación: olvido completo

### El problema del hilo que resucita
Cuando metes el borrado de hilos dentro de la herramienta `olvidar_preferencias`, el hilo actual vuelve a aparecer en `hilos.db` después de borrarlo.

¿Por qué? Porque LangGraph tiene un guardado automático: al terminar `agente.invoke()`, graba un checkpoint final del hilo activo. Como la herramienta lo borró durante la ejecución pero el `invoke` no ha terminado todavía, el guardado final lo recrea.

### La solución
Borrar el hilo activo **después** de que termine `agente.invoke()` en el bucle principal:
```python
if olvido_solicitado:
    checkpointer.delete_thread(thread_id)
```
Como se ejecuta tras el guardado automático de LangGraph, esta vez sí queda eliminado de verdad.

---

## 6. Privacidad (lo del RGPD)

- El asistente guarda dos tipos de datos: los mensajes de la charla (en `hilos.db`) y las preferencias comerciales (en `memoria.db`).
- Las preferencias solo son datos operativos (horario de entrega, tipo de café). El propio prompt de la herramienta prohíbe guardar datos sensibles o de pago.
- El aislamiento entre clientes está forzado por código (el namespace lo pone la aplicación, no el modelo), así que no se puede saltar con prompt injection.
- Cuando el cliente pide el borrado, se eliminan tanto sus preferencias como todos sus hilos de conversación. El hilo activo se borra en un segundo paso tras el `invoke()` para evitar que LangGraph lo recree.
- Artículo 17 del RGPD (derecho al olvido): borrar solo las preferencias pero dejar las conversaciones en `hilos.db` no sería suficiente, porque en los mensajes textuales puede haber datos personales. La ampliación cubre esta brecha.

---

## 7. P4 — Estado en el servidor del proveedor (demo de Gemini)

Dos formas de mantener el estado de una conversación:
1. **En la aplicación (lo que hacemos con OpenRouter):** guardamos nosotros el historial y lo reenviamos completo en cada llamada. Ventaja: no dependes de un proveedor y controlas la privacidad. Inconveniente: cada turno cuesta más tokens porque reenvías todo.
2. **En el proveedor (Gemini con `previous_interaction_id`):** solo envías el mensaje nuevo y un ID. Google guarda la conversación en sus servidores. Ventaja: envías muy poco por red. Inconveniente: te atas a ese proveedor (vendor lock-in) y los datos del cliente quedan almacenados fuera de tu control. Además OpenRouter no lo soporta.

---

## 8. Repasar antes de clase

1. **¿Checkpointer vs Store?**  
   Checkpointer = conversación en curso (corto plazo, `hilos.db`). Store = preferencias que sobreviven entre conversaciones (largo plazo, `memoria.db`).

2. **¿Por qué MANTENER debe ser par?**  
   Porque al compactar se meten dos mensajes fijos (user + assistant) y luego los N recientes. Si N es par empiezan por user y la alternancia cuadra. Si es impar empiezan por assistant y se rompe.

3. **¿Por qué sobrevive el hilo al pedir el olvido?**  
   Porque LangGraph guarda un checkpoint final después de terminar invoke(), recreando el hilo que la herramienta acababa de borrar. Se resuelve borrándolo otra vez tras el invoke.

4. **¿Cómo se aíslan los datos entre clientes?**  
   Con namespaces en el store, fijados por la aplicación (no por el modelo). El modelo no puede acceder a otro namespace aunque se lo pidan.
