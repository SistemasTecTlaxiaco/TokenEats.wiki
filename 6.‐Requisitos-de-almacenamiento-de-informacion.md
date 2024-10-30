# A.2 Requisitos de almacenamiento de información

## RI–01 Información sobre pedidos de comida

| **Elemento**            | **Descripción**                                                                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados** | • OBJ–01 Gestionar los pedidos de comida                                                                                           |
| **Requisitos asociados**| • RF–04 Alta de pedido<br>• RF–05 Baja de pedido<br>• RF–08 Modificación de pedido<br>• RF–10 Consulta de pedido<br>• RF–13 Historial de pedidos realizados |
| **Descripción**         | El sistema deberá almacenar la información correspondiente a los pedidos realizados en la plataforma de comida en línea. En concreto: |
| **Datos específicos**   | • Número del pedido<br>• Productos solicitados<br>• Estado del pedido (procesado, en entrega, completado, cancelado)<br>• Fecha y hora del pedido<br>• Métodos de pago utilizados<br>• Usuario que realizó el pedido<br>• Restaurante asociado<br>• Dirección de entrega<br>• Monto total del pedido |
| **Intervalo temporal**  | pasado y presente                                                                                                                  |
| **Estabilidad**         | alta                                                                                                                               |
| **Comentarios**         | ninguno                                                                                                                            |


## RI–02 Información sobre clientes

| **Elemento**            | **Descripción**                                                                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados** | • OBJ–02 Gestionar los clientes                                                                                                    |
| **Requisitos asociados**| • RF–14 Alta de cliente<br>• RF–15 Baja de cliente<br>• RF–16 Modificación de datos del cliente<br>• RF–17 Consulta de clientes activos y su historial |
| **Descripción**         | El sistema deberá almacenar la información correspondiente a los clientes que utilizan la plataforma de comida en línea. En concreto: |
| **Datos específicos**   | • Nombre completo del cliente<br>• Dirección de correo electrónico<br>• Dirección física<br>• Número de teléfono<br>• Historial de pedidos<br>• Preferencias de pago<br>• Tokens acumulados y usados |
| **Intervalo temporal**  | pasado y presente                                                                                                                  |
| **Estabilidad**         | alta                                                                                                                               |
| **Comentarios**         | ninguno                                                                                                                            |


## RI–03 Información sobre restaurantes

| **Elemento**            | **Descripción**                                                                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados** | • OBJ–03 Gestionar los restaurantes asociados                                                                                      |
| **Requisitos asociados**| • RF–18 Alta de restaurante<br>• RF–19 Baja de restaurante<br>• RF–20 Modificación de datos del restaurante<br>• RF–21 Consulta de disponibilidad de restaurantes |
| **Descripción**         | El sistema deberá almacenar la información correspondiente a los restaurantes que están asociados a la plataforma de comida en línea. En concreto: |
| **Datos específicos**   | • Nombre del restaurante<br>• Dirección física<br>• Número de teléfono<br>• Categoría de comida ofrecida<br>• Menú disponible<br>• Horarios de operación<br>• Historial de pedidos gestionados |
| **Intervalo temporal**  | presente                                                                                                                           |
| **Estabilidad**         | alta                                                                                                                               |
| **Comentarios**         | ninguno                                                                                                                            |


## RI–04 Información sobre pagos y transacciones

| **Elemento**            | **Descripción**                                                                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivos asociados** | • OBJ–04 Gestionar los pagos y transacciones                                                                                       |
| **Requisitos asociados**| • RF–22 Registro de transacciones<br>• RF–23 Consulta de historial de pagos<br>• RF–24 Reembolsos y devoluciones<br>• RF–25 Gestión de pagos con tokens o criptomonedas |
| **Descripción**         | El sistema deberá almacenar la información correspondiente a los pagos y transacciones realizadas en la plataforma. En concreto: |
| **Datos específicos**   | • ID de la transacción<br>• Método de pago utilizado (tarjeta de crédito, tokens, criptomonedas)<br>• Fecha y hora del pago<br>• Monto pagado<br>• Pedido asociado al pago<br>• Estado de la transacción (completado, fallido, reembolsado) |
| **Intervalo temporal**  | pasado y presente                                                                                                                  |
| **Estabilidad**         | alta                                                                                                                               |
| **Comentarios**         | ninguno                                                                                                                            |
