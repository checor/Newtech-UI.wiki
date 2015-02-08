## ¡Bienvenido a la Wiki!
Aquí podrás encontrar la documentación y la información necesaria para testear nuestro código. Está parte, como el código y mis estudios, están inconclusos.

## Tecnología a usar
Cython junta lo mejor de dos mundos: La facilidad de escribir y leer programas en Python, junto con la robustez y velocidad de C. Primero se escribirá en Python y las partes que necesiten velocidad y sean críticas para el sistema (como el monitoreo de sensores), serán hechas en C.

## Status actual: Abandonado
### Se perdió el intere$ en desarrollar este sistema
* Interfaz: Desarrollado parte de la interfaz con [Pygame](http://www.pygame.org). Faltan pop-ups e implementación de menús.
* Menués: Sólo un par de pruebas. Escritos en [YAML](http://www.yaml.org/). Lo que se lleva hasta ahora no está bien estandarizado.
* Sensores: Nada. El primero a implementar
* Teclado: Sólo uso del teclado hasta ahora. No se ha implementado el teclado i2c ni el uso del ratón
* Base de datos: Nada. Se tiene pensado usar [SQLite](http://www.sqlite.org/)
