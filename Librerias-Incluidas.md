* types: Declaracion de nuevos tipos de variables.
* string: 
   * strlength: Retorna la cantidad de caracteres de una cadena.
   * strEql: compara 2 cadenas y devuelve verdadero si son iguales y falso si son diferentes.
* system:
   * inportb: Toma un puerto y retorna el valor de el.
   * outportb: Toma un puerto y le asigna un valor dado.
* screen:
   * clearLine: Toma un numero de linea inicial y una final, para luego borrarlas de la pantalla.
   * updateCursor: Actualiza la posicion del cursor en pantalla utilizando la funcion outportb en los puertos 0x304 y 0x305, los cuales son encargados de la posicion del cursor en pantalla.
   * clearScreen: Usando la funcion clearLine, limpia toda la pantalla.
   * scrollUp: Redirige el cursor hacia arriba, el numero de lineas indicado.
   * newLineCheck: mueve el cursor al llegar al final del ancho de pantalla, utilizando la funcion scrollup.
   * printch: Imprime el dado caracter en pantalla. Establece los caracteres especiales backspace, tab, \r, \n.
   * printf: Utiliza la funcion printch para imprimir una cadena.
* kb (Keyboard):
   * readStr: Captura las teclas precionadas, retornan el valor ascii en pantalla y retornan la cadena. Utiliza los puertos 0x64 (verifica el estado del teclado para saber cuando esta precionado) y 0x60 (contiene el valor de la tecla precionada).
* util:
   * memory_copy:Copia el valor de los bytes indicados de una locacion a otra.
   * memory_set: Asigna el valor la cantidad de veces indicada a la locacion indicadal.
   * int_to_ascii: Toma un int y lo conviere en char
   * set_idt: Devuelve el IDT construido para ser utilizado. Establece la base y el limite para la memoria.
   * int_to_string:Reversa el orden de los caracteres que se obtienen de int_to_ascii
* idt(Interrupts Descriptor Table):un arreglo de 256
   * set_idt_gate: Construye la estructura y asigna valores a la IDT
   * String_to_int: Convierte una cadena a int
* isr (Interupts Service Routine): Cuando una exepcion no es manejada, el sistema operativo se reinicia. Aqui se manejan as exepciones.
   * isr_install: establece los primeros 32 registros del IDT, los cuales son exepciones.
   * isr#: devuelve un mensaje dependiendo el numero de regitro a donde apunta la exepcion en la IDT.
* shell:
   * launch_shell: Ejecuta la emulacion del shell o consola.
   













