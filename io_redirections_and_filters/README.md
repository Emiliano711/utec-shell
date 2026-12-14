# 0. Hello, World

## Descripción

Este ejercicio consiste en crear un script de Bash que imprima el mensaje `Hello, World` seguido de una nueva línea en la salida estándar.

## Requisitos

- El script debe imprimir exactamente `Hello, World`.
- Debe finalizar con un salto de línea.
- El archivo debe ser ejecutable.

## Archivo

- **`0-hello_world`**: contiene el script que imprime `Hello, World` en la salida estándar.

## Ejecución

Para ejecutar el script:

```bash
./0-hello_world
```

**Salida esperada:**

```text
Hello, World
```

Para comprobar que el mensaje termina con un salto de línea:

```bash
./0-hello_world | cat -e
```

**Salida esperada:**

```text
Hello, World$
```

El símbolo `$` representa el final de la línea.