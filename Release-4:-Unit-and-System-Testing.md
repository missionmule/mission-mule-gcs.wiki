## April 23, 2018
## Targets
1. Determine all edge cases
2. Build test suite

*Targets carried over
1. Finish GUI interaction in uploading a mission and deploying a data station 

## Responsibilities
### Dani:
* Create functionality to allow user to populate Plan View automatically based on Data Station selected in Spreadsheet View ([Issue](https://github.com/dbcarelli/qgroundcontrol-mission-mule/issues/12))
* Add code to Data Station to collect GPS data and return it on request ([Issue](https://github.com/dbcarelli/qgroundcontrol-mission-mule/issues/13))
* Write system test on Drone Companion Computer based on pre-agreed set of data stations to be received from QGC ([Issue](https://github.com/mslos/Drone-Wadi/issues/7))
* Write code to return a pre-agreed set of information to system test data station deployment. "Assert-True's" will happen at QGC.

### Mounir:
* Create functionality to store data station information to long term memory and, by extension, to read that information as well. 
* Coordinate with Kris and Dani for a system test that loads a pre-agreed list of data stations to be uploaded to the drone. "Assert-True's" will be done at the Drone. 
* Coordinate with Dani to write system test for data station deployment based on pre-agreed information. 

### Kris:
* Allow user to modify the planned mission from the spreadsheet view.
* Coordinate with Mounir and Dani for a system test that loads a pre-agreed list of data stations to be uploaded to the drone. "Assert-True's" will be done at the Drone.
