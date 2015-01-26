# User Configuration Guide

1. Install based on the requirements in the [README](../)
2. Copy or link the script so NZBGet shows it as available
3. Configure with your API Key, Pause Ratio, and Quota
4. Setup NZBGet to run a timed task to check and pause if over quota, and a catch-all job to unpause 

## Configuration Screenshots

### Main Settings
![](http://i.imgur.com/z6e4baI.png?1)
User settings added (API Key, Quota, Stop Ratio)

### Timed Script - Pause on over-threshold
![](http://i.imgur.com/INUCG9v.png?1)
Run Script when our 'unlimited' download period ends (8am for Teksavvy Customers)

### Unpause when metering not in effect (ISP)
![](http://i.imgur.com/SojXm8V.png?1)
Run the generic NZBGet 'unpause' script at 2am, when traffic  metering is off (until 8am again)



.