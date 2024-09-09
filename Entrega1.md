# Justificación del Proyecto
DescuentAr es un sitio web donde la comunidad puede cargar descuentos. A diferencia de otros proyectos existentes, no está centralizado, sino que cada usuario puede contribuir, y el contenido proviene exclusivamente de estos. Esto hace que la comunidad se sienta parte del proyecto, y no es necesario tener empleados para mantener el sitio actualizado.

El mismo reconocimiento que puede recibir un usuario por parte de sus pares al cargar un descuento útil es el incentivo para el mantenimiento de la web. En un futuro, de tener un caudal de contribuciones lo suficientemente grande, podría llegar a superar a competidores que actualmente contratan decenas de personas para este mismo propósito.

### Funciones y características principales ###
* El usuario puede cargar descuentos (lógicamente).
* El usuario puede guardar descuentos publicados por otros.
* El usuario puede suscribirse a los descuentos de una categoría específica, y cuando se verifiquen (no solo suban), descuentos de la misma, será notificado.
* El usuario puede validar descuentos publicados por otros usuarios. Luego de cierto numero de validaciones, un descuento se vuelve verificado, y ante un cierto umbral negativo, es eliminado.
* No hace falta que el usuario esté loggeado a la página para ver descuentos. Únicamente si requiere agregar o validar descuentos.


# Análisis competitivo
## Alternativas OffLine
1. Boca a Boca
- Ventajas:
  * Simple.
  * La gente filtra lo que dice y no oímos de descuentos que no nos interesan tanto.
  * Costo cero.
 
- Desventajas:
  * Escala de forma lenta.
  * Quizás hay descuentos que no llegan a nuestros oídos.
  * Tiene que haber personas igual de miserables que nosotros en nuestro entorno.

2. Radio
- Ventajas:
  * Difusión aceptable.
  * Costo cero para el usuario (sí hay costo para el comercio).

- Desventajas:
  * La gente no tiene una forma directa de validar la información y hacerse escuchar.
  * Público muy diverso.
  * Tengo que recordar lo que escuché y googlearlo más tarde.
  * Cada descuento requiere un tiempo vital que no permite exponer a la mayoría.

3. Cartelería
- Ventajas:
  * Las personas no pueden evitar verlo.
  * Los avisos se pueden adaptar al descuento u oferta.

- Desventajas:
  * No hay una segmentación del público, todos los que pasan lo reciben.
  * Costoso para el comercio.
  * Difícil de mostrar la letra chica.

## Alternativas OnLine
1. Aplicación Mobile [Clash](https://www.clash.com.ar/static/index.html)

- Ventajas:
  * Es la única alternativa con aplicación nativa para Android e iOS.
  * Consulta al usuario cuáles son sus cuentas bancarias y suscripciones para darle descuentos personalizados.
  * Permite que los comercios verificados publiquen descuentos.
  * Permite que el usuario conozca sus descuentos sin tener que loggearse.

- Desventajas:
  * No puede usarse desde un navegador web. Sí o sí hay que bajar la aplicación, que no hay tal para PC.
  * La UI de la aplicación no está bien optimizada.
  * No permite que usuarios publiquen descuentos, siendo menos descentralizado y poco escalable.

2. Comunidad de reddit ([r/DescuentosArgentina](https://www.reddit.com/r/DescuentosArgentina/))
- Ventajas:
  * Permite que el usuario conozca los descuentos sin tener que loggearse.
  * Reddit es multiplataforma, por lo que el foro puede verse en cualquier dispositivo.
  * Está mantenido por la comunidad, la cual interactúa entre sí.

- Desventajas:
  * Se remite a las funcionalidades de Reddit, que son universales sin aportar el tema del foro.
  * No hay una estructura en el sitio que organice el contenido para que la gente lo encuentre.
  * No se publican solo descuentos, y los posteos de los usuarios son muy heterogéneos.
 
3. Twitter de "Ahorrando con Lean" [perfil](https://x.com/ahorrandoandoar)

- Ventajas:
  * Las personas pueden interactúar acerca de los descuentos.
  * Tiene acceso directo al público de usuarios que usa Twitter.

- Desventajas:
  * Hay una única persona (al menos visible), que se encarga de cargar y filtrar descuentos (poco escalable).
  * Así como la comunidad de Reddit, carece de herramientas para encontrar los descuentos que uno necesita.
  * Pese a tener la posibilidad, hay una baja participación del público en los posteos.

* Todo Descuentos (https://www.tododescuentos.com.ar/)

# Identificación de usuarios
## Clases de usuarios
 * **Usuario Cliente:** accede a nuestro sitio para obtener un descuento en su compra online. No es necesario que ingrese a su cuenta. Accede a descuentos y puede cargar descuentos. 
 * **Usuario moderador:** Accede a descuentos, puede cargar descuentos  y aprueba o rechaza descuentos cargados por otros. Debe estar logueado para la carga y moderación.
 * **Usuario administrador:** administra las features del sitio y puede detectar fallos o mejoras en el sitio.

## Perfiles de usuarios

 **Carlos Larra:** tiene 25 años y es un joven programador. Utiliza mas fecuentemente una PC para acceder a la web pero tambien suele ingresar desde su celular. Es un frecuente comprador online y siempre está buscando buenas ofertas y promociones. Gracias a su profesión tiene un gran manejo de la tecnología. Carlos siempre está atento a las maneras en las que puede ahorrar. Navegando por internet, en busca de un teclado mecánico, encontró nuestro sitio donde accedió a un descuento para su teclado favorito. Donde decidió también registrarse para estar al tanto de futuros descuentos.

 **Lucia Fernandez:** tiene 28 años, es médica clínica. No se lleva bien con la tecnología pero utiliza sitios web para algunas compras esporádicas. Una colega le recomendó el sitio ya que le había comentado que todo le parecía caro. Por comodidad accede a la web desde su celular.

 **Juan Vega:** tiene 55 años y es contador. No suele utilizar la tecnología para realizar sus compras pero su sobrino le comentó sobre nuestro sitio y le gustó la idea de aprovechar descuentos en la compra de una caña para ir el fin de semana con la familia. Su sobrino le enseña a acceder a nuestra pagina desde su celular.

# Escenarios de uso
**Escenario 1:**

Acción: Encontrar un descuento específico

Usuario: Usuario cliente.

Pasos:
* Utiliza la barra de búsqueda ingresando "Samsung".
* Si algun descuento le gusta o interesa al usuario puede seleccionar en el descuento la opcion guardar.
* Guarda el descuento y ahora puede en su perfil ver los descuentos guardados.

**Escenario 2:**

Acción: Compartir un nuevo descuento

Usuario: Usuario cliente (Registrado).

Pasos:
Hace clic en "Publicar un descuento".
* Completa los detalles (tienda, producto, código, fecha de vencimiento, etc).
* Sube una imagen del producto o del anuncio original.

**Escenario 3:**

Acción: Unirse a un grupo de gamers para encontrar descuentos en juegos

Usuario: Usuario cliente (Registrado).

Pasos:
* El usuario busca en el apartado de grupos "Gamers Ahorradores".
* El usuario se une al grupo seleccionando el boton "Unirse" y puede acceder y participar en las discusiones sobre las últimas ofertas.
* Descubre un descuento en un juego que estaba esperando y lo compra a través de la información proporcionada por otro miembro del grupo.
