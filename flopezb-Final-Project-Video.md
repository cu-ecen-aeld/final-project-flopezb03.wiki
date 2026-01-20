# Overview
This page provide's an overview of flopezb contribution to the AESD Final Project

# Video Outline
See [Video](https://youtu.be/KQiShI_tB7w)

The video demonstrates:
- Every 5 seconds (it should actually be every 60 seconds, but it was changed for the video), the LCD screen is updated with the newly acquired measurements.
- Afterwards, the upper screen shows a terminal connected to the Raspberry Pi via SSH, with the command tail -f /var/log/messages running. This terminal displays periodic TCP server connection errors (every 5 seconds, for each measurement taken). This happens because the server is not running. The system continues to operate normally despite this.
- Next, another screen is shown with a terminal running server-app, where the readings sent from the Raspberry Pi are received.
- Finally, the Raspberry Pi is shown again, and the RGB LED is observed changing color from time to time. This happens because the server (which sends the instruction to change the color) was not active previously. The color change does not follow any fixed pattern, as it would in a real-world scenario.

## Challenges
My most difficult challenge when implementing this project were:
- Creating a Wi-Fi configuration that automatically connects at boot time and has access to the Internet.
- Learning how to read device datasheets in order to understand how the hardware works.
- Connecting to an NTP server for time synchronization.
- Integrating Mender without errors.

## Lessons Learned
The most important topics I learned from this project were:
- Learning the I2C protocol.
- Integrating Yocto layers such as meta-raspberrypi and meta-mender.