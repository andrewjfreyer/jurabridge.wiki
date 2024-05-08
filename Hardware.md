# Project Hardware

* ESP32 Dev Board. I used [this one.](https://www.amazon.com/gp/product/B0718T232Z/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

* Level Shifter. I used [this one.](https://www.amazon.com/gp/product/B07LG646VS/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

* Dupont connectors. I used [these](https://www.amazon.com/gp/product/B01EV70C78/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) and [these](https://www.amazon.com/gp/product/B07DF9BJKH/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1). 

See wiki for [optional modifications](https://github.com/andrewjfreyer/jurabridge/wiki/Jura-Ena-Micro-90-Modifications)

# Connection Diagram 

The ESP32 can be powered directly from the 5V rail of the Jura Ena Micro 90, but of course this means that when the machine is off so is the bridge. Separate power is also possible, but know that in this case, the ESP32 will continue to power the input board; some sensors will be readable even after the machine is "off" such as temperature sensors. Running the machine in this manner does not appear to cause damage, but whether or not this operational mode causes damage is unknown. Recommended to power the `jurabridge` from the machine itself. 

Additionally, a pushbutton should be connected to some interrupt pin. In this project, a pushbutton (not shown below) is connected between 21 and GND. I also added a debouncing cap, but in many cases this is optional. 

Connect hardware UART pins to LV pins of the converter board. Corresponding HV pins should be connected to appropriate Tx and Rx pins of the jura debug port:

<p align="center">
  <img src="https://github.com/andrewjfreyer/jurabridge/raw/main/images/wiring.png" alt="Wiring Diagram"/>
</p>

# Jura Debug/Service Port

[@AussieMakerGeek](https://github.com/AussieMakerGeek) has an annotated pinout [here](https://www.instructables.com/IoT-Enabled-Coffee-Machine/), reproduced (cropped & rotated) below:
<p align="center">
  <img src="https://github.com/andrewjfreyer/jurabridge/raw/main/images/debug_port.png" alt="Debug Port"/>
</p>

# Pushbutton 

Simple pushbutton for menu interface (not required, but neat). I also used a small cap for debounce, but do whatever you like: 

<p align="center">
  <img src="https://github.com/andrewjfreyer/jurabridge/raw/main/images/wiring_button.png" alt="Wiring Diagram"/>
</p>
