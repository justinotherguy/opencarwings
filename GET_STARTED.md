# Getting Started with OpenCARWINGS

## How does it all work?

Communication with the Nissan LEAF is initiated by sending an SMS message to the TCU inside the car. This SMS message needs to have a special content: "NISSAN_EVIT_TELEMATICS_CENTER" - that's it.

After receiving this SMS message (in fact - from any sender) the TCU starts communication with the preset web address. As Nissan has taken their servers out of service in 2024, this service needs to be provided by some other server.


## What components are involved?

### TCU

The Nissan LEAF has its built-in device to access the mobile phone network. Most cars should have a 2G modem, some have 3G. As long as you are in a region that still runs the network your LEAF's TCU has, you're good.


### SIM card

The SIM card is being used to allow the TCU to receive the "wake up" SMS message. The TCU will then use the data network to acccess the web service.

So, in fact any SIM card will do that a) allows reception of SMS messages and b) allows access to the web server via public internet.

Speaking of cost: the hologram SIM card allows you to send an SMS message without actually sending one (and therefore: causing cost on the sender side) but by providing an API that can be used to send an SMS message free of charge. The amount of data traffic should be somewhere below 100 MB per month.
TODO: add a link to the hologram SIM and the exact product
TODO: add description of the other SIM options


### web server

There are two options available: you can use the public server running at opencarwings.viaaq.eu or you can setup your own.


## So - what are the steps to get me going?

### Get a SIM and replace the one in the TCU
TODO: provide a link to the manual/video

### Allow the TCU to go online using that SIM
TODO: what are the requirements? APN data (name, depending on the provider user and password?)
TODO: add a link to the manual/video to the android app and the OBD/BT dongle

### Change the web server address to the one you want to use

### Register with that service
TODO: add a link to the manual/video for retrieving the data that is needed for the registration like VIN, ...)
(...including a hint, that authentication with the CARWINGS settings in the head unit won't work for most cars so should be left empty)


## How can I test the steps?


## List of known errors/issues


