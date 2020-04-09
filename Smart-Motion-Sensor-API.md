## /getIP

### GET

Gets the device IP address on the network and the device type.

**Request:** `http://<ip>/getIp`

**Responses:**

* **`200`:** `{"192.168.1.200":"smartMotion"}`
* **`403`**

***

## /devices

### POST

Adds a new connected device.

**Request:** `http://<ip>/devices?ip=192.168.1.100`

**Responses:**

* **`204`**
* **`403`**

### GET

Gets a list of connected devices

**Request:** `http://<ip>/devices`

**Responses:**

* Returns the list of conencted devices.
* **`403`**

### DELETE

Deletes a specific connected device.

** Request:** `http://<ip>/devices?ip=192.168.1.100`

**Responses:**

* **`204`**
* **`403`**

***

## /time

### GET

Gets the current latching time.

**Request:** `http://<ip>/time`

**Responses:**

* **`200`:** `{"time":"300"}`
* **`403`**

### PUT

Updates the latching time.

**Request:** `http://<ip>/time?time=600`

**Responses:**

* **`204`**
* **`403`**

***

## /email

### PUT

Sets the username and password for email notifications.

**Request:** `http://<ip>/email?username=johndoe@gmail.com&password=12345`

**Responses:**

* **`204`**
* **`403`**

### GET

Gets the status of the whether notifications are turned on.

**Request:** `http://<ip>/email`

**Responses:**

* **`204`:** `{"notification":"true"}`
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