El proyecto esta representado por cuatro(4) sistemas cada uno con una arquitectura de 3 capas, las cuales son:

* Presentación 

En esta capa se encuentran todas las interfaces del sistema como también, la lógica de las interfaces.

* Servicios

En esta capa se encuentran todas las clases encargadas de hacer de manera eficaz la transferencia de datos y sus respectivos traductores, de esa manera se evitará el envío de data vacía e innecesaria.

* Negocio 

En esta capa se encuentran las clases y métodos referentes a las reglas del negocio como sus funcionalidades, entidades, entre otros.. Siendo esta capa usada por la capa de presentación y a su vez esta usa la capa de Datos(manipulación de datos).

* Datos

En esta capa se encuentran todas las clases y métodos referentes al manejo de datos del negocio, en tal sentido solo se realiza la consulta, edición, inserción y eliminación de los datos, no se aplica ninguna lógica de negocio en esta capa.

Adicionalmente se tiene una capa vertical(compartida entre todas las mencionadas anteriormente):

* Comun

Esta capa contiene todas las clases y métodos que pueden ser utilizados en cualquier capa del sistema debido a que tienen una utilidad para todas las capaz.

