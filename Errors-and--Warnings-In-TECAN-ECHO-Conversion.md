# Common Errors / Warnings on TECAN ECHO Conversion 

**Murphy's Law: What can go wrong, will go wrong. **

The Conversion works perfectly, but errors can still occur with faulty input and/or output files. 

Trying to capture EVERY SINGLE error from the TECAN robot or the ECHO robot is an exercise in futility. 

To simplify my task and your "debugging / troubleshooting" workload, I have managed to reduce the total amount of potential errors to just a mere 6 total categories (3 for TECAN and 3 for ECHO). 

In addition, 2 very simple warnings to email the user the error (Gmail by default, by Boston University Server, does not allow spam messaging).

TECAN conversion: 

### Category 1: Input Output Errors 

| Error  | Meaning |
| ------------- | ------------- |
| `<filename>` does not exist! | The input file `<filename>` is not found in the Desktop  |
| Cannot create file `<outfile>`  | TECAN ECHO conversion cannot create the `<outfile>`. | 

## Note: Best solution:
something is wrong with either the naming of the input file or something is wrong with where in Desktop/directory 

### Category 2: Plate + Well Errors 

| Error | Meaning |
| ------------- | ------------- |
|Source Plate Error | Source plate is missing/incorrect from the TECAN gwl file | 
|Source Well Error | Source well is missing /incorrect from the TECAN gwl file |
|Destination Plate Error | Destination plate is missing/incorrect from the TECAN gwl file | 
|Destination Well Error | Destination well is missing/incorrect from the TECAN gwl file | 

### Category 3: Volume Error (transfer volume)
| Error | Meaning |
| ------------- | ------------- |
| Volume Type Error | The transfer volume from TECAN gwl file is not in proper floating decimal form (example: `4.0`) |
| Volume Value Error | The transfer volume is either 0.0 or negative | 

### Category 3b: Lack of Reservoir volume 
| Error | Meaning |
| ------------- | ------------- |
| Lack of Reservoir Liquid Warning | There is not enough water in the reservoir trough | 
| Invalid Reservoir Volume Liquid Warning | The value entered for Reservoir Trough Volume is invalid (also needs to be in floating decimal form (example: `500.0`) | 

ECHO conversion: 

### Category 4: ECHO Liquid Detection Errors (Transfer Volume)
### Note: first error is a type error, second is a value error 

| Error | Meaning |
| ------------- | ------------- |
| Liquid Detection Error | The transfer volume is not an integer (from ECHO CSV file) | 
| Liquid Detection Error | The transfer volume is either negative (below 0.0) or greater than allocated transfer volume (default from CIDAR is 100.0 uL) |

### Category 5: Well Error (we assume the user will not forget the plate name) 

| Error | Meaning |
| ------------- | ------------- |
| Source Well Error | Source well is missing/incorrect from the ECHO CSV file | 
| Destination Well Error | Destination well is missing/incorrect from the ECHO CSV file | 

### Category 6: User usage error
| Error | Meaning | 
| ------------- | ------------- |
| `Usage: ./echo_converter.py <input file> <output file>` | The user is missing either an input file (CSV / GWL) or output file (GWL / CSV) or potentially even both | 

### Warning 1: The subject is not defined for sending TECAN / ECHO robot error 

### Warning 2: The recipient is not defined for sending TECAN / ECHO robot error 

The errors will be explained in detail in the Youtube video. 

Consult Jason Lu (jasonlu6@bu.edu) or put a comment in the "Issues" tab in the repository if any other error(s) should occur and is not documented in the tables above. 


 





