# Development
## Verified that buttons work
* import framework
* basic testing for bleStatus, startScan, stopScan, bind, listen to button press

## Create plugin in development environment
* https://github.com/seermedical/seer-beacon-tracker 

## Test plugin in seer-app
* currently the development version of the plugin works in seer-app.
### TODO
* Update and refine functionality (i.e. we need to know distinguish itags from beacons).
* Create a custom scan function that runs bleScan and MTScan (??don't even know if this is possible, maybe we need to alternate the scans) and populates the list with both button types.
* split Device.tsx into two components - ITAG and BEACON based on some property

# Plugin structure
* central manager
* central array of buttons that can be easily identified and accessed by all functions

### TODO
* create a dictionary of callbacks for listening to connection change (like in ble central)

# Plugin functions
## startScan(successCallback)
* locate buttons and add to central array
* return buttons to callback
### TODO
* return a dictionary (instead of just address) with name, range, battery etc
* should accept scanTime (and stopScan after elapsed time)

## stopScan

## connect(address, successCallback)
* connect to a button for mac address
### TODO
* explore options to set password and name button (which makes it unique to that user)

## disconnect(address)
* remove button for mac address
### TODO
* why doesn't the connection status update?

## subscribe(address, onClickCallback)
* listen to button press
### TODO
* check connection status before subscribing (connection status always returns 2??)
* make the name more informative i.e. subscribeToClick?

# Other
* How does it handle disconnections? out of range?
