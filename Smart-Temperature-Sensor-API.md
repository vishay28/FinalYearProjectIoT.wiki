## /getIP

### GET

Gets the device IP address on the network and the device type.

**Request:** `http://<ip>/getIp`

**Responses:**

* **`200`:** `{"192.168.1.200":"smartLight"}`
* **`403`**

***

## /link

### GET

Gets all the connected links.

**Request:** `http://<ip>/link`

**Responses:**

* Sends the list of linked devices
* **`403`**

### GET

Gets the data for a specific link

**Request:** `http://<ip>/link?name=<linkName>`

**Responses:**

* **`200`:** `{"linkData":"link1,20,normal,192.168.1.100"}`
* **`403`**

### POST

Adds a new link.

** Request:** `http://<ip>/link?name=link1&threshold=20?mode=normal&device=192.168.1.100`

**Responses:**

* **`204`**
* **`403`**

### DELETE

Deletes a link.

** Request:** `http://<ip>/link?name=link1`

**Responses:**

* **`204`**
* **`403`**

***

## /temp

### GET

Gets the current temperature.

**Request:** `http://<ip>/temp`

**Responses:**

* **`200`:** `{"temp":"20"}`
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