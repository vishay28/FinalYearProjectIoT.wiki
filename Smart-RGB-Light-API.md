## /getIP

### GET

Gets the device IP address on the network and the device type.

**Request:** `http://<ip>/getIp`

**Responses:**

* **`200`:** `{"192.168.1.200":"smartLight"}`
* **`403`**

***

## /colour

### GET

Gets the current colour and status of the light.

**Request:** `http://<ip>/colour`

**Responses:**

* **`200`:** `{"status":true, "r":"255", "g":"255", "b":"255", "christmas":"true"}`
* **`403`**

### PUT

Changes the colour or status of the light.

**Request:** `http://<ip>/colour?r=255&g=255&b=255&christmas=false`

**Responses:**

* **`204`**
* **`403`**

***

## /switch

### PUT

Changes the status of the light.

**Request:** `http://<ip>/switch?status=true`

**Responses:**

* **`204`**
* **`403`**

***

## /schedule

### POST

Adds a new schedule

**Request:** `http://<ip>/schedule?name=schedule1&timings="0 0 13 * * * *"&function=turnOn`

**Responses:**

* **`201`**
* **`403`**

### GET

Gets the info for a specific schedule.

**Request:** `http://<ip>/schedule?name=<scheduleName>`

**Responses:**

* **`200`:** `{"row":"schedule1, 0 0 13 * * *, turnOn, 01"}`
* **`403`**

### DELETE

Deletes a specific schedule.

**Request:** `http://<ip>/schedule?name=<scheduleName>`

**Responses:**

* **`204`**
* **`403`**

***

## /sensor

### POST

Sets the temperature sensor in which to get data from.

**Request:** `http://<ip>/sensor?ip=192.168.1.100`

**Responses:**

* **`204`**
* **`403`**

### DELETE

Deletes a connected temperature sensor

**Request:** `http://<ip>/sensor`

**Responses:**

* **`204`**
* **`403`**

***

## /user

### POST

Adds a new user to the user list.

**Request:** `http://<ip>/user?userId=ajUam7Nw5Jmow&9`

**Responses:**

* **`201`**
* **`403`**

***

## /logs

### GET

Gets the logs file.

**Request:** `http://<ip>/logs`

**Responses:**

* Sends the log file.
* **`403`**

***

## /reset

### DELETE

Resets the device and clears all flash memory apart from the program code.

**Request:** `http://<ip>/reset`

**Responses:**

* **`204`**
* **`403`**