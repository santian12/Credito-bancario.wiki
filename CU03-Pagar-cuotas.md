### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Santiago Muñoz - 17/03/2022 |
| Nombre | Pagar Crédito|
| Descripción | Permitir al usuario pagar las cuotas del crédito guardado descontando el valor de la deuda mes a mes|
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://emekate.co/santiago/wp-content/uploads/2022/03/Captura-de-pantalla-2022-03-29-223853.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Seleccionar que cuota va pagar   |  |
| 2. Hacer clic en pagar | 3. Validar que los datos no estén vacíos  |
| |4. Validar si el numero del pago sea un numero positivo |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de solicitar crédito|

  