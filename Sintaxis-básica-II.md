# 1. Estructuras de control

Estructuras selectivas:
* if-else
* switch

Estructuras repetitivas:
* while
* for
* foreach


## 1.1. Estructura selectiva if-else
```
if (condición){
sentencia
}
```

```
if (condición){
sentencia 1
}else{
sentencia 2
}
```

```
if (condición1){
sentencia 1
}else if (condición2){
sentencia 2
...
}else if (condición n){
sentencia n
}else{
sentencia n+1
}
```
_**Nota: else if puede escribirse elseif también.**_


```
$sexo = 'F';
$nombre = 'Valentina';
if ($sexo == 'F') {
    $saludo = "Bienvenida, ";
} else {
    $saludo = "Bienvenido, ";
}
$saludo = $saludo . $nombre;
print($saludo);

```
## 1.2. Estructura selectiva switch
```
switch (expresión)
{
    case valor_1:
        sentencia 1;
        break;
    case valor_2:
        sentencia 2;
        break;
    …
    case valor_n:
        sentencia n;
        break;
    default
        sentencia n+1;
}
```
Ejemplo de estructura selectiva switch:
```
switch ($extension) {
    case ("PDF"):
        $tipo = "Documento Adobe PDF";
        break;
    case ("TXT"):
        $tipo = "Documento de texto";
        break;
    case ("HTML"):
    case ("HTM"):
        $tipo = "Documento HTML";
        break;
    default:
        $tipo = "Archivo " . $extension;
}
print($tipo);
```