### Caso de Uso: Registro de Usuario en la Plataforma de Pedidos Web 3.0

| **Código**               | RF–01 Registro de usuario en la plataforma de pedidos Web 3.0 |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| **Objetivos asociados**  | • OBJ–02 Gestionar los usuarios de la plataforma                                                   |
| **Requisitos asociados** | • RI–01 Almacenamiento de información de usuarios                                                  |
| **Descripción**          | El sistema debe permitir el registro seguro y descentralizado de nuevos usuarios en la plataforma Web 3.0, garantizando privacidad y almacenamiento de datos en blockchain. |
| **Precondición**         | El usuario no está registrado en la plataforma.                                                    |
| **Secuencia Normal**     | **Paso** | **Acción**                                                                              |
|                          | 1       | El usuario accede a la plataforma de pedidos y selecciona la opción de registro.         |
|                          | 2       | El sistema solicita datos básicos, como nombre, correo electrónico y dirección de monedero para la recompensa en tokens. |
|                          | 3       | El usuario proporciona los datos y acepta los términos de privacidad.                    |
|                          | 4       | El sistema registra los datos en la blockchain y genera un token de identificación para el usuario. |
|                          | 5       | El sistema confirma el registro y otorga acceso al usuario a las funcionalidades de la plataforma. |
| **Postcondición**        | El usuario queda registrado en la plataforma y puede realizar pedidos con su cuenta.              |
| **Excepciones**          | **Paso** | **Acción**                                                                              |
|                          | 3       | Si el usuario omite algún dato obligatorio, el sistema muestra un mensaje de error y solicita completar todos los campos requeridos. |
|                          | 5       | Si ocurre un error en el registro en blockchain, el sistema notifica el problema al usuario y le solicita intentar nuevamente más tarde. |
| **Rendimiento**          | **Paso** | **Cota de tiempo**                                                                      |
|                          | 4       | 5 segundos                                                                              |
| **Frecuencia esperada**  | 20 veces/día                                                                                       |
| **Estabilidad**          | Alta                                                                                               |
| **Comentarios**          | Se espera un incremento en la frecuencia con el crecimiento de la plataforma.                      |

---

### Caso de Uso: Realizar Pedido en la Plataforma de Pedidos Web 3.0

| **Código**               | RF–02 Realizar pedido en la plataforma de pedidos Web 3.0                                           |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| **Objetivos asociados**  | • OBJ–03 Gestionar pedidos y recompensas                                                            |
| **Requisitos asociados** | • RI–02 Confirmación y almacenamiento de pedidos                                                   |
| **Descripción**          | El sistema debe permitir a los usuarios realizar pedidos de manera segura y descentralizada en la plataforma Web 3.0, incluyendo la generación de recompensas en tokens. |
| **Precondición**         | El usuario debe estar registrado y autenticado en la plataforma.                                   |
| **Secuencia Normal**     | **Paso** | **Acción**                                                                              |
|                          | 1       | El usuario selecciona productos de la lista y los añade a su carrito de compras.         |
|                          | 2       | El usuario revisa el carrito y procede a realizar el pedido.                             |
|                          | 3       | El sistema solicita la confirmación del pedido y la dirección de entrega.                |
|                          | 4       | El usuario confirma los detalles y envía el pedido.                                      |
|                          | 5       | El sistema almacena el pedido en la blockchain, emitiendo una transacción de confirmación. |
|                          | 6       | El usuario recibe una notificación de confirmación junto con los detalles del pedido y los tokens acumulados. |
| **Postcondición**        | El pedido queda registrado en la blockchain, y el usuario recibe tokens como recompensa.          |
| **Excepciones**          | **Paso** | **Acción**                                                                              |
|                          | 3       | Si falta algún dato en el pedido, el sistema notifica al usuario para completar la información. |
|                          | 5       | Si hay un error en la transacción, el sistema notifica al usuario y solicita intentarlo nuevamente. |
| **Rendimiento**          | **Paso** | **Cota de tiempo**                                                                      |
|                          | 5       | 10 segundos                                                                             |
| **Frecuencia esperada**  | 50 veces/día                                                                                       |
| **Estabilidad**          | Alta                                                                                               |
| **Comentarios**          | A medida que crezca la plataforma, se espera una mayor frecuencia de pedidos.                      |
