### Caso de Uso: Registro de Usuario en la Plataforma de Pedidos Web 3.0

| **Código**               | RF–01 Registro de usuario en la plataforma de pedidos Web 3.0                                                                 |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados**  | OBJ–02 Gestionar los usuarios de la plataforma                                                                               |
| **Requisitos asociados** | RI–01 Almacenamiento de información de usuarios                                                                              |
| **Descripción**          | El sistema debe permitir el registro seguro y descentralizado de nuevos usuarios en la plataforma Web 3.0, garantizando privacidad y almacenamiento de datos en blockchain. |
| **Precondición**         | El usuario no está registrado en la plataforma.                                                                              |
| **Secuencia Normal**     | **Paso 1**: El usuario accede a la plataforma de pedidos y selecciona la opción de registro.<br> **Paso 2**: El sistema solicita datos básicos, como nombre, correo electrónico y dirección de monedero para la recompensa token.<br> **Paso 3**: El usuario proporciona los datos y acepta los términos de privacidad.<br> **Paso 4**: El sistema registra los datos en la blockchain y genera un token de identificación para el usuario.<br> **Paso 5**: El sistema confirma el registro y otorga acceso al usuario a las funcionalidades de la plataforma. |
| **Postcondición**        | El usuario queda registrado en la plataforma y puede realizar pedidos con su cuenta.                                        |
| **Excepciones**          | **Paso 3**: Si el usuario omite algún dato obligatorio, el sistema muestra un mensaje de error y solicita completar todos los campos requeridos.<br> **Paso 5**: Si ocurre un error en el registro en blockchain, el sistema notifica el problema al usuario y le solicita intentar nuevamente más tarde. |
| **Rendimiento**          | **Paso 4**: 5 segundos                                                                                                       |
| **Frecuencia esperada**  | 20 veces/día                                                                                                                 |
| **Estabilidad**          | Alta                                                                                                                         |
| **Comentarios**          | Se espera un incremento en la frecuencia con el crecimiento de la plataforma.                                                |

