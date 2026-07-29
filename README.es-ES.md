# SCRYPT: Una Introducción a la Codificación y Cifrado de Shellcode

## Introducción
SCRYPT es un cifrador/codificador de shellcode sencillo que utiliza la librería OpenSSL para cifrar un shellcode mediante el algoritmo de cifrado AES-256-CBC y luego aplica diversas técnicas de codificación para ofuscar un archivo de shellcode dado. Este shellcode cifrado/codificado puede utilizarse tanto para fines legítimos como maliciosos, como la explotación de vulnerabilidades del sistema o la ejecución de código arbitrario.

## Pre-requisitos
Para compilar y ejecutar este programa, necesitará tener instalado `lcrypto` en su sistema. Puede instalarlo utilizando el siguiente comando:
Linux:
```bash
sudo apt-get install openssl
sudo apt-get install libssl-dev
```
Windows:
Para instalar OpenSSL en Windows, puede seguir estos pasos:

1. Descargue el paquete binario de OpenSSL desde el sitio web oficial. Puede descargar el paquete desde el siguiente enlace: https://www.openssl.org/community/binaries.html

2. Elija la versión apropiada de OpenSSL basada en la arquitectura de su sistema (32 bits o 64 bits) y la versión de su sistema operativo.

3. Instale el paquete binario de OpenSSL ejecutando el archivo ejecutable descargado y siguiendo el asistente de instalación.

4. Después de la instalación, añada el directorio `bin` de OpenSSL a la variable de entorno `PATH` de su sistema. Esto le permitirá ejecutar comandos de OpenSSL y utilizar la librería de OpenSSL en sus programas en C.

Para añadir el directorio `bin` de OpenSSL a su variable de entorno `PATH`, puede seguir estos pasos:

1. Abra el Panel de Control de Windows.

2. Haga clic en "Sistema y Seguridad" y luego en "Sistema".

3. Haga clic en "Configuración avanzada del sistema".

4. Haga clic en el botón "Variables de entorno".

5. En la sección "Variables del sistema", desplácese hacia abajo y seleccione la variable "Path", luego haga clic en el botón "Editar".

6. Añada la ruta al directorio `bin` de OpenSSL al final del campo "Valor de la variable", separándola por un punto y coma. Por ejemplo, si OpenSSL está instalado en `C:\OpenSSL-Win64\bin`, añadiría `;C:\OpenSSL-Win64\bin` al final del campo "Valor de la variable".

7. Haga clic en "Aceptar" para guardar los cambios.


MacOS:
Para instalar OpenSSL en MacOS, puede seguir estos pasos:

1. Instale Homebrew, que es un gestor de paquetes para macOS. Puede instalar Homebrew abriendo una ventana de Terminal y ejecutando el siguiente comando:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

2. Una vez instalado Homebrew, puede instalar OpenSSL ejecutando el siguiente comando en la Terminal:

```
brew install openssl
```

3. Después de la instalación, añada el directorio `bin` de OpenSSL a la variable de entorno `PATH` de su sistema. Esto le permitirá ejecutar comandos de OpenSSL y utilizar la librería de OpenSSL en sus programas en C.

Para añadir el directorio `bin` de OpenSSL a su variable de entorno `PATH`, puede seguir estos pasos:

1. Abra la Terminal.

2. Escriba el siguiente comando para abrir el archivo `.bash_profile`:

```
nano ~/.bash_profile
```

3. Añada la siguiente línea al archivo:

```
export PATH="/usr/local/opt/openssl/bin:$PATH"
```

4. Presione `Ctrl+X` para salir de nano, luego presione `Y` para guardar los cambios.

5. Ejecute el siguiente comando para aplicar los cambios:

```
source ~/.bash_profile
```

## Compilación
Para compilar el programa, utilice el siguiente comando:
```bash
gcc -o scrypt scrypt.c -lcrypto -lssl
```
SI ESO NO FUNCIONA, INTENTE ESTO:

```bash
/usr/local/bin/gcc-13 -o scrypt scrypt.c -I/usr/local/opt/openssl/include -L/usr/local/opt/openssl/lib -lcrypto -lssl
```

