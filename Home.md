Still to do:

## autopatzerui

 - In-progress games auto-refresh
 - Larger clock
 - Cancel a seek
 - Resign, offer draw, claim draw, claim victory
 - multiple login users
 - show ip address on home screen: `ip route get 1 | head -n1 | sed 's/.* src //' | sed 's/ .*//'`
 - full-screen (if specified in .env)
 - only send op:play to autopatzerd if there is actually a new move (e.g. when a player resigns, or offers a draw, or if lichess is crazy, don't send a duplicate op:play for the last move that was played); probably we want to compared the new move history with the old one and only send new moves; we don't need to handle the case where history gets rewritten so can just count the length to compare them
 - show gained/lost squares on home screen
 - detect game end, show state ("Black resigned, white is victorious" etc.) with button to go back to home screen to start another game
 - keep cursor hidden instead of only at start
 - A way to gracefully shutdown the pi

## autopatzerd

 - en passant input
 - Serial port doesn't always work at first?
 - rfb: make the king do a victory dance

## Board

 - Limit switches instead of crash-homing
 - Why do the steppers whine at idle?
 - Would a Trinamic silent stepper driver make it run quieter (both at idle and in motion)?
 - Try reversing the polarity on the electromagnet and see what can happen
 - bottom cover so the wires can't get snagged
 - Fix floppy pulley bracket
 - Wiggle motors to make a noise to alert the user that the game has started/ended/etc. ?