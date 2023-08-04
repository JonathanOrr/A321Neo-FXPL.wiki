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

```mermaid
    flowchart TD
    A[RA 1] --> initialCheck
    B[RA 2] --> initialCheck
    
    subgraph initialCheck[Initial Check]
        direction LR
        s11[Vc > 200kts] <--> |&&| s12[RA < 50ft]
    end
    
    initialCheck ==> |Both RA false| C[Both valid]
    C ==> D{{Compare}}
    D ==> |Agree| E{{Avg of 1+2}}
    D --> |Disagree| F([Flaps Full 10s+])
    F --> |True| E
    F --> |False| G{{Clamped > 200ft}}
    
    initialCheck --> |Either RA true| H[1 valid]
    H --> |Vc > 180kts| G
    H --> |Vc <= 180kts| I{{Output valid RA}}
    
    initialCheck --> |Both RA true| J[None valid]
    J --> G

    E --> K[Output]
    G --> K
    I --> K
```
