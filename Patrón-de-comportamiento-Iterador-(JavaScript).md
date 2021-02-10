## Iterador(JavaScript)
En JavaScript, un iterador es un objeto que permite recorrer una colección y devolver un valor al terminar. 
Específicamente, un iterador es un objeto que implementa el protocolo de iteración a través del método next (), el cual devuelve un objeto con dos propiedades:
value
El siguiente valor en la secuencia de iteración.
done
Es true si el último valor en la secuencia ya ha sido consumido. Si value está presente junto con done, es el valor de retorno del iterador.
Un iterador se considera ya terminado/finalizado cuando la invocación de next () regresa un objeto donde la propiedad done es verdadero.
Una vez creado, un objeto iterador puede utilizarse explícitamente llamando repetidamente al método next ().
```
function crearIterador(arreglo){
    var siguienteIndice = 0;

    return {
       next: function(){
           return siguienteIndice < arreglo.length ?
               {value: arreglo[siguienteIndice++], done: false} :
               {done: true};
       }
    }
}

Una vez inicializado, se puede invocar al método next () para acceder a las parejas llave-valor del objeto en cuestión:

var it = crearIterador(['yo', 'ya']);
console.log(it.next().value); // 'yo'
console.log(it.next().value); // 'ya'
console.log(it.next().done);  // true

```