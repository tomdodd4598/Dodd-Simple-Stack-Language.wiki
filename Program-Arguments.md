DSSL accepts an input of one file *maximum* to run. Additional files should be accessed with the `import` keyword (see below). If no file is specified, the interpreter runs in **console mode**.

DSSL also accepts any combination of options:
- `-d`: **Debug mode** will print the stack to the console every time a token action occurs (see below).
- `-n`: **Natives mode** will allow the implementation-dependent `native` keyword to be used.

For example, running the file `script.dssl` with natives enabled would be achieved with **`java -jar dssl.jar -n script.dssl`**, where `dssl.jar` is the DSSL executable jar.