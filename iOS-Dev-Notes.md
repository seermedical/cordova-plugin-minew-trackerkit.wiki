Plugin development environment: https://github.com/seermedical/seer-beacon-tracker

# Plugin structure
* central manager
* central array of buttons that can be easily identified and accessed by all functions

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

### TODO
This doesn't seem to work at the moment. I can find the tracker and add it to the list but if I try to connect to the tracker it says 'the given tracker doesn't have a peripheral.'

## connect(address, success, failure)
* connect to a button for mac address
* success - callback on connection
* failure - callback if connection fails

## disconnect(address)
* remove button for mac address
### TODO
This does not seem to be working at the moment

## subscribeToClick(address, success, failure)
* listen to beacon click
* success - gets called every click
* failure - gets called if it fails to subscribe

## subscribeToStatus(address, success, failure)
* listen to beacon connection status
* success - gets called on successful subscribe
* failure - gets called on disconnection

# Notes / Misc TODO / Testing
* If the beacon binds to a phone with a specific password the beacon is encrypted and can only be used by that password. The beacon needs to unbind before it can be used again. Explore options to set password and name button (which makes it unique to that user)

* Beacon reconnects automatically including on background. Need to test how robust this is.

* Need to work out unbinding / restore factory settings

* Disconnection kills cordova callbacks for subscribeToStatus. It doesn't kill the callback for subscribeToClick though. We need to set up a dictionary of connection callbacks so we can persist them when the beacon comes back online. I think that is how they do it it ble-central.

* [OPTIONAL] working with multiple bound beacons 
