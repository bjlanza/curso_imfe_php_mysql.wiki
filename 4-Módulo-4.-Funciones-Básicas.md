# Funciones Básicas

- **Procedimiento**: Es un conjunto de instrucciones que cumplen una tarea
- **Función**: Como un procedimiento pero retorna un valor
- **Clase**: Concepto de programación orientada a objetos, es una forma de encapsular funcionalidad, contiene campos y métodos.
- **Método**: Puede ser un procedimiento o una función, la diferencia es que le pertenece a una clase.

## Código Reutilizable 

Una función permite almacenar código bajo un nombre y ejecutarlo posteriormente.   

Una función siempre empieza con la palabra clave `function` seguida del nombre con paréntesis y luego llaves de apertura y cierre alrededor del código.  
``` php
<?php
// Se define una función con la palabra reservada "function":
function hello_world() {
    return 'Hola Mundo';
}

```

Para llamar a la función, se utiliza el nombre de la función seguido de un paréntesis.

``` php
echo hello_world(); // => "Hola Mundo"
```

Se pueden establecer valores que se pasarán a una función. Para ello, escriba variables entre los paréntesis de la función. Cada uno de ellos deberá estar separado por una coma.


## Funciones de tipado fuerte en PHP

``` php
#<?php
function primeraLetra(string $palabra):string{
    return $palabra[0];
}
```

## Ejemplos código Funciones

### Separa las letras de una palabra con guiones

``` php
<?php

function escribe_separa($cadena){ 
   	for ($i=0;$i<strlen($cadena);$i++){ 
      	echo $cadena[$i]; 
      	if ($i<strlen($cadena)-1) 
         	echo "-"; 
   	} 
} 

escribe_separa ("hola"); 
echo "\n"; 
escribe_separa ("Texto mas largo, a ver lo que hace"); 
?> 
```


## Recursos Educativos

- [https://www.php.net/manual/es/language.functions.php](https://www.php.net/manual/es/language.functions.php)
- [https://desarrolloweb.com/articulos/312.php](https://desarrolloweb.com/articulos/312.php)
- [https://aulab.es/articulos-guias-avanzadas/33/que-es-una-funcion-en-php](https://aulab.es/articulos-guias-avanzadas/33/que-es-una-funcion-en-php)
- [https://www.w3schools.com/php/php_functions.asp](https://www.w3schools.com/php/php_functions.asp)
- [https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_PHP/Funciones](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_PHP/Funciones)
- [https://calistocode.com/php-function](https://calistocode.com/php-function)
- [https://www.guru99.com/functions-in-php.html](https://www.guru99.com/functions-in-php.html)
- [https://www.tutorialrepublic.com/php-tutorial/php-functions.php](https://www.tutorialrepublic.com/php-tutorial/php-functions.php)
- [https://phptherightway.com/pages/Functional-Programming.html](https://phptherightway.com/pages/Functional-Programming.html)
- [https://www.freecodecamp.org/news/the-php-handbook/#how-functions-work-in-php](https://www.freecodecamp.org/news/the-php-handbook/#how-functions-work-in-php)
