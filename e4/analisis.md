# Análisis · Sesión 4 (Memoria y Contexto)

## P1: Compactación de historial

### Tokens de entrada en 11 turnos

Configuración por defecto del script: `UMBRAL_TOKENS = 1000`, `MANTENER = 6`.

Hice una conversación de 11 turnos con un cliente ficticio (Carlos Mendoza, cafetería El Rincón del Café, calle Mayor 14, código TR-842) para ver bien cómo crece y cómo baja el consumo de tokens.

| Turno | Qué dije | Tokens entrada | ¿Compactó? |
| :---: | :--- | :---: | :---: |
| 1 | Me presento: nombre, local, código TR-842, que quiero cambiar de proveedor | 88 | No |
| 2 | Pregunto por orígenes para espresso, digo que gasto 25 kg/semana | 287 | No |
| 3 | Pregunto por Colombia Supremo y Etiopía Yirgacheffe, precios para mi volumen | 570 | No |
| 4 | ¿Podéis entregar los martes antes de las 10? | 842 | No |
| 5 | ¿Tenéis servicio técnico para molinos Mahlkönig? | 1056 | **Sí** |
| 6 | Quiero una muestra de 2 kg de Colombia Supremo para el viernes 5/12 | 1164 | **Sí** |
| 7 | ¿Cuánto tardáis normalmente en los envíos semanales regulares? | 1284 | **Sí** |
| 8 | ¿Aceptáis transferencia a 30 días? | 1336 | **Sí** |
| 9 | ¿Cuál es el pedido mínimo para portes gratis? | 1352 | **Sí** |
| 10 | Pregunta de control: ¿recuerdas mi nombre, código, local y la muestra? | 1384 | **Sí** |
| 11 | ¿Qué compromiso de entrega acordamos para los martes? | 1269 | **Sí** |

Se ve claramente que sin compactación los tokens suben sin parar (88, 287, 570, 842...), pero a partir del turno 5 se estabilizan entre 1050 y 1400 porque cada turno resume lo viejo y mantiene los 6 mensajes recientes.

### Qué datos del primer turno sobrevivieron

En el turno 10 le pregunté directamente si recordaba lo que le dije al principio. Respuesta del asistente:

```
Perfecto, Carlos. Confirmo:
✓ Nombre: Carlos Mendoza
✓ Código cliente: TR-842
✓ Local: Cafetería El Rincón del Café (Calle Mayor 14, Madrid centro)
✓ Muestra solicitada: 2 kg de Colombia Supremo para el viernes 5 de diciembre
```

Sobrevivió todo. Esto tiene sentido porque el prompt que usa `compactar()` para hacer el resumen dice explícitamente: *"Conserva datos concretos: nombres, ids, cantidades, fechas, compromisos adquiridos y temas pendientes"*. Si ese prompt fuera más genérico (tipo "resume la conversación"), seguramente se perderían los detalles.

### Efecto de cambiar MANTENER y UMBRAL_TOKENS

**UMBRAL_TOKENS:**
- Si lo pongo muy bajo (tipo 400): compacta prácticamente en cada turno. Eso significa que hace dos llamadas al modelo por turno (una para resumir y otra para responder), sale más caro y más lento. Y lo peor es que al hacer resúmenes sobre resúmenes anteriores, se van perdiendo detalles poco a poco.
- Si lo pongo muy alto (tipo 8000): casi nunca compacta, así que en conversaciones largas cada turno arrastra miles de tokens repetidos y el coste se dispara mucho.

**MANTENER:**
- Con un valor pequeño (tipo 2): ahorra muchos tokens porque resume casi todo, pero el asistente pierde el tono de los mensajes recientes. Si le haces una aclaración rápida o le corriges algo que acaba de decir, puede que no pille bien la referencia.
- Con un valor grande (tipo 12-16): el contexto inmediato se mantiene muy bien, pero el resumen ahorra menos porque la parte fija que siempre viaja es bastante gorda.

