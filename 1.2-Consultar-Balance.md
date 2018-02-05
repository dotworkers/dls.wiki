#### POST [EndPoints para consultar balance]
Se trabajara con el enlace suministrado por el cliente para consultar el balance del usuario, para ello se le realiza una petición `POST` en el cual se le envían una serie de parámetros con la información suministrada a continuación.
##### Resource URL
http://endpoint.domain.com/balance
##### Parámetros
| Nombre | Tipo | Descripción |
| :-- | :--:| :-- |
| params | ArrayParams| Arreglo que obtiene la información siguiente |
| user_id | integer, paramData| Id de identificación del usuario |
| username| string, paramData| Username de identificación del usuario |
##### Repuesta esperada por el cliente
``` json
{
  "Dotworkers": {
    "response": {
      "code": 200,
      "description": "OK"
    },
    "content": {
      "wallet": {
        "amount": "2900.52",
        "currency": "VEF"
      }
    }
  }
}
```