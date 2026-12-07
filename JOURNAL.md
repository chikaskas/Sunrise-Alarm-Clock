---
title: "Wall Mounted Wake Up Light"
github: ""
description: "Lights you can easily mount on your wall that slowly glow in the morning to wake you up."
created_at: "2026-12-06"
total_time: "4h"
---

# December 7, 2026: Researched some components

## Context:
I built a product that can be mounted on a wall and wakes you up by shining light before. But it wasn't the best. It functioned, it woke me and some other testers up, but it was fragile, didn't stick to my bed-board well, and looked like a bomb with all its multi-colored wires running across each module. So I want to make a polished version of the same concept. I will also try my best to communicate the research and development I do during this project vs what I knew and used before so I don't seem to be taking double credit for the same thing.


## Actual journal for today:
Started of with researching MCUs. In my old design, I used an Orpheus pico just because I had one and knew how to use it (I was still getting into this). But it wasn't the best because a RP2040 devboard costs atleast 75 THB (2.2 USD aprox) which is still considered cheap but I wanted to see if I could bring the price lower. Another issue with a pico was that it didnt have BLE or WiFi so UI (for changing settings) was difficult, which is why I used a BLE module I had lying around. I also have some experience with an ESP32-C3 super mini (which I didn't before) so I considered using it but even though it eliminated the cost and complexity (and soldering frustration) of an external BLE module, it still sat at the same price point (atleast 75 THB = 2.2USD). I thought I could still do better so I researched using Perplexity AI and looked around in Shopee to find that a ESP8266 might be better. I found a 20 THB (about 0.6 USD) listing for an ESP12F breakout board. I decided it is worth it to use a custom PCB for this product as it will make the soldering a lot easier and cleaner and also allow me to use this 20 baht breakout board. However, because this board is only 20 baht and only 9 sold with 0 ratings, I should be cautious of this listing. If this listing turns out to not work for some reason, there are alternative listings of about 60 baht per piece that are much more trustable.

Next I found an RTC module for 25 THB. It is a PCF8563 (HW-689) module with coin cell holder. I also checked my HCB card to find that I used 4.70 USD for a batch of 5 PCBs for the Solder YSWS so I can estimate the price for the PCBs for this project.

## Main outcomes:
Decision: Custom PCB (estimated 150 THB for 5 pcs)
Decision: ESP12F breakout board as main controller (20-60 THB per pc) [Shopee](https://shopee.co.th/ESP8266-%E0%B8%9E%E0%B8%AD%E0%B8%A3%E0%B9%8C%E0%B8%95%E0%B8%AD%E0%B8%99%E0%B8%B8%E0%B8%81%E0%B8%A3%E0%B8%A1-WIFI-%E0%B8%A3%E0%B8%B5%E0%B9%82%E0%B8%A1%E0%B8%97%E0%B8%84%E0%B8%AD%E0%B8%99%E0%B9%82%E0%B8%97%E0%B8%A3%E0%B8%A5%E0%B9%84%E0%B8%A3%E0%B9%89%E0%B8%AA%E0%B8%B2%E0%B8%A2%E0%B9%82%E0%B8%A1%E0%B8%94%E0%B8%B9%E0%B8%A5-wifi-ESP-12E-ESP-12F-ESP-12S-i.1618733281.44655990472?xptdk=19693c14-39cf-4776-87e9-80e4a916f0e0)
Decision: PCF8563 module (25 THB per pc) [Shopee] (https://shopee.co.th/Pcf8563-Pcf8563T-8563-Iic-%E0%B9%82%E0%B8%A1%E0%B8%94%E0%B8%B9%E0%B8%A5%E0%B8%9A%E0%B8%AD%E0%B8%A3%E0%B9%8C%E0%B8%94%E0%B8%99%E0%B8%B2%E0%B8%AC%E0%B8%B4%E0%B8%81%E0%B8%B2-Rtc-Ds3231-At24C32-3-.-3-V-i.139632720.6458852667?xptdk=2e7b7300-bcfb-450f-ba2d-07ffaec2fd8a)

![Picture of 20 baht ESP12F breakout board listing](https://fabricate.hackclub-assets.com/a6e9e3775cbdfc98cca9fbeae3ce29dd1db168b89af184ff3742dc84dee6c489/image-png/Screenshot%202026-12-07%20at%2013.52.27.png)

**Total time spent: 4h**