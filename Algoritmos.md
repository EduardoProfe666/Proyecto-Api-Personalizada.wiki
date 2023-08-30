<img src="assets/img/banner.png" width="100%">

# Algoritmos:
La api actualmente cuenta con los siguientes componentes visuales:
- 🌌 [`Busqueda`](Busqueda.md): Contiene una serie de algoritmos para la búsqueda de elementos en listas. Incluye una clase de pruebas en consola de los algoritmos incluidos.
- 🌌 [`Ordenamiento`](Ordenamiento.md): Contiene una serie de algoritmos para el ordenamiento de listas según sus elementos. Incluye una clase de pruebas en consola de los algoritmos incluidos.

> **Leyenda:**
> - 🌌 Disponible tanto en la versión estándar como en la lite.
> - 🤖 Disponible solamente en la versión estándar.

# Uso de las utilidades de la api:
Todas las utilidades se utilizan de manera estática. Por ejemplo:
```java
   List<Integer> lista = new ArrayList<>(Arrays.asList(4034,56324,2311,2,5,3));
   int indice = Busqueda.fibonacciSearch(lista,5);
 ```