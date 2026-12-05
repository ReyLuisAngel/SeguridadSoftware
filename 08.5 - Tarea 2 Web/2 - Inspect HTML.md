### Descripción

Can you get the flag? Instance: [http://chatelaine.cylabacademy.net:30237/](http://chatelaine.cylabacademy.net:30237/)

### Solución

1. Se lanzó la instancia y se obtuvo el HTML crudo de la página con `fetch(location.href).then(r=>r.text())` (para ver los comentarios HTML, que no aparecen al renderizar la página ni en el DOM accesible normalmente).
2. Al final del `<body>`, después del texto sobre Histiaeus, había un comentario HTML: `<!--academy{1n5p3t0r_0f_h7ml_22eecea7}-->`

**Flag:** `academy{1n5p3t0r_0f_h7ml_22eecea7}`