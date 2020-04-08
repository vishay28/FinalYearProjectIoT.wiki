## /getIP

### GET

Gets the device IP address on the network and the device type.

**Request:** `http://<ip>/getIp`

**Responses:**

* **`200`:** `{"192.168.1.200":"smartPlug"}`
* **`403`**

***

## /switch

### GET

Gets the current status of the plug.

**Request:** `http://<ip>/switch`

**Responses:**

* **`200`:** `{"status":"1"}`
* **`403`**

### PUT

Changes the state of the plug.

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