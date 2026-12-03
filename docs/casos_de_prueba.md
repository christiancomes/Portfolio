# Casos de prueba — Tema 4.1 (contacto.html)

> Estado: plantilla (borrador IA). Los resultados de cada caso los ejecuta y confirma el usuario en navegador; capturas en `evidencias/Q5/caso_de_prueba`.

| # | Caso | Entrada | Esperado | Resultado |
|---|---|---|---|---|
| 1 | Válido | Todos los campos correctos | Aceptado | Al cumplimentar los campos obligatorios procede sin problemas a gracias.html |
| 2 | Email vacío | email en blanco | Rechazado (required) | Al dejar en blanco no permite enviar y muestra mensaje "completa este campo" |
| 3 | Email mal formado | `juanasir.com` | Rechazado (type=email) | Como especifico tampo type=email, al no incluir la @ en la dirección, da error indicando que falta. De haber sido solo type=text habría procedido. |
| 4 | Teléfono fuera de patrón | `666 777 888` (sin +34) | Rechazado (pattern) | Dado que he especificado como patrón pattern="^\+34 [0-9]{3} [0-9]{3} [0-9]{3}$", y no incluyo el +34 lo da por erróneo y no permite el envío. |
| 5 | Fecha de nacimiento fuera de rango | fecha posterior a 2008-11-17 (menor de 18) | Rechazado (max) | Para la mayoría de edad, se debe haber nacido antes del 17/11/2008, pero el calendario no permite la selección posterior a esa fecha. |
| 6 | Método de respuesta sin elegir | radios sin marcar | Rechazado (required del grupo) | Los radios han sido configurados para indicar método preferido de respuesta de manera required. Al no indicar, da error con mensaje indicando "selecciona una de estas opciones". |
| 7 | Mensaje corto | texto de <20 caracteres | Rechazado (minlength) | Al realizar la prueba he recibido un error por falta de longitud en el campo texto del mensaje, tras revisarlo ha procedido correctamente. |
| 8 | Sin privacidad | checkbox de consentimiento vacío | Rechazado (required) | Al ser campo requerido y no marcarse no permite el envío y muestra "selecciona esta casilla si quieres continuar" |

