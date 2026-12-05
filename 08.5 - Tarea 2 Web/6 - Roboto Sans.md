### Descripción

The flag is somewhere on this web application, not necessarily on the website. Find it. Instance: [http://xebec.cylabacademy.net:36831/](http://xebec.cylabacademy.net:36831/)

### Solución

1. Se revisó `/robots.txt` (el nombre del reto, "Roboto Sans", es un juego de palabras con "robots").
2. El archivo contenía reglas `Disallow` normales y, entremezcladas, cadenas en Base64:
    - `ZmxhZzEudHh0` → decodifica a `flag1.txt`
    - `anMvbXlmaWxlLnR4dA==` → decodifica a `js/myfile.txt`
    - además de una cadena basura (`svssshjweuiwl;oiho.bsvdaslejg`) como señuelo.
3. `/flag1.txt` devolvió 404 (señuelo).
4. `/js/myfile.txt` sí existía y contenía la flag en texto plano.

**Flag:** `academy{Who_D03sN7_L1k5_90B0T5_f7d32834}`

**Concepto clave:** `robots.txt` no es un mecanismo de seguridad — solo le "pide" a los bots que no indexen ciertas rutas, pero cualquiera puede leerlo y visitar esas rutas directamente; además, ocultar pistas en Base64 dentro de archivos públicos no es ocultamiento real.