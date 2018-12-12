# Unmanned Traffic Management (UTM)
The unmanned aircraft system traffic management (UTM) is made to mimic a simple UTM capable of acquiring and providing UAV tracking information etc. for ex. tactical deconfliction and smart route planning.

## Usage
 * UAV and operator registration
 * Reporting of UAV tracking information
 * Optional data acquisition 

![API usage](https://github.com/TobiasLundby/sdu_utm/raw/master/graphics/UTM_usage.png)
Figure 1: API usage. A dashed line indicates that the API can be used as needed, a solid line indicates required API usage, and the looping grey lines indicate that the API can be used asynchronously.

## API
The API is developed based on REST HTTPS requests to support asynchronous use. 
Safety is ensured using encrypted TLS 1.2 access along with verification for data submission and encrypted storage of specific information.
The units used are primarily SI units along WGS84 for geographical positions where the altitude is given in meters.

### Register UAV
**Description**: each UAV and its primary operator needs to be registered in the UTM system. When an UAV and an operator is registered successfully in the system an UAV ID (equivalent to DroneID) is issued along with an authentication key which should be used for adding tracking data to the system etc.
**Address**: https://droneid.dk/rmuasd/utm/uav.php 
**HTTPS request type**: POST

![API usage](https://github.com/TobiasLundby/sdu_utm/raw/master/graphics/register_uav.png)

Table 1: Register UAV and operator API documentation

### Get UAV technical data
**Description**: get technical information about a specific UAV. The information returned is UAV ID, UAV name, UAV weight, UAV max. velocity, and UAV max. Endurance. 
**Address**: https://droneid.dk/rmuasd/utm/uav.php 
**HTTPS request type**: GET

![API usage](https://github.com/TobiasLundby/sdu_utm/raw/master/graphics/get_uav_technical_data.png)

Table 2: Get UAV technical data API documentation

### Add UAV tracking data
**Description**: add current and future tracking information for a specific UAV along with its operational status for deconfliction. The request is verified using the issued UAV ID and UAV authentication key. The API also sends the tracking information to DroneID (https://droneid.dk/borger/).
**Address**: https://droneid.dk/rmuasd/utm/tracking_data.php 
**Request type**: POST
**Recommended rate**: 1 Hz

![API usage](https://github.com/TobiasLundby/sdu_utm/raw/master/graphics/add_uav_tracking_data.png)

Table 3: Add UAV tracking data API documentation

### Get UAV tracking data
**Description**: get tracking information for UAVs in a given time interval calculated back from the request time. The time interval is adjustable using the time delta parameter, ex. a time delta of 180 results in the API returning tracking information received during the last 180s (3min). If a specific UAV ID is of interest it can be provided as a parameter. The API also pulls data from DroneID (https://droneid.dk/borger/) but this data only contains UAV ID, time EPOCH, current position and altitude and the other parameters are therefore set to -1 if it is a DroneID entry.
**Address**: https://droneid.dk/rmuasd/utm/tracking_data.php 
**Request type**: GET

![API usage](https://github.com/TobiasLundby/sdu_utm/raw/master/graphics/get_uav_tracking_data.png)

Table 4: Get UAV tracking data API documentation

### Get data
**Description**: the get data API is able to provide specific UAS relevant data which includes static no-fly zones, rally points etc.
**Address**: https://droneid.dk/rmuasd/utm/data.php 
**Request type**: GET
**Parameter**: data_type

![API usage](https://github.com/TobiasLundby/sdu_utm/raw/master/graphics/get_data.png)

Table 5: Get data API documentation

#### Error response
 * internal server error
   * Response code: 500 (internal server error)
   * Data format: int
   * Response: 0
 * wrong protocol
   * Response code: 505 (HTTP version not supported)
   * Data format: int
   * Response: 0
 * input error
   * Response code: 400 (bad request)
   * Data format: int
   * Response: 0


## UAV operation status’
 * Status -1: unknown (not valid for submitting tracking data)
 * Status 0: emergency, systems failing
 * Status 1: life-critical medical transport (AED, medicine)
 * Status 2: disaster and accident governmental operation
 * Status 3: medical transport (samples, medicine)
 * Status 4-9: reserved
 * Status 10: goods transport
 * Status 11: photo- and videography operation
 * Status 12-20: reserved
 * Status 21: no payload operation
 * Status 22: on ground

*The underlined items are the operation status’ thought to be applicable for a blood sample delivery system.*


License
----

BSD 3-Clause