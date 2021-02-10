## Composite(JavaScript)
El patrón compuesto permite la creación de objetos con propiedades que son elementos primitivos o una colección de objetos. Cada elemento de la colección puede contener otras colecciones, creando estructuras profundamente anidadas.
Un control de árbol es un ejemplo perfecto de un patrón compuesto. Los nodos del árbol contienen un objeto individual o un grupo de objetos.
Todos los nodos del patrón compuesto comparten un conjunto común de propiedades y métodos que admiten objetos individuales, así como colecciones de objetos.
 Esta interfaz común facilita enormemente el diseño y la construcción de algoritmos recursivos que iteran sobre cada objeto en la colección compuesta.

Como implementarlo
Imaginemos un escenario en el que tenemos que validar una estructura de datos utilizada para dar de alta un nuevo usuario en un sistema.

### Como implementarlo
Imaginemos un escenario en el que tenemos que validar una estructura de datos utilizada para dar de alta un nuevo usuario en un sistema.
```

public class NewUserInfo {

    private String name;
    private String surname;
    private Address address;
    private int age;
    private String password;
    //...
}

public class Address {

    private String line1;
    private String line2;
    private String county;
    private String city;
    private String postcode;
    //...
}
Los datos pueden provenir de un servicio web, un formulario HTML…no es demasiado importante para el ejemplo.
Lo que queremos es crear un clase Validator que reciba la instancia de NewUserInfo y devuelva una lista de Strings con todos los errores encontrados (campos sin rellenar, password insegura, menor de edad…). Es decir, queremos esto:
public interface Validator<T> {

    List<String> validate(T info);
}
La interfaz es genérica, ya que así podríamos reutilizarla para otras estrucuturas de datos.
Sin el patrón Composite, lo normal sería crear una implementación, NewUserInfoValidator, que fuera validando de forma sucesiva todos y cada uno de los campos, con la complejidad añadida de que cada campo requiere de validaciones diferentes. Por mucho que intentemos seguir las prácticas de Clean Code, lo más normal es que esa clase crezca a varios cientos de líneas, y que además requiera de mantenimiento posterior cada vez que necesitemos añadir un nuevo campo a la estructura de datos o una nueva validación a uno de los campos existentes. Por no hablar de lo monstruosos que pueden llegar a ser los tests.

```
Ejemplo:
```
package patterns.composite;

import java.util.ArrayList;
import java.util.List;

public class Manager implements Employee {

    private List<Employee> employees = new ArrayList<>();
    private String name;

    public Manager(String name) {
        this.name = name;
    }

    @Override
    public List<Employee> getEmployees() {
        return this.employees;
    }

    @Override
    public void add(Employee e) {
        if (e != null) {
            this.employees.add(e);
        }
    }

    @Override
    public void remove(Employee e) {
        if (e != null) {
            this.employees.remove(e);
        }
    }

    @Override
    public int calculatePoints() {
        if (this.employees.isEmpty()) {
            return 0;
        }
        return Math.round(this.employees.stream().mapToInt(e -> {
            System.out.println(e);
            return e.calculatePoints();
        }).sum());
    }

    @Override
    public String getName() {
        return this.name;
    }

}
```