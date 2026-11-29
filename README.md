### Compilation / Derleme

Run the following command in your terminal to compile the project:  
Projeyi derlemek için terminalde aşağıdaki komutu çalıştırın:

```bash
gcc -Wall -Wextra source.c \
    -I. -L. -lgrassfx \
    -Wl,-rpath,'\$ORIGIN' \
    -o output_name \
    \$(pkg-config --cflags --libs elementary ecore evas eina)
```
