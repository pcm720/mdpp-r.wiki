1. Select idles in HIGH state in official games. Unlicensed "games" like Everdrive and chinese multicarts actually read pads incorrectly, leaving Select pulled down after reading.
2. For 3-button mode, Select pulse length is 6-6.5 us.
3. For 6-button mode, Select period is non-uniform and depends on the game.
- For Street Fighter 2, select cycle is as follows:
  - Select is active high
  - first select pulse (to LOW state) is 25 us
  - second (HIGH) is 4.7-5 us
  - third (LOW) is 8-9 us
  - fourth (HIGH) is 4.7-5 us
  - fifth (LOW) is 9-11 us
  - sixth (HIGH) is 4.7-5 us
  - seventh (LOW) is 25 us
- For Streets of Rage 3:  
  - Select is active high
  - first select pulse (to LOW state) is 10 us
  - second (HIGH) is 6.2 us
  - third (LOW) is 7.3 us
  - fourth (HIGH) is 6.25 us
  - fifth (LOW) is 7.3 us
  - sixth (HIGH) is 6.25 us
  - seventh (LOW) is 7 us
4. 6-button pad Select cycle length is around 50-100 us (50 for Streets of Rage 3, 84 for Street Fighter 2)
5. Pad internal reset is 2 ms (according to SEGA specifications on 6-button pad), after this amount of time the pad will reset to state 0
6. Some 3-button pad-only games pulse Select line multiple times in 2 ms interval, triggering 6-button pad to output more than two states.  
For example, Ms. Pac-Man pulses Select line thrice in 100 us interval. This behaviour is considered incorrect. These pulses can be ignored by delaying for more than 100 us after the first level change.
7. It takes ~200-600 ns for 6-button pad to update its output after Select level change.
8. If you need to read only A/B/C/Start, you can pretend that 6-button controller doesn't exist thanks to SEGA's approach 

## Controller Pad states
### 3-button Pad
| State | Select (TH) | Up | Down | Left | Right | TL |   TR  |
|:-----:|:-----------:|:--:|:----:|:----:|:-----:|:--:|:-----:|
|   0   |     High    | Up | Down | Left | Right |  B |   C   |
|   1   |     Low     | Up | Down |  **LOW** |  **LOW**  |  A | Start |

### 6-button Pad
| State | Select (TH) | Up | Down | Left | Right | TL |   TR  |
|:-----:|:-----------:|:--:|:----:|:----:|:-----:|:--:|:-----:|
|   0   |     High    | Up | Down | Left | Right |  B |   C   |
|   1   |     Low     | Up | Down |  **LOW** |  **LOW**  |  A | Start |
|   2   |     High    | Up | Down | Left | Right |  B |   C   |
|   3   |     Low     | Up | Down |  **LOW** |  **LOW**  |  A | Start |
|   4   |     High    | Up | Down | Left | Right |  B |   C   |
|   5   |     Low     | **LOW** | **LOW** |  **LOW** |  **LOW**  |  A | Start |
|   6   |     High    | Z | X | Y | Mode |  B |   C   |
|   7   |     Low     | — | — |  — |  —  |  A | Start |