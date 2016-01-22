## Note
* Changing config values can cause issues if done incorrectly, if you experience any errors while doing so, change them back to the defaults shown here.

## Location
* The config file should be located in the ```/plugins/Bankraft/``` folder.

## Version
* First step, be sure that the version in the config file matches the version on the jar file.

## GUI Name
* Change this how you like, the default is ```'&2Bank'```
* This will change the name displayed in the GUI when ```/bank``` is used.

## Max Acc
* Change this how you like, but stay below 81.  Default: ```4```
* This will change the maximum number of bank accounts users are allowed to have.

## GUI Items
### Account Item
* The item displayed in the ```/bank``` screen.  Default: ```CHEST```

### Balance Item
* The item displayed in the accounts screen to show amounts of money.
* Default: ```GOLD_INGOT```

### Deposit Item
* The item displayed in the accounts screen that is clicked for depositing or withdrawing.
* Default: ```EMERALD```

### DepWith Item
* The item displayed in the deposit/withdraw screen
* Default: ```DIAMOND```

### Back Item
* The item displayed in the accounts screen, is clicked to return to the list screen
* Default: ```BARRIER```

### BackAccount Item
* The item displayed in the deposit/withdraw screen, is clicked to return to account page.
* Default: ```ARROW```

### No Item
* Item displayed when there are no bank accounts.
* Default: ```SIGN```

##Interest
###Time Between
* Time in seconds between each interest adding.
* Default: ```120```

###Inter Amount
* ```Percent / 100 + 1```.  Ex: ```1.10 = 10%```, ```1.005 = 0.05%```
* Default: ```0.05%```

###Require Online
* Whether or not player must be online to receive interest.
* Default: ```true```