***
## PROGRAMAS USADOS
### Herramienta JSF
* JSF es un framework MVC (Modelo-Vista-Controlador) basado en el API de Servlets que proporciona un conjunto de componentes en forma de etiquetas definidas en páginas XHTML mediante el framework Facelets. 
* Facelets se define en la especificación 2 de JSF como un elemento fundamental de JSF que proporciona características de plantillas y de creación de componentes compuestos. Antes de la especificación actual se utilizaba JSP para componer las páginas JSF.
* El servlet FacesServlet realiza toda la tediosa tarea de procesar las peticiones HTTP, obtener los datos de entrada, validarlos y convertirlos, colocarlos en los objetos del modelo, invocar las acciones del controlador y renderizar la respuesta utilizando el árbol de componentes.
* Entrando un poco más en detalle, JSF proporciona las siguientes características destacables:

1) Definición de las interfaces de usuario mediante vistas que agrupan componentes gráficos.Conexión de los componentes gráficos con los datos de la aplicación mediante los denominados beans gestionados.
2) Conversión de datos y validación automática de la entrada del usuario.
3) Navegación entre vistas.
4) Internacionalización

***
### Herramienta PostgreSQL
* Postgres se basa en el clásico modelo cliente-servidor: el componente central que hace de servidor. Para establecer estas conexiones solo se necesita un programa-cliente, si bien el paquete de software de PostgreSQL ya integra de forma nativa el cliente psql para operarlo desde la terminal de líneas de comando. También podría optarse por una aplicación con interfaz gráfica de usuario como pgAdmin o phpPgAdmin, fáciles de instalar y manejar. En las páginas web interactivas es el servidor web el que se encarga de hacer de cliente.
* El proyecto POSTGRESQL desempeñó una valiosa labor pionera en el desarrollo del proyecto de "Nacimientos del Ecuador"
* Las características más destacables de la herramienta son:
1) Posibilidad de realizar consultas complejas
2) Clave foránea para conectar datos de dos tablas
3) Disparadores (trigger) que se inician de forma automática a partir de una entrada y la comprueban, la confirman o la eliminan o emplean datos de referencia
4) Vistas actualizables
5) Concepto muy amplio de transacción
6) Control de concurrencia mediante versiones múltiples (Multiversion Concurrency Control, MVCC) para que el acceso simultáneo a la BD se ejecute de forma eficiente.

![PostgreSQL](https://github.com/fonsiher/Proyecto-5to-nivel/blob/master/postgresql.jpeg)

***
### Herramienta Pentaho Data Integration
* Permite que se utilicen técnicas ETL, es decir, poder implementar procesos de extracción, transformación y carga de datos.
* Kettle, además, ofrece datos analíticos muy precisos, eliminando las complejidades involucradas en la codificación al proporcionar bibliotecas en profundidad para el mismo.
* Para el desarrollo del proyecto de tuvo libre acceso a _SPOON_, para desarrollaar la **BASE DIMENSIONAL**; la cual es una interfaz de gráfica de usuario (GUI) que permite diseñar transformaciones y trabajos que se pueden ejecutar con las herramientas de Kettle.

![Spoon](https://github.com/fonsiher/Proyecto-5to-nivel/blob/master/SPOON.JPG)
***
### Herramienta de PrimeFaces
* Conjunto de componentes ricos (Editor de HTML, autocompletar, cartas, gráficas o paneles, entre otros).
* En cuanto a la experiencia de los usuarios finales los componentes de Primefaces son amigables al usuario además que cuentan con un diseño innovador. Pero en lo que respecta al programador, es que sus desarrolladores no respetan un principio básico del desarrollo de componentes: la compatibilidad hacia atrás, es decir, un componente de una nueva versión de Primefaces por lo general no es compatible al 100% con una aplicación desarrollada con la versión previa a la misma
* Versión: Primefaces1 - Trabaja con JSF