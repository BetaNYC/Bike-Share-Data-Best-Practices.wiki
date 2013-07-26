This is a listing of bike share open data law best practices. To improve this page, research other [Bike Share Data Systems](https://github.com/noneck/CitiBike-OpenData-Law/wiki/Bike-Share-Data-Systems) and integrate the best practices into this page. Don't forget to cite which cities you are pulling from.

## Currently, the bill asks for...

### Frequency of Data Refresh
* Quarterly

### Trip Duration Data
* start date and time, 
* end date and time
* start station
* end station, 
* bike number
* membership type

## The bill should include...

### Frequency of Data Refresh
* As near to realtime as possible via an [API](http://en.wikipedia.org/wiki/Application_programming_interface)

### Station Information (Looking to Paris)
* Station Number
* Station Name
* Station Address
* Station Position (lat / Lng)
* Station Payment Terminal Availability

### Station Status & Capacity (Looking to Paris)
* Station Status (Open / Closed)
* Station Stands
* Station Stands Available
* Bikes Available
* Last update from station
* Broken Bikes at station

### Ridership (Looking to DC)
* Number of trips per Month
* Trip Origin/Destination by Municipality
* Trip Origin/Destination by Station
* Trips per Time Interval
* Percentage of trips per time interval
* Miles Travelled per Month

### Fleet Performance and Safety (Looking to DC)
* Bicycles in Service
* Fleet Maintenance (Number of Bikes Inspected/Repaired) per Month
* Bicycles Damaged per Month

### Membership/Pass Status (Looking to DC)
* Total Number of Users
* New Members

### Customer Service Data (Looking to DC)
* Stations Full or Empty - Number of Instances
* Stations Full or Empty - Time Interval
* Stations Full or Empty - Percentage of Instances per Time Interval
* Stations Full - Instances of Additional Time Granted
* Stations Full - Total Number of Extra Minutes Granted
* Rebalancing - Number of Times Bicycles Picked up and dropped off at Stations
* Customer Service Calls - Number of Incoming Calls and Lost Calls

***

## Other NYC Bike Data that should be open as part of the NYC bike ecosystem.

### City Bike Map Data
* No license on map and its data.
* Bicycle Route surface quality.
* Bicycle Routes in an open standard.
* (Consider this) Bicycle Routes via an API.

### Bike Parking
* Bicycle Parking Racks location and capacity.
* Bicycle Parking Shelters location and capacity.

### Bicycle Safety 
* Crash Data in an open format but with no personal identifiable information.
* Abandoned bicycle reports geolocated and in an open format.

### Bicycle Ridership Statistics
* Bicycle "Cycle counts" in a geo tagged and open format.
* Bicycle Screen line counts in a geo tagged and an open format.