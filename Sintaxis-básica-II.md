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
