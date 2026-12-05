## Descripción
This service can provide you with a random number, but can it do anything else?
Connect to the program with netcat:
`$ nc xebec.cylabacademy.net 44607`
The program's source code can be downloaded [here](https://challenge-files.cylabacademy.net/library/92a680c234b3626f3ee6907cb93b1aad46a7669063c9ea02fae2e07901d24ad8/picker-II.py).
Hints
1
Can you point the program to a function that does something useful for you?
## Solución
```
academy{4_d14m0nd_1n_7h3_r0ugh_193d362d}
```
1 El profe descarga el archivo
2 Lo abre y observa que es lo que devuelve o como
3 Al conectarse al servidor debes ingresar Win que te daba varios numeros a descifrar
4 Con cyberchef se puede el profe decidio hacerlo por python, le dio un split
5 Lo va a volver de ese numero raro a su equivalencia en ASCII
6 Al fin se logra obtener la bandera
## Notas adicionales

## Referencias
