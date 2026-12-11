# Electronic egg timer

## Project description

A small, display-free Pomodoro study timer (or egg timer) based on the PIC12F675, with four presets: 15, 30, 45 and 60 minutes. Focus until it goes off, then take a break.

![Pomodoro timer circuit board](1752346706333.jpg)

**How to use it**

1. Plug it into any USB port.
2. Press Start 1 to 4 times (15, 30, 45 or 60 minutes), within 4 seconds of the first press.
3. The LED and buzzer confirm your selection and later signal the end of the countdown.

Stop resets the timer during a countdown. Start is ignored while counting.

## Necessary materials and software

**Hardware**

- PIC12F675, SOIC-8 ([LCSC](https://www.lcsc.com/product-detail/Microcontrollers-MCU-MPU-SOC_Microchip-Tech-PIC12F675-I-SN_C9730.html "‌"))
- Micro-USB connector (5 V supply)
- Two push buttons (Start and Stop)
- 47 kΩ resistor for the buttons, plus the other passives in the schematic
- LED
- SMD buzzer (MLT-8530) and driver transistor
- Custom PCB
- PICkit3 programmer

**Tools**

- KiCad 8
- MPLAB X IDE 6.20 (newer versions don’t support PICkit3)
- XC8 compiler

## Schematic diagram and assembly

The PIC runs on 5 V straight from USB. It drives the LED directly and the buzzer through a transistor. Both buttons share one analog input: each produces a different voltage with the help of a 47 kΩ resistor.

![Schematic diagram](schematic-diagram.png)



![PCB layout](board-layout.png)

## Firmware

Written in C with XC8, in the `egg-timer-2.X` folder.

- A 1 ms interrupt drives all timing, with no blocking delays.
- Buttons are sampled every 20 ms and smoothed with a moving average to avoid missed or ghost presses.
- Clicks are tracked every 300 ms.
- Stop resets the PIC through the watchdog.

## Software

Not applicable. There is no companion PC or phone app.

## Building details

- Designed in KiCad 8 with its standard libraries.
- Fabricated at JLCPCB ([Gerber files](FritzenLab-egg-timer-gerber.zip "‌")) and hand-soldered.
- USB powered, so a battery can’t die mid-count.
- PIC chosen for simplicity, low cost, availability in Brazil and plenty of online references.

## Testing details

The 60-minute preset (3600 s) took 3611 s, about 0.3% long, with no crystal.

Video: [https://www.youtube.com/watch?v=fgbO8k7PJj8](https://www.youtube.com/watch?v=fgbO8k7PJj8 "smartCard-inline")

![Button press demo](button-press-gif.gif)

## References

- Repository: [https://github.com/clovisf/FritzenLab-egg-timer](https://github.com/clovisf/FritzenLab-egg-timer "smartCard-inline")
- Project page: [https://fritzenlab.net/pomodoro-study-timer-with-pic12f675/](https://fritzenlab.net/pomodoro-study-timer-with-pic12f675/ "smartCard-inline")
- Blog post: [https://fritzenlab.net/2025/08/09/pomodoro-timer-with-pic12f675/](https://fritzenlab.net/2025/08/09/pomodoro-timer-with-pic12f675/ "smartCard-inline")
- Timer and comparator: [https://microcontroladores-c.blogspot.com/2014/09/como-usar-o-timer-e-o-comparador-de.html](https://microcontroladores-c.blogspot.com/2014/09/como-usar-o-timer-e-o-comparador-de.html "smartCard-inline")
- Timer0: [https://microcontroladores-c.blogspot.com/2014/09/timer0-com-pic12f675.html](https://microcontroladores-c.blogspot.com/2014/09/timer0-com-pic12f675.html "smartCard-inline")
- Timer1: [https://saeedsolutions.blogspot.com/2012/07/pic12f675-timer1-code-proteus.html](https://saeedsolutions.blogspot.com/2012/07/pic12f675-timer1-code-proteus.html "smartCard-inline")
- Timer1 interrupt (PIC16F877A): [https://stackoverflow.com/questions/73883808/pic16f877a-timer1-interrupt-time-is-not-as-expected](https://stackoverflow.com/questions/73883808/pic16f877a-timer1-interrupt-time-is-not-as-expected "smartCard-inline")
- ADC: [https://forum.microchip.com/s/topic/a5CV40000001m0zMAA/t397074](https://forum.microchip.com/s/topic/a5CV40000001m0zMAA/t397074 "smartCard-inline")
- More on the 12F675: [https://electro-dan.co.uk/electronics/PIC_delay_boost_timer.aspx#simple_timer](https://electro-dan.co.uk/electronics/PIC_delay_boost_timer.aspx#simple_timer "smartCard-inline")

---

## License

This project is provided for educational and personal use.

If you use or adapt it, a reference is always appreciated.

## Author

**Clovis Fritzen**
[LinkedIn](https://www.linkedin.com/in/clovis-fritzen-5a841220/)
