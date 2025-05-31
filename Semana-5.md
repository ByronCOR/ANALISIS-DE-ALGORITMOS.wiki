# Resumen de Notación Asintótica

Este documento resume los conceptos fundamentales de las notaciones asintóticas O, Ω y Θ, usadas en el análisis de algoritmos.

---

## 2.2 Notación Omega (Ω) – Cota inferior

- La notación Ω(g(n)) nos da una cota inferior del crecimiento de una función.
- Si decimos que f(n) ∈ Ω(g(n)), significa que para valores suficientemente grandes de n, la función f(n) crece al menos tan rápido como g(n), ignorando constantes.
- Ejemplo:
  f(n) = 7n³ + 100n² - 20n + 6 → f(n) ∈ Ω(n³)

---

## 2.3 Notación Theta (Θ) – Cota ajustada (exacta)

- La notación Θ(g(n)) representa una cota superior e inferior al mismo tiempo.
- Si f(n) ∈ Θ(g(n)), entonces existen constantes positivas c₁, c₂ y n₀ tal que:
  
  c₁ * g(n) ≤ f(n) ≤ c₂ * g(n), para todo n ≥ n₀

- Esto significa que f(n) crece al mismo ritmo que g(n), ignorando constantes.
- Ejemplo:
  f(n) = 7n³ + 100n² - 20n + 6 → f(n) ∈ Θ(n³)

---

## 2.4 Notación Asintótica Condicional

- Las notaciones O, Ω y Θ se pueden aplicar en contextos específicos como el mejor caso, peor caso y caso promedio de un algoritmo.
- Por ejemplo, en el algoritmo de ordenamiento por inserción (insertion sort):
  - Peor caso: Θ(n²)
  - Mejor caso: Θ(n)
- Las notaciones también se pueden aplicar a funciones definidas sólo en ciertos valores, por ejemplo, cuando n es una potencia de 2.

---

## O-Notación

- Representa una cota superior del crecimiento.
- Se ignoran términos de menor orden y coeficientes.
- f(n) ∈ O(g(n)) si existe c > 0 y n₀ tal que f(n) ≤ c * g(n) para todo n ≥ n₀.
- Ejemplo: f(n) = 4n² + 100n + 500 ∈ O(n²)

---

## Ω-Notación

- Representa una cota inferior del crecimiento.
- f(n) ∈ Ω(g(n)) si existe c > 0 y n₀ tal que f(n) ≥ c * g(n) para todo n ≥ n₀.
- Ejemplo: f(n) = 7n³ + 100n² - 20n + 6 ∈ Ω(n³)

---

## Θ-Notación

- Representa una cota exacta del crecimiento.
- f(n) ∈ Θ(g(n)) si f(n) es O(g(n)) y también es Ω(g(n)).
- Es decir, f(n) crece igual que g(n) hasta factores constantes.

---

## Ejemplo: Insertion Sort

- Tiene dos bucles: uno externo (for) que se ejecuta n - 1 veces, y uno interno (while) cuyo número de iteraciones depende del contenido.
- En el peor caso, cada elemento se desplaza a la izquierda completamente, causando una cantidad total de iteraciones proporcional a n².
- En el mejor caso (arreglo ya ordenado), el bucle interno se ejecuta 0 veces en cada iteración → tiempo lineal.
- Conclusión:
  - Peor caso: Θ(n²)
  - Mejor caso: Θ(n)

---

## o-Notación (o-pequeña)

- Describe funciones que crecen estrictamente más lento que otra.
- f(n) ∈ o(g(n)) si:
  
  lim (n → ∞) f(n)/g(n) = 0

- Ejemplo: f(n) = 2n ∈ o(n²)

---

## Consideraciones Finales

- Las notaciones asintóticas permiten comparar algoritmos ignorando detalles menores.
- Es preferible usar Θ cuando se conoce con precisión el comportamiento.
- O se usa cuando queremos indicar sólo un límite superior general.
- No se debe decir “el tiempo de ejecución es Θ(n²)” si sólo aplica al peor caso.
