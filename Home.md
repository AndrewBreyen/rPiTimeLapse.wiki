Welcome to the rPiTimeLapse wiki!

This repo houses my scripts that I use for having a Raspberry Pi take a picture with a USB webcam, on a set interval.

You are free to use these scripts, as long as the licence terms are followed.

### The Problem:
I wanted to time-lapse something that was going to be too long to record with a simple iPhone time-lapse built into iOS.

So, I wanted to use tech I already had to time-lapse something that would take several months. 

### The Solution:
Raspberry Pi! This little computer, combined with some simple programming, a USB webcam, a USB flashdrive, and any simple video editor, you can make the time-lapse work!

### So, How can I do this??
It's really very simple. First, you need a Pi, a MicroSD card to run the OS, and Raspbian installed on the MicroSD card. You can use [NOOBS](https://www.raspberrypi.org/help/noobs-setup/) to install [Raspbian](https://www.raspberrypi.org/downloads/raspbian/). Once Raspbian is installed, with WiFi connected, run the [RUN ME FIRST script](https://github.com/AndrewBreyen/rPiTimeLapse/blob/master/RUN-ME-FIRST.sh). After the [RUN ME FIRST script](https://github.com/AndrewBreyen/rPiTimeLapse/blob/master/RUN-ME-FIRST.sh) has been run, no internet is needed, unless you want push notifications for when an image has been taken.