3/29/2015
Things that have been figured out for now:

No matter what data pattern we use, the sensor records are too large for the ATMega328 internal memory. Memory expansion is absolutely required.
According to Barrett, the sensor unit needs to have 2 different modes in term of collecting and dispatching sensor data:
Polling based. In this mode, the rider is riding the bike and the bottle dynamo is charging the Li-Po battery in the back box, which means we have plenty of power to play with. Polling every 1-2 seconds should be good enough (1s for now)
Timer interrupt based. In this mode the rider is no longer riding the bike, which means we have to preserve battery as much as we can. In this mode the data is collected and sent out based on ATMega328 internal internal interrupt every 8-32 seconds (4s for now without looping).

Thoughts and ideas:

Can the Arduino be set up in two different modes using the same setup function? or If it is just a single setup upon when the Arduino is booted up and then the setup function is never reached again?

Is there a way, or a signal to indicate mode change? If so, the mode change can be made in the loop() so that the timer interrupt can be enabled / disabled.

Things to do today:

Rewrite code for individual sensors (starting with the Grove dust sensor) to switch from polling based to interrupt based, to see how good they work compared to polling. Verify the thoughts and ideas earlier.
If possible, try to set up a single sensor program using two different modes (use voltage source as a mode switcher, poll it (in a much slower speed) to detect the change.

Notes for Grove sensor:
Sample code that uses polling: http://www.seeedstudio.com/wiki/Grove_-_Dust_Sensor
Rewrote the code for Grove on an interrupt base.
The frequency of timer compare interrupt is given by:
microcontroller clock frequency / [(prescaler)×(compare match register value+1)]
If we need an interrupt coming every 4s, we do this calculation:

1/4 = 16 * 10^6 / (1024*(OCR1A + 1))

and it yields an OCR1A value of 62499.
Notice in the sample code for grove sample code the data collection time is 30s, so if we want an interrupt coming every 30s, we do this calculation:

1/30 = 16 * 10^6 / (1024*(OCR1A + 1))

And it yields an OCR1A value of 468749. Notice that OCR1A is 16 bits and COULD NOT EXCEED 2^16 = 65536.

Finished working code for Grove so that it takes an extra input pin as a “mode” input. If mode is 1 then rider must be on the bike, disable timer interrupt and do the polling; if mode is 0 then rider must be off the bike, enable the timer interrupt for longer intervals and better battery life.

NOTICE: cli() will disable all interrupts and is really destructive. In this case, doing “cli()” will also destroy the serial interrupts leading to serial print commands no longer working. To disable the timer1 interrupt only, we can just set TIMSK1 to 0:

TIMSK1 = 0;

 to re-enable it, write a 1 to OCIE1A bit in  TIMSK1.

TIMSK1 |= (1 << OCIE1A);

That’ll do the trick.

Now that this is done, we can apply the same procedure to all other sensors and try to make them work in two different modes individually.

NOTICE:
The “mode” input pin is just a temporary setup for mode switching. In the final product, the mode switching signal comes from the OBI back box via serial interface. For our debugging purposes, this can be achieved by programming a second Arduino board to output the signal through RS232 serial interface.
There’s a “toggle” set up in the timer1 compare vector who serves the timer compare interrupt. It is used for outputting a pulse signal which is in sync with the interrupt frequency to a selected pin so that the interrupt signal is made visible if we monitor it using an oscilloscope. This part must be removed in the final version of the code. It’s solely for debugging purposes.

Notes for Sharp dust sensor:
Sample setup and code: http://sensorapp.net/sharp-dust-sensor-and-arduino/
Datasheet: https://www.sparkfun.com/datasheets/Sensors/gp2y1010au_e.pdf
To read the dust value, the LED is set to be powered on for 280ms and then off after 40ms. There’s another delay at the end which is 200ms; so, in order to achieve 1 sec polling, the offtime delay needs to be 1-0.28-0.04-0.2 = 0.48s.


Issues and TO-DOs:
Apply same method of interrupt / polling setup for the rest sensors. CO, temperature and humidity, and then pulse.
The sharp sensor utilizes hard delay which is not good when working in parallel with other sensors. There should be a way to eliminate the delays. Refer to Bigazzi’s code.


4/1/2015
Things known for today:

Barrett, in the latest email reply, said all data collection is to be done on interrupt base. So all polling needs to be eliminated completely.

Thoughts and ideas:

If everything is coming upon interrupt request every 4 seconds, hard delays might not be too bad. 
Sharp sensor has an 1 second total delay
Grove doesn’t have hard delays
CO sensor doesn’t have hard delays
Temperature and humidity sensor has 2.311s total hard delay
Pulse sensor doesn’t have hard delays
So total hard delays for now would be 3.311s which does not exceed 4s interrupt interval.

Things to do today: 
Rewrite interrupt based code for Grove, sharp, CO, temperature and humidity.

Programming notes:

Grove and Sharp have been re-programmed to work with interrupt only.
MQ7 re-programmed, test circuit layout at:
http://davidhoulding.blogspot.com/2014/03/co-carbon-monoxide-gas-sensor-using.html
For the MQ7, if the sensor is in cleaning phase (high, 5V), the output value would be “-” to indicate is an invalid value. After 60 seconds, valid values will be read out through serial interface.

Issues & To-dos:

Verify how the temperature sensor works. For now the serial ports doesn’t seem to output anything.
Verify how the pulse sensor works.

4/5/2015 Meetup over the phone with Barrett Hafner

Issues and concerns before meeting:
The main concern is the design of the state machine
How is the clock to be synced?
Why does the clock need to be powered given that it’s gonna be synced every time on system startup?
How does the data packet look like?
Is hard delay hazardous to which point that it has to be eliminated?

Answers:
functions needed:
clock sync
send data
send record count
two data sending modes
whole dump
incremental
10 mins data request interval when rider is riding
sleep mode: when rider gets off, send data every 30 mins
send data before entering sleep mode

Expectations:
State machine skeleton on Wed 4/8

4/8/2015

Things known for today: 

Barrett made it clear that 4-second interval is fine for data collection.

Thoughts and ideas:

Time syncing and serial command will be a big part of programming.
Memory expansion is on SPI interface and will cause timing conflict with data collection.
Data transmission will conflict with data collection as well, but unlike memory operations, transmission is an interrupt by itself.
If it just so happens that data transmission conflicts with collection, since memory expansion will be occupied during this process, the data collection should be disabled instead of pending to prevent any conflicts with upcoming data collection interrupts.
Another way to solve this is to set longer buffer time in case the data transmission failed.

Things to do for today:

Get temperature and humidity sensor working, and rewrite the code on an interrupt base
Get pulse sensor working, and rewrite the code on an interrupt base
Create rough state machine sketch for both front box and main box

Programming notes:

DHT22 is working properly with nothing changed. Maybe last time I didn’t sync the GND on the Arduino to PIN 4 on DHT22.
Code rewritten for DHT22 and works very well.

Another thing to notice: Ali mentions that the MQ7 needs 48 straight cleaning up time before we actually testrun it.

23LCV1024 links:

https://ucexperiment.wordpress.com/2013/02/26/more-memory-arduino-and-23lc1024/

http://forum.dev.arduino.cc/index.php?topic=253420.0

Issues and TO-DOs:

Pedro didn’t come.
Pulse sensor needs to be figured out.
Start memory expansion


4/12/2015
Things known for today:

sketch of state diagram is good for now

Thoughts and ideas:

The heart rate sensor, by itself, keeps record of heart rate in an incremental way. The “read” from other sensor is just a one-time thing, but heart rate sensor requires a large time span for the reading to be accurate.
The heart rate sensor could have its own interrupt, which is at a different speed.
The sampling rate for heart rate sensor is 2ms / 500 Hz. It’s not good.

Things to do today:

Get pulse sensor working
Program memory expansion

Programming notes:

The original sample code used timer 2. Switch to timer 1 for consistency.
If we want the sampling rate to be 2ms / 500 Hz, the OCR1A calculation would be:
500 = 16 * 10^6 / (1024*(OCR1A + 1))
Then OCR1A would be 121/4 = 30.

If we want the sampling rate to be 20ms / 50 Hz, the OCR1A would be 623/2 = 312.

use millis() function to stop printing every cycle

4/19/2015

Things known:

Now we have 3 ways to implement the pulse sensor which runs on an entirely different speed than all other sensors.
Robert suggested that we should try to eliminate delays from all, or most, hard delays in the interrupt and then chop up the code for all other sensors into numerous pieces, so that the code can be fitted into this 20ms interval. Problem is, not all hard delays can be gotten rid of, and moreover, too many interrupts might have conflict with serial commands.
My idea is that since we have a timer compare interrupt coming in every 4 seconds,  we can set up an if() branch to collect data from all other sensors for the first 4 seconds and then pulse sensor for another 4 seconds. Problem with this solution is that the timestamp of the pulse sensor is too far off compared to the other sensors, making it a bit hard to correlate the data collected later on. Plus, this means a complete data packet could only be generated every 8 seconds which is a bit slow.
Ali brought up a good idea on Wednesday that since the pulse sensor needs to be running on a consistent basis, we can put the code intended for data collection for pulse sensor in the loop and it will keep updating the pulse data every loop. The problem is that according to Barrett, all sensors should be run on an interrupt-only base.

We checked Alex Bigazzi’s code for his Portland Ace project looking to find out what his solution is in terms of keep different sensors running on different speeds. It turns out that he chose to get rid of all interrupts and used fixed timing, hardcoding every timestamp for each sensor. Obviously this is the worst solution in this case since we need to implement memory expansion, RTC and serial transmission at the same time on an interrupt basis.

Another thing is that the pulse sensor, which is an optical sensor, has its own design flaws and cannot output data that is stable enough even with the slightest movement, let alone attached to a bike rider who is for sure to have continuous movements.

I personally prefer Ali’s solution on this matter. It requires rewriting the code for the pulse sensor on a polling basis.

Programming Notes:

Code rewritten for pulse sensor, but even with the same timing, the data coming out of the pulse sensor on two different modes are different. Don’t know why that is.

A problem came up saying “failed to read from DHT22”. The reason is we are performing a digital read on an analog pin. Changing the pin number from 1 to A1 made it right.


4/22/2015

Things known for today:

Proceed on to memory expansion. We’re using a 23LCV1024 where V is for volatile. We have the CR2032 coin battery to keep the memory powered even when the system is off. The data sheet for the memory epansion is available at: http://ww1.microchip.com/downloads/en/DeviceDoc/25156A.pdf

Programming Notes:

Someone built an SPI library for the memory chip on arduino forum: http://forum.arduino.cc/index.php?topic=182918.0

One thing to notice is that since we’re pulling CS pin low constantly, we don’t need the code to do anything about the SS. And we don’t care about the burst operation. Maybe we’ll need the page operation, I’m not sure.
Robert mentioned that serial interface will be slower than memory, so burst read and page read are both not needed.


4/26/2015

Things to do today:
Test memory expansion again
Integrate memory expansion with one of the sensors
Integrate memory expansion with all sensors

Programming notes:

The basic idea and connection can be found here:
https://ucexperiment.wordpress.com/2013/02/26/more-memory-arduino-and-23lc1024/

The “big” problem that happened is that if CS is always low for the memory chip, the data read out will be random 0xFFs or 0x00s. We’ll have to change the hardware design.

A new issue is that some of the sensor data read out are longer than 8 bits. The SRAM supports byte (8 bits) r/w, or page (32 bits) r/w, or burst; we want to keep the program short and simple by only using the byte r/w. As a result, data longer than 8 bits needs to be chopped into bytes.

According to our discussion, given that the serial transmission between our box and the dummy back box could be programmed as byte format as well, we can read out the bytes from the SRAM in our back box AS IS, sent it over the RJ45 connection to the dummy box. After the dummy box checks the checksum and ACK is sent out, the data will be reconstructed in the dummy box.

Typecast is another issue. For now the SPI r/w functions only accepts uint8_t as an argument, but ideally it should take various data types with the length of 8 bits. But it will require reprogramming the SPI r/w functions to handle different data types.


4/29/2015

Thoughts and ideas:

First thing is, the merged code doesn’t work correctly with the USB disconnected.

Prof Jeske raised a good point of doing error checking for every sensor, and make the checksum better.

CRC16  is a built in library for Arduino; or we can use SHA256 to compute a hashed value for the 13 bytes (likely) we are sending over the tx-rx line to the back box.

Serial transmission isn’t a tall order.

Ali used his android tablet as a serial monitor with an OTG cable attached to the Arduino.


5/3/15

Meeting with Barrett Hafner

Barrett suggested that we use something other than serial monitor to store the data; Either a USB drive or an SD card. Either way it requires extra hardware since the Uno doesn’t have that functionality.

Barrett also brought the GPS sensor GP635t. According to the datasheet we could pull UTC time off of the satellite data, which means we now have a way to sync the real time without the OBI unit which talks to the cloud.

We decided to order a shield board from adafruit so we can utilize the sd library to store the data record on the sd card.

Barrett mentioned that we could create a local data buffer (32 or 64 bytes, as long as it’s a multiplication of 32 bytes which is the page size of the SRAM) so that we can use page write/read for the memory chip, or we can set up another buffer for sending data over the serial line to the back box. But since it does not improve the code or shorten it in any way we decided to just stick to our original design which uses byte data operations for both functions.

One more thing about test plan is that we need the test to be repeatable, and air ventilation needs to be figured out for the enclosure.  
