- [General](#general)
- [Endpoints](#endpoints)
    - [Coordinates](#coordinates)
    - [Login](#login)
    - [Users](#users)
        - [Check username](#check-username)
        - [Create user](#create-user)
        - [Get all users](#get-all-users)

# General
Base Uri: https://{function_app}.azurewebsites.net/api/{function_name}

# Endpoints

## Coordinates
Route: /api/coordinates  
Legacy route: /service/fapservice/getStandortPerAdresse

HTTP Method: GET

Headers:  
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
|Accept          |application/json               |true                         |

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
|Ok               |200 OK                         |true                         |
|Parameter missing|400 BadRequest                 |false                        |
|Location unknown |404 NotFound                   |false                        |
|Header missing   |415 UnsupportedMediaType       |false                        |

Response JSON:
```json
{
  "standort": {
    "laengengrad": 0.0,
    "breitengrad": 0.0
  }
}
```

---

## Login
Route: /api/login  
Legacy route: /service/fapservice/login

HTTP Method: POST

Headers:
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
|Accept          |application/json               |true                         |
|Content-Type    |application/json               |true                         |

Request JSON:
```json
{
  "loginName": "xxx-xxx",
  "passwort": {
    "passwort": "1234"
  }
}
```

Return codes:
|Case                |Response Code                  |Content                      |
|--------------------|-------------------------------|-----------------------------|
|Ok                  |200 OK                         |true                         |
|Parameter missing   |400 BadRequest                 |false                        |
|Invalid Credentials |401 Unauthorized               |false                        |
|Header missing      |415 UnsupportedMediaType       |false                        |
|Database Offline    |503 Service Unavailable        |false                        |

Response JSON:
```json
{
  "sessionId": "xxx-xxx"
}
```

---

## Users
### Check username
Route: /api/users/available  
Legacy route: /service/fapservice/checkLoginName

HTTP Method: GET

Headers:  
None

Request JSON:
```json
{
  "loginName": "xxx-xxx",
  "passwort": {
    "passwort": "1234"
  }
}
```

Return codes:
|Case                |Response Code                  |Content                      |
|--------------------|-------------------------------|-----------------------------|
|Ok                  |200 OK                         |true                         |
|Parameter missing   |400 BadRequest                 |false                        |

Response JSON:
```json
{
  "ergebnis": true|false
}
```

---

### Create user
Route: /api/users/new  
Legacy route: /service/fapservice/addUser

HTTP Method: POST

Headers:  
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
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
|Ok               |200 OK                         |true                         |
|Parameter missing|400 BadRequest                 |false                        |
|Location unknown |404 NotFound                   |false                        |
|Header missing   |415 UnsupportedMediaType       |false                        |

Response JSON:
```json
{
  "standort": {
    "laengengrad": 0.0,
    "breitengrad": 0.0
  }
}
```

---

### Get all users

---