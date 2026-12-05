## Descripción
Can you figure out how this program works to get the flag? Connect to the program with netcat:
`$ nc chatelaine.cylabacademy.net 36748`

The program's source code can be downloaded [here](https://challenge-files.cylabacademy.net/library/8fffd28e5e71954eff5b80565e7f04fb0abfb5e57c7f218bc00474bf9d9ecc10/picker-IV.c). The binary can be downloaded [here](https://challenge-files.cylabacademy.net/library/8fffd28e5e71954eff5b80565e7f04fb0abfb5e57c7f218bc00474bf9d9ecc10/picker-IV).

Hints
1
With Python, there are no binaries. With compiled languages like C, there is source code, and there are binaries. Binaries are created from source code, they are a conversion from the human-readable source code, to the highly efficient machine language, in this case: x86_64.
2
How can you find the address that `win` is at?
## Solución
```

```
1 Descarga los archivos 
2 con nm nombre del binario, puedes observar la direccion de memoria, en este caso la direccion de memoria de la funcion win
3 En el server al concetarte te pide la direccion de la funcion para ejecutarla


## Notas adicionales

## Referencias
