### Descripción

We have several pages hidden. Can you find the one with the flag? Instance: [http://xebec.cylabacademy.net:44065/](http://xebec.cylabacademy.net:44065/)

### Solución

Se siguió una cadena de rutas ocultas, cada una revelada en el código fuente HTML de la anterior (atributos `src`/`href` apuntando a carpetas no enlazadas desde la navegación visible):

1. `/` → el HTML fuente referencia `secret/assets/index.css` y `secret/assets/DX1KYM.jpg` → se prueba `/secret/`.
2. `/secret/` → mensaje "Finally. You almost found me." y su CSS está en `hidden/file.css` → se prueba `/secret/hidden/`.
3. `/secret/hidden/` → una página de login falsa; el formulario tiene un campo oculto: `<input type="hidden" name="db" value="superhidden/xdfgwd.html">` (el nombre del archivo es un señuelo — da 404 directamente).
4. Siguiendo el patrón de carpetas en vez del archivo señuelo, se probó el **directorio** `/secret/hidden/superhidden/` (sin el `.html`), que index-lista su contenido y muestra directamente la flag.

**Flag:** `academy{succ3ss_@h3n1c@10n_2389750f}`

**Concepto clave:** "seguridad por oscuridad" (ocultar rutas sin protegerlas con autenticación real) no es seguridad — cualquier ruta no listada en la navegación sigue siendo accesible si se conoce o se adivina la URL, y los propios archivos fuente a menudo delatan la siguiente ruta.