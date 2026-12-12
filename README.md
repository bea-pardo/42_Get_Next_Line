*Este proyecto ha sido creado como parte del currículo de 42 por bpardo-l.*

# get_next_line

## Descripción

**get_next_line** es una función en C que lee y devuelve una línea a la vez desde un descriptor de archivo (`fd`). El objetivo de este proyecto es aprender cómo funcionan las **variables estáticas** en C, cómo gestionar memoria dinámica de forma segura (`malloc` y `free`), y cómo leer datos a bajo nivel usando la llamada al sistema `read()`.

Cada llamada a `get_next_line()` devuelve la siguiente línea terminada en `\n`, excepto cuando se alcanza el final del archivo (`EOF`) si el archivo no termina con un salto de línea. Cuando no queda nada por leer o ocurre un error, devuelve `NULL`.

### Estructura del proyecto

```text
.
├── README.md
├── get_next_line.h        # Prototipos, macro BUFFER_SIZE e includes requeridos
├── get_next_line.c        # Funciones principales: read_to_stash, extract_line, update_stash, get_next_line
└── get_next_line_utils.c  # Funciones auxiliares: ft_strlen, ft_strchr, ft_strjoin, ft_substr
```

## Instrucciones

### Compilación

Compila los archivos fuente junto con un main de prueba usando `cc` y las flags `-Wall -Wextra -Werror`. Puedes elegir el tamaño del buffer en tiempo de compilación con `-D BUFFER_SIZE=n` (si se omite, por defecto es 42 en `get_next_line.h`):

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
```

Para testear casos edge durante la evaluación, recompila con diferentes tamaños de buffer:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=1 get_next_line.c get_next_line_utils.c main.c -o gnl
cc -Wall -Wextra -Werror -D BUFFER_SIZE=9999 get_next_line.c get_next_line_utils.c main.c -o gnl
```

### Uso y Main de Evaluación

Copia y pega este `main.c` durante la evaluación para testear cualquier archivo pasado como argumento (por ejemplo, `./gnl README.md`) o entrada estándar (stdin) si se ejecuta sin argumentos:

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int	main(int argc, char **argv)
{
	int		fd;
	char	*line;

	if (argc == 2)
		fd = open(argv[1], O_RDONLY);
	else
		fd = 0;
	if (fd < 0)
		return (1);
	line = get_next_line(fd);
	while (line != NULL)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	if (fd > 0)
		close(fd);
	return (0);
}
```

Ejecútalo contra el propio README.md o lee desde entrada estándar (Ctrl + D para enviar EOF):

```bash
./gnl README.md
./gnl
```

## Algoritmo y estructura de datos

### Cómo funciona el algoritmo

Como `read()` lee bloques fijos de `BUFFER_SIZE` bytes en lugar de parar en `\n`, una lectura a menudo captura caracteres que pertenecen a la siguiente línea. Para conservar esos caracteres sobrantes entre llamadas sin usar variables globales prohibidas, `get_next_line()` usa un único puntero estático `char *stash` y divide el trabajo en cuatro funciones:

**Validación (`get_next_line`):** Comprueba que `fd >= 0` y `BUFFER_SIZE > 0`. Si no, devuelve `NULL`.

**Lectura (`read_to_stash`):** Asigna un buffer temporal en el heap de `BUFFER_SIZE + 1` bytes y llama a `read()` en un bucle hasta que `ft_strchr(stash, '\n')` encuentra un salto de línea o `read()` devuelve 0 (EOF). Cada trozo se añade a `stash` con `ft_strjoin()`, que libera automáticamente el puntero antiguo de `stash` para evitar memory leaks.

**Extracción (`extract_line`):** Cuenta caracteres en `stash` hasta el primer `\n` (incluido) o `\0` y asigna la línea exacta a devolver usando `ft_substr()`.

**Actualización (`update_stash`):** Copia todo lo que queda después del `\n` en una nueva string en el heap para la siguiente llamada y libera el `stash` antiguo. Si no queda `\n` (EOF), `stash` se libera y se pone a `NULL`.

### Estructuras de datos

- **`static char *stash`**: Almacenada en memoria estática (segmento `.bss`, inicializada a `NULL` por defecto) para que su puntero persista entre llamadas a la función mientras permanece privada a `get_next_line()`.

- **Buffer asignado en heap**: Asignado con `malloc()` en lugar de un array en la pila para que flags de compilación extremos como `-D BUFFER_SIZE=10000000` no causen stack overflow.

## Recursos

### Referencias

- `man 2 read` – lectura de bytes desde un file descriptor y manejo de EOF (0) y errores (-1).
- `man 2 open` / `man 2 close` – apertura y cierre de file descriptors en programas de test.
- `man 3 malloc` / `man 3 free` – asignación y limpieza de memoria dinámica en heap.
- `42 Network Urduliz` – Aprendizaje peer-to-peer y revisiones de código.

### Uso de IA

De acuerdo con las directrices de IA de 42, todo el código y lógica en C fueron desarrollados por mí mediante aprendizaje peer-to-peer. La IA se usó para revisar casos edge, verificar cumplimiento de Norminette y formatear este `README.md`. He revisado toda la base de código y puedo explicar cada función y línea durante la evaluación.