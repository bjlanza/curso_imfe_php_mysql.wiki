# Módulo 2

## Identificadores

### Reglas a la hora de definir identificadores

1. Un identificador **DEBE** empezar por una letra o un signo `_`.  
2. Un identificador **NO** puede tener el mismo nombre que una palabra reservada.  
3. Un identificador **NO** puede tener espacios en blanco.  
4. Después de que un identificador empiece por `_`, puede tener cualquier cantidad de letras, líneas o números.  

[Lista de Palabras reservadas en PHP](https://www.php.net/manual/es/reserved.keywords.php)  

Ejemplo

```php
Este_identificador_es_valido
_este_tambien_es_correcto
esteEsCamelCase
laCiudadDeMalagaEsMaravillosa
```

Ejemplos inválidos s0on:

```php
Este es un identificador // contiene espacios
123_Identificador_inválido // empieza con números
PHP_VERSION // éste es inválido ya que **YA** existe (es una constante pre-definida)
```