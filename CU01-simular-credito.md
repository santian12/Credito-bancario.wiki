### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Santiago Muñoz - 17/03/2022 |
| Nombre | Simular Crédito|
| Descripción | Simular un crédito con los datos de nombre, identificación, dinero que desea solicitar el usuario y cantidad meses a pagar para conocer el valor de las cuotas que debe pagar el usuario según la cantidad, una cantidad de tiempo y una tasa de interés
| Datos entrada| Número de identificación, nombres, dinero que desea solicitar y meses en que va a pagar el credito, todos son obligatorios|
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://emekate.co/santiago/wp-content/uploads/2022/05/Captura-de-pantalla-2022-05-25-091156.png)|


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos de entrada|  |
| 2. Hacer clic sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| |4. Validar si los datos, número de identificación y el dinero a solicitar sean positivos |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de solicitar crédito|

  