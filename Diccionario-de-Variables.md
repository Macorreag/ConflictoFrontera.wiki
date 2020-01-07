DICCIONARIO DE VARIABLES INTERNAS DEL PROGRAMA

---------Lo que se expone a continuación es para uso exclusivo del programador--------

- .TIPO ENTERO

 i,m, inicio, l, c, columna, fila, registro, dado, p, j,z, temporal, conclusion, tecla,muerte;

- .TIPO BOOLEANO

salida=false;

- .APUNTADORES TIPO BITMAP&#39;S

- .BITMAP \*buffer;
- .BITMAP \*ColombianoD;
- .BITMAP \*ficha;
- .BITMAP \*Dado1;
- .BITMAP \*Dado2;
- .BITMAP \*Dado3;
- .BITMAP \*Dado4;
- .BITMAP \*Dado5;
- .BITMAP \*Dado6;
- .BITMAP \*Dado7;
- .BITMAP \*Dado8;
- .BITMAP \*Dado9;
- .BITMAP \*Dado10

- .ESTRUCTURAS

struct casilla{

                int contenido;

struct NODO{

 int dato;

 int contenido;

        char \*nombre;

 NODO \*siguiente;

};

NODO \*cab;

- .APUNTADORES TIPO CHAR

 char  \*nombre;

- .STRING&#39;S &amp; CHAR&#39;S

string cad3=&quot;-----&quot;;

string cad2=&quot;-----&quot;;

string cadena

char vacio[6]=&quot;°°°°°&quot;;





--Las funciones de las anteriores variables están expuestas como comentarios en el código---