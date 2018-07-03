Plugin development environment: https://github.com/seermedical/seer-beacon-tracker

# Plugin structure
* central manager
* central array of buttons that can be easily identified and accessed by all functions

* permissions - don't start scanning straight away. The user needs to grant location access first.

# Plugin functions
## startScan(success, failure)
* locate buttons and add to central array
* return buttons (as a dictionary) to callbacks

### TODO
* should accept scanTime (and stopScan after elapsed time)

## stopScan(success, failure)
* stop currently running scan

## find(address, success, failure)
* look for previously bound beacon address and connect
* success - callback on connection
* failure - callback if connection fails

### TODO
At the moment this works via setting up a new connection listener because the bindVerify callback was unresponsive. It is working as intended but should look into this further.

## connect(address, success, failure)
* connect to a button for mac address
* success - callback on connection
* failure - callback if connection fails

## disconnect(address, success, failure)
* remove button for mac address
* success - called on success (currently only works on android)

## subscribeToClick(address, success, failure)
* listen to beacon click
* success - gets called every click
* failure - gets called if it fails to subscribe

## subscribeToStatus(address, success, failure)
* listen to beacon connection status
* success - gets called on reconnection
* failure - gets called on disconnection

# Notes / Misc TODO / Testing

