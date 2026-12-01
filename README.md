# UVash: una shell de Unix en C

Práctica de **Estructura de Sistemas Operativos (ESO)** de la Universidad de Valladolid. `UVash` es un intérprete de comandos sencillo con modo interactivo y por lotes, comandos internos, redirección de la salida y ejecución de comandos en paralelo.

## Contexto

Práctica individual, subida a GitHub en marzo de 2025. El profesor dio el enunciado, los tests y el script que los ejecuta, todo dentro de [`laboratorio-eso/`](laboratorio-eso/). Ese material es una adaptación del curso [ostep-projects](https://github.com/remzi-arpacidusseau/ostep-projects) de la Universidad de Wisconsin-Madison. Mi trabajo es la implementación de la shell en [`laboratorio-eso/Practica2/UVash.c`](laboratorio-eso/Practica2/UVash.c).

## Qué hace la shell

```text
$ ./UVash
UVash> ls -l > listado.txt
UVash> cd /tmp
UVash> ./tarea1.sh & ./tarea2.sh & echo hola
UVash> exit
```

| Función | Cómo está implementada |
|---|---|
| Modo interactivo y por lotes | Bucle con `getline()` sobre `stdin` o sobre el fichero que se pasa como argumento. El prompt `UVash> ` solo sale en modo interactivo. |
| Separar la línea en palabras | `strtok()` con espacios y tabuladores en dos pasadas: la primera cuenta las palabras y la segunda llena un array terminado en `NULL`. |
| Comandos internos `exit` y `cd` | Se ejecutan en el propio proceso de la shell, con `chdir()` en el caso de `cd`, y comprueban el número de argumentos. |
| Comandos externos | `fork()` + `execvp()`, que buscan el programa en el `PATH`. |
| Redirección `cmd > fichero` | `open()` con `O_TRUNC` y `dup2()` en el hijo, para `stdout` y `stderr`. Da error si hay más de un fichero o si falta el comando. |
| Comandos en paralelo con `&` | Cada `&` se cambia por `NULL` y así quedan varios `argv` dentro del mismo array. Se lanzan todos y después se espera a cada hijo con `wait()`. |
| Errores | Un único mensaje, `An error has occurred`, por `stderr`, como pide el enunciado. |

Limitaciones conocidas: `>` y `&` tienen que ir separados por espacios (`ls>f` no se reconoce), y los comandos internos no admiten redirección (el enunciado no lo pide).

## Qué es mío y qué no

| Ruta | Autoría |
|---|---|
| `laboratorio-eso/Practica2/UVash.c` | Mío |
| `laboratorio-eso/` (enunciados, tests, `tester/`) | Material del profesor, adaptado de ostep-projects |
| `apuntes/` | Notas mías sobre `vi`/`vim` y una chuleta en PDF |

La Práctica 1 (`UVacat`, `UVagrep`, `UVazip` y `UVaunzip`) solo contiene el enunciado y los tests del profesor. No la entregué desde este repositorio.

## Compilar y ejecutar

Funciona **solo en Linux o WSL**, porque usa `fork`, `execvp`, `dup2` y `wait` de POSIX.

```bash
sudo apt install gcc
git clone https://github.com/ssanjo/ESO.git
cd ESO/laboratorio-eso/Practica2
gcc -o UVash UVash.c -Wall -Werror
./UVash             # modo interactivo
./UVash lote.txt    # modo por lotes
```

## Comprobar que funciona

Los tests del profesor comparan la salida estándar, la salida de error y el código de retorno con los esperados:

```bash
cd ESO/laboratorio-eso/Practica2
./test-UVash.sh        # se para en el primer fallo
./test-UVash.sh -c     # sigue hasta el final
```

Resultado: **22 de 22 tests superados**. Lo he comprobado con gcc 15.2 en Ubuntu sobre WSL 2.

## Créditos y licencia

- Enunciados, tests y `tester/`: material de la asignatura ESO (UVa), basado en [ostep-projects](https://github.com/remzi-arpacidusseau/ostep-projects) de Remzi y Andrea Arpaci-Dusseau.
- `UVash.c`: implementación propia.

El material base no indica ninguna licencia, así que este repositorio tampoco añade una.

## Nota sobre el historial

Los tres primeros commits son de marzo de 2025, cuando hice la práctica. Los posteriores, de diciembre de 2026, ordenan el repositorio para el portfolio: quitan archivos generados, restauran un test del profesor que se había sobrescrito, corrigen una fuga de descriptores en `UVash.c` y añaden este README.
