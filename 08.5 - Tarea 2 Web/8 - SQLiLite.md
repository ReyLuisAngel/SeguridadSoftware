### Descripción

Can you login to this website? Instance: [http://xebec.cylabacademy.net:45642/](http://xebec.cylabacademy.net:45642/) ("Login")

### Solución

1. Formulario clásico de usuario/contraseña sin ninguna protección visible.
2. Se probó una inyección SQL clásica en el campo de usuario:
    - Username: `' OR '1'='1' -- -`
    - Password: `anything`
3. La página devolvió la consulta SQL construida (modo debug/didáctico): `SELECT * FROM users WHERE name='' OR '1'='1' -- -' AND password='anything'` El `OR '1'='1'` hace la condición siempre verdadera y `-- -` comenta el resto de la consulta (incluyendo la verificación de password) → login bypasseado.
4. La página mostró "Logged in!" pero la flag no aparecía visualmente — estaba en un elemento HTML con el atributo `hidden`: `<p hidden>Your flag is: academy{...}</p>` Se leyó inspeccionando el `innerHTML` completo del documento.

**Flag:** `academy{L00k5_l1k3_y0u_solv3d_it_8fcb45de}`

**Concepto clave:** inyección SQL por concatenación directa de entradas del usuario en la consulta (sin sentencias preparadas/parametrizadas); además, ocultar contenido con CSS/atributo `hidden` no es seguro — sigue estando en el HTML y es legible por cualquiera que inspeccione la página.