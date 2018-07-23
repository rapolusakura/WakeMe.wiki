# WakeMe
WakeMe wakes up people on public transport when they are near their destination. 

## Audience
This app is useful for people who use public transport regularly and want to sleep without missing their stop. This app also eliminates the need to set an alarm to wake oneself up before one arrives because it uses location services to calculate exactly when the user is arriving at their destination. 
​
## Experience
A user opens the app and enters where their destination is. The app calculates an approximation of when it will wake the user up and tells the user how many minutes of sleep they can get. The user can also modify the type of alarm (i.e. vibration, loud alarm) 
​
# Technical
## Models
### Alarm struct 
- message
​
## Views
- need to create an ETA 
- page to enter destination 
​
## Controllers
- enterDestinationViewController - simple UI to enter destination 
- viewProgressViewController - view progress and see how much time is left before alarm is sounded and how close the user is to the destination 
​
## Other
- Apple Maps (MapKit) or Google Maps API 
- Cause vibration on phone/create an alarm/reminder
​
# Weekly Milestone
## Week 4 - Usable Build
- Get Apple Maps/Google Maps API to function 
- Create an alert when I am nearby a location 
​
## Week 5 - Finish Features
- create an estimate of how long it will take me to get to the destination 
- display the amount of time user will be able to nap/be distracted 
- get alarm functionality to work and allow phone to vibrate 
​
## Week 6 - Polish 
- make UI look nice 