## Usage of TECAN / ECHO Converter (via command line): 

## The reason to use the command line is to show how to convert two scripts of INPUT and OUTPUT from the system.

## TECAN TO ECHO CONVERSION: 

To convert from Tecan to Echo, use the following command in Terminal / Command Line: 

`user$ python tecan_converter.py <input file> <output file>`

Example usage: (for completion): 

`python tecan_converter.py Assembly_11_Tecan.gwl Assembly_check7_Echo.csv`

## Error Information:  

If the input file nor output file (or even both) are not specified, then the conversion script will throw an error to the user: 

`Usage: python tecan_converter.py <input file> <output file>`
## ECHO TO TECAN CONVERSION: 

To convert from Echo to Tecan, use the following command in Terminal / Command Line: 

`user$ python echo_converter.py <input file> <output file>`

Example usage (for completion): 

`python echo_converter.py Assembly_check7_Echo.csv Assembly_test_Tecan.gwl`

## Error Information:  

If the input file nor output file (or even both) are not specified, then the conversion script will throw an error to the user: 

`Usage: python echo_converter.py <input file> <output file>`

See the CIDAR documentation for explicit usage of TECAN / ECHO robotic automation scripts. 
