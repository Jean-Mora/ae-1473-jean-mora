# Preguntas — Arquitectura en Capas

## 1. ¿Qué es un controlador?
Un controlador es la capa que recibe las peticiones HTTP y devuelve respuestas al cliente.

## 2. ¿Qué responsabilidad tiene la capa de servicio?
La capa de servicio contiene la lógica de negocio de la aplicación.

## 3. ¿Qué hace el repositorio?
El repositorio se encarga de comunicarse con la base de datos para guardar o consultar información.

## 4. ¿Qué es una entidad?
Una entidad es una clase que representa una tabla en la base de datos.

## 5. ¿Para qué sirve un DTO?
Un DTO sirve para transportar datos entre el cliente y la aplicación sin exponer directamente la entidad.

## 6. ¿Cuál es la diferencia entre un Request y un Response?
El Request contiene los datos que llegan desde el cliente y el Response contiene los datos que devuelve la API.

## 7. ¿Por qué separamos la aplicación en capas?
Porque permite organizar mejor el código y separar responsabilidades.

## 8. ¿Qué anotación se usa para marcar un controlador REST y un servicio?
Para un controlador REST se usa @RestController y para un servicio se usa @Service.

## 9. ¿Qué hace @RequestBody?
@RequestBody permite recibir el cuerpo de una petición HTTP y convertirlo en un objeto Kotlin.

## 10. ¿Cuál es el flujo de un request?
El request llega al controller, el controller llama al service, el service aplica la lógica de negocio y usa el repository para guardar o consultar datos.