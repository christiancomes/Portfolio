## Decisiones técnicas

# Formato de tabla visual
He decidido utilizar formato visual, **temporalmente**, para hacer la página más presentable y fácil de leer.
Soy consciente de que usar html no es aconsejable y que se debe usar CSS pero aún no hemos llegado a CSS y desconozco cómo usarlo, tan pronto lleguemos, pasaré a sustituir el método.

# He presentado a la IA con el siguiente prompt.

"User: Necesito que asumas el rol de un profesor de LMGI de ASIR y teniendo en cuenta que soy alumno principiante de primero me expliques en la construcción semántica y accesible de sitios webs cómo se construyen tablas correctamente, cómo les damos formato SIN css, y que generes el código de ejemplo para que yo lo pegue en un archivo y pueda estudiarlo.
"
# Esta es su respuesta inicial y el resto de la interacción
"
Copilot: Read , line 1 to the end
Completed with input: {
  "path": "/run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/proyectos.html",
  "view_range": [
    1,
    -1
  ]
}

Find files matching `**/*`

# Tablas semánticas y accesibles en HTML

Una tabla HTML debe utilizarse para representar **datos relacionados entre filas y columnas**, por ejemplo:

- Horarios.
- Inventarios.
- Precios.
- Calificaciones.
- Listados comparativos.
- Características de varios proyectos.

No debemos utilizar tablas para organizar visualmente una página. Para organizar el diseño de un sitio se utilizan elementos semánticos como `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` y `<footer>`, como ya haces en `proyectos.html`.

---

## 1. Estructura básica de una tabla

La estructura mínima es:

```html
<table>
  <tr>
    <td>Dato de la primera celda</td>
    <td>Dato de la segunda celda</td>
  </tr>
</table>
```

Sin embargo, esta tabla no es suficientemente descriptiva ni accesible porque:

- No tiene un título.
- No diferencia los encabezados de los datos.
- Un lector de pantalla no sabe qué significado tiene cada columna.

Una tabla correctamente construida utiliza normalmente:

```html
<table>
  <caption>Título o descripción de la tabla</caption>

  <thead>
    <tr>
      <th scope="col">Encabezado de columna</th>
      <th scope="col">Otro encabezado</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Dato</td>
      <td>Dato</td>
    </tr>
  </tbody>
</table>
```

---

# 2. Elementos principales

## `<table>`

Es el elemento que contiene toda la tabla.

```html
<table>
  ...
</table>
```

No debe utilizarse para crear columnas visuales de una página. Su finalidad es mostrar información tabular.

---

## `<caption>`

Proporciona un título o una descripción breve de la tabla.

```html
<caption>Inventario de servidores del clúster Nucster</caption>
```

Es importante porque una persona que utiliza un lector de pantalla puede conocer la finalidad de la tabla antes de recorrer sus celdas.

El `<caption>` debe colocarse inmediatamente después de abrir `<table>`.

---

## `<thead>`

Contiene las filas de encabezado de la tabla.

```html
<thead>
  <tr>
    <th scope="col">Servidor</th>
    <th scope="col">Sistema operativo</th>
  </tr>
</thead>
```

---

## `<tbody>`

Contiene el cuerpo principal de la tabla, es decir, los datos.

```html
<tbody>
  <tr>
    <td>Nucster 01</td>
    <td>Proxmox VE</td>
  </tr>
</tbody>
```

---

## `<tfoot>`

Contiene información final o un resumen.

```html
<tfoot>
  <tr>
    <th scope="row" colspan="2">Total de servidores: 3</th>
  </tr>
</tfoot>
```

No es obligatorio utilizar `<tfoot>`, pero resulta útil cuando la tabla tiene totales, resúmenes o notas finales.

---

## `<tr>`

Significa **table row**, es decir, fila de tabla.

```html
<tr>
  ...
</tr>
```

Cada fila debe contener celdas `<th>` o `<td>`.

---

## `<th>`

Significa **table header**, es decir, celda de encabezado.

```html
<th scope="col">Nombre</th>
```

Se utiliza para indicar el título de una columna o de una fila.

Los encabezados son importantes para la accesibilidad porque permiten que un lector de pantalla relacione cada dato con su encabezado correspondiente.

---

## `<td>`

Significa **table data**, es decir, celda de datos.

