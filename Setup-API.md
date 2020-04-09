## /

### GET

Gets the status of the whether notifications are turned on.

**Request:** `http://<ip>/`

**Responses:**

* **`200`**
* **`403`**

***

## /setup

### POST

Sets the network details.

**Request:** `http://<ip>/setup`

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