# Machine Modifications

## Automatically Refill Reservoir with Float Valve and Water Connection

* **STRONGLY RECOMMENDED** This is the single best automation I have done with the machine. I tapped the water line for my fridge and connected a simple float valve. It's been running constantly without any leaking for years. It's truly great. I [used this.](https://www.amazon.com/gp/product/B076HJZQMY/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) Drill an appropriate sized hole through the reservoir lid (roughly 1cm), and secure the float valve and 90deg bend. 

![drill through](https://github.com/andrewjfreyer/jurabridge/raw/main/images/plumb-connection.png)

Orient the float so that it can rise at an angle. This will only allow the reservoir to fill about half-way, but of course this doesn't matter. The reservoir will fill immediately as the water level drops. Be sure to also install the valve at the top in case you need to move the tank or machine from time to time. 

The filter can be easily replaced by removing the filter cover entirely, as it will no longer be able to pivot out of the way. 

![Float Valve](https://github.com/andrewjfreyer/jurabridge/raw/main/images/plumb-float.png)

## Create Cable Feed Aperture through Upper Housing Part

* Create aperture through input board cover piece to feed cable to ESP32. 

## `jurabridge` Custom Housing 

* [3D Printed Bridge housing for bridge](https://github.com/andrewjfreyer/jurabridge/tree/main/models). I printed the body in black PLA and the diffuser in a glow in the dark PLA I had laying around. 

## Power Control Board 

* Splice into momentary switch leads (high voltage and low voltage, two pairs), close splices with 2-channel relay. I used [this one](https://www.amazon.com/gp/product/B00E0NTPP4/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1). Relays are required if you'd like to turn the machine on. 

![Splice Annotation](https://github.com/andrewjfreyer/jurabridge/raw/main/images/splices_annotated.jpg)

![Switch Splice Detail](https://github.com/andrewjfreyer/jurabridge/raw/main/images/lv_splice.jpg)

![Power Splice Detail](https://github.com/andrewjfreyer/jurabridge/raw/main/images/hv_splice.jpg)

Here's an ESPHome config for a simple ESP32 controller of the relays: 

```
esphome:
  name: jurabridge-power-controller
  friendly_name: Jura Power Controller

esp32:
  board: esp32dev
  framework:
    type: arduino

# Enable logging
logger:

# Enable Home Assistant API
api:
  encryption:
    key: "[yourkey]"

ota:

button:
  - platform: template
    name: "ENA90 Relay Power Button"
    icon: "mdi:power"
    on_press:
      - switch.turn_on: relay2
      - switch.turn_on: relay1

switch:
  - platform: gpio
    name: "LV Relay"
    internal: true
    pin: 
      number: 16
      inverted: true
    id: relay2
    icon: "mdi:power"
    on_turn_on:
    - delay: 1s
    - switch.turn_off: relay2

  - platform: gpio
    name: "HV Relay"
    internal: true
    pin: 
      number: 17
      inverted: true
    id: relay1
    icon: "mdi:power"
    on_turn_on:
    - delay: 1s
    - switch.turn_off: relay1

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "Esphome-Web-F64Df0"
    password: "ZIWeX9gvSAYl"

captive_portal:
    
```

The controller can be disposed in a housing external to the Jura. There's probably room to put it behind the pump, but I didn't bother. 

![2ch relay](https://github.com/andrewjfreyer/jurabridge/raw/main/images/plumb-controller.png)