```html
<td>Servidor 01</td>
```

Contiene la información normal de la tabla.

---

# 3. El atributo `scope`

El atributo `scope` indica qué datos describe un encabezado.

## `scope="col"`

Se utiliza cuando el encabezado describe una columna completa.

```html
<th scope="col">Proyecto</th>
<th scope="col">Estado</th>
<th scope="col">Año</th>
```

Visualmente sería:

| Proyecto | Estado | Año |
|---|---|---|
| Nucster | En desarrollo | 2026 |

---

## `scope="row"`

Se utiliza cuando el encabezado describe una fila.

```html
<tr>
  <th scope="row">Nucster</th>
  <td>En desarrollo</td>
  <td>2026</td>
</tr>
```

En este caso, `Nucster` identifica toda la fila.

---

# 4. Combinar celdas con `colspan`

`colspan` permite que una celda ocupe varias columnas.

```html
<th colspan="3">Información del proyecto</th>
```

Por ejemplo:

```html
<tr>
  <th colspan="3">Proyecto Nucster</th>
</tr>
```

La celda ocupará el espacio correspondiente a tres columnas.

Debe utilizarse únicamente cuando la combinación tenga sentido semántico. No debe emplearse para crear espacios o decorar la tabla.

---

# 5. Combinar celdas con `rowspan`

`rowspan` permite que una celda ocupe varias filas.

```html
<td rowspan="2">En desarrollo</td>
```

Ejemplo:

```html
<tr>
  <th scope="row">Servidor 01</th>
  <td rowspan="2">En desarrollo</td>
</tr>
<tr>
  <th scope="row">Servidor 02</th>
</tr>
```

La celda `En desarrollo` se relaciona con las dos filas siguientes.

Es importante contar correctamente las celdas. Si utilizamos `rowspan` o `colspan`, algunas filas tendrán menos elementos escritos porque una celda está ocupando el espacio de varias.

---

# 6. Cómo dar formato sin CSS

Aunque lo recomendable en HTML moderno es utilizar CSS para el formato, HTML permite algunos atributos de presentación.

Un ejemplo sencillo es:

```html
<table border="1">
```

El atributo `border="1"` muestra un borde alrededor de la tabla y sus celdas.

También existen otros atributos tradicionales:

```html
<table border="1" cellpadding="8" cellspacing="0" width="100%">
```

Estos atributos significan:

- `border="1"`: muestra un borde.
- `cellpadding="8"`: añade espacio interior dentro de las celdas.
- `cellspacing="0"`: elimina el espacio entre las celdas.
- `width="100%"`: intenta hacer que la tabla ocupe todo el ancho disponible.

Para cambiar el color de fondo sin CSS, algunos navegadores todavía interpretan:

```html
<th bgcolor="#1f4e79">Proyecto</th>
```

Para alinear el contenido:

```html
<td align="center">En desarrollo</td>
```

Para alinear verticalmente:

```html
<td valign="top">Descripción del proyecto</td>
```

## Importante

Estos atributos son una forma antigua de presentación. En HTML moderno se consideran menos recomendables porque mezclan:

- La estructura y el significado: HTML.
- La apariencia visual: CSS.

Aun así, son útiles para comprender cómo se podía dar formato a una tabla **sin utilizar CSS**, que es el objetivo de este ejercicio.

La estructura semántica y la accesibilidad no dependen de estos atributos. Una tabla puede tener bordes y colores, pero seguirá siendo accesible principalmente gracias a:

- `<caption>`.
- `<thead>`.
- `<tbody>`.
- `<th>`.
- `scope`.
- Una estructura lógica.
- Texto comprensible.

---

# 7. Código completo para estudiar

