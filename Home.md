# Adding P1 and P2 as icons
In play_game(), set the two cycle icons where I'm currently doing a 1x1 rectangle.

Need more advanced collision check...do a new function that takes new player "corner", direction, and checks to see whether the cycle will collide with the collision matrix.  Example:  if you are going up, you need to check the top three middle pixels in the 5x5.

When moving the cycle, need to first erase the current cycle, then draw the new one.  I think draw and erase can stay in play_game()...just have a 5x5 all black cycle for the erase.

New direction:  erase current cycle, put new cycle rotated for direction.  

Icons:  I'm gonna start with a 1x5 body with two 1x2 wheels on either side.  Later, try erasing the top and bottom mid pixel.  That means for the "barrier", it needs to spit out the middle of the side opposite our direction.

