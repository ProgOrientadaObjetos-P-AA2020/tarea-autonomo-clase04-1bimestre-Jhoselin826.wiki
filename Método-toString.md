
El método toString() es un método de la clase Object. Como todos los objetos en Java heredan de dicha clase, todos ellos tienen acceso a este método. Siempre y cuando la referencia que utilices no apunte a null, llamar al método toString() va a compilar.

Aquí toString() de la clase Object se reemplaza en la clase Objeto para proporcionar datos significativos sobre el objeto al imprimirlo.

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-Jhoselin826/blob/master/deber/programacion.PNG)

Cuando se utiliza println() , el método toString() del objeto se llama implícitamente.

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-Jhoselin826/blob/master/deber/programacion1.PNG)

Si el toString() no se reemplaza en la clase de Objeto mencionada anteriormente, System.out.println(objeto) puede devolver Objeto@659e0bfd o una cadena similar casi sin información útil, excepto el nombre de la clase.

Bibliográfica:

* RipTutorial(2019)."Java Langueage". recuperado de "https://riptutorial.com/es/java/example/568/metodo-tostring---"

* Berenguer, M. C. (2019, marzo 22). " Aprende a utilizar el método toString() en Java". Recuperado de "https://javautodidacta.es/metodo-tostring-java/"
