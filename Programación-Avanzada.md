# Proyecto de investigación - Primer bimestre
## Concurrencia Scala
La actividad consiste en realizar una búsqueda de información sobre los modelos de programación concurrente que utilizan otros lenguajes de programación y comprender sus similitudes y diferencias con el modelo que usa el lenguaje que está estudiando (Java, que se basa en Threads). El lenguaje asignado es Scala, en el cual se hará la multiplicación de dos matrices usando hilos.

![image](https://github.com/ikestrella/PAvanzada/assets/115649439/0341a46f-e9b8-4af7-8467-d33c7fbbd69c)

En Java, los hilos se gestionan explícitamente mediante la creación de instancias de la clase Thread o mediante la implementación de la interfaz Runnable. La gestión de hilos en Java es más manual y requiere un control más detallado sobre la creación, inicio y sincronización de los hilos. En comparación, Scala proporciona una abstracción más alta a través de Future, lo que simplifica la programación concurrente al manejar la creación y la sincronización de hilos de manera implícita.

### Código Scala Hilos con Future

Como ejemplo vamos a implementar un código de multiplicación de matrices, en el cual vamos a hacer el uso de hilos vamos a usar los siguientes imports:

```scala
import scala.concurrent._
import scala.concurrent.duration._
import scala.concurrent.ExecutionContext.Implicits.global
```

Dadas las matrices:
```scala
val a = Array(
  Array(1, 2, 3),
  Array(0, 5, 2)
)

val b = Array(
  Array(1, 2),
  Array(4, 5),
  Array(7, 8)
)
```

creamos la función para hacer la multiplicacion, la cual retorna un Array[Array[Int]] el cual es el resultado

```scala
def multiplyMatrices(a: Array[Array[Int]], b: Array[Array[Int]]): Array[Array[Int]] = {
  val rowsA = a.length
  val rowsB = b.length
  val colsA = a(0).length
  val colsB = b(0).length

  val resultado = Array.ofDim[Int](rowsA, colsB)

  if (colsA == rowsB){
    val futures = for
      i <- (0 until rowsA)
      j <- (0 until colsB)
    yield Future:
      var sum = 0
      for k <- (0 until colsA) do
        sum += a(i)(k) * b(k)(j)
      resultado(i)(j) = sum
    // Espera que se completen los hilos
    Await.result(Future.sequence(futures), Duration.Inf)
  }
  resultado
}
```

Las variables rowsA, rowsB, colsA, colsB y resultado el cual va a tomar la longitud de rowsA y colsB. 

Después verificamos si la fila de la matriz B es igual a la columna de la matrizA ya que es una multiplicación y es necesario verificar esto para hacer una multiplicación.

```scala
val futures = for
      i <- (0 until rowsA)
      j <- (0 until colsB)
    yield Future:
      var sum = 0
      for k <- (0 until colsA) do
        sum += a(i)(k) * b(k)(j)
      resultado(i)(j) = sum
    // Espera que se completen los hilos
    Await.result(Future.sequence(futures), Duration.Inf)
```

dentro de esta condición creamos una variable futures en el que se van a crear los hilos los cuales van a hacer la multiplicación, y una vez realizada la multiplicación va asignando los valores a la variable resultado.



## Conclusión

Ambos lenguajes permiten la programación concurrente, pero utilizan modelos diferentes. Scala, con su uso de Future y ExecutionContext, proporciona una manera más simplificada y abstracta para manejar la concurrencia, mientras que Java ofrece un control más explícito y detallado mediante el uso directo de hilos y ejecutores (Executors).

- Data race condition
- Deadlock
- Livelock
- Resource starvation
- Priority inversion.