# Fundamentos OOP

![image](https://github.com/bjlanza/curso_imfe_php_mysql/assets/4384524/c1b5f7f7-46b5-4535-a921-af509f9935da)

## Sobrecarga

- [https://desarrolloweb.com/articulos/sobrecarga-constructores-php.html](https://desarrolloweb.com/articulos/sobrecarga-constructores-php.html)
- [https://barcelonageeks.com/como-implementar-la-sobrecarga-de-metodos-en-php/](https://barcelonageeks.com/como-implementar-la-sobrecarga-de-metodos-en-php/)


## Código

`vehiculo.php`

```php

<?php

// Interface

interface Conducir {
    public function acelerar($velocidad);
    public function frenar($velocidad);
}

//Definición clase Vehiculo - Recordad Nombre de clases en mayúscula

abstract class Vehiculo implements Conducir {

    // Propiedades
    protected $marca = null;
    protected $potencia = null;
    
    // Constructor
      public function __construct($marca, $potencia) {
        $this->marca = $marca;
        $this->potencia = $potencia;
    }

    // Getters y Setters

    // Atributo Marca
      public function getMarca() {
        return $this->marca;
    }

     public function setMarca($marca) {
        $this->marca = $marca;
    }
    
    // Atributo Potencia

     public function getPotencia() {
        return $this->potencia;
    }
    
     public function setPotencia($potencia) {
        $this->potencia = $potencia;
    }

    // Métodos
    abstract public function hacerSonido();
    
    protected function imprimirTexto($texto) {
        echo $texto . "\n";
    }

    // Implementación Interface

     public function acelerar($velocidad) {
        $this->imprimirTexto("Acelerando a $velocidad km/h");
    }
    
    public function frenar($velocidad) {
        $this->imprimirTexto("Frenando a $velocidad km/h");
    }

}

// Clases Derivadas

class Moto extends Vehiculo {
    public function caballito() {
        // Método adicional de la clase Moto
        echo "Haciendo el Caballito" . "\n";
    }
    
    public function hacerSonido() {
        $this->imprimirTexto("¡La moto está haciendo ruido!");
    }
}

class Coche extends Vehiculo {
    protected $numeroPuertas;
    
    public function __construct($marca, $potencia, $numeroPuertas) {
        parent::__construct($marca, $potencia);
        $this->numeroPuertas = $numeroPuertas;
    }
    
    public function getNumeroPuertas() {
        return $this->numeroPuertas;
    }
    
    public function setNumeroPuertas($numeroPuertas) {
        $this->numeroPuertas = $numeroPuertas;
    }
    
    public function hacerSonido() {
        $this->imprimirTexto("¡El coche está haciendo ruido!");
    }
}

class Camion extends Vehiculo {
    protected $carga;
    
    public function __construct($marca, $potencia, $carga) {
        parent::__construct($marca, $potencia);
        $this->carga = $carga;
    }
    
    public function getCarga() {
        return $this->carga;
    }
    
    public function setCarga($carga) {
        $this->carga = $carga;
    }
    
    public function hacerSonido() {
        $this->imprimirTexto("¡El camión está haciendo ruido!");
    }
}

?>
```

`pruebas.php`
```php
<?php

require_once 'vehiculo.php';

// Crear objetos de cada clase hija
$moto = new Moto("Honda", 100);
$coche = new Coche("Toyota", 150, 4);
$camion = new Camion("Volvo", 200, 5000);

// Probar métodos implementados
$moto->hacerSonido();
$coche->hacerSonido();
$camion->hacerSonido();

$camion->frenar(120);

?>

```
## Recursos Educativos

- [https://informaticapc.com/tutorial-php/clases-objetos-herencia.php](https://informaticapc.com/tutorial-php/clases-objetos-herencia.php)
- [https://diego.com.es/programacion-orientada-a-objetos-en-php](https://diego.com.es/programacion-orientada-a-objetos-en-php)
- [https://www.php.net/manual/es/language.oop5.php](https://www.php.net/manual/es/language.oop5.php)
- [https://desarrolloweb.com/articulos/1697.php](https://desarrolloweb.com/articulos/1697.php)
- [https://code.tutsplus.com/es/basics-of-object-oriented-programming-in-php--cms-31910t](https://code.tutsplus.com/es/basics-of-object-oriented-programming-in-php--cms-31910t)
- [https://code.tutsplus.com/es/tutorials/object-oriented-php-for-beginners--net-12762](https://code.tutsplus.com/es/tutorials/object-oriented-php-for-beginners--net-12762)
- [https://styde.net/aprende-programacion-orientada-a-objetos-poo-con-php/](https://styde.net/aprende-programacion-orientada-a-objetos-poo-con-php/)
- [https://www.adaweb.es/programacion-orientada-objetos-poo-php/](https://www.adaweb.es/programacion-orientada-objetos-poo-php/)
- [https://www.guru99.com/object-oriented-programming.html](https://www.guru99.com/object-oriented-programming.html)
- [https://www.phptutorial.net/php-oop/](https://www.phptutorial.net/php-oop/)