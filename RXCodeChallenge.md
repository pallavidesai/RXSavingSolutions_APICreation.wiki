# Rx Savings Solutions Backend Developer Code Challenge

Submitted by : Pallavi Desai

This document contains 

1. Objective
2. Technologies used
3. How to execute application 
4. Input/ Output
5. Approach
6. Testing
7. Improvement 
8. References

***

## Objective 

* Create a very basic API
* The API will receive a latitude/longitude, using the provided list in pharmacies.csv the API will calculate the closest pharmacy to the input latitude/longitude.
* The API will return the closest pharmacy (with name and address) in a consumable response packet.
* The API will include the distance (in miles) between the input latitude/longitude and the selected closest pharmacy in the response packet.

## Technologies used 

* Front end : HTML5, CSS3, AngularJS 1.4.4, Bootstrap, 
* Database Used : MongoDB
* Back end : NodeJS 6.4.1


## How to execute application 

* Save source code and navigate until you find package.json
* Open command prompt to this path and type "npm install"
* This will install all dependencies. It may take a while, be patient.
* Run server.js. Now your computer will be listening to port 5000.
* Run index.html in your browser. 
* Input latitude and longitude and press "Find Pharmacy".
* Web app will give you nearest pharmacy. 

## Input/ Output

### Input : This web application receive current latitude and longitude of user.

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/BasicGUI.JPG)

### Output : This web application include the distance (in miles) between the input user latitude and longitude and the selected closest pharmacy in the response packet.

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/guiResult.JPG)

## Approach

Step 1 : Imported given CSV file into my mlab.

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/mlab.JPG)

Step 2 : Created package.json file and installed it.This will install all dependencies

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/package.JPG)

Step 3 : Created server.js and started express server and start listening to port 5000

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/server.JPG)

Step 4 :  Set request handlers using .get(). The callback accepts one parameter. This contains latitude and longitude separated by comma. The res is the response body and it will return json data which contains names, address and distance in miles of pharmacy.

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/app.get.JPG)

Step 6 : Calculate distance using Haversine formula. 

Step 5 : Create front end using HTML5, CSS3 and Bootstrap. And initialize angular app and module.

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/html.JPG)

Step 6 : Get longitude and latitude values from text box using ng-model and pass it to API.

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/angularAPI.JPG)

Step 7: API will return JSON. I then display it in view using {}

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/angularAPI.JPG)

![](https://github.com/pallavidesai/RXSavingSolutions_APICreation/blob/master/Documents/guiResult.JPG)

## Testing

* Did manual testing.
* Calculated manually using Haversine formula.
* Compared with the result of API.
* Performed 10 tests and all tests passes.

## Improvements

* I could include google maps to give directions to user.
* I could check for valid latitude and longitude.
* I could use server-less architecture for scalability. Because number of concurrent requests our API can handle is now limited by processing power of machine where it is deployed. If we run it on cloud you can scale it to handle increasing load.

## References: 

* https://docs.mlab.com/connecting/
* https://hackernoon.com/19-things-i-learnt-reading-the-nodejs-docs-8a2dcc7f307f
* https://www.w3schools.com/angular/angular_modules.asp
* https://stackoverflow.com/questions/27928/calculate-distance-between-two-latitude-longitude-points-haversine-formula



