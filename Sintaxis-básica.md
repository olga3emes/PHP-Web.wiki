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
