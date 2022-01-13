## Description
There are two radio altimeters on the A321XLR. Most systems on the aircraft use data from individual sensors. Some complex systems use a more sophisticated method of output from both RA sensors.

The power source of RA sensors:
| RA Sensors | Power Source |
|------------|--------------|
| RA 1       | AC 1         |
| RA 2       | AC 2         |

## Usage
In order to acquire RA output for single RA systems, one must use the following function:

```lua
RA_sys.single_RA_user(primary_RA)
```

The primary RA sensor of the system must be entered as an argument, as the output swaps to the secondary RA value if the primary sensor is invalid.

In order to acquire RA output for dual RA systems, one must use the following function:

```lua
RA_sys.all_RA_user()
```

No arguments are required, as shown in the image below, the system automatically determines the output based on the sensors' validity.

![RA 1+2 users output](https://media.discordapp.net/attachments/923766373350522950/931194243517644830/RA_Validation.png?width=490&height=655)