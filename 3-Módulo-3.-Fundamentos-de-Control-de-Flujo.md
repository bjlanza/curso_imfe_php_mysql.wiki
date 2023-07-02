# Módulo 3

![image](https://github.com/bjlanza/curso_imfe_php_mysql/assets/4384524/c1b5f7f7-46b5-4535-a921-af509f9935da)


## Operadores

- [Manual PHP - Operadores en PHP](https://www.php.net/manual/es/language.operators.php) 
- [Manual de PHP - Operadores Lógicos](https://www.php.net/manual/es/language.operators.logical.php)

## Estructuras de Control

### Bucles While

``` php
<?php

// Código PHP de un bucle While
$num = 2;

while ($num < 12) {
	$num += 2;
	echo $num, "\n";
}

?>
```

## Operador de comparación combinada **<=>** (nave espacial)

- [https://wiki.php.net/rfc/combined-comparison-operator](https://wiki.php.net/rfc/combined-comparison-operator)
- [https://codedtag.com/php/php-spaceship-operator/](https://codedtag.com/php/php-spaceship-operator/)
- [https://franktheprogrammer.com/blog/php/php-spaceship-operator](https://franktheprogrammer.com/blog/php/php-spaceship-operator)

En PHP 7, se introdujo una nueva característica, el operador nave espacial. Se utiliza para comparar dos expresiones. 

El operador nave espacial es un operador de tres vías utilizado para realizar una comparación basada en las operaciones mayor que, menor que e igual a. El operador nave espacial realiza las mismas operaciones que los métodos `version_compare()` y `strcmp()`.  

El operador nave espacial se utiliza con los tipos de datos como enteros, flotantes, cadenas, matrices, objetos, etc. He aquí algunos puntos importantes sobre la comparación combinada del operador <=>.  

- El operador nave espacial devolverá 0 si los operandos de ambos lados son iguales.
- El operador nave espacial devolverá 1 si el operando de la izquierda es un valor mayor.
- El operador nave espacial devolverá -1 si el operando de la derecha es un valor mayor.

``` php
<?php
  var_dump( 5 <=> 4 ); // int(1)
?>
```

``` php
<?php
// Integers
echo 1 <=> 1; // 0
echo 1 <=> 2; // -1
echo 2 <=> 1; // 1
 
// Floats
echo 1.5 <=> 1.5; // 0
echo 1.5 <=> 2.5; // -1
echo 2.5 <=> 1.5; // 1
 
// Strings
echo "a" <=> "a"; // 0
echo "a" <=> "b"; // -1
echo "b" <=> "a"; // 1
 
echo "a" <=> "aa"; // -1
echo "zz" <=> "aa"; // 1
 
// Arrays
echo [] <=> []; // 0
echo [1, 2, 3] <=> [1, 2, 3]; // 0
echo [1, 2, 3] <=> []; // 1
echo [1, 2, 3] <=> [1, 2, 1]; // 1
echo [1, 2, 3] <=> [1, 2, 4]; // -1
 
// Objects
$a = (object) ["a" => "b"]; 
$b = (object) ["a" => "b"]; 
echo $a <=> $b; // 0
 
$a = (object) ["a" => "b"]; 
$b = (object) ["a" => "c"]; 
echo $a <=> $b; // -1
 
$a = (object) ["a" => "c"]; 
$b = (object) ["a" => "b"]; 
echo $a <=> $b; // 1
 
$a = (object) ["a" => "b"]; 
$b = (object) ["b" => "b"]; 
echo $a <=> $b; // 0
```


## Recursos educativos:  
- [https://www.php.net/manual/es/language.control-structures.php](https://www.php.net/manual/es/language.control-structures.php)
- [https://aulab.es/articulos-guias-avanzadas/32/secuencia-seleccion-e-iteracion-en-php](https://aulab.es/articulos-guias-avanzadas/32/secuencia-seleccion-e-iteracion-en-php)
- [https://www.w3schools.com/php/php_if_else.asp](https://www.w3schools.com/php/php_if_else.asp)
- [https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_PHP/Operadores](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_PHP/Operadores)
- [https://desarrolloweb.com/manuales/manual-php.html#subtitle22](https://desarrolloweb.com/manuales/manual-php.html#subtitle22)
- [https://www.geeksforgeeks.org/php-decision-making/?ref=lbp](https://www.geeksforgeeks.org/php-decision-making/?ref=lbp)
- [https://www.guru99.com/control-structures-and-loops.html](https://www.guru99.com/control-structures-and-loops.html)
- [https://www.guru99.com/php-loop.html](https://www.guru99.com/php-loop.html)
- [https://www.geeksforgeeks.org/php-loops/](https://www.geeksforgeeks.org/php-loops/)

### Flujogramas

- [Wikipedia - Diagrama de Flujo](https://es.wikipedia.org/wiki/Diagrama_de_flujo)
- [Símbolos comunes de Diagrama de Flujo](https://www.lucidchart.com/pages/es/simbolos-comunes-de-los-diagramas-de-flujo)

### Operador Ternario

- [Wikipedia - Operador Ternario](https://es.wikipedia.org/wiki/Operador_ternario)

``` php
<?php
    
$edad = 8;
$tipo = $edad >= 18 ? "adulto" : "menor";
echo $tipo;

?>
```


## Ejemplos Códigos

### Obtener y cambiar la zona horaria del servidor.
``` php
<!DOCTYPE html>
<html>
<body>

<?php

date_default_timezone_set('Europe/Madrid'); // Establecer la zona horaria de Madrid, España

$timezone = date_default_timezone_get();

echo "La zona horaria actual es: " . $timezone ."<br>";
$serverTime = date("H:i:s"); // Obtener la hora del servidor Apache
echo "La hora del servidor Apache es: " . $serverTime;

?>

</body>
```

``` php
<!DOCTYPE html>
<html>

<body >
<center>

<div style="color: Aqua; background-color: Black; font-size: 20px; padding: 10px;
display: inline-block; text-align: center;" >
<?php

$t= date("h");
echo"<p> The hour of the server is $t<p>" ;

if($t<10){
echo("Buenos días");

}

else if($t<20){
echo("Buenas tardes");
}

else{
echo("Buenas noches");
}

?>
</div>
</body>
</html>
```
