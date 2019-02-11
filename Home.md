Documentación 
 Acerca de: esta aplicación RESTful Web Services esta basada en patrones de diseño corporativos y modelos para asegurar la escalabilidad y usabilidad de los Web Services.

• Proyecto: Este proyecto es una api rest multifuncional con la cual se puede descargar, subir y borrar archivos especificados en el parámetro path por medio de los métodos GET, POST y DELETE, respectivamente. Ademas de que se apoya de los siguientes recursos.
 Recurso para listar contenidos de un directorio en específico por medio del parámetro dir. Los archivos listados
generan un link para su descarga por medio del recurso file/.
 Recurso para crear (enviar) y listar el registro de las notificaciones.
 Recurso para obtener colección usuarios.
 Recurso principal el cual contiene los recursos disponibles: user, directory, file, notify. 

Dentro de la clase Recurso file, el recurso se encargará de descargar y borrar archivos especificados en el parámetro de solicitud path y subir archivos con los parámetros file de tipo MultipartFile; name para el nombre y dir para el directorio objetivo.
por otro lado el recurso directory se encargará de listar el contenido de un directorio especificado en el parámetro dir. 
De igual manera los métodos del recurso notify se encargará enviar y listar el registro de notificaciones. 
y de este modo también, el recurso user se encargará de crear, listar, borrar usuarios en una base de datos simulada en un HashMap.

Este proyecto se desarrollo en eclipse y Tomcat 8 como el servidor de aplicaciones web. así como varias librerias para su mejor visualización. como twitter bootstrap para una mejor apariencia, log4g para manejar los logging, etc.

A partir del código del repositorio crea un archivo War para que puedas ejecutar la aplicación, asegúrate de contar con todas las dependencias dentro del archivo pom.xml