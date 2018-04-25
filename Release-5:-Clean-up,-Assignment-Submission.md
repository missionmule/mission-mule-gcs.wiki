## April 30, 2018
## Targets
1. Clean up Spreadsheet view and GUI
2. Auto landing plan integration
3. Some unit/system tests
4. Project done

Notes:
The LandingSequenceManger is necessary for Kris and Dani to finish off their parts of the project. I (Dani) suggest that Mounir starts working on this while Dani and Kris begin writing the tests in the mean-time. Then, once the LandingSequenceManger is done, Kris and Dani can work on integrating that while Mounir works on the DataStationLink issue. 

## Responsibilities
### Dani:
* Write system test on Drone Companion Computer based on pre-agreed set of data stations to be received from QGC ([Issue](https://github.com/mslos/Drone-Wadi/issues/7))
* Write code to return a pre-agreed set of information to system-test data station deployment. "Assert-True's" will happen at QGC ([Issue](https://github.com/dbcarelli/qgroundcontrol-mission-mule/issues/22))
* Modify Auto-Gen Mission to include the landing sequence and takeoff ([Issue](https://github.com/dbcarelli/qgroundcontrol-mission-mule/issues/21))

### Mounir:
* Create LandingSequenceManager (this is a blocking element)
* Sort out the DataStationLink auto-disconnect thing
* Coordinate with Kris and Dani for a system test that loads a pre-agreed list of data stations to be uploaded to the drone. "Assert-True's" will be done at the Drone ([Issue](https://github.com/mslos/Drone-Wadi/issues/7))
* Coordinate with Dani to write system test for data station deployment based on pre-agreed information ([Issue](https://github.com/dbcarelli/qgroundcontrol-mission-mule/issues/22))

### Kris:
* Coordinate with Mounir and Dani for a system-test that loads a pre-agreed list of data stations to be uploaded to the drone. "Assert-True's" will be done at the Drone ([Issue](https://github.com/mslos/Drone-Wadi/issues/7))
* Create functionality to select pre-designed landing sequences
* Coordinate with Dani to write system test for data station deployment based on pre-agreed information ([Issue](https://github.com/dbcarelli/qgroundcontrol-mission-mule/issues/22))
