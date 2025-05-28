public class FibonacciRecursivo 

```java
{
    public static int fibonacci(int n) {
        if (n == 0) return 0;
        if (n == 1) return 1;
        return fibonacci(n - 1) + fibonacci(n - 2);
    }

    public static void main(String[] args) {
        int n = 10;
        for (int i = 0; i <= n; i++) {
            System.out.println("F(" + i + ") = " + fibonacci(i));
        }
    }
}
```java


# Identificación de la Recurrencia

La función fibonacci(n) se llama a sí misma dos veces por cada llamada cuando n > 1, generando un árbol binario de llamadas. Por cada nivel de profundidad, el número de llamadas se multiplica.

La relación de recurrencia que describe este comportamiento es:


T(n) = T(n - 1) + T(n - 2) + c

Donde:

T(n) representa el tiempo de ejecución para calcular fibonacci(n).

c es una constante que representa el tiempo requerido para realizar la suma de los dos resultados.

Ecuación General
La relación anterior es análoga a la sucesión de Fibonacci, por lo tanto, la cantidad de llamadas y el tiempo de ejecución también siguen un crecimiento exponencial.

Esto lleva a la complejidad temporal:


T(n) ∈ O(2^n)

Esto significa que el tiempo de ejecución se duplica aproximadamente con cada incremento en el valor de n.

# Demostración por Sustitución
Queremos demostrar por inducción que:

T(n) ≤ c * 2^n

Paso 1: Base de la inducción
Para n = 1 y n = 2, el algoritmo hace un número constante de operaciones:

T(1) ≤ c * 2^1 = 2c
T(2) ≤ c * 2^2 = 4c

Ambos cumplen la desigualdad para alguna constante c.

Paso 2: Suposición inductiva
Asumimos que:

T(k) ≤ c * 2^k    para todo k < n

Paso 3: Sustitución en la fórmula

T(n) = T(n - 1) + T(n - 2) + d
T(n) ≤ c * 2^(n - 1) + c * 2^(n - 2) + d
T(n) ≤ c * 2^(n - 2) * (2 + 1) + d
T(n) ≤ 3c * 2^(n - 2) + d

Esto sigue siendo O(2^n), ya que:


3c * 2^(n - 2) = (3/4)c * 2^n

Lo que prueba que la complejidad crece como máximo exponencialmente.
