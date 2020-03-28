# Towers Of Hanoi - Assembly

This is a simple implementation of the Towers Of Hanoi Game for an **Atmega 328P** (Arduino UNO) with three disks. Here you can read the [rules of the games](https://en.wikipedia.org/wiki/Tower_of_Hanoi). In order to play this game on real hardware, some additional components are needed.
This game is designed to be played with three buttons. One for each of the three towers. Each tower is displayed using 9 LEDs, representing the 3 different kind of plates. Also, one status LED for each tower is used to indicated the currently selected tower.
 
[[images/architecture.png]]

In order to get so many LEDs connected to the Arduino UNO, I used 8 Bit shift registers. To be exact, I used 4x the **47HC595** in daisy chain.

[[images/74hc595.jpg]]

This is how it looked on my breadboard. I actually didn’t check if the connections in this picture are still correct, since this setup wandered around several boxes during the last few months… It’s just to give you an idea 😉

[[images/breadboard.jpg]]

[[images/soldered_leds.jpg]]

This scheme shows you the correct wiring (but only for 3 shift registers)

[[images/74hc595_daisychain.jpg]]

As the very first image from above shows, the LED with the number **1** should be connected to the very first output pin (Q0) of the first shift register in the chain. Therefore, this bit is the last one to be shifted into the registers!

[[images/74hc595_scheme.jpg]]

The following table shows how the components need to be connected in order to work with my software:

Component | Pin | Arduino pin label
--- | --- | ---
Button tower 1 | PD2 | 2
Button tower 2 | PD3 | 3
Button tower 3 | PD4 | 4
Status LED tower 1 | PD5 | 5
Status LED tower 2 | PD6 | 6
Status LED tower 3 | PD7 | 7
Shift register - data | PB1 | 9
Shift register - latch | PB2 | 10
Shift register - clock | PB3 | 11
