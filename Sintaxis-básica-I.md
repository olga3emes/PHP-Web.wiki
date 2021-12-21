# 1. Para imprimir: **echo y print**

**echo:** muestra una o más cadenas

**print:** muestra una cadena
 ``` 
echo cadena1 [, cadena2…];
echo “Hola mundo”;
echo “Hola “, “mundo”;
```
```
print cadena;
print “Hola mundo”;
print “Hola “ . “mundo”;
```

# 2. Inclusión de ficheros externos:

**– include()**

**– require()**

Ambos incluyen y evalúan el fichero especificado

Diferencia: en caso de error include() produce un warning y require() un error fatal

Se usará require() si al producirse un error debe interrumpirse la carga de la página

Ejemplo:

```
<HTML>

<HEAD>
    <TITLE>Título</TITLE>
    <?PHP
    // Incluir bibliotecas de funciones
    require("conecta.php");
    require("fecha.php");
    require("cadena.php");
    require("globals.php");
    ?>
</HEAD>

<BODY>
    <?PHP
    include("cabecera.html");
    ?>
    // Código HTML + PHP
    . . .
    <?PHP
    include("pie.html");
    ?>
</BODY>

</HTML>
```
#  3. Tipos de Datos

PHP soporta 8 tipos de datos primitivos:

* Tipos escalares: boolean, integer, double, string
* Tipos compuestos: array, object
* Tipos especiales: resource, NULL

El tipo de una variable no se suele especificar. Se decide en tiempo de ejecución en función del contexto y puede variar
Funciones de interés:
* La función gettype() devuelve el tipo de una variable
* Las funciones is_type comprueban si una variable es de un tipo dado:

is_array(), is_bool(), is_float(), is_integer(), is_null(),
is_numeric(), is_object(), is_resource(), is_scalar(), is_string()

* La función var_dump() muestra el tipo y el valor de una variable.
Es especialmente interesante con los arrays

Ejemplos:

* Tipo integer (números enteros):
>  27, -5, 0
* Tipo double (números reales)
> 1.234, -5.33
* Tipo boolean (lógico)
> Valores: true, false (insensibles a las mayúsculas)
>  El 0 y la cadena vacía tienen valor false
* Tipo string:

 Las cadenas se encierran entre comillas simples o dobles:

> - ‘simples’: admite los caracteres de escape \’ (comilla simple) y \\ (barra). Las variables NO se expanden

> - “dobles”: admite más caracteres de escape, como \n, \r, \t, \\, \$, \”. Los nombres de variables SÍ se expanden
```
$a = 9;
print 'a vale $a\n';
// muestra a vale $a\n
print "a vale $a\n";
// muestra a vale 9 y avanza una línea
print "<IMG SRC='logo.gif'>";
// muestra <IMG SRC=‘logo.gif’>
 "<IMG SRC=\"logo.gif\">";
// muestra <IMG SRC=“logo.gif”>
```
-  Acceso a un carácter de la cadena:
```
$inicial = $nombre{0};
```
# 4. Variables
Las variables siempre van precedidas de un $

El nombre es sensible a las mayúsculas

Comienzan por letra o subrayado, seguido de letras, números o subrayado

*  Variables predefinidas: $GLOBALS, $_SERVER, $_GET, $_POST, $_COOKIES, $_FILES, $_ENV, $_REQUEST, $_SESSION

Ámbito: globales al fichero (excepto funciones) o locales a una función
>  Ejemplo:

```
<?php
$valor = 5;
print "El valor es: " . $valor . "\n";
print "El valor es: $valor\n"; // ojo: comillas dobles
//El resultado es: 5

```


## 4.1. Variables variables
 
Se pueden crear nombres de variables dinámicamente

La variable variable toma su nombre del valor de otra variable previamente declarada

> Ejemplo:
```
$a = "hola";
$$a = "mundo";
print "$a $hola\n";
print "$a ${$a}";
/*Resultado:
hola mundo
hola mundo*/
```

> Ejemplo de variables variables: página internacionalizada (1)

```
$mensaje_es="Hola";
$mensaje_en="Hello";
$idioma = "es";
$mensaje = "mensaje_" . $idioma;
print $$mensaje;
```


> Ejemplo de variables variables: página internacionalizada (2)

```
$mensaje_es="Hola";
$mensaje_en="Hello";
$idioma = "en";
$mensaje = "mensaje_" . $idioma;
print $$mensaje;

```

# 5. Constantes
Definición de constantes:
```
define (“CONSTANTE”, “hola”);
print CONSTANTE;
```
No llevan $ delante

Sólo se pueden definir constantes de los tipos escalares (boolean, integer, double, string)

# 6. Expresiones y operadores

