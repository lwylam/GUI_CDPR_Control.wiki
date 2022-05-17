## model.json Example
A typical _model.json_ follows the structure below:

```
{
    "ModelName": "CNC Cable Robot",
    "tekMotorNum": 8,
    "home": [2.8, 1.8, 0.8, 0, 0, 0],
    "limit": [-0.01, 5.9, -0.01, 3.92, -0.05, 2.1],
    "targetTorque": -2.5,
    "toMotorCmdScale": 814873.3086,
    "pulleyRadius": 0.045,
    "pulleyZdir": [ 1, 1, 1, 1, -1, -1, -1, -1],
    "frameAttachments":[
        [0.000, 0.000, 2.126],
        [0.000, 3.900, 2.126],
        [5.830, 3.900, 2.126],
        [5.830, 0.000, 2.126],
        [0.000, 0.000, -0.056],
        [0.000, 3.900, -0.056],
        [5.830, 3.900, -0.056],
        [5.830, 0.000, -0.056]
    ],
    "endEffectorAttachments":[
        [-0.194, -0.200, 0.222],
        [-0.196, 0.197, 0.223],
        [0.197, 0.197, 0.220],
        [0.197, -0.197, 0.221],
        [-0.190, -0.220, -0.190],
        [-0.190, 0.220, -0.190],
        [0.190, 0.220, -0.190],
        [0.190, -0.220, -0.190]
    ]
}
```

## Element Explanation
`"ModelName"` is a name given for easy identification. This does not affect the actual operation of the cable robot, so please feel free to name it to your convenience.

`"tekMotorNum"` is usually the number of Teknic motors that are connected in the cable robot. However, if it is desired that a lesser number of motors is used in the system, ie. for a 3-cable suspended robot instead of all 8 motors, then please define the number as 3, and the programme will only command the first 3 motors to move for the rest of the robot operation.

`"home"` is the robot position that is used for homing. Usually a pose closer to the center of the workspace would be ideal, where the overall cable tensions are similar. The 6 array elements are x, y, z positions in meter, x, y, z rotations in radian respectively.

![Home Position](https://github.com/lwylam/GUI_CDPR_Control/blob/main/images/EE_coordinates.jpeg)

`"limit"` is a roughly defined boundary to prevent out-of-workspace motions in manual mode. The 6 array elements are x lower and upper bound, y lower and upper bound, and z lower and upper bound.

`"targetTorque"` is a percentage of full torque of the motor, used for tightening the cables in the initialization section. Note that -ve is the direction for retrieving cables.

`"toMotorCmdScale"` is the scaling for cable length in meters to motor internal count. For example, 6400 encoder count per revolution, 40 times gearbox, 50mm spool radius gives 6400\*40/(2\*pi\*0.05), which is 814873.3086 . If needed, empirical results can be used in this scaling.

`"pulleyRadius"` is the radius in meter of the pulley from the center to where the cable runs. This is the pulley from which the cable comes out of the frame to the end effector.

Assuming the pulleys run in the z direction, `"pulleyZdir"` indicates the side of pulley that the cables pass through. 1 is for cable going over the pulley, -1 is for going under pulley.

`"frameAttachments"` is the list of xyz coordinates where the cables come out from the frame to the end effector. This point is on the pulley, marked as follows.

![Frame Attachment Point on Pulley](https://github.com/lwylam/GUI_CDPR_Control/blob/main/images/pulleyFrmOut.png)
![Frame Coordinates](https://github.com/lwylam/GUI_CDPR_Control/blob/main/images/Frame_coordinates.jpeg)

`"endEffectorAttachments"` is the list of xyz coordinates from the defined end effector origin to its cable attachment points.

![Frame Attachment Point on Pulley](https://github.com/lwylam/GUI_CDPR_Control/blob/main/images/EE__attachment_coordinates.jpeg)

**IMPORTANT!** The sequence as listed in `"pulleyZdir"`, `"frameAttachments"` and `"endEffectorAttachments"` must match with the motor sequence plugged on the SC-Hub. Please pay extra attention to the `"frameAttachments"` sequence if crossed cable configuration is adapted.