Se pretende desarrollar un sistema web para la gestión de una biblioteca con los siguientes requisitos, que lo pueden usar tres usuarios diferentes con la siguiente funcionalidad:
* Administrador de biblioteca
  * Da de alta a nuevos títulos en el catálogo, para lo cual es requisito indispensable que al menos añada un ejemplar.
  * Añadir nuevos ejemplares, es decir, un nuevo libro (copia) de un título.
  * Borrar o actualizar un título existente.
  * Borrar un ejemplar (por ejemplo, por estar en mal estado, extravío, etc.)
* Bibliotecario/a:
  * Prestar ejemplar. En este caso el sistema comprobará que el usuario no tiene el cupo de libros para sacar completo, ni tiene penalizaciones pendientes.
  * Gestionar devolución de un ejemplar. En el caso de devolución con retardo, el sistema aplicará una penalización al usuario que se tendrá en cuenta para futuros préstamos.

  * El trabajador podrá hacer la reserva de un ejemplar cuando un usuario desee un ejemplar que no
está disponible. Al realizar un préstamo, todas las reservas para dicho ejemplar se borrarán.

* Usuario:
  * A través del terminal en la biblioteca podrá de forma autónoma hacer la misma funcionalidad que el trabajador de la biblioteca.
