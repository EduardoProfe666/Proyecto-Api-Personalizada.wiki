<img src="assets/img/banner.png" width="100%">

# Componentes Visuales
La api actualmente cuenta con los siguientes componentes visuales:
- 🌌 [`AvatarCircular`](AvatarCircular): Permitirá la representación de un avatar circular con tamaño y color de borde variable, dada una imagen.
- 🌌 [`BotonAnimacion`](BotonAnimacion): Permitirá el modelado de un botón con animación al ser presionado.
- 🌌 [`CampoCIValidado`](CampoCIValidado): Permitirá el empleo de un JFormattedTextField modificado para la validación en tiempo real del carnet de identidad. Una vez válido, extrae información del mismo, dígase edad, fecha de nacimiento y sexo.
- 🌌 [`CarruselImagenes`](CarruselImagenes): Permitirá el empleo de un carrusel de imágenes.
- 🌌 [`Imagen`](Imagen.md): Permitirá la generación de una imagen que se reajuste automáticamente a las dimensiones dadas.
- 🌌 [`ImagenAnimada`(Beta)](ImagenAnimada): Permitirá modelar una imagen con una animación de movimiento sinusoide en dirección vertical u horizontal.
- 🌌 [`JLabelAnimacion`](JLabelAnimacion): Permitirá la modelación de un JLabel con texto animado.
- 🌌 [`JLabelHora`](JLabelHora): Permitirá la modelación de un reloj digital, con distintos formatos de hora.
- 🌌 [`JLabelMultilineaMultialineado`](JLabelMultilineaMultialineado): Permitirá la modelación de un JLabel con capacidad de mostrar texto extenso en múltiples líneas y alinearlo de diversas formas, pudiendo estar justificado.
- 🌌 [`JTextFieldModificado`](JTextFieldModificado): Permitirá el empleo de un JTextField modificado, con un límite, validado o no con letras o dígitos, y con o sin efecto de sonido.
- 🌌[`Linea`](Linea): Permitirá generar una línea, pudiendo ser personalizada con el grosor, color, orientación y el tipo de línea.
- 🌌 [`Notificaciones`](Notificaciones): Permitirá el empleo de un sistema de notificaciones, con posiciones variables dentro de la pantalla y diferentes tipos de notificaciones.
- 🤖 [`NotificacionesModernas`](NotificacionesModernas): Permitirá el empleo de un sistema de notificaciones modernas, con posiciones variables dentro del componente especificado y diferentes tipos de notificaciones. Incluye la posibilidad de notificar en cascada
- 🌌 [`PanelAnimacionCurvas`](PanelAnimacionCurvas): Permitirá la modelación de un panel con animación. Puede ser empleado en pantallas de carga.
- 🌌 [`PanelBordeOval`](PanelBordeOval): Permitirá la modelación de un panel con bordes ovales variables, sin necesidad de ser equitativos.
- 🌌 [`PanelGradiente`](PanelGradiente): Permitirá la modelación de un panel gradiente. Es el empleado en PanelAnimacionCurvas.
- 🌌 [`PanelGradienteH`](PanelGradienteH): Permitirá la modelación de un panel gradiente con sentido horizontal.
- 🌌 [`PanelGradienteV`](PanelGradienteV): Permitirá la modelación de un panel gradiente con sentido vertical.
- 🌌 [`RelojAnalogico`](RelojAnalogico): Permitirá la modelación de un reloj analógico.

> **Leyenda:**
> - 🌌 Disponible tanto en la versión estándar como en la lite.
> - 🤖 Disponible solamente en la versión estándar.


## Importación de los componentes visuales de la api:
Para poder usar los componentes visuales de la api es necesario importarlos al componente deseado, por ejemplo 
un `JFrame`. 

> Nota:
> Algunos componentes visuales como [`Notificaciones`](Notificaciones.md) y [`NotificacionesModernas`](NotificacionesModernas.md)
> tienen otros métodos para poder ser utilizados.

Para lograr esto en Eclipse IDE se pueden seguir los siguientes pasos (`JFrame`):
1. Abrir el `JFrame` con `Windows Builder`.
2. Seleccionar la sección Design del mismo.
3. Dirigirse a la paleta de componentes, buscar la sub-carpeta _System_ y seleccionar la
opción `Choose Component`.
4. Buscar el componente deseado y agregarlo al `JFrame`.

> **Tutorial Eclipse IDE Preview:**
> <img alt="Descarga Google Drive" src="assets/gif/cmp-eclipse.gif" width="100%">

Para lograr esto en IntelliJ IDEA se pueden seguir los siguientes pasos (`Swing UI Designer/GUI Form`):
1. Abrir el `.form`
2. Dirigirse al final de la paleta de componentes y seleccionar `Non-Palette Component`.
3. Colocarlo donde desee.
4. Buscar la clase visual por su nombre.

> **Tutorial IntelliJ IDEA:**
> <img alt="Descarga Google Drive" src="assets/gif/cmp-intellij.gif" width="100%">