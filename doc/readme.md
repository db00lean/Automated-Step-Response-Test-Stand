# Automated Step Response Test Stand Software Documentation
David Boullie – 2019
MKS Instruments®

## Computer VIs

### Add_Subtract for Min_Max

![add_subtract_for_min_max-fp](img/add_subtract_for_min_max-fp.png)
![add_subtract_for_min_max-bd](img/add_subtract_for_min_max-bd.png)

This VI is used for giving a buffer to a max and min value from the "Array Min and Max" VI. This VI is mainly used when graphing the output of the units with the "Graph Data" VI. It comes in handy when setting the x and y min and max for the xy graph.

### ASRT Main

![asrt_main-fp1](img/asrt_main-fp1.png)

![asrt_main-fp2](img/asrt_main-fp2.png)

![asrt_main-bd1](img/asrt_main-bd1.png)

![asrt_main-bd2](img/asrt_main-bd2.png)

This case resets all the variables as well as GUI controls.

![asrt_main-bd3](img/asrt_main-bd3.png)

This case is where the GUI rests inbetween tests. This is also where any of the buttons, text fields, and enums are managed.
When the go button is pressed, the test settings, unit information, and other variables and values are reset. The test also begins. 

![asrt_main-bd4](img/asrt_main-bd4.png)

When any of the Unit info is changed, this structure checks whether the information entered is valid which either enabled or disabled the go button and whether UUT 2’s information is grayed out.

![asrt_main-bd5](img/asrt_main-bd5.png)

When the settings button is pressed, it launches the Settings Panel VI.

![asrt_main-bd6](img/asrt_main-bd6.png)

When the graphs button is pressed, the make graph case is run.

![asrt_main-bd7](img/asrt_main-bd7.png)

When the exit button is pressed, the program stops.

![asrt_main-bd8](img/asrt_main-bd8.png)

This case is where the device profiles located in the Device Profiles folder are appended to the RIO's EtherCAT device profiles.

![asrt_main-bd9](img/asrt_main-bd9.png)

This case runs the "Test Initializer" VI to find the tank pressure, scan period, pulse width, test time, and digital type. The Test variable is set to true, which begins the test protocol on the RIO manager.

![asrt_main-bd10](img/asrt_main-bd10.png)

This case is where the Test shared variable is checked to decide whether the test completed.

![asrt_main-bd11](img/asrt_main-bd11.png)

This case is where the data is checked and where the test decides to restart or finish.

![asrt_main-bd12](img/asrt_main-bd12.png)

![asrt_main-bd13](img/asrt_main-bd13.png)

This case runs when the tests are complete and is where the folders are created. Depending on whether there are two units or not, the folders are either made in the "Single" or "Comparison" Folders in the "C:\Tests" directory. The unit's folders are then based off the serial number(s) of the unit(s).

![asrt_main-bd14](img/asrt_main-bd14.png)

This case is where the files are made. The "Test File Maker" VI is ran, and once done, the test file is added to the unit(s)' folder. The graphs button becomes enabled and the user is told that the tests are complete and that the graphs are ready.

![asrt_main-bd15](img/asrt_main-bd15.png)

This case is where the Graphing VI is ran.

![asrt_main-bd16](img/asrt_main-bd16.png)

This case is where the program stops the current test.

![asrt_main-bd17](img/asrt_main-bd17.png)

![asrt_main-bd18](img/asrt_main-bd18.png)

This loop is used to update the GUI's monitoring map with the active pressure readings and valve states.

If the test is running, the case structure prevents the VI from overriding the valves, thus interrupting the test. To prevent this, the buttons become read only and are disabled. If the test isn't running, the buttons become enabled and can control the valves individually.
This loop also controls the background color of the warning message on the stand control tab. This is so the message appears to be flashing when the test stand is controllable.

![asrt_main-bd19](img/asrt_main-bd19.png)

This loop is used to control the two tabs of the front panel GUI.

### Data Analyzer

![data_analyzer-fp](img/data_analyzer-fp.png)

![data_analyzer-bd](img/data_analyzer-bd.png)

This VI is responsible for making the test calculations and determining if the test was successful in reaching the reach point. Depending on the number of units, and if the units are analog only, the scanned data from the Data Array is parsed. Then, the scanned data of each unit runs through a for loop, where noise and response time are calculated, and where the VI checks whether the test was successful. Then, the latency is calculated, and bundled with the other test calculations.

### Frequency to Scan Period

![frequency_to_scan_period-fp](img/frequency_to_scan_period-fp.png)

![frequency_to_scan_period-bd](img/frequency_to_scan_period-bd.png)

This VI is used to calculate the scan period in microseconds of the scan engine based on the inputted Scan frequency in Hz. It takes the reciprocal of the frequency and multiplies it by a million.

### Graph Data

### Graph Type Changer

### Import Device Profiles

### Initial Tank Pressure Calculator

### Ion Gauge Conversion

### Latency Calculator

### Max Value Checker

### Noise Calculator

### Response Time Calculator

### Round to Precision

### Resting Output Displayer

### Resting Output Finder

### Settings Panel



### Tank Adjustment Pressure Calculator

![tank_pressure_adjustment_calculator-fp](img/tank_pressure_adjustment_calculator-fp.png)

![tank_pressure_adjustment_calculator-bd](img/tank_pressure_adjustment_calculator-bd.png)

This VI is used to calculate the optimal tank pressure change based on the unit range.
The formula used is:
(log(x) + 2) / 2 = Adjustment pressure

### Test File Formatter

![test_file_formatter-fp](img/test_file_formatter-fp.png)

![test_file_formatter-bd1](img/test_file_formatter-bd1.png)

![test_file_formatter-bd2](img/test_file_formatter-bd2.png)

