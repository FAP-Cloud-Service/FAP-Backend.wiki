- [General](#general)
- [Endpoints](#endpoints)
    - [Users](#users)
        - [Check if username is available](#check-username)
        - [Create user](#create-user)
        - [Get all users](#get-all-users)
    - [Login](#login)
    - [Logout](#logout)
    - [Validate your session](#session-validation)
    - [Coordinates](#coordinates)
    - [Locations](#locations)
        - [Set Location](#set-location)
        - [Get Location](#get-location)

# General
Base Uri: https://fap-backend-function-app.azurewebsites.net

# Endpoints

## Users
### Check username
Route: /api/users/available  
Legacy route: /service/fapservice/checkLoginName

HTTP Method: GET

Headers:  
None

Parameters:
|Name            |Type                           |Required                     |
|----------------|-------------------------------|-----------------------------|
|id              |string                         |true                         |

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

Request JSON:
```json
{
  "loginName": "xxx-xxx",
  "passwort": {
    "passwort": "1234"
  },
  "vorname": "",
  "nachname": "",
  "strasse": "",
  "plz": "",
  "ort": "",
  "land": "",
  "telefon": "",
  "email": {
      "adresse": ""
  }
}
```

Return codes:
|Case             |Response Code                  |Content                      |
|-----------------|-------------------------------|-----------------------------|
|Ok               |201 Created                    |false                        |
|Parameter missing|400 BadRequest                 |false                        |
|Header missing   |415 UnsupportedMediaType       |false                        |
|Database offline |503 Service Unavailable        |false                        |

Response JSON:  
None

---

### Get all users
Route: /api/users  
Legacy route: /service/fapservice/getBenutzer

HTTP Method: GET

Headers:  
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
|Accept          |application/json               |true                         |

Parameters:
|Name            |Type                           |Required                     |
|----------------|-------------------------------|-----------------------------|
|login           |string                         |true                         |
|session         |string                         |true                         |

Return codes:
|Case                |Response Code                  |Content                      |
|--------------------|-------------------------------|-----------------------------|
|Ok                  |200 OK                         |true                         |
|No users found      |204 NoContent                  |false                        |
|Parameter missing   |400 BadRequest                 |false                        |
|Invalid Credentials |401 Unauthorized               |false                        |
|Header missing      |415 UnsupportedMediaType       |false                        |

Response JSON:
```json
{
  "benutzerliste": [
    {
        "loginName": "",
        "vorname": "",
        "nachname": ""
    },
    {
        "loginName": "",
        "vorname": "",
        "nachname": ""
    }
  ]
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
|Database offline    |503 Service Unavailable        |false                        |

Response JSON:
```json
{
  "SessionId": "xxx-xxx"
}
```

---

## Logout
Route: /api/logout
Legacy route: /service/fapservice/logout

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
  "sitzung": "xxx-xxx"
}
```

Return codes:
|Case                |Response Code                  |Content                      |
|--------------------|-------------------------------|-----------------------------|
|Ok                  |200 OK                         |true                         |
|Parameter missing   |400 BadRequest                 |false                        |
|Header missing      |415 UnsupportedMediaType       |false                        |

Response JSON:
```json
{
  "ergebnis": "true"
}
```

---

## Session validation
Route: /api/sessions/validate
Legacy route: None

HTTP Method: POST

Headers:
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
|Content-Type    |application/json               |true                         |

Request JSON:
```json
{
  "loginName": "xxx-xxx",
  "sessionId": "xxx-xxx"
}
```

Return codes:
|Case                |Response Code                  |Content                      |
|--------------------|-------------------------------|-----------------------------|
|Session valid       |200 OK                         |false                        |
|Parameter missing   |400 BadRequest                 |false                        |
|Session invalid     |401 Unauthorized               |false                        |
|Header missing      |415 UnsupportedMediaType       |false                        |

---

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
|Location unknown |204 NoContent                  |false                        |
|Parameter missing|400 BadRequest                 |false                        |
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

## Locations
### Set Location
Route: /api/setlocation  
Legacy route: /service/fapservice/setStandort

HTTP Method: PUT

Headers:  
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
|Content-Type    |application/json               |true                         |

Request JSON:
```json
{
  "loginName": "xxx-xxx",
  "sitzung": "xxx-xxx",
  "standort": {
    "laengengrad": 0.0,
    "breitengrad": 0.0
  }
}
```

Return codes:
|Case               |Response Code                  |Content                      |
|-------------------|-------------------------------|-----------------------------|
|Ok                 |200 OK                         |false                        |
|Parameter missing  |400 BadRequest                 |false                        |
|Invalid Credentials|401 Unauthorized               |false                        |
|Database offline   |503 Service Unavailable        |false                        |

---

### Get Location
Route: /api/getlocation  
Legacy route: /service/fapservice/getStandort

HTTP Method: GET

Headers:  
|Name            |Value                          |Required                     |
|----------------|-------------------------------|-----------------------------|
|Accept          |application/json               |true                         |

Parameters:
|Name            |Type                           |Required                     |
|----------------|-------------------------------|-----------------------------|
|login           |string                         |true                         |
|session         |string                         |true                         |
|id              |string                         |true                         |

Return codes:
|Case               |Response Code                  |Content                      |
|-------------------|-------------------------------|-----------------------------|
|Ok                 |200 OK                         |true                         |
|No location set    |204 NoContent                  |false                        |
|Parameter missing  |400 BadRequest                 |false                        |
|Invalid Credentials|401 Unauthorized               |false                        |

Response JSON:
```json
{
  "breitengrad": 0.0,
  "laengengrad": 0.0
}
```