<img src="assets/img/banner.png" width="100%">

# Notificaciones:
<b>`Notificaciones`</b>: Permitirá el empleo de un sistema de notificaciones, con posiciones variables dentro de la pantalla y diferentes tipos de notificaciones.
  
<img src="assets/gif/notificacion.gif" width="100%">

> Las posiciones de las notificaciones actualmente soportadas son:
> - POSICION_SUP_IZQ = 0
> - POSICION_SUP_DER = 1
> - POSICION_INF_IZQ = 2
> - POSICION_INF_DER = 3

> Los tipos de notificaciones actualmente soportados son:
> - ERROR
> - ADVERTENCIA
> - INFORMACION
> - EXITO

> Ejemplo de uso:
  > ```java
  > Notificaciones.lanzarNotificacion("HOLA","JELOU",2,Notificaciones.POSICION_INF_DER, Notificaciones.MENSAJE_EXITO);
  > ```