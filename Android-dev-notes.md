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
* look for previously bound beacon

## connect(address, success, failure)
* connect to a button for mac address
* success - callback on connection
* failure - callback if connection fails

## disconnect(address)
* remove button for mac address

## subscribeToClick(address, success, failure)
* listen to beacon click
* success - gets called every click
* failure - gets called if it fails to subscribe

## subscribeToStatus(address, success, failure)
* listen to beacon connection status
* success - gets called on successful subscribe
* failure - gets called on disconnection

# Notes / Misc TODO / Testing