Puedes copiar el siguiente contenido en un archivo llamado, por ejemplo, `tabla.html`:

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>Ejemplo de tabla accesible</title>
  </head>

  <body>
    <header>
      <h1>Inventario del homelab</h1>

      <nav aria-label="Navegación principal">
        <a href="#inventario">Ir al inventario</a>
        <a href="#explicacion">Ir a la explicación</a>
      </nav>
    </header>

    <main>
      <section id="inventario" aria-labelledby="titulo-inventario">
        <h2 id="titulo-inventario">Inventario de servidores</h2>

        <p>
          La siguiente tabla muestra algunos equipos del clúster Nucster.
        </p>

        <table border="1" cellpadding="8" cellspacing="0" width="100%">
          <caption>
            Inventario de servidores del clúster Nucster
          </caption>

          <thead>
            <tr>
              <th scope="col">Equipo</th>
              <th scope="col">Función</th>
              <th scope="col">Sistema</th>
              <th scope="col">Estado</th>
              <th scope="col">Año de instalación</th>
            </tr>
          </thead>

          <tbody>
            <tr>
              <th scope="row">Nucster 01</th>
              <td>Nodo de virtualización</td>
              <td>Proxmox VE</td>
              <td>Operativo</td>
              <td>2026</td>
            </tr>

            <tr>
              <th scope="row">Nucster 02</th>
              <td>Nodo de virtualización</td>
              <td>Proxmox VE</td>
              <td>Operativo</td>
              <td>2026</td>
            </tr>

            <tr>
              <th scope="row">Firewall</th>
              <td>Enrutamiento y seguridad</td>
              <td>pfSense</td>
              <td>En pruebas</td>
              <td>2026</td>
            </tr>
          </tbody>

          <tfoot>
            <tr>
              <th scope="row" colspan="4" align="right">
                Total de equipos:
              </th>
              <td align="center">3</td>
            </tr>
          </tfoot>
        </table>
      </section>

      <section id="explicacion" aria-labelledby="titulo-explicacion">
        <h2 id="titulo-explicacion">Explicación de la tabla</h2>

        <dl>
          <dt><code>&lt;caption&gt;</code></dt>
          <dd>
            Indica el título y el contenido general de la tabla.
          </dd>

          <dt><code>&lt;thead&gt;</code></dt>
          <dd>
            Contiene la fila de encabezados de las columnas.
          </dd>

          <dt><code>&lt;tbody&gt;</code></dt>
          <dd>
            Contiene los datos principales.
          </dd>

          <dt><code>&lt;tfoot&gt;</code></dt>
          <dd>
            Contiene el resumen final de la tabla.
          </dd>

          <dt><code>&lt;th scope="col"&gt;</code></dt>
          <dd>
            Indica que una celda es el encabezado de una columna.
          </dd>

          <dt><code>&lt;th scope="row"&gt;</code></dt>
          <dd>
            Indica que una celda es el encabezado de una fila.
          </dd>

          <dt><code>&lt;td&gt;</code></dt>
          <dd>
            Contiene un dato normal de la tabla.
          </dd>
        </dl>
      </section>
    </main>

    <footer>
      <p>Ejemplo educativo de HTML semántico y accesible.</p>
    </footer>
  </body>
</html>
```

---

# 8. Qué hace accesible a esta tabla

Este ejemplo es accesible por varios motivos:

### Tiene un título

```html
<caption>
  Inventario de servidores del clúster Nucster
</caption>
```

La persona sabe qué información va a consultar.

### Utiliza encabezados reales

```html
<th scope="col">Equipo</th>
```

No se han creado encabezados escribiendo datos normales dentro de `<td>`.

### Tiene encabezados de fila

```html
<th scope="row">Nucster 01</th>
```

El nombre del equipo identifica el resto de datos de esa fila.

### La tabla tiene una estructura lógica

La información está organizada así:

1. Encabezado de la tabla.
2. Cuerpo con los datos.
3. Pie con el total.

### No utiliza una tabla para maquetar

La tabla contiene datos relacionados. No se utiliza para colocar el menú a la izquierda, el contenido en el centro o el pie de página abajo.

### No utiliza espacios vacíos

No se deben crear espacios escribiendo muchas celdas vacías:

```html
<!-- Evitar -->
<td>&nbsp;</td>
<td>&nbsp;</td>
```

Si se necesita separación visual, lo apropiado es utilizar CSS.

---

# 9. Errores habituales

## Error 1: Usar `<td>` para los encabezados

Incorrecto:

```html
<tr>
  <td>Nombre</td>
  <td>Estado</td>
</tr>
```

Correcto:

```html
<tr>
  <th scope="col">Nombre</th>
  <th scope="col">Estado</th>
</tr>
```

---

## Error 2: No utilizar `<caption>`

Incorrecto:

```html
<h2>Inventario</h2>

<table>
  ...
