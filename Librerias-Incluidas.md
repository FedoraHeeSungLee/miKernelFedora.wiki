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
   * printf: utiliza la funcion printch para imprimir una cadena.
* kb (Keyboard):
   * readStr: Captura las teclas precionadas, retornan el valor ascii en pantalla y retornan la cadena. Utiliza los puertos 0x64 (verifica el estado del teclado para saber cuando esta precionado) y 0x60 (contiene el valor de la tecla precionada).
* idt(interrupts descriptor Table)
* isr
* util
* shell













