# API Endpoints

[Back](Server)

## Auto system
Presents the status, letting the end user change if the automatic system is enabled or not by using the 'enabled' GET parameter with the values 'on' or 'off'.

**URL** : `/autosystem`

**Arguments**:  
- `enabled: ["on", "off"]`

**Method** : `GET`

#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "Current status: On",
    "status": 1,
    "changed": False
}
```

#### Error Response

**Condition** : If UART connection failed

**Code** : `406 Not Acceptable`

**Content** :

```json
{
    "warning": "Error changing Automode"
}
```

## Temperature
Route to get the temperature of a room in the house

**URL** : `/temperature`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "29.7"
}
```

#### Error Response

**Condition**: If couldn't send the UART command.

**Code** : `500 Internal Server Error`

**Content** :

```json
{
    "message": "Could not read the temperature."
}
```
## Music

### Upload Music
**URL** : `/music/upload`

**Method** : `POST`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "File added"
}
```

#### Error Response

**Code** : `400 Bad Request`

**Content** :

```json
{
    "error": "No file provided."
}
```
---
### Music List

**URL** : `/music/list`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "count": <List length>,
    "list": <List of values>
}
```

#### Error Response

**Code** : `400 Bad Request`

---
### Play Music

**URL** : `/music/play`

**Arguments** : `name: string`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "Playing: <music name>"
}
```

#### Error Response

**Code** : `400 Bad Request`

---
### Music Status

**URL** : `/music/status`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "Currently playing: <music name>"
}
```

#### Error Response

**Code** : `400 Bad Request`

---
### Stop Music

**URL** : `/music/stop`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "Music stopped."
}
```

#### Error Response

**Code** : `400 Bad Request`

## Luminosity
### Minimum light level detected by the sensor 

**URL** : `/minilum`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Arguments** :
- `lum: [0 - 1000]`

**Content example**

```JSON
{
    "message": "<luminosity level>"
}
```

#### Error Response

**Code** : `400 Bad Request`

```JSON
{
    "message": "Invalid luminosity value provided."
}
```
---
### Level of luminosity detected by the sensor 

**URL** : `/luminosity`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "<luminosity level>"
}
```

#### Error Response

**Code** : `500 Internal Server Error`

```JSON
{
    "message": "Couldn't get luminosity level."
}
```

## Lights
### Route to control and get lights information

**URL** : `/lights`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Arguments**:  
- `room: [0 - 5]`  
- `enabled: ["on", "off"]`

**Content example**

```JSON
{
    "message": "Lights turned off successfully."
}
```

#### Error Response

**Code** : `500 Internal Server Error`

```JSON
{
    "message": "Error while turning the lights off."
}
```
## Rooms
### Add division

**URL** : `/rooms/add/<name>`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "Division added"
}
```

#### Error Response

**Code** : `400 BAD REQUEST`

---

### Remove division

**URL** : `/rooms/remove/<name>`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": "Division deleted"
}
```

#### Error Response

**Code** : `400 BAD REQUEST`

---

### List all rooms

**URL** : `/rooms/show_all`

**Method** : `GET`
#### Success Response

**Code** : `200 OK`

**Content example**

```JSON
{
    "message": [
        {
            "id": <room id>,
            "name": "<room name>"
        },
        ...
    ]
}
```

#### Error Response

**Code** : `400 BAD REQUEST`