This VI is responsible for formatting the test data so that it can be properly appended to the test file. The way it is formatted depends on the type of test; Set Pressure, and both Variable Pressure tests are the same, and the Finder type tests are the same as well. This was made because the data that is being appended to the file varies based on the type of test. For the Pressure Tests, the file data includes the calculations plus the readings from the units and trigger and feedback. For the Finder Tests, the data just includes the test settings along with the resting response of the unit.

### Test File Maker

![test_file_maker-fp](img/test_file_maker-fp.png)

![test_file_maker-bd](img/test_file_maker-bd.png)

This VI is responsible for creating the test file. An Excel report is created, along with the file name of which is the time when the file is being made. A for loop is ran once for each test, creating a new worksheet and appending the data. The data is formatted in the Test File Formatter VI, which runs differently depending on the type of test. Once the report is complete, it is saved to the file and then deleted.
It is important to note that this version of Excel autogenerates 3 worksheets when opened. If the number of tests is less than 3, there will be one or two empty sheets titled "Sheet 2" and/or "Sheet 3." If the number of tests is 3 or greater, the sheets will be renamed and the proper file data will be appended to them. There is no current way to programmatically delete the extra worksheets without making the LabVIEW code specific to this machine only.


### Test File Worksheet Namer

![test_file_worksheet_namer-fp](img/test_file_worksheet_namer-fp.png)

![test_file_worksheet_namer-bd](img/test_file_worksheet_namer-bd.png)

This VI is responsible for naming each worksheet in the Test File. It takes the iteration of the for loop, and creates a unique name for the worksheet including the name of the test. This VI was created because you cannot create two worksheets with the same name, and keeping track of how many different types of individual tests were run would be too complicated considering this much easier solution.

### Test Initializer



### Test Profile Chooser



### Test Result Handler



### Valve Response Finder

![value_response_finder-fp](img/value_response_finder-fp.png)

![value_response_finder-bd](img/value_response_finder-bd.png)

This VI is responsible for finding the time at which the high-speed valve triggered. The trigger time is used to calculate the latency of the scanned data. The trigger time is found by taking parsed Trigger and Feedback arrays, subtracting half of the maximum value in either of them, and finding the index of the smallest value (the index of the value closest to 50% of the max). Then, the index is used to find the time in the Time Array at which to measure the latency from.
The Trigger and Feedback arrays are parsed to get the rise of voltage of the signal sent to/received from, rather than the fall. Because both signals are not clean square waves, the time at which the latency should be measured from should be before the index of the maximum value of each array, rather than afterward. Thus, each array is parsed accordingly.

## RIO VIs

### 100 PSI/500 Torr PC Controller



### Discover EtherCAT Devices

![discover_ethercat_devices-fp](img/discover_ethercat_devices-fp.png)

![discover_ethercat_devices-bd](img/discover_ethercat_devices-bd.png)

This VI is used to detect EtherCAT devices that are connected to the CompactRIO. It does so by first resetting the scan engine and refreshing the modules. Then, it searches the RIO for connected devices. If any of those connected devices are EtherCAT Controllers, it will search the EtherCAT Controllers for EtherCAT Responders. If Responders are found, then the VI will export the array of connected Responders.

### I-O Controller

![io_controller-fp](img/io_controller-fp.png)

![io_controller-bd](img/io_controller-bd.png)

This VI is responsible for reading and writing all the shared variables to the analog and digital I/Os. This VI is meant to run as fast as possible and is only stopped when the main program does.

### Pressure Converter

![pressure_converter-fp](img/pressure_converter-fp.png)

![pressure_converter-bd](img/pressure_converter-bd.png)

Converts pressure from Torr to PSI, or vice versa.

### RIO Manager



### Scan

![scan-fp](img/scan-fp.png)

![scan-bd](img/scan-bd.png)

This VI is responsible for running the scan of the analog and digital inputs and outputting the data. After refreshing the scan engine, the timed loop where the inputs are getting scanned at the 2 less than the scan period entered. Concurrently, after waiting 30% of the inputted scan time, the flat sequence structure records two time-stamps on either side of the VI that actuates the step valve for the inputted pulse width. When the scan is complete, the actual pulse width is found by the subtraction of those two time-stamps. The scanned data is properly formatted and outputted, as well as the actual period of the scan.

### Step Valve Control

![step_valve_control-fp](img/step_valve_control-fp.png)

![step_valve_control-bd](img/step_valve_control-bd.png)

This VI is responsible for actuating the Step Valve for the duty cycle inputted.

### Tank Manager

![tank_manager-fp](img/tank_manager-fp.png)

![tank_manager-bd](img/tank_manager-bd.png)

This VI is responsible for deciding the PC to use depending on the inputted tank pressure. If the input is less than 2 PSI, the VI will first vent the tank to atmosphere, to make sure the 500 Torr PC does not experience a pressure above its limitations (roughly 45 PSIA). Then, it will run the 500T PC controller VI. If the input is above 2 PSI, then the 100PSI PC controller VI will run.

### Valve Changer

![valve_changer-fp](img/valve_changer-fp.png)

![valve_changer-bd](img/valve_changer-bd.png)

### Variable Selector

![variable_selector-fp](img/variable_selector-fp.png)

![variable_selector-bd](img/variable_selector-bd.png)

This VI is used to get the digital variables needed to complete the digital scan of the connected units. As of now, other EtherCAT units can be connected to the RIO. After discovering the EtherCAT devices using the VI, the variables of the outputted Responders are found. The pressure reading PDO variable for all EtherCAT units is the second variable in the found variable array, so it is indexed and added to an array. If the variable array is empty, the VI makes sure it outputs a proper empty array.

## Variables

![variables](img/variables.png)