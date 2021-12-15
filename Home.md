La programación orientada a objetos (**Object Oriented Programming OOP**) es un **modelo de lenguaje de programación** organizado por **objetos** constituidos por **datos y funciones**, entre los cuales se pueden crear relaciones como herencia, cohesión, abstracción, polimorfismo o encapsulamiento. Esto permite que haya una gran flexibilidad y se puedan crear **objetos** que pueden heredarse y transmitirse sin necesidad de ser modificados continuamente.


**Indice de contenido**
| |
| --- | 
| 1. Clases y Objetos | 
| 2. Interacciones entre objetos |
| 3. Public, protected y private |
| 4. Paamayim Nekudotayim |
| 5. Constantes | 
| 6. Propiedades y métodos estáticos |
| 7. Traits |
| 8. Type hinting |
| 9. Métodos mágicos |

### 1. Clases y objetos

Una **clase** define los datos y la lógica de un objeto. La lógica se divide en funciones (**métodos**) y variables (**propiedades**).

Para definir una propiedad:

```
class Coche {
    public $color;
}
```

Para definir un método:

```
class Coche {
    public function getColor()
    {
        // Contenido de la función
    }
}
```

Para **crear un objeto** hay que **instanciar una clase**: 

```
class Coche {
 // Contenido de la clase
}
$miCoche = new Coche(); // Objeto
```

La **clase** es como una **plantilla** que define características y funciones. El **objeto** agrupa los datos de la clase y permite utilizarlos desde una unidad.

Podemos definir las características de un coche de la siguiente forma:

```
class Coche {
    public $color;
    public $potencia;
    public $marca;
}
$miCoche = new Coche();
$miCoche->color = 'rojo';
$miCoche->potencia = 120;
$miCoche->marca = 'audi';
```

De momento sólo hemos definido **propiedades** del objeto. Si queremos mostrar alguna característica ahora:

```
//...
echo 'Color del coche: ' . $miCoche->color; // Muestra Color del coche: rojo
```

Ahora vamos a definir un **método que devuelve una propiedad**:

```
class Coche {
    //...
    public function getColor()
    {
        return $this->color;
    }
}
//...
```

El método _**getColor()**_ nos permite devolver el color del objeto instanciado. La variable _**$this**_ se puede utilizar en cualquier método, y hace referencia al objeto que hemos instanciado, en este caso $miCoche. Podemos obtener el mismo resultado que antes para mostrar el color del coche pero ahora utilizando un **método** para mostrar la **propiedad **color:

```
//...
echo 'Color del coche: ' . $miCoche->getColor();
```

Las **propiedades** pueden tener **valores por defecto**:

```
class Coche {
    public $color = 'rojo';
//...
}
```

De esta forma siempre que se instancie un objeto de la clase **Coche**, éste será de color rojo a no ser que se modifique después. Ahora creamos también el objeto _$otroCoche_ y le ponemos otras características:

```
class Coche {
    public $color = 'rojo';
    public $potencia;
    public $marca;
    public function getColor()
    {
        return $this->color;
    }
}
$miCoche = new Coche();
$miCoche->color = 'verde';
$miCoche->potencia = 120;
$miCoche->marca = 'audi';
$otroCoche = new Coche();
$otroCoche->color = 'azul';
$otroCoche->potencia = 100;
$otroCoche->marca = 'bmw';
```

Creamos ahora dos "_getters_" para la potencia y la marca:

```
class Coche {
    public $color = 'rojo';
    public $potencia;
    public $marca;
    public function getColor()
    {
        return $this->color;
    }
    public function getPotencia()
    {
        return $this->potencia;
    }
    public function getMarca()
    {
        return $this->marca;
    }
}
```

Y creamos una función (fuera de la clase) que devuelve las caracteristicas totales de un objeto coche:

```
function printCaracteristicas($cocheConcreto)
    {
        echo 'Color: '. $cocheConcreto->getColor();
        echo "\n";
        echo 'Potencia: '. $cocheConcreto->getPotencia();
        echo "\n";
        echo 'Marca: '. $cocheConcreto->getMarca();
    }
$miCoche = new Coche();
$miCoche->color = 'verde';
$miCoche->potencia = 120;
$miCoche->marca = 'audi';
$otroCoche = new Coche();
$otroCoche->color = 'azul';
$otroCoche->potencia = 100;
$otroCoche->marca = 'bmw';
printCaracteristicas($miCoche);
echo "\n";
printCaracteristicas($otroCoche);
```

La función _printCaracteristicas()_ requiere un argumento, _$cocheConcreto_, que es una instancia de la clase Coche que mostrará las características del propio objeto.

