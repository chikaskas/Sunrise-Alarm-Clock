---
title: "Wall Mounted Wake Up Light"
github: "https://github.com/chikaskas/Sunrise-Alarm-Clock"
description: "Lights you can easily mount on your wall that slowly glow in the morning to wake you up."
created_at: "2026-12-06"
total_time: "29h"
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

# December 8, 2026: Started schematics

Finished picking core components for control module and started PCB schematics. I learned about bootstrapping which refers to pulling certain logic levels to certain pins on a microcontroller. I found I need to pull the EN pin high to keep the ESP on and GPIO0 determines how the ESP boots and other things like that.

![](https://fabricate.hackclub-assets.com/0ffa53bb09ea6450c05f47e44e80306230051586964c337a98ceb75caec70f34/image-png/Screenshot%202026-12-08%20at%2012.28.14.png)

**Total time spent: 1h**

# December 8, 2026: Continued PCB Schematic

Made sure my boot strap pins were correct. Then added 4 push buttons for soft reset, hard reset, boot, and general purpose. Then researched pins needed for programming using my Orpheus pico and mapped pins to connectors in way that allows me to easily plug in my pico and program easily. Finally I got Claude to 'peer-review' it and then I fixed the little mistakes (biggest mistake being I didn't have a push button for BOOT before).

![](https://fabricate.hackclub-assets.com/a799da72b2025149945441574831832cdedb216f372458589e5923e1c5008e79/image-png/Screenshot%202026-12-08%20at%2017.53.14.png)

**Total time spent: 3h**

# December 10, 2026: Redo Schematic

I decided to design my programming pin connectors for an ESP-C3 SuperMini instead of my Orpheus pico for a few reasons: the SuperMini is standard while Orpheus pico is custom (other ppl might not have it); in order to get the 5V and the 5 GPIO pins I wanted on the pico, I would have to use like 16 pins which would have been a bit ugly; also the SuperMini would allow a cool wireless flashing feature if I wanted later. I could still program it using the pico using a breadboard but it just wont be a simple plug-in, I will have to jumper wire the right pins to the right things.

My schematic was already a bit messy and then it got really really messy after I changed the pinout from for pico to for C3. So I decided to redo the schematic and make it much cleaner now that I knew what I was doing (before I was still learning about the different pins and stuff). This time I am going to use labels a lot more rather than just wires to keep the schematic organised.

Schematic before:
![](https://fabricate.hackclub-assets.com/75a5a4b30e66079263b4426c75493248606283f48745f1c5aa7ec44e13999c08/image-png/Screenshot%202026-12-10%20at%2009.10.40.png)

Schematic after:
![](https://fabricate.hackclub-assets.com/feb9bd2e645f34fd4bae0aa71c26efe5a982614ac7970fb50b74ff2555abbd47/image-png/Screenshot%202026-12-10%20at%2009.44.27.png)

**Total time spent: 4h 30m**

# December 10, 2026: Almost finished schematic and made custom footprint

I almost finished the schematic. I got Chat GPT to verify it but I haven't finished responding to its questions and recommended changes. I have little things to do left like decide a capacitor type and value and then I can assign all the footprints and do a final check.

![](https://fabricate.hackclub-assets.com/22b67fc6099700e4bf9c42623b0f0fecd6dcb7661b9c62d9f9aba59c907c222f/image-png/Screenshot%202026-12-10%20at%2017.48.45.png)

I also asked Chat GPT to help me make a custom footprint for the buck converter, which it did, but it also MADE the entire footprint. I asked it how it knew the dimensions and spacing of the pads and stuff (which I didn't know myself) and it said it estimated. So then I had the idea to make a 'flexible footprint' where each solder pad is not a typical circle but a big rectangle around where I think the solder points would land so that I didn't have to worry about fitting the footprint exactly (there are no documented dimensions or available foot print for that module, at least that I or Chat GPT could find). I figured drawing and sending a picture would be the best way to communicate the idea so thats what I did.

![](https://fabricate.hackclub-assets.com/b58086d12cd11094dee590690b1f5f80790ecd3a3e4db476cbfb95b83cbfdff9/image-jpeg/WhatsApp%20Image%202026-12-10%20at%2017.50.51.jpeg)

It made the footprint for me but there were some modifications I needed to make and it also made an error in its footprint 'code' that it fixed after I told it. Then when I put the footprint on the PCB to see if it looked correct, I found that the pins were messed up (they didn't map how I expected). So I fixed it myself manually in the footprint editor.

![](https://fabricate.hackclub-assets.com/17397726271a5fe7b4380c48b85a4ed71320255fac71d74dd766e5a0e1ad6e8e/image-png/Screenshot%202026-12-10%20at%2017.49.16.png)

**Total time spent: 4h**

# December 13, 2026: A lot of various things

I'v done a lot of different things since last journal entry.

I confirmed my schematic with multiple AIs and made any necessary changes. That included some electrical safety like adding diodes and changing the 3.3V supply method.

Also after talking to my friend, I reconsidered outsourcing the assembly to JLCPCB (PCBA). My friend forgot the cost so I researched and tried my unrouted PCB in JLCPCB's website. Turned out it would cost a fixed fee of 8 USD for common parts only and 25 USD for more parts (my ESP12F was under the 'extended' part list so it was 25). The parts were also either the same price or more expensive on JLCPCB as the ESP was 20-60 THB on Shopee while JLCPCB was about 2.14 USD or something (about 70 THB). The most important factor was the 8 USD fee weighed against me having to hand solder the SMD ESP12F's 2mm thin pads (never done anything like it before) but also getting better at soldering. I can probably ask a friend to help me soldering if I really can't do it myself.

I also did other things but I can't remember them rn. I should have kept a note or journalled sooner.

Outcomes:
- Final schematic complete. (I am aware things don't always go as planned and might need changing)
- Decision: No PCB assembly, I hand solder.

![](https://fabricate.hackclub-assets.com/9a95455c75e3bae39fd3a40347fde081602a0e08857007526f7e21e9c5afb2ae/image-png/Screenshot%202026-12-13%20at%2010.01.45.png)

**Total time spent: 7h 30m**

# December 13, 2026: Finished the PCB

Finished routing the entire PCB. Also finished useful silkscreens and stuff. Placed parts on both sides to ease up soldering (so it's not that crowded). DRC passed with no errors and a few warnings like silkscreen cut off bc my ESP12F's antenna hangs off the PCB (for better antenna reliability and also it was more convenient). I also changed some things in the schematic.

![](https://fabricate.hackclub-assets.com/9b539667978d60d536da231af1a25811f79f522187959041110d031cba92b003/image-png/Screenshot%202026-12-13%20at%2015.55.42.png)

What's left now it to get it reviewed by AI and maybe even people in the Slack's Fabricate channel and other friends.

**Total time spent: 5h**
