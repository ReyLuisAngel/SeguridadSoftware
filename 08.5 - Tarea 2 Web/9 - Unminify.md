### Descripción

I don't like scrolling down to read the code of my website, so I've squished it. As a bonus, my pages load faster! Instance: [http://chatelaine.cylabacademy.net:37384/](http://chatelaine.cylabacademy.net:37384/)
### Solución

1. La página muestra un mensaje genérico ("Welcome to my flag distribution website!").
2. Se inspeccionó el HTML completo (`document.documentElement.innerHTML`), que estaba "minificado" (todo en una sola línea, sin espacios/saltos).
3. Dentro del HTML, casi todos los elementos tenían `class="academy{}"` vacío como relleno/distracción — excepto uno: `<p class="academy{pr3tty_c0d3_c7ba568b}"></p>`

**Flag:** `academy{pr3tty_c0d3_c7ba568b}`

**Concepto clave:** minificar código no es ofuscación real ni seguridad — solo cambia el formato (quita espacios/saltos de línea); el contenido sigue siendo completamente legible si se inspecciona el HTML/JS, aunque sea más incómodo a simple vista.