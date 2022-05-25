### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Santiago Muñoz - 19/05/2022 |
| Nombre | Pagar Crédito|
| Descripción | Permitir al usuario pagar el crédito simulado mes a mes descontando su saldo pendiente|
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|![captura](https://emekate.co/santiago/wp-content/uploads/2022/05/Captura-de-pantalla-2022-05-25-092000.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita el numero de documento   |  |
| 2. Hacer clic en pagar |  3. Validar que los datos no estén vacíos  |
| |4. Validar que el numero de documento este registrado |
| |5. Mostar tabla con datos del crédito |
| 3.Dar clic en el botón pagar|6. Mostar Mensaje de pago confirmado y mostrar la tabla con el saldo pendiente |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Numero de documento no registrado"|
|  | 3.3. Volver a la pantalla de simular crédito|

  