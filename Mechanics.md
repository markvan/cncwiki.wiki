## Choose accuracy

### Accuracy levels and accuracy needed

[cnccookbook.com](http://s3.cnccookbook.com/MTLatheCNCAccuracy.htm) discusses accuracy thus

| in | mm | Accuracy level |
| -- | -- | -- |
| 0.02 | 0.508 | Beginnings of “hobby class” machining accuracy |
| 0.01 | 0.254 | Most hobby work is doable except for engines and complex parts |
| 0.005 | 0.127 | Some engine work is now doable and parts are beginning to have a fairly finished appearance |
| 0.001 | 0.0254 | You can build about any model engine or complex tool with the exception of turbines and other very high rpm |
| < 0.001 | < 0.0254 | Now you are into the serious stuff -- seems improbable |

0.01 mm achevable for aluminium, sounds OK from table above, [but check agreement on that which is from geospatialworld.net ](https://www.geospatialworld.net/blogs/5-things-cnc-machined-aluminium/) 

Lets say that we decide we want 

| in | mm | Accuracy level |
| -- | -- | -- |
| **0.005** | **0.127** | **Some engine work is now doable and parts are beginning to have a fairly finished appearance** |

## What ballscrew accuracy grade to choose 

So what accuracy level do we need for our ballscrews? Let's work to these being for x and/or y at 600mm  long.

This [totally fabulous forum post about ballscrews](https://www.cnczone.com/forums/linear-and-rotary-motion/8813-cnc-software.html) that is well worth reading provides the following info on ballscrew accuracy, abstracted into tables with some copied adn quoted words below. All that material is from the forum post.

Ballscrew **lead variations** for different accuracy grades follow. In the forum post this comes with a 'these are worst case' warning, eg worst case over sections of screw, but surely one takes a patchy worst case as being general. 

Ground ballscrews

| Grade | Lead variation per | 300 mm | 12" |
|---|---|---|---|
|C0 | 3um | 0.003 mm | 0.0001"  |
|C3 | 7um | 0.007 mm | 0.00027" |
|C5 | 14um | 0.014 mm | 0.0005" |

"Above C5, we enter the rolled ballscrew range." 

| Grade | Lead variation per | 300 mm | 12" |
|---|---|---|---|
|T7 | 52 um  | 0.052 mm | 0.002"  |
|T10 | 210 | 0.21 mm | 0.008" |

"You can see that T7 isn't bad, but above that it can get ugly, at least for a CNC machine."

So say one wanted to achieve the following **bold** level of accuracy over 600mm then T7 helps. This accuracy and use table comes from a discussion in [cnccookbook.com](http://s3.cnccookbook.com/MTLatheCNCAccuracy.htm).

| in | mm | use |
| -- | -- | -- |
| 0.01 | 0.254 | Most hobby work is doable except for engines and complex parts |
| **0.005** | **0.127** | **Some engine work is now doable and parts are beginning to have a fairly finished appearance** |
| 0.001 | 0.0254 | You can build about any model engine or complex tool with the exception of turbines and other very high rpm |

Of course there is always a compounding effect of z inaccuracy in x and y, inc any sway. 

The [totally fabulous forum post about ballscrews](https://www.cnczone.com/forums/linear-and-rotary-motion/8813-cnc-software.html) advises use of a zero backlash nut on rolled ballscrews like T7. 

**Summary so far: Choose T7 with a no-backlash nut.**

### Steps for the desired accuracy

So we want **0.127 mm** accuracy, but can a stepper motor manage that with a ballscrew? Is this obvioulsy a 'Err, yeah!" question? 

Well, lets check it out: Given a stepper motor has  200 steps per revolution, each step is 1.8 degrees. 

Ignore for the moment microstepping: How many steps are needed in  **0.127 mm** that we want to be able to achieve?

| Lead length | Step distance | *Steps in  0.127 mm* | Distance at 300rpm |
|---|---|---|---|
| 4 mm | 0.02 mm |  _6.35_ | 1.2 m |
| 5 mm  |  0.025 mm | _5.08_ | 1.5 m/sec |

Seems good so far that we have the capability of positioning at the desired location with steps alone, throw in microstepping later when I understand it.


### Step distance and speed of travel

According to [Fab article about ballscrews](https://www.cnczone.com/forums/linear-and-rotary-motion/8813-cnc-software.html) we want 4 or 5 mm lead ball screws (as showm immediately above).  Given those leads, the table below shows step distance, and distance travelled at 300 RPM. If we want to achieve 1 meter travel per second when moving in free air, we need a lead length greater than 3.3mm ( 1000mm/300revolutions = 3.33mm/revolution).

| Lead length | step distance  | speed |
|---|---|---|
| 3.33 mm | 0.0165 mm | 0.999 m |
| 4 mm | 0.02 mm | 1.2 m |
| 5 mm | 0.025  | 1.5 m |

Why choose 300 RPM? Max stepper motor torque for this [2.0 Nm closed look Nema 23](https://www.soprolec.com/shop/en/servomotors/74-hybrid-servomotor-20nm.html)
<img src="http://www.americanmotiontech.com/Upload/TorqueCurve/573S20_EC_1000.jpg"  width="300"  />







### See also
 
* [Common ballscrew terms explained](https://www.linearmotiontips.com/common-ball-screw-terms-explained/)
* [Ballscrew basics](https://www.machinedesign.com/mechanical-motion-systems/article/21835292/ball-screw-speed-basics)
* [useful purported cnccookbook motor sizing advice](https://www.cnccookbook.com/step-and-servo-motor-sizing-software-for-cnc/)
* [Lead screws and ball screws [Hackaday]](https://hackaday.com/2018/11/13/mechanisms-lead-screws-and-ball-screws/)
* [What is backlash and how to measure it [YouTube]](https://www.youtube.com/watch?v=vr8xfpdHiIc&feature=youtu.be)
* [Tips on designing with (miniature) ballscrews](https://www.machinedesign.com/automation-iiot/article/21829166/tips-on-designing-with-miniature-ballscrews)
* [Bearing selector](https://products.emersonbearing.com/viewitems/standard-angular-contact-ball-bearings/light-duty-standard-angular-contact-ball-bearings?)
* .
* [Micrometer to Millimeter Conversion (um to mm)](https://www.conversion-metric.org/length/micrometer-to-millimeter)
* [Micrometer to Inches Conversion (um to in)](https://www.inchcalculator.com/convert/micrometer-to-inch/)
* [Misc ballscrew advice 1](https://www.cnczone.com/forums/diy-cnc-router-table-machines/89628-ballscrew-1610-2m.html)
* [The 6 steps of ball screw selection - plenty formula](https://www.tuli-shop.com/blog/ball-screw-selection.html)
* [What’s the difference between ball screw critical speed and characteristic speed?](https://www.linearmotiontips.com/whats-the-difference-between-ball-screw-critical-speed-and-characteristic-speed/)



