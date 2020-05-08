Still to do:

## autopatzerui

 - Larger clock
 - Cancel a seek
 - Resign, offer draw, claim draw, claim victory
 - rated games
 - multiple login users
 - show ip address on home screen
 - full-screen (if specified in .env)
 - only send op:play to autopatzerd if there is actually a new move (e.g. when a player resigns, don't send a duplicate op:play for the last move that was played)

## autopatzerd

 - en passant input
 - Serial port doesn't always work at first?
 - rfb: make the king do a victory dance

## Board

 - Limit switches instead of crash-homing
 - Guards around PCB to stop motors from crashing into it
 - Why do the steppers whine at idle?
 - Would a Trinamic silent stepper driver make it run quieter (both at idle and in motion)?
 - Try reversing the polarity on the electromagnet and see what can happen
 - bottom cover so the wires can't get snagged