## Uso
Para utilizar este programa, ejecute el siguiente comando:
```
./scrypt <shellcode_file> <num_iterations>
```
Donde `shellcode_file` es el nombre del archivo que contiene el shellcode que se desea cifrar/codificar (nota: puede tener cualquier extensión de archivo).
&& `num_iterations` es el número de veces que se codificará el shellcode (nota: debe ser un número entero positivo).
Después de ejecutar el programa, el shellcode cifrado/codificado se escribirá en su terminal en formato estilo C. Puede copiar y pegar este shellcode cifrado/codificado en su propio programa en C y utilizarlo para sus propios fines. Se proporciona un ejemplo de decodificador en el archivo `decoder.c`, donde el usuario puede copiar y pegar el shellcode cifrado/codificado en el espacio asignado en la parte superior del archivo y ejecutar el programa para descifrar/decodificar el shellcode y almacenarlo dentro de la variable unsigned char `decrypted_shellcode` (puede compilar este programa de la misma manera que SCRYPT, pero en la plantilla de decodificador proporcionada no es necesario proporcionar argumentos).

## Algoritmo de Cifrado
El código utiliza la librería OpenSSL para cifrar un shellcode mediante el algoritmo de cifrado AES-256-CBC. 
Se genera una clave aleatoria y un vector de inicialización (IV) utilizando la función `RAND_bytes()` de la librería OpenSSL.
Se crea un objeto de contexto `EVP_CIPHER_CTX` utilizando la función `EVP_CIPHER_CTX_new()` de la librería OpenSSL para mantener el estado del cifrado.
El algoritmo de cifrado se inicializa utilizando la función `EVP_EncryptInit_ex()`, que toma como parámetros el contexto de cifrado, el objeto de cifrado AES-256-CBC, la clave y el IV.
La función `EVP_EncryptUpdate()` se utiliza para cifrar el shellcode de entrada utilizando el contexto de cifrado inicializado. El shellcode cifrado se escribe en un búfer llamado `ciphertext`.
Se llama a la función `EVP_EncryptFinal_ex()` para finalizar el proceso de cifrado y escribir cualquier byte restante en el búfer `ciphertext`.
El contexto de cifrado se libera utilizando la función `EVP_CIPHER_CTX_free()`.

## Técnicas de Codificación
SCRYPT utiliza las siguientes técnicas de codificación para ofuscar el shellcode:
* **Codificación XOR**: SCRYPT genera una clave XOR aleatoria del mismo tamaño que el shellcode y aplica la operación XOR a cada byte del shellcode con un byte correspondiente de la clave XOR. Esta técnica puede dificultar que el software antivirus detecte el shellcode.
* **Codificación ROT**: SCRYPT genera un número aleatorio entre 1 y 8 y realiza una operación de rotación (desplazamiento) en cada byte del shellcode por esa cantidad. Esto ofusca aún más el shellcode.
* **Codificación DEC**: SCRYPT resta un valor aleatorio de cada bit del shellcode para producir una representación decimal del valor original. Esta técnica de codificación también se conoce como codificación decimal o decimalización.
* **Codificación NOT**: SCRYPT itera sobre los bytes de los datos de entrada y aplica el operador de negación a nivel de bits (~) a cada byte. Esta operación invierte los bits del byte, cambiando los 0 por 1 y viceversa. El resultado es una versión transformada del shellcode original.

## Payloads de Shellcode
Un shellcode es un fragmento pequeño de código diseñado para realizar una tarea específica o ejecutar código arbitrario cuando se inyecta en un proceso o sistema vulnerable. Los payloads de shellcode pueden utilizarse tanto para fines legítimos como maliciosos, dependiendo del contexto y la intención del usuario.

## Capturas de Pantalla
A continuación se proporcionan dos capturas de pantalla de SCRYPT en acción:

![Screenshot 1](./media/screenshot1.png "Screenshot 1")

![Screenshot 2](./media/screenshot2.png "Screenshot 2")

## Conclusión
SCRYPT proporciona una introducción a la codificación de shellcode y demuestra algunas técnicas básicas de codificación que pueden utilizarse para ofuscar payloads de shellcode. Sin embargo, es importante señalar que el uso de shellcode para fines maliciosos es ilegal y puede tener consecuencias graves. Este programa solo debe utilizarse con fines educativos o de investigación, y no para ninguna actividad maliciosa.
