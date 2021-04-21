## Tables

1. Users
2. Sessions
3. Locations

## Entities

### User
|PK loginname  |passwort      |vorname       |nachname      |strasse       |plz           |ort           |land          |telefon       |email         |
|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|--------------|

### Session
|PK,FK loginname  |sessionId     |
|-----------------|--------------|

### Location
|PK,FK loginname  |breitengrad   |laengengrad   |
|-----------------|--------------|--------------|