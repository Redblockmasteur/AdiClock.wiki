# ⚙️ How to configure your AdiClock

## 📡 WiFi connection
First, you want to edit the following lines of code. Don't panic its really not that complicated
Open the code (the .ino file) and go to line 38.
You should see something like this:

    // Wifi Setup
    const char* ssid = "XXX";
    const char* password = "YYY";


Then replace XXX with the name of the wifi you want to connect to and YYY with the wifi password

## ⛱️/❄️ Daylight saving time configuration
Go to line 60, you should see something like this:

    //Time change rules
    //TimeChangeRule myRule = {abbrev, week, dow, month, hour, offset};
    //myRule name of the rule
    //week : is the week of the month when the rule begins.
    //dow : is the day of the week when the rule begins.
    //hour : is the hour in local time when the rule starts (0-23).
    //offset is the UTC offset in minutes for the time zone being defined.

    //For convenience, the following symbolic names can be used:
    //week: First, Second, Third, Fourth, Last
    //dow: Sun, Mon, Tue, Wed, Thu, Fri, Sat
    //month: Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec
    TimeChangeRule summerTime = {"RHEE", Last, Sun, Mar, 2, 120};
    TimeChangeRule winterTime = {"RHHE", Last, Sun, Oct, 3, 60};


### Example: For the Eastern US time zone, the TimeChangeRules could be defined as follows:

    TimeChangeRule summerTime = {"EDT", Second, Sun, Mar, 2, -240};  //UTC - 4 hours
    TimeChangeRule winterTime = {"EST", First, Sun, Nov, 2, -300};   //UTC - 5 hours

## 🦾 Servo calibration 
Because evry servo is not perfectly aligned from the factory you can adjust the values in the tables in lines 70 to 77.

    int segmentHOff[14] = {400, 205, 205, 200, 395, 400, 405, 405, 200, 200, 210, 405, 400, 410}; //On positions for each HOUR servo
    int segmentHOn[14] = {200, 405, 405, 400, 195, 200, 205, 205, 400, 400, 410, 205, 200, 210}; //Off positions for each HOUR servo

    int segmentCOff[7] = {400, 200, 210, 210, 400, 410, 385}; //On positions for each H servo
    int segmentCOn[7] = {200, 400, 410, 410, 200, 210, 185}; //Off positions for each H servo

    int segmentMOff[14] = {415, 190, 192, 205, 380, 385, 415, 385, 200, 200, 190, 410, 400, 415}; //On positions for each MINUTE servo
    int segmentMOn[14] = {215, 390, 392, 405, 180, 185, 215, 185, 400, 400, 390, 210, 200, 215}; //Off positions for each MINUTE servo

Try to change a value at a time and see the result by + or - 10 and see the result.
You can use this charts to know with value correspond to with servo on the board.
![numbering schematics](https://github.com/Redblockmasteur/AdiClock/blob/main/img/mumbering%20schematics.png)