</table>
```

Aunque el `<h2>` puede explicar el contenido de la sección, el `<caption>` identifica específicamente la tabla.

Mejor:

```html
<table>
  <caption>Inventario de servidores</caption>
  ...
</table>
```

Se pueden utilizar ambos elementos si la página necesita un título de sección y la tabla necesita una descripción propia.

---

## Error 3: Crear una tabla para organizar el diseño

Incorrecto:

```html
<table>
  <tr>
    <td>Menú</td>
    <td>Contenido principal</td>
  </tr>
</table>
```

Para esto se deben utilizar elementos semánticos:

```html
<header>
  <nav>Menú</nav>
</header>

<main>
  Contenido principal
</main>
```

---

## Error 4: Desordenar el número de columnas

Si la tabla tiene cinco encabezados, normalmente cada fila debe tener cinco celdas:

```html
<tr>
  <th scope="col">Equipo</th>
  <th scope="col">Función</th>
  <th scope="col">Sistema</th>
  <th scope="col">Estado</th>
  <th scope="col">Año</th>
</tr>
```

Después, cada fila de datos debería tener cinco celdas:

```html
<tr>
  <th scope="row">Nucster 01</th>
  <td>Virtualización</td>
  <td>Proxmox VE</td>
  <td>Operativo</td>
  <td>2026</td>
</tr>
```

Las excepciones son las combinaciones realizadas con `colspan` o `rowspan`.

---

# 10. Esquema para memorizar

Puedes recordar esta estructura:

```html
<table>
  <caption>Título de la tabla</caption>

  <thead>
    <tr>
      <th scope="col">Encabezado 1</th>
      <th scope="col">Encabezado 2</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">Nombre de la fila</th>
      <td>Dato</td>
    </tr>
  </tbody>

  <tfoot>
    <tr>
      <td colspan="2">Resumen</td>
    </tr>
  </tfoot>
