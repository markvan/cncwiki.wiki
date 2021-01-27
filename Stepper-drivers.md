### [Basic motor control](https://reprap.org/wiki/Motor_control_loop)

Page from the Reprap project (3D printer to print more 3D printers).



### [Useful pages on motor control](https://hackaday.io/project/8116-supercon-talk-a-pragmatic-guide-to-motor-controls/log/26765-scope)

> Motor control is a very broad topic. It touches on traditional electronic design, power design, signals, physical properties, math, embedded systems...I actually can't think of an area it doesn't touch. There are experts in the field who spend their entire life improving the discipline. As a non-expert, I just want to make robots walk. As such, I want to know the "how" and fill in the "why" when it matters or when curiosity strikes. I hope that this talk to be similarly pragmatic and practical. You should take away what you need to make the majority of motorized projects.
>
> I'm grouping the discussion of motor control into 3 buckets:
> 
> -    Motors (well, actuators) and their properties
> -    Systems (power and silicon)
> -    Software (1's and 0's)


### [How to Make a Stepper Motor Driver](https://hackaday.io/project/176000-how-to-make-a-stepper-motor-driver)

> The project describes how to configure GreenPAK for a bipolar stepper motor controller. In this usage case, motor rotation is controlled using current control for each Coil. Motor torque depends on the current going through the motor's coils, and it results in motor rotation with constant torque.

> In this project an example of SLG47105 usage is shown for the bipolar stepper motor. Since current flows across entire coil, bipolar motors have greater torque than in the unipolar motor case.  In brief, the SLG47105 is used as a driver for the stepper motor. The MCU controls the driver. In this design example, the driver has two modes: full step and 1/16 step.  

* [SLG47105 Product pages](https://www.dialog-semiconductor.com/products/slg47105)
* [SLG47105 Data sheet](https://www.dialog-semiconductor.com/sites/default/files/slg47105_ds_2v0.pdf)
* [SLG47105 on Mouser](https://www.mouser.co.uk/new/dialog-semiconductor/dialog-semi-slg47105/) including evaluation boards (scroll down to see)

### Hybrid stepper motor data sheets

* [PrimoPal HBS series](http://www.primopal.com/primopal/files/pdf/Datasheet_Hybrid_Servo_Drives.pdf)
* [HBS57](https://www.damencnc.com/userdata/file/2134_HBS57.pdf)
* [HB60H](http://sahel.rs/media/sah/techdocs/hb860h_manual.pdf), a bit more Chinese stylee data sheet


### [Rudimentary stepper controller ](https://www.youtube.com/watch?v=bDjuvhEt0og)

555 control, source your own PCBs

### Wire thickness

https://embeddedtronicsblog.wordpress.com/2021/01/25/stepper-motor-wire-size/

https://www.rapidtables.com/calc/wire/wire-gauge-chart.html



