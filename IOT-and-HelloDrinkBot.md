# Connecting HelloDrinkBot to the Internet of Things

Sending commands to the HelloDrinkBot API:

Visiting the correct url will send a 'make drink' request to the DrinkBot.  
`Example Request:http://10.0.0.1/ws/drink/12?booze1=120&booze79=120`

In the above URL:
* `http://10.0.0.1/ws/drink/` contains the Pi's local IP address and the start of the API endpoint
* `12?` contains the drink number (found in the bartendro drinks table)
* `booze1=120&booze79=120` tells the Pi which booze to pour and how much (in mL)

## IFTTT and connecting to the Internet






Share you project with us!  Join the HelloDrinkBot Facebook page [to share your projects.](https://www.facebook.com/groups/602734573508700/)
