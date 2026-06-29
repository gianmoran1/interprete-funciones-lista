Intérprete de funciones de lista.
  Este es un intérprete del modelo de cálculo denominado "funciones de lista".
En el mismo podremos definir funciones de lista, definir listas, aplicar las 
funciones a listas y buscar una función que lleve de una lista dada a otra.

  Compilación: Para compilar el programa basta con colocar << make >> en la 
terminal.

  Ejecución: Para correr el intérprete colocamos << ./bin/main >> en la terminal.
Para ejecutarlo con Valgrind colocamos << valgrind -s --leak-check=full 
--track-origins=yes --show-leak-kinds=all ./bin/main >> 

  Test: Para probar el programa con las sentencias de el archivo "test.txt" se 
coloca << ./bin/main  < ./test/test.txt >> en la terminal.

  Ejemplo de ejecución: 
> deff Mi = 0i < Si > Dd ;
> defl L1 = [ 1 , 2 , 3 ] ;
> apply Mi L1 ;
>> [ 3 1 2 ]
> search { [ ] , [ 0 , 0 ] ; [ 1 , 2 ] , [ 0 , 1 , 2 , 0 ] } ;
>> 0i 0d 
> Q

  IMPORTANTE: En el enunciado de indican las sentencias search sin llaves, pero
se le deben colocar llaves para empezar a listar los pares.
Además los símbolos de las sentencias se deben separar con un espacio. Por
ejemplo, no es una sentencia valida "defl L1 = [1, 2, 3];", en todo caso se debe
escribir "defl L1 = [ 1 , 2 , 3 ] ;".

  En la carpeta "bin" se guarda el binario resultado de la compilación del
programa. En "build" se guardan los archivos objeto (.o). En "docs" se halla la
documentación del programa. La carpeta "include" es la que tiene los archivos de
cabecera "principales", estos son los que usa el main. En "src" se guardan los
archivos .c de los diferentes módulos del programa y en algunos casos se guardan
junto a sus archivos de cabecera debido a que la implementación es "interna".
Por último, en la carpeta "test" se halla un archivo .txt para probar el
programa. 
