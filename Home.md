Welcome to the treadmill wiki!

I'll write up a more detailed 'new tips' section as we go.

(0) Don't be afraid of the HUGE size of python tracebacks when there is a one line error in your python code. This is a nasty thing about python. One line errors can trigger hundreds of lines of traceback errors. Once you learn how to read 'where' the error is by usually finding reference to one of your source code files with a line number, you can fix it.

(1) Make sure you limit the use of serial writing in the arduino code. Serial writing is 'blocking' and will delay other code like running the motor and reading the encoder. My new strategy in v2 is to save all the trial information into arduino memory arrays and then have a single serial comand at the end of the trial (when it is no longer running) to dump the trial information (what happened) to the serial. I read this tex/serial from the Pi and save it to disk (after the trial is over)

(2) Cabling the system can be a huge stumbling block. I have started using RJ45/ethernet breakout-boards that allow me to buy pre-made ethernet cables and use them with the breakout to route 8x wires per ethernet cable. For example, I now run ethernet cables from inside the scope light-tight box out to the arduino/raspberry. I use these for the motor, encoder, and some LEDs.

http://www.gravitech.us/rjbrbo.html

(3) Cabling for the camera is also critical and the Raspberry ribbon cable is sily. I found a breakout board that converts the ribbon cable to HDMI. This way you can run HDMI cable into and out of the light-tight microscope box (instead of the ribbon cable)


http://petitstudio.blogspot.jp/2015/04/the-raspberry-pi-camera-extension-cable.html
https://www.tindie.com/stores/freto/?ref=offsite_badges&utm_source=sellers_freto&utm_medium=badges&utm_campaign=badge_large

(4) I am also using BNC adapters to make it easy to plug other scope/components into the tangled mess of wires surrounding my Raspberry/Arduino. I want to upgrade this to a 4-port bnc breakout (same idea)

https://www.adafruit.com/products/2889
