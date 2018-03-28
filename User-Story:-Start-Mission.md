# User Story: Start Mission
As a **drone operator**,

I want the ability to **upload a mission to the Wadi Drone data mule system**,

So that **all components have access to the required information to autonomously conduct a mission**.

 
## Acceptance Criteria

1. The operator should have a spreadsheet view of all data stations in his/her installment displaying the following read-only information about each unit:

    1. ID

    2. Name

    3. GPS Coordinates

2. The operator should have the ability to select, in the spreadsheet, which data stations will be serviced in the next mission

3. The operator should have the ability to select a landing sequence in the spreadsheet or to create a new one

4. Upon uploading the mission to the drone, the map view should populate showing:

    a. All data stations, distinguishing between the ones that will be serviced

    b. The landing sequence

5. The operator should be able to start the drone’s companion computer navigation and receive confirmation that the new mission was received

6. The operator should have the ability to stop the drone’s companion computers navigation code

## Definition of Done

1. Pass all acceptance criteria

2. Should display a warning when the drone’s mission does not agree with the GCS mission

