# Patrones de diseño
## Patrones creacionales
## Builder(Python)
Builder es un patrón de diseño creacional que nos permite construir objetos complejos paso a paso. El patrón nos permite producir distintos tipos y representaciones de un objeto empleando el mismo código de construcción.
### Estructura
![EstructuraBuilderPython](https://refactoring.guru/images/patterns/diagrams/builder/structure-indexed.png)

1. La interfaz Constructora declara pasos de construcción de producto que todos los tipos de objetos constructores tienen en común.

2. Los Constructores Concretos ofrecen distintas implementaciones de los pasos de construcción. Los constructores concretos pueden crear productos que no siguen la interfaz común.

3. Los Productos son los objetos resultantes. Los productos construidos por distintos objetos constructores no tienen que pertenecer a la misma jerarquía de clases o interfaz.

4. La clase Directora define el orden en el que se invocarán los pasos de construcción, por lo que puedes crear y reutilizar configuraciones específicas de los productos.

5. El Cliente debe asociar uno de los objetos constructores con la clase directora. Normalmente, se hace una sola vez mediante los parámetros del constructor de la clase directora, que utiliza el objeto constructor para el resto de la construcción. No obstante, existe una solución alternativa para cuando el cliente pasa el objeto constructor al método de producción de la clase directora. En este caso, puedes utilizar un constructor diferente cada vez que produzcas algo con la clase directora.
### Cómo implementarlo

Asegúrate de poder definir claramente los pasos comunes de construcción para todas las representaciones disponibles del producto. De lo contrario, no podrás proceder a implementar el patrón.

Declara estos pasos en la interfaz constructora base.

Crea una clase constructora concreta para cada una de las representaciones de producto e implementa sus pasos de construcción.

No olvides implementar un método para extraer el resultado de la construcción. La razón por la que este método no se puede declarar dentro de la interfaz constructora es que varios constructores pueden construir productos sin una interfaz común. Por lo tanto, no sabemos cuál será el tipo de retorno para un método como éste. No obstante, si trabajas con productos de una única jerarquía, el método de extracción puede añadirse sin problemas a la interfaz base.

Piensa en crear una clase directora. Puede encapsular varias formas de construir un producto utilizando el mismo objeto constructor.

El código cliente crea tanto el objeto constructor como el director. Antes de que empiece la construcción, el cliente debe pasar un objeto constructor al director. Normalmente, el cliente hace esto sólo una vez, mediante los parámetros del constructor del director. El director utiliza el objeto constructor para el resto de la construcción. Existe una manera alternativa, en la que el objeto constructor se pasa directamente al método de construcción del director.

El resultado de la construcción tan solo se puede obtener directamente del director si todos los productos siguen la misma interfaz. De lo contrario, el cliente deberá extraer el resultado del constructor.
```
from __future__ import annotations
from abc import ABC, abstractmethod, abstractproperty
from typing import Any


class Builder(ABC):
    """
    La interfaz Builder especifica métodos para crear las diferentes partes de
    los objetos Producto.
    """

    @abstractproperty
    def product(self) -> None:
        pass

    @abstractmethod
    def produce_part_a(self) -> None:
        pass

    @abstractmethod
    def produce_part_b(self) -> None:
        pass

    @abstractmethod
    def produce_part_c(self) -> None:
        pass


class AceroBuilder(Builder):
    """
    Las clases de constructores concretos siguen la interfaz del constructor y proporcionan
    implementaciones específicas de los pasos de construcción. Tu programa puede tener
    Varias variaciones de Builders, implementadas de manera diferente.
    """

    def __init__(self) -> None:
        """
        Una instancia de generador nueva debe contener un objeto de producto en blanco, que es
        utilizado en el montaje posterior.
        """
        self.reset()

    def reset(self) -> None:
        self._product = Product1()

    @property
    def product(self) -> Product1:
 
        product = self._product
        self.reset()
        return product

    def produce_part_a(self) -> None:
        self._product.add("Carroceria")

    def produce_part_b(self) -> None:
        self._product.add("Pertas")

    def produce_part_c(self) -> None:
        self._product.add("Tapa frontal o Capó")


class Product1():

    def __init__(self) -> None:
        self.parts = []

    def add(self, part: Any) -> None:
        self.parts.append(part)

    def list_parts(self) -> None:
        print(f"Partes creadas: {', '.join(self.parts)}", end="")


class Director:

    def __init__(self) -> None:
        self._builder = None

    @property
    def builder(self) -> Builder:
        return self._builder

    @builder.setter
    def builder(self, builder: Builder) -> None:
    
        self._builder = builder

    def build_minimal_viable_product(self) -> None:
        self.builder.produce_part_a()

    def build_full_featured_product(self) -> None:
        self.builder.produce_part_a()
        self.builder.produce_part_b()
        self.builder.produce_part_c()


if __name__ == "__main__":
    director = Director()
    builder = AceroBuilder()
    director.builder = builder

    print("Produccion de carroseria: ")
    director.build_minimal_viable_product()
    builder.product.list_parts()

    print("\n")

    print("Produccion  final ")
    director.build_full_featured_product()
    builder.product.list_parts()

    print("\n")

    print("Creacion de partes perzonalizada: ")
    builder.produce_part_a()
    builder.produce_part_b()
    builder.product.list_parts()
```

## Patrones estructurales
## Adapter(Python)
Adapter es un patrón de diseño estructural que permite la colaboración entre objetos con interfaces incompatibles.
### Estructura
Esta implementación utiliza el principio de composición de objetos: el adaptador implementa la interfaz de un objeto y envuelve el otro. Puede implementarse en todos los lenguajes de programación populares.

![EstructuraAdapter](https://refactoring.guru/images/patterns/diagrams/adapter/structure-object-adapter-indexed.png)


Estructura del patrón de diseño Adapter (el adaptador de objetos)
La clase Cliente contiene la lógica de negocio existente del programa.

La Interfaz con el Cliente describe un protocolo que otras clases deben seguir para poder colaborar con el código cliente.

Servicio es alguna clase útil (normalmente de una tercera parte o heredada). El cliente no puede utilizar directamente esta clase porque tiene una interfaz incompatible.

La clase Adaptadora es capaz de trabajar tanto con la clase cliente como con la clase de servicio: implementa la interfaz con el cliente, mientras envuelve el objeto de la clase de servicio. La clase adaptadora recibe llamadas del cliente a través de la interfaz adaptadora y las traduce en llamadas al objeto envuelto de la clase de servicio, pero en un formato que pueda comprender.

El código cliente no se acopla a la clase adaptadora concreta siempre y cuando funcione con la clase adaptadora a través de la interfaz con el cliente. Gracias a esto, puedes introducir nuevos tipos de adaptadores en el programa sin descomponer el código cliente existente. Esto puede resultar útil cuando la interfaz de la clase de servicio se cambia o sustituye, ya que puedes crear una nueva clase adaptadora sin cambiar el código cliente.
## Cómo implementarlo
1. Asegúrate de que tienes al menos dos clases con interfaces incompatibles:

* Una útil clase servicio que no puedes cambiar (a menudo de un tercero, heredada o con muchas dependencias existentes).
* Una o varias clases cliente que se beneficiarían de contar con una clase de servicio.
Declara la interfaz con el cliente y describe el modo en que las clases cliente se comunican con la clase de servicio.

2. Crea la clase adaptadora y haz que siga la interfaz con el cliente. Deja todos los métodos vacíos por ahora.

3. Añade un campo a la clase adaptadora para almacenar una referencia al objeto de servicio. La práctica común es inicializar este campo a través del constructor, pero en ocasiones es adecuado pasarlo al adaptador cuando se invocan sus métodos.

4. Uno por uno, implementa todos los métodos de la interfaz con el cliente en la clase adaptadora. La clase adaptadora deberá delegar la mayor parte del trabajo real al objeto de servicio, gestionando tan solo la interfaz o la conversión de formato de los datos.

5. Las clases cliente deberán utilizar la clase adaptadora a través de la interfaz con el cliente. Esto te permitirá cambiar o extender las clases adaptadoras sin afectar al código cliente.

```
class Target:
    """
    Define la interfaz especifica del dominio utilizada por el cliente
    """

    def request(self) -> str:
        return "Objetivo: el comportamiento del objetivo predeterminado."


class Adaptee:
    """
    El adaptador contiene un comportamiento útil, pero su interfaz es 
    incompatible con el código de cliente existente. El Adaptador necesita 
    alguna adaptación antes de que el código del cliente pueda usarlo.
    """

    def specific_request(self) -> str:
        return ".eetpada esalc al ed laicepse otneimatropmoc"


class Adapter(Target, Adaptee):
    """
    El adaptador hace que la interfaz del Adaptee sea compatible con la 
    interfaz del objetivo mediante herencia múltiple.
    """

    def request(self) -> str:
        return f"Adapter: (Trduccion) {self.specific_request()[::-1]}"


def client_code(target: "Target") -> None:
    """
    El código de cliente admite todas las clases que siguen la interfaz de destino.
    """

    print(target.request(), end="")


if __name__ == "__main__":
    print("Cliente: puedo trabajar bien con los objetos de destino:")
    target = Target()
    client_code(target)
    print("\n")

    adaptee = Adaptee()
    print("Cliente: la clase Adaptee tiene una interfaz extraña. "
          "No se entiende:")
    print(f"Adaptee: {adaptee.specific_request()}", end="\n\n")

    print("Cliente: Pero puedo trabajar con él a través del Adaptador:")
    adapter = Adapter()
    client_code(adapter)


```

## Patrones de comportamiento
