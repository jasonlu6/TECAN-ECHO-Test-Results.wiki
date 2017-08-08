# Introduction: 

The CIDARLAB, as coordinated by my principal investigator Douglas Densmore (ECE Professor, Department of Computer Engineering at Boston University), wanted an approach to "automate" robotic scripts (mainly TECAN and ECHO). We have decided to work on a project, which is to use programming technologies to "convert" the TECAN script to ECHO script. 

The TECAN robot by itself is considered an adequate tool for pipetting and DNA assembly, however, there are some considerable disadvantages to only having the TECAN available. As described in my UROP abstract, the TECAN robot consumes more resources and time, thus hampering progress and productivity in the CIDARLAB, since researchers are often spending time waiting for the robot to finish processing experiments rather than immediately comparing the TECAN script results to the script results of ECHO. 

So, to streamline the process, and make the scripts "automated", I have devised an approach in Python, which has the following 3 files. The Python Conversion, with respect to the files, can take either .csv, .gwl as input and respectively have .gwl, .csv as output. CSV files should result in GWL files, and vice versa. 

## Deliverables: 

`tecan_converter.py`: Python file that converts a TECAN script (without reservoir source/destination wells or reagent commands)into a corresponding ECHO file (with the source well, the destination well, the source plate, the destination plate, and the transfer volume). 

`echo_converter.py`: Python file that converts an ECHO script (CSV form) into a corresponding TECAN script, which should mirror the aspirate and dispense commands from the original GWL file, including wash (`W;`), commands. 

`coordinate_convert.py`: Python file that does the coordinate conversion of TECAN (`1-96`) to ECHO (`A1-H12`) and respectively, ECHO coordinates back to TECAN coordinates. 

Mathematical intuition is explained in the code. 

Conversion from TECAN to ECHO example: 
`tecan_to_echo(20)` -> "D3" 

Conversion from ECHO to TECAN example: 
`echo_to_tecan("D3")` -> 20

### View the Python files in detail to see more usage of the conversion scripts, including error handling and try/catch exception statements 

