# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%20Classes.jpg)

*This was completed in Visual Studio which cannot display the relationships and therefore gets less marks (2) than the same diagram completed in Visual Paradigm.*
## Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/BNU-Comp-Mauro/ConsoleApps15/blob/master/ConsoleAppProject/Images/app01console1.png)
![Screen Shot](https://github.com/BNU-Comp-Mauro/ConsoleApps15/blob/master/ConsoleAppProject/Images/app01console2.png)
![Screen Shot](https://github.com/BNU-Comp-Mauro/ConsoleApps15/blob/master/ConsoleAppProject/Images/app01console3.png)
## Unit Testing (24 Marks)
![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | ok |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1 | ok |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2 | ok |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.344 | not rounded down |
| 06 | Miles to Metres | miles = 2.0 | 3218.69 | 3218.688 | not rounded up |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 0.999997514515231 | not rounded up |
| 08 | Meters to Miles | metres = 3218.69 | 2.0 | 2.0000012427423846 | not rounded down |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.2808399 | not rounded up |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.5616798 | not rounded up |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0000000304799999 | not rounded down |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0000000609599997 | not rounded down |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message |  | |
| 02 | Invalid unit | choice = 55 | Error Message | Error Message | ok |
| 03 | Invalid number | choice = "miles" | Error Message |  | |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Error message for invalid number.
2. Error message for invalid distance.
3. Web front UI.
4. Additional units like yards and leagues.
5. Memory function to store previously output results.