<!-- vscode-markdown-toc -->
* 1. [.h и .c](#1)
* 2. [Сборка](#2)
* 3. [Компиляция по шагам](#3)
* 4. [Makefile](#4)
* 5. [Текстовые файлы](#5)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->

# Сборка и файлы

##  1. <a name='1'></a>.h и .c

`utils.h` - интерфейс, `utils.c` - реализация, `main.c` - вход в программу:

```c
// utils.h
#ifndef UTILS_H
#define UTILS_H
int sum(int a, int b);
#endif
```

```c
// utils.c
#include "utils.h"
int sum(int a, int b) { return a + b; }
```

```c
// main.c
#include <stdio.h>
#include "utils.h"
int main(void) { printf("%d\n", sum(2, 3)); }
```

`#ifndef / #define / #endif` - чтобы заголовок не подключился дважды.

##  2. <a name='2'></a>Сборка

```bash
gcc main.c utils.c -o app
./app
```

Заголовки лежат не рядом - флаг `-I`:

```bash
gcc main.c src/utils.c -Isrc -o app
```

##  3. <a name='3'></a>Компиляция по шагам

```bash
gcc -c main.c -o main.o    # только компиляция
gcc -c utils.c -o utils.o
gcc main.o utils.o -o app  # линковка
```

`undefined reference to 'sum'` - функция объявлена, но нигде не реализована. `multiple definition of 'sum'` - определена в двух файлах.

##  4. <a name='4'></a>Makefile

```makefile
app: main.o utils.o
	gcc -o app main.o utils.o

main.o: main.c utils.h
	gcc -c main.c -o main.o

utils.o: utils.c utils.h
	gcc -c utils.c -o utils.o

clean:
	rm -f *.o app
```

```bash
make        # собрать (пересоберёт только изменённое)
make clean  # удалить собранное
```

##  5. <a name='5'></a>Текстовые файлы

`fopen`/`fclose` - открыть и закрыть. Режимы: `"r"` - читать, `"w"` - писать, `"a"` - дописывать:

```c
FILE *f = fopen("data.txt", "r");
if (f == NULL) return 1;  // не открылся
fclose(f);
```

Запись - `fprintf` (тот же `printf`, только в файл):

```c
FILE *f = fopen("data.txt", "w");
fprintf(f, "%d %d\n", 2, 3);
fclose(f);
```

Чтение - `fgets` (построчно) или `fscanf` (по формату):

```c
char line[256];
FILE *f = fopen("data.txt", "r");
while (fgets(line, sizeof(line), f) != NULL)
    printf("%s", line);
fclose(f);
```

```c
int a, b;
FILE *f = fopen("data.txt", "r");
fscanf(f, "%d %d", &a, &b);
fclose(f);
```

Читать или писать - через `argv`:

```c
int main(int argc, char **argv) {
    // argv[1] - "w" или "r", argv[2] - имя файла
    if (argc < 3) return 1;

    if (argv[1][0] == 'w') {
        FILE *f = fopen(argv[2], "w");
        fprintf(f, "hello\n");
        fclose(f);
    } else {
        char line[256];
        FILE *f = fopen(argv[2], "r");
        while (fgets(line, sizeof(line), f) != NULL)
            printf("%s", line);
        fclose(f);
    }
}
```

`./a.out w data.txt` - записать, `./a.out r data.txt` - прочитать.
