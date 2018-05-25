#### POST `/security/auth/agency`
Genera la sesión del cliente por dos horas que será utilizada en la mayoría de las api que requieran la información correspondiente.
##### Resource URL
https://api.v2.dls.dotworkers.com/security/auth/agency
##### Parámetros
| Nombre | Tipo | Descripción |
| :-- | :--:| :-- |
| dls-token | HEADER,GET | Token del cliente que realiza la solicitud.<br/>**Ejemplo:** fdff8e81-c016-4b75-a518-e64e2e291af8 |
| product | GET | Producto para el cual solicita el acceso<br/>**Ejemplo:** spin500 |
| currency | GET | Moneda a generar<br/>**Ejemplo:** VEF |
| country | GET | Moneda a generar<br/>**Ejemplo:** VE |
##### Petición de Ejemplo
> curl -X POST -H "dls-token: fdff8e81-c016-4b75-a518-e64e2e291af8" 'https://api.v2.dls.dotworkers.com/security/auth/agency'

Una vez que se envíen los datos hacía la URL de la API, el sistema verifica si la información es correcta, Si el resultado de la petición es el solicitado, el sistema generará una respuesta como se muestra a continuación:

##### Resultado de Ejemplo
``` json
{
  "Dotworkers": {
    "header": {
      "author": ".dev SPACE",
      "status": 200,
      "description": "OK",
      "timestamp": 1510242116
    },
    "content": {
      "token": "24eabd31-ff9f-4302-bea2-b755e3238f63",
      "lobby": "//app.v2.dls.dotworkers.com/launch/24eabd31-ff9f-4302-bea2-b755e3238f63"
    }
  }
}
```

Una vez obtenida la respuesta, se debe tomar el contenido de la variable `:token` y conectarse a la URL de la interfaz que se muestra a continuación

##### URL Interfaz
https://app.v2.dls.dotworkers.com/launch/:token

Y con eso, el usuario ya tiene una sesión activa para poder utilizar el sistema.