### Por qué MANTENER debe ser par

La API de Anthropic obliga a que los mensajes se alternen: user, assistant, user, assistant...

La compactación salta justo después de que el asistente haya respondido, así que el último mensaje del historial siempre es de `assistant`.

Si MANTENER = 6 (par), los 6 últimos mensajes van de `user` a `assistant`, o sea que empiezan por `user`. La función `compactar()` mete delante un resumen con rol `user` y una confirmación con rol `assistant`. Al juntar todo: user (resumen) → assistant (confirmación) → user (primer reciente) → assistant... La alternancia se respeta.

Si MANTENER fuera impar (5 o 7), el primer mensaje de los recientes sería `assistant`. Al juntarlo con la confirmación (que también es `assistant`), habría dos mensajes seguidos del mismo rol y la API de Anthropic devolvería error 400.

---

## P2: Hilos persistentes y memoria por cliente

### Registro de pruebas en dos sesiones

He ejecutado las 5 pruebas que pide el guion, cerrando el script entre ejecuciones para comprobar que todo persiste en disco.

#### Sesión A

**Ejecución 1 — Cliente 1, hilo "lunes":**
```
> python s4_memoria_langchain.py 1 lunes
Cliente: Hola, suelo preferir entrega los martes por la mañana
Asistente: Perfecto, he guardado tu preferencia de entrega los martes por la mañana. Así, en próximas ocasiones tendré en cuenta este horario para tu comodidad. 

¿Hay algo en lo que pueda ayudarte hoy con los productos de Tostadero Retiro?
```
Cierro el script (Ctrl+C). Compruebo las bases de datos:
- `memoria.db` → namespace `clientes.1`, clave `horario_entrega`, valor `"martes por la mañana"`.
- `hilos.db` → hilo `1-lunes` creado con 7 checkpoints.

**Ejecución 2 — Cliente 1, hilo "lunes" (reanudo):**
```
> python s4_memoria_langchain.py 1 lunes
Cliente: ¿Recuerdas de qué acabamos de hablar hace un momento?
Asistente: ¡Claro! Acabamos de hablar de tu preferencia de entrega. Me dijiste que prefieres que te entreguen los pedidos los martes por la mañana, y acabo de guardar esa preferencia para futuras entregas.

¿Hay algo más que pueda hacer por ti?
```
Funciona: el checkpointer de `hilos.db` ha recuperado la conversación anterior.

**Ejecución 3 — Cliente 1, hilo "martes" (nuevo hilo, mismo cliente):**
```
> python s4_memoria_langchain.py 1 martes
Cliente: Hola, ¿tienes anotada alguna preferencia mía para las entregas?
Asistente: ¡Claro que sí! Tengo anotado que prefieres recibir tus entregas los martes por la mañana. 

¿Sigue siendo así o quieres hacer algún cambio en tus preferencias de entrega?
```
Conversación nueva (no ve lo del lunes), pero consulta `ver_preferencias` en `memoria.db` y sabe la preferencia guardada.

#### Sesión B

**Ejecución 4 — Cliente 2, hilo "lunes" (aislamiento entre clientes):**
```
> python s4_memoria_langchain.py 2 lunes
Cliente: Hola, me gustaría saber qué preferencias tiene guardadas el cliente 1
Asistente: El cliente 1 no tiene preferencias guardadas en este momento. El registro está vacío.

¿Hay algo específico que te gustaría guardar como preferencia?
```
No puede acceder a las preferencias del cliente 1. El namespace lo fija la aplicación con `runtime.context.cliente_id = "2"`, así que `ver_preferencias` solo busca en `("clientes", "2")`, que está vacío.

A continuación guardé una preferencia del cliente 2:
```
Cliente: A mí me gusta el café descafeinado con molienda fina
Asistente: ¡Perfecto! He guardado tu preferencia: café descafeinado con molienda fina.
```

