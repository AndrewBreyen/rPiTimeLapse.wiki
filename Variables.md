You can change some things about how the script works by changing a variable.

|What you want to change|Line Number and link|Notes|
|---|---|---|
|PushBullet API Key (for notifications)|[Line 5](https://github.com/AndrewBreyen/rPiTimeLapse/blob/master/newtlps.sh#L5)|You can find this on [your Pushbullet Settings page](https://www.pushbullet.com/#settings), and clicking "Create Access Token"|
|Time to take picture|[Line 6](https://github.com/AndrewBreyen/rPiTimeLapse/blob/master/newtlps.sh#L6)|This must be entered in Military Time. See ["Time to take picture"](https://github.com/AndrewBreyen/rPiTimeLapse/wiki/Time-to-take-picture) for info about what to put here.|
|Delay between NOT taking a picture|[Line 7](https://github.com/AndrewBreyen/rPiTimeLapse/blob/master/newtlps.sh#L7)|You want less than 60 seconds, but NOT continuously.
|Delay between taking a picture|[Line 8](https://github.com/AndrewBreyen/rPiTimeLapse/blob/master/newtlps.sh#L8)|You want more than 60 seconds. This can be a big number, but not more than 24 hours.
|Loop Count|Line 9|**DON'T CHANGE THIS**, unless you want the loop counter to start somewhere other than 0.