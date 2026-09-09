---
title: "SoCTRIS - System on Chip Tetris"
date: 2026-09-01
draft: false 
---

# Introduction 

The SoCTRIS is a recreation of Tetris on a hardware and softwere level. The game is displayed in a RGB LED matrix at 100Hz in a 7 color pallette. The game is controlled via a CY8KIT-050 board, 74HC595 Shift Registers, ULN2803 Darlington Arrays, and some passive components. The system is able to fully recreate a game of Tetris including the theme, with the aid of a buzzer. 


<img src="/images/SoCTRIS3.webp" alt="Emilio Gonzalez Chavez" style="display: block; max-width: 500px; border-radius: 8px; margin: 15px auto 25px auto;">

This project was initially conceived to be my final project for MIT's Microcomputer Project Laboratory. My first ideas all revolved around videogames and custom made LED matrices, however due to the tediousness of creating the matrix given the timeframe of the project, I was forced to compromise on resolution. While brainstorming over what I could do in my constrained array, I saw someone playing Tetris and I was quickly convinced that this is what I had to do. This project served not only as a my final project but also as a tribute to videogames and what other game could be a better choice than Tetris.

Tetris needs little introduction, but if for some reason you need exposure, I would highly recommend [giving it a try](https://play.tetris.com/)

---

# Hardware

The main challenge of this project is driving the RGB LED matrix. Tetris is played in a 20 x 10 grid. With a standard 4 lead RGB LED ( a pin for red, green, blue, and a common cathode), naively this would require 800 connections. Quickly, we can simplify this by connecting all grounds together, brining down the pins required to 600, however, we are still require an order of magnitude higher than the total of pins that the PSoC has, thus we must reduce pins somehow.

<img src="/images/SoCTRIS7.webp" alt="Emilio Gonzalez Chavez" style="display: block; max-width: 500px; border-radius: 8px; margin: 15px auto 25px auto;">

Connecting all the pins for the red, green, and blue anodes row by row, while separating the cathodse by columns, we can turn on a column at a time. If we turn on all columns of a frequency of 60Hz or higher, the human eye perceives the display to be continous and this allows it to create the illusion of a contious image. The benefit of multiplexing is that we now need pins to control one column worth of LEDs and a way to control which column is grounded at a given point in time. Since a column would still require 60 GPIOs, which exceedes the capabilities of the microcontrolle used in this project, shift registers were used to function as additional GPIOs.

<img src="/images/SoCTRIS8.webp" alt="Emilio Gonzalez Chavez" style="display: block; max-width: 500px; border-radius: 8px; margin: 15px auto 25px auto;">

The 74HC595 is a serial-in, parallel-out shift register that allows a microcontroller to control eight digital outputs using only three pins. Data is fed into the chip one bit at a time through the Serial Data (SER) pin. Each time the Shift Register Clock (SRCLK) pin is pulsed, the chip reads the SER pin and shifts the bits forward into its internal memory. ONce all eight bits are loaded, a pulse to the Latch (RCLK) pin transfers that memory to the storage register, simultaneously updating all eight physical output pins. 


<img src="/images/SoCTRIS1.webp" alt="Emilio Gonzalez Chavez" style="display: block; max-width: 500px; border-radius: 8px; margin: 15px auto 25px auto;">


Additionally, multiple chips can be daisy-chained via the serial out pint QH' to expand the number of output using the same initial control lines. Thus, we only need four GPIOto control multiple shift registers, which in our case, we need 8. 


<img src="/images/SoCTRIS9.webp" alt="Emilio Gonzalez Chavez" style="display: block; max-width: 500px; border-radius: 8px; margin: 15px auto 25px auto;">


The ULN2803A transistory array is a set of transistor that connect to a common ground. The out pin connect to ground if the Input value for that pin is High. This allows us to control the columns being displayed. 

--- 

# Software

The software for this project was writtin in C using PSoC Creator. The information of the game is stored in a struct that contains the current pieces in the tetris board, the current peice, its location, and the current score. Every game tick, which is updated upon reaching a certain score threshold, the game pushes the current pecie down and checks if a collusion occured, if it does, the peice is added to the 2D matrix representation of the game. Each piece is encoded with different numbers to represent color. If the user interacts with some of the buttons, the piece will move left, right, rotate, or drop if the move is legal. The code also checks for line clearing upon a collision and updates the score accordingly. 

The LED matrix is driven by an Interrupt Service Routine that communicates with the shift registers via SPI. 8 bits are sent 8 times to communicate a combination of values that allow us to control the RGB values of the LED in a binary way. This encoding allow us to create 7 different colors that can be shown in the matrix which matches the 7 shapes seen in tetris. At each ISR, a new column chosen to be displayed to create the continous image display illusion with multiplexing. 

---

# Updates 
I recreated this project by making a PCB, SMD components, and the CY8KIT-059.


<img src="/images/SoCTRIS6.webp" alt="Emilio Gonzalez Chavez" style="display: block; max-width: 500px; border-radius: 8px; margin: 15px auto 25px auto;">
