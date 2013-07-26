This is a listing of bike share open data law best practices. To improve this page, research other [Bike Share Data Systems](https://github.com/noneck/CitiBike-OpenData-Law/wiki/Bike-Share-Data-Systems) and integrate the best practices into this page. Don't forget to cite which cities you are pulling from.

## Currently, the bill asks for...

### When it should take affect
* 90 Days, with 90 Days after 1 Jan 2014 being the first day data is required to be published.

### Frequency of Data Refresh
* Quarterly

### Format of the data
* a commonly available non-proprietary format or spreadsheet format that is suitable for analysis

### Trip Duration Data
* start date and time, 
* end date and time
* start station
* end station, 
* bike number
* membership type


***


## The bill should include...

### When it should take affect
* Law should take effective immediately, with 30 days for the first disclosure of data, and 90 Days to implement API access to the data.

### Frequency of Data Refresh
* As near to realtime as possible via an [API](http://en.wikipedia.org/wiki/Application_programming_interface) as defined by [NYC Local Law 11 of 2012](http://www.nyc.gov/html/doitt/html/open/local_law_11_2012.shtml), section 23-505.

### Format of the data
* A website and a commonly available non-proprietary format via programatic access. (As defined via [NYC Local Law 11 of 2012](http://www.nyc.gov/html/doitt/html/open/local_law_11_2012.shtml) Section 23-501)
* All Citi Bike data should fall under compliance of [NYC Local Law 11 of 2012](http://www.nyc.gov/html/doitt/html/open/local_law_11_2012.shtml)'s 23-502.
* Data set policy and technical standards should fall inline with [NYC Local Law 11 of 2012](http://www.nyc.gov/html/doitt/html/open/local_law_11_2012.shtml)'s 23-505. 

### Trip Duration Data (Looking at Boston)
* Trip ID
* Start date and time 
* End date and time
* start station location
* end station location
* bike number
* membership type
* zipcode of ride (of registered user)
* age of rider (of registered user)
* gender of rider (of registered user)


### Station Information (Looking to Paris)
* Station Number
* Station Name
* Station Address
* Station Position (lat / Lng)
* Station Payment Terminal Availability
* Installed Date (Looking at Boston)
* Installed Status - Yes / No (Looking at Boston)
* Installed Type - Permeant / Temporary  (Looking at Boston)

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
* There should be no copyright license on the NYC Bike map and its data.
* Bicycle Route surface quality should be published.
* Bicycle Routes should be published in an open standard in compliance with [NYC Local Law 11 of 2012](http://www.nyc.gov/html/doitt/html/open/local_law_11_2012.shtml).
* (Consider this) Bicycle Routes via an API as indicated via [NYC Local Law 11 of 2012](http://www.nyc.gov/html/doitt/html/open/local_law_11_2012.shtml).

### Bike Parking
* Bicycle Parking Racks location and capacity.
* Bicycle Parking Shelters location and capacity.

### Bicycle Safety 
* Crash Data in an open format but with no personal identifiable information.
* Abandoned bicycle reports geolocated and in an open format.

### Bicycle Ridership Statistics
* Bicycle "Cycle counts" in a geo tagged and open format.
* Bicycle Screen line counts in a geo tagged and an open format.