![image of UX workflow for the vehicle console](https://github.com/stephenhoward/rideflow-vehicle/blob/master/docs/software_workflow.png?raw=true)

## Lock Screen
When the system first boots, it will begin on the lock screen.  A user will need to authenticate to get into the system.  The plan for authentication generally is to have an NFC badge for quick access.

## Settings
If the authenticated user is a manager, they will have access to the setting screen. This will let them indicate which vehicle this console is assigned to. This screen has a timeout built into it so that if it does not receive any input in a short time, it will go back to the lock screen to keep unauthorized users from changing settings.

## Start a Session
Once authenticated, the driver of the vehicle will confirm which route they are going to drive and hit start.  This screen has a timeout built into it so that if it does not receive any input in a short time, it will go back to the lock screen to keep unauthorized users from interacting with the system.

## Active Session Screen
When the driver has started a session, this screen will display information useful to them during their drive.  This should include ETA to next stop, a dwell timer to help them gauge how long they have been at a stop, and information to help them avoid bunching up with other vehicles ahead or behind them that are driving the same route.

## Pause or End a Session
By reauthenticating themselves on the active session screen, a driver can pause or end their driving session. This will take them back to the lock screen.  The offer to pause or end the session will timeout if they do not interact with it in a short time period to avoid non-authorized access.