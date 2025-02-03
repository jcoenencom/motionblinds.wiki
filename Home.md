Welcome to the motionblinds wiki!


# First [install the dependencies, motiongw and motionblinds module](https://github.com/jcoenencom/motiongw/wiki)


The module provides a class for motionblinds devices (Stores/blinds ...)

The module creates an fhempy device with preset attributes

The state of the device is one of

1. ### **up **blind is fully up (Opened = position 0), command can only be down
2. ### **down **blind is fully down (Closed position is 100), command can only be up
3. ### **Stopped_Opening **the blind motion has been stopped while opening its next move is down
4. ### **Stopped_Closing **the blind motion has been stopped while closing its next move is up
5. ### **Opening **the blind is opening next command is stop
6. ### **Closing **the blind is closing next command is stop

The current motion is stored in the reading direction, which is updated either when the blind finishes moving or a stop is issued

The icon is set according to the state, the attribute DevStateIcon being

`up:fts_garage_door_down:down down:fts_garage_door_up:up Stopped_Opening:fts_shutter_down:down Stopped_Closing:fts_shutter_up:up Opening:rc_GREEN:Stop Closing:rc_GREEN:Stop`

## Technically:

Each time a request is sent to the gateway for the blind, the gateway sends back a UDP packet, which is received by a listening method in the device, a call back routine is then called for to action the packet.

As this callback is not awaited, it needs to call a coroutine within the main event loop to be able to await the fhem readings update.

As the blind can be operated manually or by the app on a smartphone, these updates also cause a UDP packet to be generated and fhem will update the readings accordingly.

 