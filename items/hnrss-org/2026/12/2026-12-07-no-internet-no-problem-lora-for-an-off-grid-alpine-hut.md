---
title: 'No Internet, No Problem: LoRa for an Off-Grid Alpine Hut'
link: https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/
source: hnrss-org
published: 2026-12-07T10:46:20Z
updated: 2026-12-07T10:46:20Z
first_seen: 2026-12-07T21:43:23.387920361Z
authors:
- quintussss
content: extracted
html: 2026-12-07-no-internet-no-problem-lora-for-an-off-grid-alpine-hut.html
remote_preview:
  url: https://www.jakobmaier.at/blob/media/esp32-lora/IMG_5834.webp
---

My family owns a small hut in the Austrian Alps that has no internet connection and is powered only by solar panels. I want to install sensors for temperature, solar output, and battery status and send their readings to a dashboard, but I need a way to communicate with the house. Luckily, my parents’ house is only around 3 km from the hut in a straight line.

Using a small Python script and a digital elevation model (DEM), I was able to verify that there is indeed a direct line of sight, ideal for radio communication.

![](https://www.jakobmaier.at/blob/media/esp32-lora/path_profile_868MHz.png)\
Path profile shows direct line of sight

Enter *LoRa*, a low-power, long-range wireless radio modulation technique for IoT devices. It is perfect for sending small amounts of data, such as sensor readings, over several kilometers. I chose the EBYTE E32 868 MHz module, which allows communication at a range of up to about 3 km according to the manufacturer. Combined with an ESP32-C3 Super Mini and a small OLED display, it gives me a system that can communicate over several kilometers and send data to an MQTT broker for use in a dashboard.

Eventually the system will consist of a module at the hut that receives sensor data from other ESP32 devices over ESP-NOW and forwards it to the ESP32 at my parents’ house over LoRa. The ESP32 at my parents’ house is connected to Wi-Fi, so it can publish the data to an MQTT broker, where it can be visualized.

That all sounds great in theory, but how will it perform in practice?

I wrote a simple Arduino sketch that sends pings between the two nodes every 5 minutes, which should give me a good assessment of how reliable the connection is. The first tests looked very promising, as I immediately started receiving pings as soon as I plugged in the device to a powerbank. The sky was clear at the hut, while dense clouds hung over my parents’ house and between the two locations. I initially thought I would need to install the antennas outside in elevated positions, but both nodes worked perfectly while inside near windows along the line of sight.

After having now proven that the LoRa link works reliably, the next steps will be connecting actual sensors as well as mounting the nodes in a way so that they can be powered permanently.

![](https://www.jakobmaier.at/blob/media/esp32-lora/IMG_5834.webp)\
My view while testing
