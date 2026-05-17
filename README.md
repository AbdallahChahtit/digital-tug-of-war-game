
### README Content:

```markdown
# Digital Tug-of-War Game (Multisim)

## Overview
This is a digital logic circuit design for a two-player tug-of-war game. Players press buttons to move a lit LED toward their side. The first to reach the end wins, and scores are shown on 7-segment displays.

## Circuit Components
- **74LS193** (Up/Down counter) - tracks LED position
- **CD4514** (4-to-16 decoder) - converts counter value to LED output
- **Two 7-segment displays** - show player scores
- **Push buttons with debouncing** - player inputs
- **Logic gates** - winner detection and button lock-out

## Key Technical Challenge Solved
**Problem:** The counter would only start at 0 (leftmost LED) instead of the middle position (LED 8 / counter value 7).

**Solution:** The `~LOAD` pin must be pulsed LOW to load the starting value, then returned HIGH to allow counting. Holding it LOW permanently disables counting. Implemented momentary LOW pulse circuit using K3 button with pull-up resistor.

## Game Rules
| Action | Result |
|--------|--------|
| Player A (K1) presses | Light moves LEFT |
| Player B (K2) presses | Light moves RIGHT |
| Light reaches left end | Player A wins, buttons disabled |
| Light reaches right end | Player B wins, buttons disabled |
| K3 pressed | New round (LED back to center, scores unchanged) |
| K4 pressed | Clear both scores to 00 |

## Circuit Diagram
(Add screenshot of your Multisim circuit here)

## How to Open
1. Install National Instruments Multisim
2. Open the `.ms14` or `.ms13` file
3. Press F5 to start simulation

## Skills Demonstrated
- Digital logic design
- Datasheet analysis (74LS193, CD4514)
- Timing diagram interpretation
- Asynchronous vs synchronous load understanding
- Pull-up resistor networks
- Debouncing circuits
- 7-segment display drivers
