## Getting the files from github

## What the project files do
### auth.py
* This is the settings file you need to edit to personalise your Gardener Bear
### gardenerbear_full.py
* This file contains the main Python code for the Raspberry Pi.
### gardenerbear_moisturesensor.py
* This file will simply provide moisture sensor reads to the console - no-frills to let you make sure the moisture sensor is working
### gardenerbear_startwater.py
* This file will simply start watering the plants - no-frills to let you make sure the pump is working
### gardenerbear_stopwater.py
* This file will simply stop watering the plants - no-frills to let you make sure the pump is working
### gardenerbear_twitter.py
* This file will simply tweet a picture - no-frills to let you make sure twitter is working
### gardenerbear.sh
* This is the cronjob; running it every hour or so will make sure program hangs won't result in your plant dying :)