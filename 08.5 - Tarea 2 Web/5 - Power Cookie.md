### Descripción

Can you get the flag? Instance: [http://chatelaine.cylabacademy.net:10734/](http://chatelaine.cylabacademy.net:10734/) ("Online Gradebook")

### Solución

1. La página principal ofrece "Continue as guest", que redirige a `check.php`.
2. Como invitado, `check.php` responde "We apologize, but we have no guest services at the moment." — denegado.
3. Se inspeccionaron las cookies (`document.cookie`) y apareció: `isAdmin=0`.
4. Se cambió el valor de la cookie directamente desde la consola:

js

```js
document.cookie = 'isAdmin=1';
```

5. Al recargar `check.php` con la cookie modificada, el servidor confía en el valor del cliente y entrega la flag.

**Flag:** `academy{gr4d3_A_c00k13_2dd015a8}`

**Concepto clave:** las cookies las controla el cliente — si el servidor usa su valor para decidir permisos (`isAdmin`) sin verificarlo contra una sesión/firma del lado del servidor, cualquiera puede modificarla y escalar privilegios.