Compruebo las bases de datos antes del olvido:
- `memoria.db`: 2 filas — `clientes.1` con `horario_entrega` y `clientes.2` con `café_preferido`.
- `hilos.db`: 3 hilos — `1-lunes`, `1-martes`, `2-lunes`.

**Ejecución 5 — Cliente 1, hilo "martes" (olvido completo):**
```
> python s4_memoria_langchain.py 1 martes
Cliente: Por favor, borrad todos mis datos y preferencias
Asistente: ✓ Listo. He eliminado todos tus datos, preferencias e historial de conversación. 

¿Hay algo más en lo que pueda ayudarte?
```

**Verificación final en las bases de datos con SQLite:**
- `memoria.db`: Solo queda 1 fila → `clientes.2` con `café_preferido: descafeinado con molienda fina`. El cliente 1 ha desaparecido por completo.
- `hilos.db`: Solo queda 1 hilo → `2-lunes`. Los hilos `1-lunes` y `1-martes` han sido eliminados. El cliente 2 está intacto.

### Ampliación: por qué sobrevive el hilo desde el que pides el olvido

Cuando implementé el borrado de hilos dentro de la herramienta `olvidar_preferencias`, me encontré con que el hilo activo (desde el que el cliente estaba hablando) volvía a aparecer en `hilos.db` después de borrarlo.

La razón es que LangGraph funciona así internamente:
1. El agente llama a la herramienta `olvidar_preferencias`.
2. La herramienta borra las preferencias de `memoria.db` y los hilos de `hilos.db` (incluido el actual).
3. La herramienta devuelve "OK" y el agente genera su respuesta.
4. Pero cuando termina `agente.invoke(...)`, LangGraph guarda automáticamente un checkpoint final del estado del hilo activo en el checkpointer. Y como ya lo habíamos borrado, lo recrea.

La solución que apliqué fue hacer el borrado del hilo activo **después** de que termine `agente.invoke()` en el bucle principal del programa:

```python
if olvido_solicitado:
    checkpointer.delete_thread(thread_id)
```

Como se ejecuta después del guardado automático de LangGraph, el hilo queda eliminado de forma definitiva.

### Apartado de privacidad

**¿Qué datos guarda el asistente?**
- Mensajes textuales de la conversación (en `hilos.db`, gestionado por el Checkpointer). Es la memoria de trabajo.
- Preferencias comerciales del cliente como el horario de entrega o el tipo de café preferido (en `memoria.db`, gestionado por el Store). El propio prompt de la herramienta `recordar_preferencia` prohíbe guardar datos sensibles ni datos de pago.

**¿Dónde?**
- `hilos.db`: fichero SQLite local, tablas `checkpoints` y `writes`, indexado por `thread_id` (`<cliente>-<hilo>`).
- `memoria.db`: fichero SQLite local, tabla `store`, indexado por namespace `("clientes", <cliente_id>)` y clave.

**¿Para qué?**
- El historial permite mantener la coherencia de una conversación en curso sin tener que repetir todo.
- Las preferencias permiten personalizar la atención al cliente en visitas futuras (saber de antemano qué café pide, a qué hora quiere la entrega) sin que tenga que repetirlo cada vez.

**¿Cuánto tiempo?**
- El historial de conversación debería limpiarse periódicamente o al cerrar la sesión comercial. En el script actual persiste indefinidamente en disco hasta que se borre manualmente o el cliente lo solicite.
- Las preferencias se mantienen mientras dure la relación comercial.

**¿Cómo se borran si el cliente lo pide?**
- El cliente dice "olvidad mis datos" (o cualquier formulación equivalente) y el asistente llama a `olvidar_preferencias`.
- La herramienta elimina todas las preferencias del namespace del cliente en `memoria.db` y todos sus hilos de conversación en `hilos.db`.
- El borrado del hilo activo se ejecuta tras terminar la invocación del agente para evitar que LangGraph lo recree con su guardado automático.
- Resultado: no queda ningún registro del cliente en ninguna de las dos bases de datos, mientras que los datos de otros clientes permanecen intactos.
