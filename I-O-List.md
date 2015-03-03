Link: https://docs.google.com/spreadsheets/d/1jkgKQAAE_Ko8rKuTHCzBaiU6wlLflFRWg_skvPQe-RY/edit?usp=sharing <br>
As of 3/3/2015 morning, I/O List is:
	Name	Description	Control device	Termination Power	Terminations Control	Java Reference Name
Vision (VI-XX)	VI-GO	Gopher-camera			Outer USB Slave Port	
	VI-HK	Hawk-camera			Inner USB Slave Port	
						
Drive System (DS-XX)	DS-LF	CIM Drive left front	Talon SR	Power Distribution	PWM output 0	frontLeft
	DS-LB	CIM Drive left Back	Talon SR	Power Distribution	PWM output 1	backLeft
	DS-RF	CIM Drive right front	Talon SR	Power Distribution	PWM output 2	frontRight
	DS-RB	CIM Drive right Back	Talon SR	Power Distribution	PWM output 3	backRight
	DS-GY	PID Adjustment Gyro	Gyro		Analog In 0	
						
Deck (DE-XX)	DE-SM	Deck Lead screw	Talon SR	Power Distribution	PWM output 5	
	DE-OS	Travel Limit Outer-switch 	Limit Switch		DIO 0	frontLimit
	DE-IS	Travel Limit Inner-switch 	Limit Switch		DIO 1	
	DE-SE	Deck Encoder	Encoder	roboRIO	DIO 9	
						
Lift (LF-XX)	LF-SM	Lift Lead screw	Talon SR	Power Distribution	PWM output 4	tower1
	LF-SE	Lift Encoder	Encoder	roboRIO	DIO 8	
	LF-TL	Top-Limit Switch	Limit Switch	roboRIO	DIO 2	limitTop
	LF-BL	Bottom-Limit Switch	Limit Switch	roboRIO	DIO 3	limitBottom
	LF-EN	Lift Encoder	Encoder	Breakout Board	DIO 1, 2	liftDistanceEncoder
						
Claw (CL-XX)	CL-LC	Left Claw motor	Talon SR	Power Distribution	PWM output 6	
	CL-RC	Right Claw motor	Talon SR	Power Distribution	PWM output 7	
	CL-DI	Detect item	Limit Switch	roboRIO	DIO 4	
	CL-LF	Left Front	Limit Switch	roboRIO	DIO 5	
	CL-RF	Right Front	Limit Switch	roboRIO	DIO 6	
	CL-LB	Left Back			DIO 7	
	CL-RB	Right Back			DIO 8	
						
Tape Dispenser	TD	Tape Dispenser	Talon SR	Power Distribution	PWM output 8	
						
Ultrasonic		Ultrasonic	Ultrasonic	roboRIO	Analog In 1	