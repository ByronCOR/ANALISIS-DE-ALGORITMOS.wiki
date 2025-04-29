```java
public class MergeSort {

    // Método para hacer la fusión de dos subarreglos ordenados
    public static void merge(int[] A, int p, int q, int r) {
        int nL = q - p + 1; // longitud del subarreglo izquierdo
        int nR = r - q;     // longitud del subarreglo derecho

        int[] L = new int[nL];
        int[] R = new int[nR];

        // Copiar A[p..q] en L[0..nL-1]
        for (int i = 0; i < nL; i++) {
            L[i] = A[p + i];
        }

        // Copiar A[q+1..r] en R[0..nR-1]
        for (int j = 0; j < nR; j++) {
            R[j] = A[q + 1 + j];
        }

        int i = 0; // índice para L
        int j = 0; // índice para R
        int k = p; // índice para A

        // Fusionar los arreglos temporales en A[p..r]
        while (i < nL && j < nR) {
            if (L[i] <= R[j]) {
                A[k] = L[i];
                i++;
            } else {
                A[k] = R[j];
                j++;
            }
            k++;
        }

        // Copiar los elementos restantes de L (si hay)
        while (i < nL) {
            A[k] = L[i];
            i++;
            k++;
        }

        // Copiar los elementos restantes de R (si hay)
        while (j < nR) {
            A[k] = R[j];
            j++;
            k++;
        }
    }

    // Método auxiliar para mostrar el arreglo
    public static void printArray(int[] A) {
        for (int value : A) {
            System.out.print(value + " ");
        }
        System.out.println();
    }

    // Ejemplo para probar el método merge
    public static void main(String[] args) {
        int[] A = {1, 3, 5, 2, 4, 6};
        int p = 0;
        int q = 2; // divide en [1,3,5] y [2,4,6]
        int r = 5;

        System.out.println("Antes de merge:");
        printArray(A);

        merge(A, p, q, r);

        System.out.println("Después de merge:");
        printArray(A);
    }
}
java```