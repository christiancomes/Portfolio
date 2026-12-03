## Tabla de requisitos

* Las validaciones del servidor son teóricas: al carecer por ahora de un servidor para publicar una versión dinámica del sitio, no he podido testearlas. La idea es levantar una VM con servidor web en el propio clúster, pero queda para cuando tenga tiempo y un plan definido.
* Solo se listan los campos requeridos. Los opcionales no bloquean el envío, así que no son requisitos. En el servidor, «opcional» significaría validar solo si el valor llega.

| Campo | Atributo HTML5 | Validación Cliente | Validación Servidor (prevista) | Caso de prueba |
|---|---|---|---|---|
| Nombre | `required minlength="2" maxlength="100"` | Rechaza vacío o fuera del rango 2–100 | Rechaza si falta o no cumple la longitud; recorta espacios y escapa HTML antes de guardar | [Caso 1](../evidencias/Q5/caso_de_prueba/caso_de_prueba_01_solo_obligatorios.png), [caso 7](../evidencias/Q5/caso_de_prueba/caso_de_prueba_07_solo_obligatorios_fallo_longitud_texto.png) |
| Email | `type="email" required` | Rechaza vacío o formato inválido | Rechaza si falta o no pasa el patrón de email; normaliza a minúsculas y comprueba duplicados en la base de datos | [Caso 2](../evidencias/Q5/caso_de_prueba/caso_de_prueba_02_email_vacio.png), [caso 3](../evidencias/Q5/caso_de_prueba/caso_de_prueba_03_email_mal_formado.png) |
| Asunto | `select required` con opción vacía | Rechaza si no se elige opción | Rechaza si el valor no está en la lista blanca (`homelab`, `errata`, `colaboracion`, `profesional`) | [Caso 1](../evidencias/Q5/caso_de_prueba/caso_de_prueba_01_solo_obligatorios.png) |
| Método preferido de respuesta | `radio required` en el grupo, sin `checked` | Rechaza si no se marca ninguno | Rechaza si el valor no es `email` ni `telefono`; validación cruzada: si se elige teléfono y el campo teléfono viene vacío, error | [Caso 6](../evidencias/Q5/caso_de_prueba/caso_de_prueba_06_metodo_de_respuesta_vacio.png) |
| Mensaje | `textarea required minlength="140" maxlength="1000"` | Rechaza vacío o fuera del rango 140–1000 | Rechaza fuera de rango; guarda el texto escapado | [Caso 7](../evidencias/Q5/caso_de_prueba/caso_de_prueba_07_solo_obligatorios_fallo_longitud_texto.png) |
| Fecha de nacimiento | `date required min="1937-11-17" max="2008-11-17"` | Rechaza fuera de rango | Rechaza fuera de rango y recalcula la edad con la fecha del servidor, no la del navegador | [Caso 5](../evidencias/Q5/caso_de_prueba/caso_de_prueba_05_menor_de_edad.png) |
| Privacidad | `checkbox required` | Rechaza si no está marcado | Rechaza si no llega el consentimiento; registra la fecha y la versión del texto aceptado | [Caso 8](../evidencias/Q5/caso_de_prueba/caso_de_prueba_08_sin_Check_aprobación.png) |

Nota: el caso 4 (teléfono fuera de patrón) cubre un campo opcional y por eso no tiene fila propia, pero su captura existe en `evidencias/Q5/caso_de_prueba/caso_de_prueba_04_teléfono_mal_formado.png`.
