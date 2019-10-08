choose your board:
* [D1 Mini and NodeMCU](#D1-Mini-and-NodeMCU)
* [DOIT ESP32 DEVKIT V1](#DOIT-ESP32-DEVKIT-V1)

### D1 Mini and NodeMCU
| Config option | Pin |
|----|---|
| `DATA_PIN` | `D3` |
| `POWER_BUTTON_PIN` | `D4`  _*See Notes below_|
| `COLOR_BUTTON_PIN` | `D7` |
| `EFFECT_BUTTON_PIN` | `RX` |
| `BRIGHTNESS_ENCODER_DT` | `D1` |
| `BRIGHTNESS_ENCODER_CLK` | `D2` |
| `SPEED_ENCODER_DT`| `D5` |
| `SPEED_ENCODER_CLK` | `D6` |

_Notes. Using pin D4 for a button will disable the built in LED, causing it to be illuminated when the button is pressed.  This has been the only way to connect all the options on this board.  If you are not using all the options, it it suggested to move the power button to an alternative pin_

### DOIT ESP32 DEVKIT V1
| Config option | Pin |
|----|---|
| `DATA_PIN` | `23` |
| `POWER_BUTTON_PIN` | `18` |
| `COLOR_BUTTON_PIN` | `19` |
| `EFFECT_BUTTON_PIN` | `21` |