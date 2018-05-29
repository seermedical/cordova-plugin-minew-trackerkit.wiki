## Stage 1: Verified that buttons work
* import framework
* bleStatus
* startScan, stopScan
* bind, listen to button press

# TODO

## Stage 2: Plugin structure
* create a button class
* create a central array of buttons that can be easily identified and accessed by all functions

## Stage 3: Add functions
### startScan
* locate buttons and add to central array
* return new buttons to callback
* should include distance (so can connect to closest)
* should accept scanTime (and stopScan after elapsed time)

### stopScan
*  return boolean to callback

### connect
* connect to a button
* INPUT: mac address
* explore options to set password and name button (which makes it unique to that user)

### disconnect
* remove button
* INPUT: mac address

### subscribe
* listen to button press
* 

## Stage 4: Debug
* How does it handle disconnections? out of range?