---
title: "SoCTRIS - System on Chip Tetris"
date: 2026-08-31
draft: true
---


<!-- # SoCTRIS: System on Chip Tetris -->

The SoCTRIS first originated as the final project for 6.2060 - Microcomputer Project Laboratory, however, I revised my final prototype into a more sophisticasted final design. The goal of this project was to create a self-encompassing tetris recreation using a hand-crafted RGB LED 20 x 10 Matrix of Tetris. The first protottype was implemented using a PSOC BALNSK I FORGOT, 8 74HC595 shfit registers, 2 ULN2803 Darlington Arrays, 200 RGB LEDs, and the breadboarding kit provided by my laboratory. The final design was done in a PCB with the similar components in SMD packaging. 

---
## Hardware

The RGB LEDs that i selected have four leads in the following order: red, anode, green, blue. A naive approach to control all the 200 LEDs would be to allocate a GPIO pin to each cathode and connect the grounds, however, this would lead to an absurd 600 GPIO Pins. As most comercial microcontrollers do not have anywhere near this ammount of pins, the pins that we do have must be shared somehow, and this is where the 74HC595 shift registers come in. The 74HC595 shift registers, as there name implies, store values, shift those values to different output ports. The shift registers work by taking in a value, and upon a clock signal shifting down the value inputed. Upon another signal, the value can be outputted to the display ports of the 74HC595. There is also an additional pin that can continue the ladder of values by connecting it to the input value of another shift registers. Thus with only a value pulse, a clock signal, and a display pulse, we can increment our total amount of pins significantly which can allow to in theory all the 600 pins that we would need. 




<img src="/images/SoCTRIS1.webp" alt="Emilio Gonzalez Chavez" style="display: block; max-width: 500px; border-radius: 8px; margin: 15px auto 25px auto;">


Each 74HC595 pin provides a total of 8 pins, thus we would need a total of 75 74HC595 shift registers, which is absurdly impractical. Therefore we need to use another trick to reduce the amount of hardware needed to control the matrix. I decided to multiplex the matrix by column for this endeavor. This means that at any given time, there are 8 shift registers with 60 values given to a specific column to control the color of each individual pixel. I can do this by using ULN2803 Darlington Transistor arrays, which allow me to select which column in active at any given time with a GPIO pin per column. This allows for the continuous display of an image due to limitations in the human eye. With frequencies of 60Hz of higher, the human eye can be tricked to perceive the display as being fully lit.

---
## Software

I recreated Tetris in C and created a custom hardware interface to communicate with the hardware. 

### Tetris 

The game of tetris is composed of falling SHAPENAME which can be moved left or right to fit in a way attempting to fill rows while avoiding reaching the top of the game board. I used two structs to represent the game, one for the game board and one for the current piece. At the beginning of the game, each piece is assigned to a color used later for display purposes. At each timestep for the given level, gravity is applied to the current piece in the middle of the game which pulls the current piece to the bootom of the board. The code handles player input to either move the piece or rotate it if valid. Once a piece has collided vertically with another piece, the piece is locked in place and moved to the game struct and another peice begins to drop.

### Hardware Communication

There is an additional struct utilized to send the data to the shift registers. Because the shift registers are daisy chained, with the first shift register being connected to the input pin, the data has to be inputted in different order. Furthermore, the color has to be decoded to a 3 bit value to be properly outputted. This is all conducted via SPI and data interrupts created to reach a 100Hz refresh rate, well above the 60hz needed to produce a proper light display. 


