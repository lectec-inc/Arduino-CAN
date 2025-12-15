# Motor Melody Example

This example creates musical tones using a buzzer that change based on the motor's duty cycle percentage.

## What It Does

- Reads the motor's duty cycle from the VESC
- Maps duty cycle ranges to different musical notes
- Plays tones through a buzzer as the motor speed changes
- Creates a "melody" that reflects the motor's power output

## Hardware Requirements

- ESP32-C3 with MCP2515 CAN transceiver (standard VESC_API setup)
- Active buzzer connected to GPIO 19
- VESC motor controller

## Wiring

```
Buzzer Connections:
  Buzzer GND  → PCB GND
  Buzzer VCC  → PCB 3V3
  Buzzer I/O  → GPIO 19
```

## Files Required

This example only needs **three files** in the same folder:

1. `motor_melody.ino` - Main sketch file
2. `VESC_API.h` - VESC API header
3. `VESC_API.cpp` - VESC API implementation

## Compilation Error Fix

### Error: "_defs.h: No such file or directory"

If you see this error:
```
fatal error: _defs.h: No such file or directory
```

**This means you have incorrect or outdated files.** Follow these steps:

### Solution Steps:

1. **Delete** your local `motor_melody` folder completely
2. **Download** a fresh copy from the repository
3. **Verify** you only have these 3 files:
   - `motor_melody.ino`
   - `VESC_API.h`
   - `VESC_API.cpp`

4. **Check** that `motor_melody.ino` line 8-9 shows:
   ```cpp
   #include "VESC_API.h"
   #include <math.h>
   ```

   **NOT** `#include "motor_math.h"` or anything else

### Files That Should NOT Exist:

- ❌ `motor_math.h` - Not used in this example
- ❌ `_defs.h` - Does not exist in this repository
- ❌ Any other `.h` files besides `VESC_API.h`

## How to Upload

1. Open `motor_melody.ino` in Arduino IDE
2. Select your ESP32-C3 board
3. Install the `mcp_can` library if needed (Tools → Manage Libraries)
4. Click Upload

## How It Works

The example maps duty cycle percentages to musical notes:

| Duty Cycle | Note | Frequency |
|------------|------|-----------|
| < 1%       | Silent | - |
| 1-10%      | C4 | 262 Hz |
| 11-20%     | E4 | 330 Hz |
| 21-30%     | G4 | 392 Hz |
| 31-40%     | C5 | 523 Hz |
| 41-50%     | E5 | 659 Hz |
| > 50%      | E5 | 659 Hz |

## Customization

You can modify the tones by changing the `BAND_TONE` array:
```cpp
const int BAND_TONE[] = { 262, 330, 392, 523, 659 };
```

Or adjust the duty cycle ranges in the `dutyToBand()` function.

## Troubleshooting

**No sound from buzzer:**
- Check buzzer connections
- Verify buzzer type (active vs passive)
- Ensure GPIO 19 is correct for your board
- Check VESC is connected and running

**Compilation errors:**
- Delete and re-download the example
- Ensure only the 3 required files are present
- Check `mcp_can` library is installed
- Verify ESP32 board package is installed

## Support

For issues or questions, please open an issue on the GitHub repository.
