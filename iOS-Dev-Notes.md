## Verified that buttons work
* import framework
* bleStatus
* startScan, stopScan
* bind, listen to button press

## Plugin structure
### Done
* create a central manager
* create a central array of buttons that can be easily identified and accessed by all functions

### TODO
* create a dictionary of callbacks for listening to connection change (like in ble central)

# Plugin functions
## startScan
### Done
* locate buttons and add to central array
* return new buttons to callback
### TODO
* return a dictionary (instead of just address) with name, range, battery etc
* should accept scanTime (and stopScan after elapsed time)

## stopScan

## connect
### Done
* connect to a button for mac address
### TODO
* explore options to set password and name button (which makes it unique to that user)

## disconnect
### Done
* remove button for mac address
### TODO
* why doesn't the connection status update?

## subscribe
### Done
* listen to button press
### TODO
* check connection status before subscribing (connection status always returns 2??)

# Other
* How does it handle disconnections? out of range?
