# Basic Operations

## Common Options


### Path Profile
A profile follows the boundaries of solid or a feature on a solid (eg a hole).  The cutter moves to depth and then follows the edge at the radius of the cutter.  

If the material cannot be cut in a single pass, a 'step-down' value indicates how far down the cutter descends on each pass until the final depth is reached.

![](http://i.imgur.com/8FEcaCE.png)

A vertical feed rate indicates how fast the cutter plunges into the material

A horizontal feed rate indicates how fast the cutter moves forward.

The speed that the cutter spins at is called 'spindle speed'.  The spindle can turn in either a forward or reverse direction.  This can be represented as either two properties (speed and direction) or as a single float ranging from -n to +n.

The direction that the cutter travels interacts with the direction it rotates.  This is referred to as "climb" vs "conventional/standard" milling.  The user should specify which method they prefer and the dirction of travel should be inferred.
![](http://www.cnccookbook.com/img/MillStuff/ClimbMilling.jpg)

Finishing Pass.  Often a user will prefer to have numerous step-downs to rough-cut the profile and leave a small amount of material behind. A finishing pass is then done at full depth to remove the remaining material and produce a better surface finish.  The user should be able to indicate that a finishing pass is desired and the amount of extra material to leave behind on the non-finishing passes.
 

### Path Pocket

Unlike a profile, a pocket uses the boundaries of a part feature to indicate the area to be cleared.
  
Just like a profile, the user will expect to set certain option to control details of the operation:
* The cutter may need to 'step down' a small amount on each pass until reaching the final depth.
* spindle speed & direction
* vertical and horizontal feed rates
* climb/conventional milling mode.

Specific to pocketing:
An area can be cleared in many different ways.  The specific patterns and required properties is an area where extensive future development can be expected. 
![](http://i.imgur.com/YLB2Tda.png)
![](http://i.imgur.com/T6bwPLi.png)
![](http://i.imgur.com/Tie0YBa.png)

Unless the pocket is being cleared in very soft material, the user will not want 100% of the cutter to be clearing material.  Like 'step-down' the user will want to specify 'Step-over'.  The can be expressed as either an absolute value or as a percentage of the cutter diameter.



### Drilling

Drilling is a relatively simple operation but has some options the user will expect to set.

Like other operations, the user will want expect to set: 
* The safe-height for traveling between drilling location.
* The spindle speed and direction.
* The vertical feed rate.
* The tool to use.

Specific to drilling, the user will want to indicate:
* The start depth of the drilling feed move.
* The final depth of the drilling operation.
* The 'peck depth'  This is similar to a step-down.  It is the distance to feed the drill before retracting to clear chips from the hole.
* The retract height.
* The dwell time.  This is the time to dwell at the end of each feed cycle before retracting.
* A boolean value to indicate whether coolant should be turned on.
* A boolean value to indicate whether to retract at feed speed or rapid speed.


## Future enhancement ideas.

### Project properties

If a part has material data associated with it, it should be possible to pre-populate a machining operation with reasonable feed/speed data. No single algorithm will generate correct values in all cases, but reasonable defaults are better than nothing and also better than re-using the last values entered by the user. [Issue #8](../issues/8)

### Array of parts

User describes the geometry and work operations for a single part but wants to cut multiple copies from the same piece of stock.  The system can help the user by selecting the number of copies in X and Y direction. [Issue #22](../issues/22)

### Automatic nesting

When cutting multiple parts or multiple copies of the same part, the system should help the user by nesting parts for optimum use of raw material.

**Note** This is really a hard and complex matter, and I don't think we can solve it without finding a library able to calculate such nesting.

### Interface and interaction with machine control software

Actual control of the CNC machine is and always will be out of scope.  Some interaction with the control software is, however, possible with existing interfaces if applications are on the same machine or network accessible.  A button in the GUI that opens LinuxCNC and passes the generated gcode is one example.  Automatic synchronization of tool table data is another.

**Note** This might be trickier and in any case can probably only be done by someone who has access to such a controller...