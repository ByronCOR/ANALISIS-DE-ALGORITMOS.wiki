
## 1. Fundamentos de la Algoritmia
- **Algoritmo**: Secuencia finita y ordenada de pasos para resolver un problema.
es sencillamente un conjunto de reglas para efectuar algun calculo, bien sea amano o ma s  frecuentemnte , en una maquina
los métodos que aprendimos  en la escuela para sumar , multiplicar y dividir numeros, son tambien algoritmos,
- Formalmente: un algoritmo transforma una entrada `E` en una salida `S = f(E)`.
- **Ejemplo**: Ordenar una lista de números:
  - Entrada: `[14, 13, 20, 16, 18]`
  - Salida: `[13, 14, 16, 18, 20]`
- **Instancia**: Una entrada válida específica para el problema.

---

## 2. Algoritmia como Ciencia
- Estudio y análisis sistemático de algoritmos.
- Permite comparar y elegir algoritmos según el contexto.
- Incluso con computadores rápidos, algunos problemas requieren algoritmos eficientes.
- 👉 *Una buena elección puede marcar la diferencia entre resolver o no un problema.*

---

## 3. Ejemplos de Multiplicación de Enteros
- **Multiplicación a la rusa**: solo requiere sumar y dividir por 2.
- **Método clásico vs. Divide y vencerás**:
  - Clásico: aprendido en la infancia, útil con lápiz y papel.
  - Divide y vencerás: más eficiente para números grandes.

---

## 4. Eficiencia de Algoritmos
- Medida del uso de **tiempo** y **memoria** por parte del algoritmo.
- Objetivo: soluciones rápidas y que consuman pocos recursos.
- Algunos problemas siguen siendo *intratables* con algoritmos ineficientes.

---

## 5. Análisis de Algoritmos

### 📌 Análisis Empírico
1. Implementar el algoritmo.
2. Medir el tiempo de ejecución.
3. Probar con diferentes tamaños de entrada.
4. Graficar resultados.

**Desventajas**:
- Requiere implementación previa.
- Los resultados dependen del entorno.
- No garantiza generalización.

### 📌 Análisis Teórico
- Se usa pseudocódigo y funciones de tiempo `T(n)`.
- Independiente del hardware o lenguaje.
- Ejemplo: 
  - Búsqueda lineal: `T(n) = cn`
  - Búsqueda binaria: `T(n) = c log n`

---

## 6. Tipos de Análisis
- **Peor caso**: Tiempo máximo posible.
- **Mejor caso**: Tiempo mínimo posible.
- **Caso promedio**: Tiempo esperado considerando todas las entradas.

---

## 7. Herramientas Matemáticas
- Conjuntos: `N`, `Z`, `R`
- Lógica proposicional: ∧, ∨, ¬
- Cuantificadores: ∀ (para todo), ∃ (existe)
- Funciones, sumas (`∑`), productos (`∏`), logaritmos.

---

## 8. Demostración de Correctitud y Eficiencia

### 🔹 Contradicción
- Prueba indirecta: negar lo que se quiere probar y mostrar contradicción.
- Ejemplo: Euclides prueba que hay infinitos números primos.

### 🔹 Inducción Matemática
1. **Caso base**
2. **Hipótesis de inducción**
3. **Paso inductivo**
- Usada para validar fórmulas, algoritmos y propiedades.

---

## 9. Importancia Práctica de la Eficiencia
- Crucial en:
  - Grandes volúmenes de datos.
  - Aplicaciones en tiempo real (e.g. videojuegos, GPS).
  - Sistemas con recursos limitados o alta demanda simultánea.

- **Ejemplo**: Ordenar 1 millón de datos
  - Algoritmo eficiente → segundos
  - Algoritmo ineficiente → horas

---

