- [General](#general)
- [Endpoints](#endpoints)
    - [Coordinates](#coordinates)
    - [Login](#login)
    - [Users](#users)
        - [Check username](#check-username)
        - [Create user](#create-user)
        - [Get all users](#get-all-users)
    - [Locations](#locations)
        - [Set Location](#set-location)
        - [Get Location](#get-location)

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
  "ort": "",
  "plz": "",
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
|Ok               |200 OK                         |false                        |
|Parameter missing|400 BadRequest                 |false                        |
|Header missing   |415 UnsupportedMediaType       |false                        |
|Database Offline |503 Service Unavailable        |false                        |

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
|Parameter missing   |400 BadRequest                 |false                        |
|Invalid Credentials |401 Unauthorized               |false                        |
|No users found      |404 NotFound                   |false                        |
|Header missing      |415 UnsupportedMediaType       |false                        |

Response JSON:
```json
[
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

Parameters:
|Name            |Type                           |Required                     |
|----------------|-------------------------------|-----------------------------|
|login           |string                         |true                         |
|session         |string                         |true                         |
|latitude        |double                         |true                         |
|longitude       |double                         |true                         |

Return codes:
|Case               |Response Code                  |Content                      |
|-------------------|-------------------------------|-----------------------------|
|Ok                 |200 OK                         |false                        |
|Parameter missing  |400 BadRequest                 |false                        |
|Write in DB failed |503 Service Unavailable        |false                        |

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
|userId          |string                         |true                         |

Return codes:
|Case               |Response Code                  |Content                      |
|-------------------|-------------------------------|-----------------------------|
|Ok                 |200 OK                         |true                         |
|Parameter missing  |400 BadRequest                 |false                        |
|No Location in DB  |503 Service Unavailable        |false                        |
|User not logged in |401 Unauthorized               |false                        |

Response JSON:
```json
[
    Coordinates: {
        "longitude": 00.000,
        "latitude": 00.000
    }
]
```