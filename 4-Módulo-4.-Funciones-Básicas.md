# Funciones Básicas

![image](https://github.com/bjlanza/curso_imfe_php_mysql/assets/4384524/c1b5f7f7-46b5-4535-a921-af509f9935da)


## Conceptos 

- **Procedimiento**: Es un conjunto de instrucciones que cumplen una tarea
- **Función**: Como un procedimiento pero retorna un valor
- **Clase**: Concepto de programación orientada a objetos, es una forma de encapsular funcionalidad, contiene campos y métodos.
- **Método**: Puede ser un procedimiento o una función, la diferencia es que le pertenece a una clase.

### Parámetros vs Argumentos  

- [https://learn.microsoft.com/es-es/dotnet/visual-basic/programming-guide/language-features/procedures/differences-between-parameters-and-arguments](https://learn.microsoft.com/es-es/dotnet/visual-basic/programming-guide/language-features/procedures/differences-between-parameters-and-arguments)

Un parámetro es una propiedad intrínseca de un procedimiento, dado que está incluido en su definición. Por ejemplo, un procedimiento que calcule la suma de dos números enteros necesitará dos parámetros, uno para cada número.  
En general, un procedimiento puede ser definido con cualquier número de parámetros (o ninguno). Si un procedimiento tiene parámetros, la parte de su definición que los especifica es llamada lista de parámetros.  

En tanto, los argumentos son más bien los valores actuales asignados a los parámetros variables cuando la función es llamada.  

Cuando se realiza una llamada a la función, los "valores" pasados se denominan argumentos.  

En la práctica no se suele distinguir tajantemente entre ambos términos.  

Se recomienda habitualmente definir las funciones con pocos parámetros.
La idea de utilizar pocos parámetros busca conseguir: código limpio, legible, fácil de entender, escribir, leer y darle mantenimiento. 

## Funciones vs Métodos 
Una definición muy general de la diferencia principal entre una Función y un Método es:  

- Las funciones se definen fuera de las clases.
- Los métodos se definen dentro de y son parte de las clases.

## Código Reutilizable 

Una función permite almacenar código bajo un nombre y ejecutarlo posteriormente.   

## Funciones incorporadas en PHP

Una función es un bloque de código autónomo que realiza una tarea específica.  

PHP tiene una enorme colección de funciones internas o incorporadas que puede llamar directamente dentro de sus scripts PHP para realizar una tarea específica, como `gettype()`, `print_r()`, `var_dump`, etc.  

Por favor revise la sección de referencia de PHP para una lista completa de funciones útiles incorporadas en PHP.  

## Funciones definidas por el usuario 

- [https://www.php.net/manual/es/functions.user-defined.php](https://www.php.net/manual/es/functions.user-defined.php)

Además de las funciones incorporadas, PHP también permite definir funciones propias. Es una forma de crear bloques de código reutilizables que realizan tareas específicas y pueden ser guardados y mantenidos por separado del programa principal. Estas son algunas ventajas de usar funciones:

- **Las funciones reducen la repetición de código dentro de un programa** - La función le permite extraer bloques de código de uso común en un único componente. Ahora se puede realizar la misma tarea llamando a esta función donde se desee dentro del programa sin tener que copiar y pegar el mismo bloque de código una y otra vez.
- **Las funciones hacen que el código sea mucho más fácil de mantener** - Dado que una función creada una vez puede ser utilizada muchas veces, por lo que cualquier cambio realizado dentro de una función se implementa automáticamente en todos los lugares sin tocar los varios archivos.
- **Las funciones hacen que sea más fácil eliminar los errores** - Cuando el programa se subdivide en funciones, si se produce algún error usted sabe exactamente qué función está causando el error y dónde encontrarla. Por lo tanto, la corrección de errores se hace mucho más fácil.
- **Las funciones pueden ser reutilizadas en otra aplicación** - Debido a que una función está separada del resto del programa, es fácil reutilizar la misma función en otras aplicaciones con sólo incluir el archivo php que contiene esas funciones.  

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

### Funciones con Parámetros  

- [https://www.php.net/manual/es/functions.arguments.php](https://www.php.net/manual/es/functions.arguments.php)

Se pueden establecer valores que se pasarán a una función. Para ello, escriba variables entre los paréntesis de la función. Cada uno de ellos deberá estar separado por una coma.  

``` php
function miFunc($unParámetro, $otroParámetro){
    // Código a ejecutar
}
```

``` php
function saludar($nombre, $apellido) {
    echo "hola $nombre $apellido\n";
}
```

``` php
<?php
// Definición de la función
function getSuma($num1, $num2){
  $suma = $num1 + $num2;
  echo "La suma de los dos números $num1 y $num2 es : $sum";
}



// Llamada a la función
getSum(10, 20);
?>
```

Entonces, se pueden pasar los valores cuando se invoca una función. En la función **saludar**, "Borja" se asigna a $nombre y "Lanza" a $apellido.

``` php
saludar('John', 'Smith');
}
```

También se puede devolver un valor desde una función. Sólo se puede devolver un único valor desde una función.  

``` php
function capitalizar($value) {
    return mb_strtoupper($value);
}
```
Cuando se llama a una función, ésta devuelve un valor que se puede almacenar en una variable.

``` php
$ciudad = capitalizar('malaga');
echo "$ciudad\n";
```

Antes de crear nuestra primera función definida por el usuario, veamos las reglas que debemos seguir al crear nuestras propias funciones.  

- Los nombres de las funciones deben empezar por una letra o un guión bajo, pero no por un número.
- El nombre de la función debe ser único
- El nombre de la función no debe contener espacios
- Se considera una buena práctica utilizar nombres de función descriptivos.
- Las funciones también pueden aceptar parámetros y valores de retorno.

## Funciones Anónimas

// Desde PHP 5.3 es posible declarar funciones anónimas;

``` php
$inc = function ($x) {
    return $x + 1;
};
```

## Closures (Cierres)
También se pueden crear funciones sin nombre llamadas closures. Las closures pueden almacenarse en variables o pasarse a otras funciones.  

``` php
$sum = function ($a, $b) {
    return $a + $b;
};
```

Para ejecutar un closure, coloque un paréntesis después de la variable que contiene el closure.

``` php
echo $sum(1, 2) . "\n";

```
## Funciones de tipado fuerte en PHP

- [https://parzibyte.me/blog/2018/10/04/funciones-chequeo-tipos-php-7/](https://parzibyte.me/blog/2018/10/04/funciones-chequeo-tipos-php-7/)
- [https://codersfree.com/courses-status/aprende-php-y-mysql-desde-cero/funciones-con-tipado-definido-en-php](https://codersfree.com/courses-status/aprende-php-y-mysql-desde-cero/funciones-con-tipado-definido-en-php)

``` php
#<?php
function primeraLetra(string $palabra):string{
    return $palabra[0];
}
```

## Obtener todos los parámetros pasados a una función


``` php

function parametros() {
    $numargs = func_num_args();
    if ($numargs > 0) {
        echo func_get_arg(0) . ' | ';
    }
    $args_array = func_get_args();
    foreach ($args_array as $key => $arg) {
        echo $key . ' - ' . $arg . ' | ';
    }
}

parametros('Hello', 'World'); // Hello | 0 - Hello | 1 - World |

```

## Resumen

- Definir función en PHP: Función es un bloque de código que realiza una tarea específica.
- Una función incorporada en PHP es una función que viene con PHP.
- PHP tiene más de 700 funciones incorporadas
- Las funciones de cadena manipulan datos de cadena
- Funciones numéricas manipulan datos numéricos
- Funciones de fecha manipulan datos de fecha
- Otras funciones como is_array, fopen etc. son usadas para manipular arrays y archivos respectivamente.
- Las funciones definidas por el usuario son funciones que puede crear cada persona para mejorar PHP.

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

### Ejemplo Calcular IVA

``` php
<?php

/**
 * Calcula el precio total de un producto con IVA.
 *
 * @author     Borja
 * @version    0.1
 * @param float $precioSinIva El precio del producto sin IVA.
 * @param float $porcentajeIva Optional. El porcentaje de IVA a aplicar (por defecto: 21%).
 * @return float El precio total del producto con IVA.
 */
function calcularPrecioConIva(float $precioSinIva, $porcentajeIva = 21) {
    // Calcula el valor del IVA
    $iva = ($precioSinIva * $porcentajeIva) / 100;
    
    // Calcula el precio total con IVA
    $precioTotal = $precioSinIva + $iva;
    
    // Devuelve el precio total con IVA
    return $precioTotal;
}

// Ejemplo de uso
$precio = 100; // Precio sin IVA
$iva = 21; // Porcentaje de IVA (opcional, por defecto es 21%)

$precioConIva = calcularPrecioConIva($precio, $iva);
echo "El precio total con IVA es: " . $precioConIva;

```
### Función con Enumeración de Tipos de IVA

``` php
/**
 * Tipos de IVA disponibles
 */
class TipoIva {
    const REDUCIDO = 0.04;
    const GENERAL = 0.21;
    const INTERMEDIO = 0.10;
}

/**
 * Calcula el precio total de un producto con IVA
 *
 * @param float $precioSinIva El precio del producto sin IVA
 * @param float $tipoIva El tipo de IVA a aplicar (por defecto TipoIva::GENERAL)
 * @return float El precio total del producto con IVA
 */
function calcularIva($precioSinIva, $tipoIva = TipoIva::GENERAL) {
    $iva = $precioSinIva * $tipoIva;
    $precioTotal = $precioSinIva + $iva;
    return $precioTotal;
}

```

### Función para calcular el IVA y con manejo de Excepciones

``` php
/**
 * Enumeración de tipos de IVA.
 */
class TipoIva {
    const TIPO_4 = 4;
    const TIPO_10 = 10;
    const TIPO_21 = 21;
}

/**
 * Calcula el precio total de un producto con IVA.
 *
 * @param float $precioSinIva El precio del producto sin IVA.
 * @param int $tipoIva El tipo de IVA a aplicar (por defecto: TipoIva::TIPO_21).
 * @return float El precio total del producto con IVA.
 */
function calcularPrecioConIva($precioSinIva, $tipoIva = TipoIva::TIPO_21) {
    // Verifica que el tipo de IVA sea válido
    if (!in_array($tipoIva, [TipoIva::TIPO_4, TipoIva::TIPO_10, TipoIva::TIPO_21])) {
        throw new InvalidArgumentException("Tipo de IVA inválido.");
    }
    
    // Calcula el valor del IVA
    $iva = ($precioSinIva * $tipoIva) / 100;
    
    // Calcula el precio total con IVA
    $precioTotal = $precioSinIva + $iva;
    
    // Devuelve el precio total con IVA
    return $precioTotal;
}

// Ejemplo de uso
$precio = 100; // Precio sin IVA
$tipoIva = TipoIva::TIPO_10; // Tipo de IVA (opcional, por defecto es TipoIva::TIPO_21)

try {
    $precioConIva = calcularPrecioConIva($precio, $tipoIva);
    echo "El precio total con IVA es: " . $precioConIva;
} catch (InvalidArgumentException $e) {
    echo "Error: " . $e->getMessage();
}
```

``` php
/**
 * Calcula el diámetro, circunferencia y área de un círculo dado su radio.
 *
 * @param float $radio El radio del círculo.
 * @return string La información del círculo en una cadena de texto.
 */
function calcularInformacionCirculo($radio) {
    // Calcula el diámetro
    $diametro = 2 * $radio;
    
    // Calcula la circunferencia
    $circunferencia = 2 * M_PI * $radio;
    
    // Calcula el área
    $area = M_PI * pow($radio, 2);
    
    // Crea la cadena de texto con la información del círculo
    $texto = "Radio: " . $radio . "\n";
    $texto .= "Diámetro: " . $diametro . "\n";
    $texto .= "Circunferencia: " . $circunferencia . "\n";
    $texto .= "Área: " . $area . "\n";
    
    // Devuelve la cadena de texto con la información del círculo
    return $texto;
}

// Ejemplo de uso
$radio = 5; // Radio del círculo

$informacionCirculo = calcularInformacionCirculo($radio);
echo $informacionCirculo;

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
