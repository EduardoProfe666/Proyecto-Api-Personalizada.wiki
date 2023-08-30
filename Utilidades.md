<img src="assets/img/banner.png" width="100%">

# Utilidades:
La api cuenta actualmente con las siguientes clases de utilidades:
- 🌌 [`Auxiliares`](Auxiliares.md): Contiene métodos auxiliares para el trabajo con `Date`, el carnet de identidad cubano y otros.
- 🌌 [`AuxiliaresVisuales`](AuxiliaresVisuales.md): Contiene métodos auxiliares para las interfaces gráficas.
- 🌌 [`GeneradorCICubano`](GeneradorCICubano.md): Permite la generación de ci cubanos válidos, únicos y de forma aleatoria.
- 🌌 [`GeneradorContraseñas`](GeneradorContrasenas.md): Clase que permite la generación de contraseñas de longitud y tipos variables.
- 🌌 [`GeneradorNombres`](GeneradorNombres.md): Permite la generación de nombres masculinos y femeninos; además de la generación de sus respectivos apellidos.
- 🌌 [`ManejadorLookAndFeels`](ManejadorLookAndFeels.md): Permite el manejo de los Look and Feels referenciados de una manera sencilla, permitiendo incluso cambiarlo en tiempo de ejecución.
- 🌌 [`Validaciones`](Validaciones.md): Contiene validaciones para el trabajo con números, `String`, `List`, carnets de identidad cubano y otros.

> **Leyenda:**
> - 🌌 Disponible tanto en la versión estándar como en la lite.
> - 🤖 Disponible solamente en la versión estándar.

# Uso de las utilidades de la api:
Todas las utilidades se utilizan de manera estática. Por ejemplo:
```java
   String ci_generado = GeneradorCICubano.generarCICubano(Sexo.MASCULINO,36);
 ```