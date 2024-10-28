| **RF–01**                           | **Alta de Usuario**                                                                                                 |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**             | • OBJ–02 Gestionar los usuarios del sistema                                                                          |
| **Requisitos asociados**            | • RI–02 Información sobre usuarios                                                                                   |
| **Descripción**                     | El sistema deberá registrar un nuevo usuario en la plataforma cuando alguien se registra para realizar pedidos.       |
| **Precondición**                    | El solicitante no es un usuario registrado en la plataforma y tiene la información requerida.                        |
| **Secuencia Normal**                |                                                                                                                      |
| Paso                                | Acción                                                                                                               |
| 1                                   | El usuario accede a la página de registro y selecciona la opción de crear una cuenta.                                |
| 2                                   | El sistema solicita la información necesaria del nuevo usuario: nombre, correo electrónico, contraseña, etc.         |
| 3                                   | El usuario ingresa los datos requeridos y los envía para su verificación.                                            |
| 4                                   | El sistema verifica que la información sea válida y que el correo no esté en uso.                                    |
| 5                                   | El sistema almacena los datos proporcionados y confirma la creación de la cuenta.                                    |
| 6                                   | El usuario recibe un mensaje de confirmación y se le redirige a la página de inicio de sesión.                       |
| **Postcondición**                   | El usuario está registrado en la plataforma y puede iniciar sesión para realizar pedidos.                            |
| **Excepciones**                     |                                                                                                                      |
| Paso                                | Acción                                                                                                               |
| 4                                   | Si la información proporcionada no es válida o el correo electrónico ya está en uso, el sistema muestra un mensaje de error. |
| **Rendimiento**                     |                                                                                                                      |
| Paso                                | Cota de tiempo                                                                                                       |
| 4                                   | 3 segundos                                                                                                           |
| **Frecuencia Esperada**             | 50 registros/día                                                                                                     |
| **Estabilidad**                     | Alta                                                                                                                 |
| **Comentarios**                     | Se espera una mayor frecuencia de registros durante las campañas promocionales.                                      |