* Operadores aritméticos: +, -, *, /, %, ++, --
* Operador de asignación: =
* Operadores combinados: .=, +=, -=, etc.
```
$a = 3; $a += 5; //a vale 8
$b = “hola ”; $b .= “mundo”; // b vale “hola mundo”
// Equivale a $b = $b . “mundo”;
```
* Operadores de comparación: ==, !=, <, >, <=, >=, ===
* Operador de control de error: @. Antepuesto a una expresión, evita cualquier mensaje de error que pueda ser generado por la expresión
* Operadores lógicos: and (**&&**), or (**||**), not **!**, xor **and/&& y or/||** tienen diferentes prioridades
* Operadores de cadena: concatenación: . (punto) y  asignación con concatenación: .=

* Precedencia de operadores (de mayor a menor):
```
++     --

*   /   %

+    -

<   <=    >     >=

==     !=

&&

||

and

or
```
## 6.1. Ejemplo uso de Operadores Aritméticos:
```
$a=2;
$b=6;

//Suma o adición
$suma=$a+$b;
echo $suma;
echo "<br>";

//Resta o sustracción
$resta=$a-$b;
echo $resta;
echo "<br>";

//Multiplicación o producto
$multiplica=$a*$b;
echo $multiplica;
echo "<br>";

//División o cociente
$divide=$b/$a;
echo $divide;
echo "<br>";

//Módulo o resto
$modulo=$b%$a;
echo $modulo;
echo "<br>";

//Potencia
$potencia=$a**$b;
echo $potencia;
echo "<br>";
```

## 6.2. Ejemplo de uso de Operadores de Comparación:
```
//==Igualdad

$num1=12;
$num2="12";

echo "hola soy el operador == <br>";
var_dump($num1==$num2);
echo "<br>";

//=== Identidad
echo "hola soy el operador === <br>";
var_dump($num1===$num2);
echo "<br>";

// != o <> Diferencia

echo "hola soy el operador != <br>";
var_dump($num1!=$num2);
echo "<br>";

echo "hola soy el operador <> <br>";
var_dump($num1<>$num2);
echo "<br>";

//!== Operador NO idéntico

echo "hola soy el operador !== <br>";
var_dump($num1!==$num2);
echo "<br>";

// > Operador mayor que

$a=12;
$b=13;

echo "hola soy el operador > <br>";
var_dump($a > $b);
echo "<br>";
```
## 6.3. Ejemplo de uso de Operadores de Asignación:
```
//operador de asignación es =
$a=5;
$b=15;

//Operadores combinados

//Suma-igualdad
$afirmacion=3;
$resta=-4;

$afirmacion+=$resta;
echo $afirmacion . " ";
echo $resta;
echo "<br>";

//Resta-igualdad
$negacion=3;
$negacion-=$resta;
echo $negacion . " ";
echo $resta;
echo "<br>";

// +=, -=, *=, %=, /=, **=
//.= 

//Incremento ++ incrementa la variable en 1 unidad;
echo "Post-incremento: <br>";
echo $a;
echo "<br>";
echo $a++;
echo "<br>";
echo $a;
echo "<br>";

echo "Pre-incremento: <br>";
echo $a;
echo "<br>";
echo ++$a;
echo "<br>";
echo $a;
echo "<br>";

//Decremento  -- decrementa la variable en 1 unidad;
echo "Post-decremento: <br>";
echo $a--;
echo "<br>";

echo "Pre-decremento: <br>";
echo --$a;
echo "<br>";
```
## 6.4. Ejemplo de uso de Operadores de Interpolación y Concatenación:
```
//Concatenar es unir cadenas
//Comillas dobles
$palabra="Código ";

$union=$palabra . "php";

echo $union . "<br>";

//Concatenar rápido

$palabra.="php2";

//Interpolación: más rápida en rendimiento que la concatenación -----
echo "Bienvenido a la clase de $palabra bye bye";

//Mejor con llaves:
echo "Bienvenido a la clase de {$palabra} bye bye";

//Comillas simples --- NO PODEMOS HACER INTERPOLACIÓN

echo '$palabra hola';
echo $palabra . 'hola';
```
## 6.5. Ejemplo de uso Operadores Lógicos:

```
//Operador && and
echo "operador AND <br>";
$bool=(5==5)&&(15==15);// MAYOR PRIORIDAD
//$bool=(5==5)and(15==15);
var_dump($bool);
echo "<br>";

//Operador || or
echo "operador AND <br>";
$bool=(15==5)||(15==15);// MAYOR PRIORIDAD
//$bool=(5==5)or(15==15);
var_dump($bool);
echo "<br>";

//Operador XOR
echo "operador XOR <br>";
$bool=(15==5)xor(15==15);
var_dump($bool);
echo "<br>";

//Operador NOT
echo "operador NOT <br>";
$bool=!(15==15);
var_dump($bool);
echo "<br>";
```
