## General
Base Uri: https://{function_app}.azurewebsites.net/api/{function_name}

## Endpoints

### Coordinates
Route: /api/coordinates  
Legacy route: /service/fapservice/getStandortPerAdresse

HTTP Method: GET

Headers:
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
|Accept          |application/json               |true                         |
|Content-Type    |application/json               |true                         |

Parameters:
|Name            |Type                           |Required                     |
|----------------|-------------------------------|-----------------------------|
|land            |string                         |true                         |
|plz             |string                         |true                         |
|ort             |string                         |true                         |
|strasse         |string                         |true                         |

Return codes:
|Case             |Response Code                  |Content                      |
|-----------------|-------------------------------|-----------------------------|
|Header missing   |415 UnsupportedMediaType       |false                        |
|Parameter missing|400 BadRequest                 |false                        |
|Location unknown |404 NotFound                   |false                        |
|Ok               |200 OK                         |true                         |

Response JSON:
```json
{
  "standort": {
    "laengengrad": 0.0,
    "breitengrad": 0.0
  }
}
```

### Login
Route: /api/login  
Legacy route: /service/fapservice/login

HTTP Method: POST

Headers:
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
|Accept          |application/json               |true                         |
|Content-Type    |application/json               |true                         |

Parameters:
|Name            |Type                           |Required                     |
|----------------|-------------------------------|-----------------------------|
|loginName       |string                         |true                         |
|passwort        |string                         |true                         |

Return codes:
|Case                |Response Code                  |Content                      |
|--------------------|-------------------------------|-----------------------------|
|Header missing      |415 UnsupportedMediaType       |false                        |
|Parameter missing   |400 BadRequest                 |false                        |
|Invalid Credentials |401 Unauthorized               |false                        |
|Database Offline    |503 Service Unavailable        |false                        |
|Ok                  |200 OK                         |true                         |

Response JSON:
```json
{
  "sessionId": "xxx-xxx"
}
```