</table>
```

La idea fundamental es:

> **HTML describe qué es cada cosa; CSS describe cómo se ve.**

En una tabla:

- `<table>` indica que hay una tabla.
- `<caption>` explica su finalidad.
- `<th>` identifica los encabezados.
- `<td>` contiene los datos.
- `scope` relaciona los encabezados con sus filas o columnas.
- `border`, `cellpadding`, `cellspacing`, `align` y `bgcolor` modifican la apariencia sin CSS, aunque son atributos antiguos y no recomendables para proyectos modernos.

User: revisa semánticamente tabla.html

Copilot: Search for `tabla\.html|<table`

Read , line 1 to the end
Completed with input: {
  "path": "/run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/tabla.html",
  "view_range": [
    1,
    -1
  ]
}

Read , line 1 to the end
Completed with input: {
  "path": "/run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/ContextoIA/memoriaagente.md",
  "view_range": [
    1,
    -1
  ]
}

Read , line 1 to the end
Completed with input: {
  "path": "/run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/AGENTS.md",
  "view_range": [
    1,
    -1
  ]
}

Voy a revisar la estructura de la tabla y sus relaciones entre encabezados, grupos y datos, sin modificar el archivo. También comprobaré si los enlaces de sus celdas apuntan a documentos existentes.

Search for `<section|<h2|<table|<caption|<thead|<tbody|<tr|<th|<td|</thead>|</tbody>|port...`

Find files matching `content/posts/portfolio/*`

Search for `aria-labelledby="indice_proyectos"|id="indice_proyectos"|id="titulo-indice-pr...`

## Revisión semántica de `tabla.html`

La tabla tiene una buena base: utiliza `<table>`, `<caption>`, `<thead>`, `<tbody>`, `<th>`, `<td>` y `scope`. Sin embargo, hay **tres problemas semánticos principales** que deberías corregir.

---

## 1. `aria-labelledby` apunta al elemento equivocado

En la línea 39 tienes:

```html
<section id="indice_proyectos" aria-labelledby="indice_proyectos">
```

Pero el encabezado de la sección tiene otro identificador:

```html
<h2 id="titulo-indice-proyectos">Índice de Proyectos</h2>
```

El atributo `aria-labelledby` debe apuntar al `id` del encabezado que describe la sección.

### Corrección

```html
<section id="indice_proyectos" aria-labelledby="titulo-indice-proyectos">
```

Así, un lector de pantalla entenderá que el nombre de la sección es «Índice de Proyectos».

Este problema aparece en la sección de la tabla de [tabla.html](</run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/tabla.html>:39).

---

## 2. La segunda fila de encabezados está fuera de `<thead>`

Actualmente tienes:

```html
<thead>
  <tr>
    <th scope="col" colspan="2">Nucster</th>
    <th scope="col">Portfolio</th>
  </tr>
</thead>

<tr>
  <th scope="col">Blog</th>
  <th scope="col">Informes</th>
  <th scope="col">Blog de Construcción</th>
</tr>

<tbody>
```

La fila que contiene `Blog`, `Informes` y `Blog de Construcción` también es una fila de encabezados. Por tanto, debe estar dentro de `<thead>`.

Ahora mismo está colocada directamente entre `</thead>` y `<tbody>`. El navegador puede intentar corregir automáticamente esta estructura, pero semánticamente no es correcta.

### Corrección básica

```html
<thead>
  <tr>
    <th scope="colgroup" colspan="2">Nucster</th>
    <th scope="colgroup">Portfolio</th>
  </tr>

  <tr>
    <th scope="col">Blog</th>
    <th scope="col">Informes</th>
    <th scope="col">Blog de Construcción</th>
  </tr>
</thead>
```

La estructura correcta sería:

```html
<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <caption>
    Índice de proyectos aquí publicados.
  </caption>

  <thead>
    <tr>
      <th scope="colgroup" colspan="2">Nucster</th>
      <th scope="colgroup">Portfolio</th>
    </tr>

    <tr>
      <th scope="col">Blog</th>
      <th scope="col">Informes</th>
      <th scope="col">Blog de Construcción</th>
    </tr>
  </thead>

  <tbody>
    ...
  </tbody>
</table>
```

---

## 3. El primer nivel de encabezados debe utilizar `scope="colgroup"`

En la primera fila tienes:

```html
<th scope="col" colspan="2">Nucster</th>
```

`Nucster` no representa una columna concreta. Representa un **grupo de dos columnas**:

- Blog.
- Informes.

Por eso es más correcto utilizar:

```html
<th scope="colgroup" colspan="2">Nucster</th>
```

El encabezado `Portfolio` también representa un grupo, aunque solo contenga una columna:

```html
<th scope="colgroup">Portfolio</th>
```

La diferencia es:

```html
scope="col"
```

Indica el encabezado de una columna.

```html
scope="colgroup"
```

Indica el encabezado de un grupo de columnas.

---

# Estructura semántica corregida

La parte principal de la tabla debería quedar así:

```html
<section id="indice_proyectos" aria-labelledby="titulo-indice-proyectos">
  <h2 id="titulo-indice-proyectos">Índice de Proyectos</h2>

  <p>
    La siguiente tabla recoge de forma clara los proyectos actuales.
  </p>

  <table border="1" cellpadding="8" cellspacing="0" width="100%">
    <caption>
      Índice de proyectos aquí publicados.
    </caption>

    <thead>
      <tr>
        <th scope="colgroup" colspan="2">Nucster</th>
        <th scope="colgroup">Portfolio</th>
      </tr>

      <tr>
        <th scope="col">Blog</th>
        <th scope="col">Informes</th>
        <th scope="col">Blog de Construcción</th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>
          <a href="content/posts/nucster/cluster01elgermen.html">
            Clúster 01 - El germen
          </a>
        </td>

        <td>
          <a href="content/informes/nucster/informe-cluster01.html">
            INF-2026-01 - Clúster 01: fase de planificación
          </a>
        </td>

        <td>
          <a href="content/posts/portfolio/portfolio01planificacion.html">
            Portfolio 01 - Planificación
          </a>
        </td>
      </tr>

      <tr>
        <td>
          <a href="content/posts/nucster/cluster02primerospasos.html">
            Clúster 02 - Primeros pasos
          </a>
        </td>

        <td>
          <a href="content/informes/nucster/informe-cluster02.html">
            INF-2026-02 - Clúster 02: puesta en servicio del clúster Proxmox
          </a>
        </td>

        <td>
          <a href="content/posts/portfolio/portfolio02construccion.html">
            Portfolio 02 - Construcción
          </a>
        </td>
      </tr>

      <tr>
        <td>
          <a href="content/posts/nucster/cluster03primerpfsense.html">
            Clúster 03 - El primer pfSense
          </a>
        </td>

        <td>
          <a href="content/informes/nucster/informe-cluster03.html">
            INF-2026-03 - Clúster 03: instalación del firewall pfSense master
          </a>
        </td>

        <td>
          <a href="content/posts/portfolio/portfolio03configuracion.html">
            Portfolio 03 - Configuración
          </a>
        </td>
      </tr>
    </tbody>
  </table>
</section>
```

---

# 4. Hay un enlace que parece estar roto

En la línea 73 aparece:

```html
<a href="content/posts/portfolio/portfolio03configuracion.html">
```

Pero en la carpeta del proyecto existe:

```text
portfolio03validacion.html
```

Y no existe:

```text
portfolio03configuracion.html
```

Además, en la lista de «Entradas Recientes» enlazas a:

```html
portfolio03validacion.html
```

Por tanto, debes comprobar cuál es el título y el nombre correcto del documento:

```html
<a href="content/posts/portfolio/portfolio03validacion.html">
  Portfolio 03 - Validación y accesibilidad
</a>
```

Este problema no es estrictamente semántico, pero sí afecta a la calidad y funcionalidad de la tabla: una tabla accesible no debe contener enlaces que lleven a páginas inexistentes.

---

# 5. Los atributos de formato funcionan, pero son antiguos

Actualmente utilizas:

```html
<table border="1" cellpadding="8" cellspacing="0" width="100%">
```

Para el ejercicio de practicar tablas **sin CSS**, es comprensible y visualmente funcionará.

Sin embargo, en HTML moderno estos atributos son antiguos y no recomendables:

- `border`
- `cellpadding`
- `cellspacing`
- `width`

La semántica de la tabla no depende de ellos. Su función es únicamente visual.

En un proyecto moderno lo habitual sería:

```html
<table>
```

Y la apariencia se definiría con CSS. Como tu objetivo es estudiar cómo dar formato sin CSS, puedes mantenerlos en este ejercicio, pero conviene saber que un validador HTML puede señalar su uso como obsoleto.

---

# Resultado de la revisión

| Elemento | Estado |
|---|---|
| `<caption>` | Correcto |
| `<thead>` | Correcto, pero debe contener las dos filas de encabezados |
| `<tbody>` | Correcto |
| `<th>` | Correctamente utilizado |
| `scope="col"` | Correcto en los encabezados inferiores |
| `scope="colgroup"` | Recomendable en `Nucster` y `Portfolio` |
| `aria-labelledby` | Debe apuntar a `titulo-indice-proyectos` |
| Filas de datos | Correctas |
| Enlaces | Uno parece apuntar a un archivo inexistente |
| Atributos visuales sin CSS | Válidos para el ejercicio, aunque antiguos |

## Valoración final

La tabla está **bien planteada para un nivel inicial**, pero antes de considerarla semánticamente correcta deberías:

1. Corregir el `aria-labelledby`.
2. Introducir la segunda fila de encabezados dentro de `<thead>`.
3. Cambiar el primer encabezado a `scope="colgroup"`.
4. Revisar el enlace de `portfolio03configuracion.html`.

No es necesario añadir `<tfoot>`, porque la tabla no contiene totales ni un resumen final.

User: He corregido los errores, vuelve a revisar

Copilot: Voy a comprobar de nuevo únicamente la estructura semántica corregida y los enlaces de la tabla, sin hacer cambios en el archivo.

Read , lines 35 to 110
Completed with input: {
  "path": "/run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/tabla.html",
  "view_range": [
    35,
    110
  ]
}

Find files matching `content/posts/portfolio/*`

Search for `href="[^"]+"`

## Segunda revisión de `tabla.html`

Has corregido correctamente los problemas principales:

- `aria-labelledby` ahora apunta al encabezado correcto:
  ```html
  <section id="indice_proyectos"
           aria-labelledby="titulo-indice-proyectos">
  ```
- Las dos filas de encabezados están dentro de `<thead>`.
- `Nucster` utiliza correctamente:
  ```html
  <th scope="colgroup" colspan="2">Nucster</th>
  ```
- El enlace de Portfolio 03 apunta ahora a un archivo existente:
  ```html
  portfolio03validacion.html
  ```
- La tabla mantiene una estructura ordenada:
  ```text
  table
  ├── caption
  ├── thead
  │   ├── grupo de columnas
  │   └── encabezados concretos
  └── tbody
      └── filas de datos
  ```

## Única mejora semántica pendiente

En esta línea:

```html
<th scope="col">Portfolio</th>
```

`Portfolio` también representa un grupo de columnas, aunque solamente tenga una columna hija. Por coherencia con `Nucster`, podrías escribir:

```html
<th scope="colgroup">Portfolio</th>
```

La cabecera quedaría:

```html
<tr>
  <th scope="colgroup" colspan="2">Nucster</th>
  <th scope="colgroup">Portfolio</th>
</tr>
```

No es un error grave dejar `scope="col"` en `Portfolio`, porque visualmente y para una tabla sencilla funcionará. Sin embargo, `scope="colgroup"` describe mejor la relación jerárquica de la primera fila:

- `Nucster` agrupa `Blog` e `Informes`.
- `Portfolio` agrupa `Blog de Construcción`.

## Conclusión

La tabla está ahora **semánticamente bien estructurada y accesible para el nivel del ejercicio**. Solo recomendaría cambiar `scope="col"` por `scope="colgroup"` en `Portfolio` para que los dos encabezados principales tengan el mismo tratamiento semántico.

No he realizado cambios en el archivo.

User: revisa de nuevo

Copilot: Haré una comprobación final del encabezado de grupos y de la tabla completa, incluyendo la consistencia de sus enlaces, sin modificar [tabla.html](</run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/tabla.html>).

Read [](), lines 35 to 78
Completed with input: {
  "path": "/run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/tabla.html",
  "view_range": [
    35,
    78
  ]
}

Search for `<section id=|<h2 id=|<table|<caption|<thead>|</thead>|<tbody>|</tbody>|<th |<td>`

Find files matching `content/{posts/nucster,informes/nucster,posts/portfolio}/*.html`

## Revisión final de [tabla.html](</run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/tabla.html>)

La tabla está ahora **correctamente estructurada desde el punto de vista semántico**.

### Comprobaciones correctas

- La sección apunta al encabezado adecuado:

```html
<section id="indice_proyectos"
         aria-labelledby="titulo-indice-proyectos">
```

- El `<h2>` tiene un `id` único y correcto.
- La tabla tiene `<caption>`.
- Las dos filas de encabezados están dentro de `<thead>`.
- El cuerpo está dentro de `<tbody>`.
- Los encabezados de grupos utilizan correctamente:

```html
<th scope="colgroup">
```

- Los encabezados concretos utilizan:

```html
<th scope="col">
```

- El grupo `Nucster` ocupa correctamente dos columnas:

```html
<th scope="colgroup" colspan="2">Nucster</th>
```

- Cada fila de datos contiene tres celdas, que corresponden con:

```text
Blog | Informes | Blog de Construcción
```

- Los enlaces de la tabla apuntan a archivos existentes, incluido:

```html
content/posts/portfolio/portfolio03validacion.html
```

## Estructura obtenida

```text
<table>
├── <caption>
├── <thead>
│   ├── Nucster
│   │   ├── Blog
│   │   └── Informes
│   └── Portfolio
│       └── Blog de Construcción
└── <tbody>
    ├── Fila de Clúster 01
    ├── Fila de Clúster 02
    └── Fila de Clúster 03
```

Esta relación es comprensible tanto visualmente como para un lector de pantalla.

## Única observación no relacionada directamente con la tabla

Si [tabla.html](</run/media/kolvert/Datos/ASIR/Primero/Lenguajes_de_Marcas/Q4UD4/Trabajo/comes_christian_tema_04/tabla.html>) se abre como una página independiente, revisa esta parte de la navegación:

```html
<a href="proyectos.html" aria-current="page">Proyectos</a>
```

En ese caso, `aria-current="page"` está señalando `proyectos.html`, aunque la página actual es `tabla.html`. Si `tabla.html` solo es un archivo de estudio y no una página publicada, puedes dejarlo así. Si se va a publicar como página independiente, habría que adaptar la navegación.

Los atributos `border`, `cellpadding`, `cellspacing` y `width` siguen siendo antiguos, pero son coherentes con tu objetivo de practicar formato sin CSS.

### Veredicto

**Tabla aprobada semánticamente y accesible para el nivel del ejercicio.** No necesita más cambios estructurales.
"
