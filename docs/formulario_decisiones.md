# Decisiones de formulario — Tema 4.1 (contacto.html)

> Estado: borrador de trabajo. Práctica 4.1 de LMSGI (ASIR). Implementación directa en `contacto.html` según plan del usuario (17/11/2026); sin `formulario.html` aparte.
> Autoría: estructura y atributos propuestos por el agente; textos públicos y adopción final: Christian Comes.

## Método y acción

- Decisión: `method="post"` con `action="gracias.html"` (página de confirmación estática; no hay backend en GitHub Pages).
- Razón (decisión del usuario: privacidad y seguridad como pilares del proyecto): POST viaja en las cabeceras HTTP y no queda expuesto en la URL, el historial del navegador ni las páginas referidas; GET sí lo hace. Matiz técnico: POST por sí solo no cifra; el cifrado lo aporta HTTPS (TLS). En GitHub Pages el sitio se sirve por HTTPS, así que el par POST + HTTPS es la combinación correcta para este formulario.
- Sin `number` (decisión del usuario del 17/11/2026).

## Controles previstos

| Campo | Tipo | Atributos de validación | Razón |
|---|---|---|---|
| Nombre | `text` | `required minlength="2" maxlength="100"` | Identifica al remitente; mínimo 2 evita basura de 1 carácter |
| Email | `email` | `required` | Formato validado por el navegador; en móvil abre teclado de email |
| Teléfono | `tel` | `pattern="^\+34 [0-9]{3} [0-9]{3} [0-9]{3}$"` (opcional) | Formato español +34; opcional, no todo contacto quiere dar teléfono |
| Web / perfil | `url` | `type="url"` (opcional) | Permite compartir portfolio o LinkedIn |
| Asunto | `select` | `required` | Normaliza las consultas; opciones fijas en HTML (en producción vendrían de BD) |
| Método preferido de respuesta | `radio` ×2 | `required` en el grupo (un solo `name="respuesta"`), sin `checked` | Excluyente por definición: email o teléfono. Decisión del usuario (17/11/2026): se sustituye el grupo de prioridad (radios ×3) por este; sin valor por defecto para que el usuario elija forzosamente |
| Temas de interés | `checkbox` ×N | sin `required` | Selección múltiple no excluyente (homelab, formación, colaboración) |
| Mensaje | `textarea` | `required minlength="140" maxlength="1000"` | Cuerpo del contacto; el usuario subió el mínimo a 140 para exigir sustancia |
| Fecha de nacimiento | `date` | `required min="1937-11-17" max="2008-11-17"` | Mayoría de edad forzosa: solo se admiten entre 18 y 89 años a fecha 17/11/2026. Cambio del usuario sobre el borrador original (era ventana de respuesta) |
| Adjunto | `file` | `accept=".pdf"` | Soporte documental (CV, informe); la etiqueta llama a la API del SO |
| Privacidad | `checkbox` | `required` | Consentimiento obligatorio, único checkbox exigible |
| Copia al remitente | `checkbox` | — | Opcional |

## Estructura

- 3 `<fieldset>` con `<legend>`: Datos de contacto / Detalles del mensaje / Adjuntos y consentimientos.
- Todo `<input>` con `<label for>` + `aria-describedby` hacia un `<span>` de ayuda.
- `<button type="submit">` y `<button type="reset">`.

## Registro de adopción

- El usuario adoptó y corrigió el borrador directamente en `contacto.html` (17/11/2026): min/max de la fecha invertidos en su primera versión y corregidos por él, radios de prioridad retirados y sustituidos por el grupo de método de respuesta, nota de obligatorios añadida, documento anidado limpiado y skip-link reparado (id="contacto" en <main>, parche del agente por orden).
- Página de confirmación `gracias.html` creada por el agente (texto amable + retrato + JSON-LD); honesta: sin backend, GitHub Pages no procesa datos.
- Textos públicos: revisión del usuario en curso.
