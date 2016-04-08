* There is currently no exception handling. Code that does catch exceptions does not have appropriate error handling code.
* Streams and requests are not currently closed.
* Methods meant to initialize objects from saved data are unimplemented.
* Methods meant to set up from saved attributes are unimplemented.  
* No log out function.
* There is a possibility of a race condition if REST API calls and updating methods are used concurrently or close to each other. This only applies to persistent pins.
* Not known if API will distinguish Pi from other services listed on Weaved (device type may not be unique for Pi). 