##  Consumir servicio de Api para obtener el valor de la conversión de moneda
En este ejemplo se utilizo el servicio de [https://cambio.today/api](https://cambio.today/api)
`
http://api.currencies.zone/v1/quotes/{target}/{format}?quantity={quantity}&key={YOUR_KEY}
http://api.currencies.zone/v1/quotes/THB/EUR/json?qty=3&k={YOUR_KEY}
`

***
`
{
"result": {
"updated": "2017-07-25T12:53:00",
"source": "THB",
"target": "EUR",
"value": 0.0261,
"quantity": 3.0,
"amount": 0.07829
},
"status": "OK"
} 
`
También se utilizo la herramienta de [https://quicktype.io/](https://quicktype.io/) para crear el modelo del Json resultante de la petición.