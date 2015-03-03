_Under the conditions of an autonomous of moving the can then the tote_ <br>

#Pieces Involved<br>
Ultrasonics<br>
Claw<br>
Lift<br>
Axis Camera (through network tables)<br>
DriveTrain (and subclass Gyro (just assume we're always correcting for Gyro)) <br>


#Pieces not Involved<br>
Deck<br>
USBCamera<br>
TapeShooter<br>

#Plan of Attack<br>
##Picking up the Can and Moving it to the Autonomous Zone<br>
**Start: robot facing can, grippers nearly touching it**<br>
**End: Facing yellow tote, lined up perpendicular to it**<br>

1 close gripper, stop when gripper LS touch [Claw]<br>
2 move lift upwards [Lift]<br>
3 move backwards (towards autozone)[DriveTrain]<br>
4 let go of tote/open gripper [Claw]<br>
5 Turn around and line up again [DriveTrain] [Axis Camera]<br>

