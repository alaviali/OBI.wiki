**Open Bike Initiative Capstone Meeting Minutes**

12/1/14

Brad Biddle
Kevin Bross
Professor Jeske
Robert Flory
Pedro Munoz

-Brad reviewed current OBI design. The system is a box with GPS and cellular connectivity.  Users receive a code via text that allows them to unlock and use the bicycle.

-They are interested in expanding the system using a kiosk-less model. A 30 bike trail will begin in January 2015 using the latest board. The system will have a 2.5GHz cellular modem, capacitive keypad and RFID reader.

-Areas for further development include power optimization and powering the system.  It currently uses a 4400mAH rechargeable battery.  We talked about equipping the bicycles with hub or bottle dynamos.  This would add to the cost of the bike. Kevin had a novel idea about generating power by attaching magnets to the rim under the tube.  Voltage would be induced in a coil, in the shape of a "U", mounted on the bicycle.   

-The board also has an I2C interface. There was discussion of using this to provide air-quality and other sensor information to the processor. Brad volunteered that John McArthur could provide information on an air-quality sensor.  His office is the the FAB building.  We stopped by after the meeting but he wasn't there.

-Kevin said he would provide the current board layout and mechanical details of the project.  These have been posted to the google docs page.

-We agreed that we would submit a project proposal in the first 2 weeks of January 2015.

------------------------------------------------------------------------------
12/23/14

Robert, Meng, Ali

-FONA modem to communicate ($3-5 per bike per month)
-Have app (android only)
-presented idea to use wifi and bluetooth
-30 bike pilot beginning in January
-get source code to app
  -new android studio google released
-uses 3.3V arduino pro
-get code for microcontroller
-need sample system
-3 color display purpose?
-how long are the batteries expected to last?
-air quality sensor
-heart rate monitor sensors for fitness analysis
-dynamo power

-------------------------------------------------------------------------------------
1/11/15

Robert, Meng, Ali, Pedro

- Robert starts leading for first month
- Ali research android
- Prototype the wheel dynamo for power
- everyone research air quality sensors
- We will meet every Sunday

---------------------------------------------------------------------------------------
1/18/15

Robert, Meng, Ali, Pedro

- pedro will communicate with intel through lync and Prof Jeske through class
- will submit proposal by wednesday
- work on air quality sensor (mux, how is data encoded and trasmitted, what sensors are we going to use)
- magnet power generation
- inform intel team that dynamo is the way to go for power  generation
- run idea of doing certain work with Jeske ANYWAY even if it will not be implemented
- continue android work for Ali (LOOKS AT SOURCE CODE FROM BIGAZZI)
- Ali research sensor for carbon monoxide
     - find sensor info
     - what is acceptable level?
     - risks
     - etc.
- pedro temp+humidity
- robert alcohol+benzene
- meng particulate matter
- sulfur dioxide sensor?
- use interrupts?
- will need enclosure eventually
- 2 weeks from now swap leaders
- pedro volunteered second shift
- edit weekly report document with what you did this week and what you’ll do next week

---------------------------------------------------------------------------------------------
1/25/15

Robert, Meng, Ali, Pedro

- incorporate fitness information into the air sensor design.
- air sensor calculations
- bottle dynamo? cheaper
- which sensors?
- Ali bring Arduino UNO
- Ali Get Locker from EP100 or EPL -

Incorportating:
- CO
- temp humidity
- pm
- heart rate sensor (look into)
https://www.sparkfun.com/products/11574?gclid=CLnR74_JsMMCFUZbfgodZ3AAjw
- Ali further CO research
- interrupts? look into it
-no more android-

-----------------------------------------------------------------------------------------
2/1/2015

Robert, Meng, Ali, Pedro

- Create documents - 1) official proposal 2) requirements doc 3) project schedule
     - talk to prof. Jeske tomorrow to see what needs to be done/turned in
- Ali set up Github repository
- Ali continue CO sensor work
- Meng - I2C research and dust
- Pedro - pulse sensor
- Robert ordered sensors
- ZH series JST 6 pin 1.5mm – Ali check surplus gizmos
- fill out weekly report document
- Pedro created bill of materials
- Ali rented locker (155)
- Meng did research for I2C
- Pedro leading this month

-------------------------------------------------------------------------------------
2/8/2015

Robert, Meng, Ali, Pedro

- Ali drafted proposal and was reviewed by group
- Official proposal drafted and sent to prof. Jeske
- Robert is continuing temp/humidity work
- Ali has Arduino code for CO sensor. 
	- Ali is looking at ways to make sensor work since it has two phases of operation
	- 5V at 150 mA (60s) and 1.4V (90s).
	- Needs power source
	- possibility of using regulator and relay for circuit
- Pedro reviewed pulse sensor sample code and applied glue to pulse sensor
- Must submit proposal as soon as it’s reviewed
- Everyone continuing sensor work

-------------------------------------------------------------------------------------------
2/15/15 
Robert, Ali, Meng, Pedro 

2/16/15 (meeting with Prof. Jeske)
Robert, Ali, Meng, Pedro (Skype)

Notes by prof. Jeske:
- Add deliverable section in proposal; and ask sponsor about fund approval process
- (What data format does the OBI team need? Raw or processed?)
- Finish the weekly report on working process for different sensors
- Rearrange and add research section in proposal
- Start to work on project schedule in order to finish project in mid-May
- Send group report every week in word format (containing works done and challenges)

Our notes:
- abandoning mux and using microcontroller. More versatile, more capable, and clearly the right option. Should have decided that from beginning. Many advantages such as I2C slave device, facilitating comms with I2C host, data preprocessing, ADC, timer interrupts and other sensor comms, Flexibility.
- Robert continuing temp/humidity programming
- Ali designed CO sensor circuit and ordered parts
- Meng purchased a second Arduino and continuing particulate matter sensor code
- Pedro ran pulse sensor sample code and noted it’s functionality
- We will edit and send proposal ASAP
- Meng will begin work on project schedule

---------------------------------------------------------------------------------------
2/22/15

Robert, Ali, Meng

- Awaiting sponsor feedback on proposal
- Robert continuing work on temp/humidity sensor
- Ali sent final proposal on 2/18 and purchased parts for CO sensor circuit. Expected to arrive tomorrow.
- Meng programming PM sensor
- Meng’s Arduino arrived
- Meng continuing work on schedule
- Haven’t found connectors for sharp PM sensor
- Pedro added to bill of materials
- Hoping to finish sensor work to begin integration
- Ali will finish individual CO sensor work and consider conversion of its output
- Meng will get grove sensor working and finish project schedule by end of week
- Pedro will send report to Prof. Jeske

---------------------------------------------------------------------------------------------
3/2/15

Robert, Ali, Meng, prof. Jeske, Pedro (skype)

- Ali leader for the month
- Sponsor response received about proposal
•	RS232 Tx/Rx interface (no longer I2C).
•	turning 3.3V power on when we want it to collect data and off otherwise. 
•	provide timestamping of the data.  Will want to have an RTC (real-time clock) in the system to maintain clock even when power is off (this is usually doing with a coin cell, such as a CR2032 cell).
•	should develop code for their local sensor and the upstream (main) box
•	main box will set the time in the downstream box; this will synchronize time events between the upstream and downstream sensors.
•	set the sensing rate.  Though I would expect 5 seconds/cycle would be fairly common, they should support sampling between 1 and 300 seconds between cycles (1 Hz down to ~0.003333 Hz).
•	collect up to ~100 sensor readings and store them locally (in the front box).
•	Report number of sensor records stored locally.  This will return a number from 0 to 100 to indicate how many records have been stored locally.
•	Read sensor record.  After this is sent and acknowledged, that sensor record should be deleted locally.
•	Clear all sensor records.
•	have some sort of application that reads this spreadsheet and presents data to the researcher reviewing the data.
•	design their board with an RJ-45 as the connection to the main box, using the pinout in the attached thread with UW.
•	provide 2-pin terminal blocks or a 2-pin header to pass through the V_AC_x lines.  This is what we would connect to the dynamo.  However, their board should not otherwise use these lines.
•	provide a second 2-pin terminal block or 2-pin header for V5X_USB and GND; we may want to hang off a small USB cable for this.

- Robert finished temp/humidity sensor and it works well
- Ali finished CO sensor work. He made the circuit using relay and regulator with Arduino to switch between 5V and 1.4V. The unit uses lots of power and runs through 9V battery quickly.
- CO sensor will be tested with candle under enclosed space.
- CO sensor will not work with 3.3V
- Meng tested grove sensor and it works with 3.3V
- Grove sensor needs smoke to be tested effectively
- Meng finished project schedule
- Connector still not available for sharp sensor
- Pedro sent report to Prof. Jeske
- We will be doing a face to face proposal presentation to sponsors on week of 3/9
- We will also need to submit first team evaluation forms
- Robert committed the code to GitHub
- Robert will adjust proposal based on sponsor feedback
- Ali will contact Brad and set of meeting for week of 3/9 (ideally Monday or Thursday morning)
- Ali will send proposal to Brad
- Ali will be sending weekly report to brad
- Ali is working on making CO sensor circuit in Eagle
- Meng will adjust schedule based on sponsor feedback and send to professor Jeske
- Meng will be working on merging code
- Pedro will start working on circuit on Eagle
- Pedro will commit pulse sensor code to GitHub

--------------------------------------------------------------------------------------------------
3/8/15

Robert, Ali, Meng

- Proposal adjust and sent to Brad, presentation is scheduled for Thursday 3/12/15
- Design is almost complete, changes have been made based on sponsor feedback
- Robert modified the proposal and committed CO sensor code to GitHub
- Ali added boost converter to CO sensor circuit to step up 3.3V to 5V
- Ali: CO sensor circuit completed in Eagle and uploaded
-  Ali began working on slides for proposal presentation
- Ali has found and ordered connectors for Sharp sensor from China, it will be a while before it arrives.
- Meng finish project schedule and adjusted it based on sponsors response
- Meng is working on mergin code
- Pedro has requested to work on overall schematic and plans to have it done for proposal presentation
	- pinouts needed to be discussed for microcontroller
- Pedro committed pulse sensor code
- Everyone still needs to submit group evaluations
- Robert planning on making some contributions to schematic (Real time clock, crystal for microcontroller, programming interface)
-Ali will complete PowerPoint slides for proposal presentation
- Meng will be continuing work on code merging
- Pedro will continue schematic work and return pulse sensor to locker

----------------------------------------------------------------------------------------------------
3/11/15

Robert, Ali, Meng

- Ali finished slides for proposal presentation tomorrow
- We discussed some options regarding the design and made decisions about what to present tomorrow
- Robert has been working on his parts of schematic and is continuing his work
- We will present a block diagram tomorrow, but no schematic
- Points of discussion:
	- features summary
	- block diagram
	- sensing rate clarification considering sensors can’t all detect at 1Hz
	- Syncing time and using real time clock, why both?
	- How much power available on 3.3V line? Especially for CO sensor
	- cost reimbursement process?

------------------------------------------------------------------------------------------------------------
3/12/15

Robert, Ali, Meng, Pedro, Prof. Jeske, Brad (sponsor), Barrett (sponsor)

- Barrett gave us Intel Edison boards and asked up so consider those instead of Arduino due to their capabilities
- How does different circumstance (separate cycle path or right next to cars, or waterfront with no cars) affect PM concentration in coordination with GPS data.
- Can pulse sensor be wireless? Does it have to be attached to rider’s finger or earlobe? Brad advises to go with the current design but consider changes.
- Brad wants details information regarding the practicality of the magnet design, then decide which way to proceed on that
- Do extra research and decide that if we can pivot the entire project from Arduino Uno to Intel Edison.
- Bike has 2 different modes: move state and sleep state; need to switch between polling and interrupt-based data collection.
- Always adapt to the simpler design because of limited time frame.
- A lot of commands have been changed or simplified.
- “Request for package of stream of data”
- Intel will have a high-end air quality sensing board as well, with a few weeks until we see their first prototype; So we are actually working in parallel and try to deliver a working product first
- Charging from the front box is not prioritized; but it’s nice to have since the battery in the back box in not accessible right away
- Contract manufacturers could do weatherproofing for ports or sensors, but even if the functional product is only usable on sunny weather it’s still OK
- Reimbursement: No limitations of purchasing as long as the cost stays under $500
- Time syncing: Power on -> sync time -> take all data out before powering off
- Memory problem: ATMega328 only has 32K memory; a couple-hour long bike ride could generate more data than that; Is Edison more feasible in this case?
- Global smart cities challenge in June: Show actual functional implemented IoT components
- If we can deliver and run fully functional bikes, we can be part of the story (best case scenario)
- Power: OBI team is actually planning on adding the dynamo hub
- Battery in front box could be dropped
- Back box not sending data up to cloud in real time but in batches
- Take into account that Intel will most likely to request 2-4 boards finally, and it takes some extra time

---------------------------------------------------------------------------------------------------
3/15/15

Robert, Ali, Meng

- Discussion underway for switching from Arduino to Edison and its possibility
- Edison has RTC and memory which would be helpful, but programming and interfacing considering all currently done work could be an issue
- Robert found a suitable RTC that communicates via I2C. His part of the preliminary schematic is complete with microcontroller, RTC, and supporting circuitry
- Ali modified proposal based on sponsor feedback
- Meng is merging and re-writing code
- Pedro is working on schematic
- Everyone is working on determining feasibility of transitioning to Edison boards including the RTC and transitioning codes
-Finals week, progress may be a bit slow.

--------------------------------------------------------------------------------------------------------
3/22/15

Robert, Ali, Meng

- Finals are completed and back to work
- Robert and Ali tried to test their sensors with the Edison boards with no success. Decided to abandon Edison and continue work with Arduino in the interest on time.
- Decided to run the entire circuit on 5V because multiple sensors need 5V, and to avoid the need for multiple logic level shifters.
	- Boost converter will be needed on 3.3V input
- Figured out memory for record storage, need to add additional memory. Will be adding 256K SRAM chip.
- Robert figured out that Edison board RTC is accessible using Linux commands.
- Robert updated boost converter on schematic.
- Ali edited MQ7 circuit to be adjusted for constant 5V and no battery use.
- Ali edited schematic to make 1.4V by using a voltage divider rather than a regulator. Later realized that the resistance in the sensor itself will make this impossible and looking at alternatives.
- Meng received sharp connector
- Pedro submitted a draft of schematic
- Schematic will need to be edited for boost converter and real time clock
- Hardware design and schematic will need to be done soon
- Robert will continue working on schematic
- Ali will finalize MQ7 design to implement, including 1.4V block
- The schematic will be updated to reflect the design
- May need to use SPDT switch for transitioning between 5V and 1.4V lines
- Decided regulator would be the best option for 1.4V
- Ali will help with schematic
- Ali will begin working on Wiki
- Meng will re-write existing code to accommodate 2-mode polling and interrupt based mechanism
- Meng will help with schematic in terms of pinouts
- Pedro will edit draft of schematic

---------------------------------------------------------------------------------------------------
3/29/15

Robert, Ali, Meng, Pedro

-Robert designed a transistor switch to swap between two lines using 5V signal from microcontroller
-Decided to use Roberts transistor switch circuit for CO switching
-checked overall power usage and boost converter works perfectly
	-using about 300mA @ 5V
	-can have up to 600mA @ 5V	
-Found micro USB-B connector to use
	-ZX62R-B-5P	
-Found a 1024kBit memory unit to replace the 256kBit and just stick with that
	-23LCV1024
-Picked out all other parts
-Completed Schematic!
-Decision made to start meeting twice a week (Wednesdays and Sundays)
- Ali added LM317 as voltage regulator for MQ7 1.4V
- Ali has made significant progress on Wiki
- Ali got in touch with Barrett regarding progress and will continue updating him. He sent the final schematic to him
- Meng has completed updating codes to 2-mode for individual PM sensors.
- Pedro helped complete schematic
- We will need to begin breadboarding as soon as we get all the parts
- We decided through-hole for all parts
- We will need to meet with Barrett to discuss programming which Ali will arrange
- Ali will need to edit schedule and send it to Barrett
- Ali will need to keep working on Wiki
- Ali is planning on making communication programming state machine
- Pedro will work on PCB layout

----------------------------------------------------------------------------------------------
4/1/15

Robert, Ali, Meng

- Robert completed and submitted order for all parts
 - some parts from Digikey, some from Sparkfun, some from Newegg (all depending on ideal cost)
- Decided new project milestones
 1) Parts are all picked out and will be ordered before Wednesday, we're hoping to get them by the end of the week if not Monday.
 2) Start bread-boarding the circuit as soon as the parts arrive.
 3) Lay out PCB and send to OSH Park before the end of next week (before April 10).
 4) Finalize programming which we hope to have done by mid to late April.
 5) Begin designing our enclosure while we wait to get our PCBs.
 6) Will likely get the PCBs back near the end of April, at which time we will start assembling them.
 7) Laser cut the enclosure and assemble that by early may.
 8) Complete the project by mid-may.
 
- Ali updated project schedule and sent to Barrett
- Ali communicated need to meet over phone/skype to discuss system model with Barrett via email
- Ali sent weekly report to Jeske
- Meng will be team leader for this month
- Meng made progress with interrupt based code regarding sensors. Pulse and Temp sensors still need to be completed.

-------------------------------------------------------------------------------------------------------
4/5/2015

Robert, Ali, Meng

Meeting with Barrett over the phone to discuss system

-Functions needed: clock sync (acknowledge), get data, got data, how many records
-every 10 mins & before sleep send data to back box
-record test?
-sampling rate? do not set
-1 record every 4 seconds
-transfer data 1 record at a time ( first how many?, then send oldest, got it, and delete, keep sending one by one)

-All parts have been ordered from several different sources (sparkfun, newegg, digikey) all based on best cost
- Ali added more info to wiki
- Robert continuing schematic work
- Meng rewrote Arduino code for all sensors based on Barrett’s feedback to have it all be interrupt based
- Team must continue system modeling and finish PCB layout
- Robert is prototyping transistor switch to test
- Robert and Ali working on testing boost converter
- Robert is planning on prototyping real time clock
- Ali and Meng will work on state machine
- Ali continuing Wiki edits
- Ali will help breadboard
- Meng continuing adjustment of sensor code
- Meng will work on testing sensors based on new programming
- Meng will work on data packet checksum implementation and serial transmission

----------------------------------------------------------------------------------------------------------
4/8/2015

Meeting with Prof. Jeske, Robert, Ali, Meng

Notes by Professor Jeske:
-adjust timeline a bit to make it more clear
-make notes about every choice and detail
-write test plan
-update wiki with all details
-Professor Jeske may not be available during the date of our presentation which means she will join us via Skype.
-tested and confirmed transistor switching circuit
-updated temp+humidity sensor code
-made system model decisions

-----------------------------------------------------------------------------------------------------
4/12/2015

Robert, Ali, Meng, Pedro

-Changing and analysing pulse sensor code to merge with other sensors.
-tested RTC
-Tested LT1302 (boost): has major issues with drawing too much current on heavy load, but not heavy enough. Fear it might not work.
-Sending board in to OSH park ASAP
-making good progress with rest of code
-Ali has made good progress with test plan but needs to put it on hold until system details are worked out.
-Ali completed state machine
-Ali helped with some schematic modification
-Ali is researching battery options since we will likely need to change
-Meng has gotten pulse sensor working but the data is very unreliable
-Meng has merges sensor code without pulse
- Pedro working on layout
- We will send board layout to OSH park this week
- Robert helped complete layout and ordered on 4/15
-Robert will be working on integrated sensor code with Meng
-Must integrate RTC into serial output and test memory expansion
-Ali will work on finding 5V USB battery pack that can stay powered on with low loads
-Ali will continue work on test plan
- Ali will work on system block diagram
- Meng will work on exploring new ways to keep sensors running at different speeds
- Incremental test of all sensors must be done and RTC must be integrated (meng)

----------------------------------------------------------------------------------------------------------
4/13/2015

Robert and Ali

-LT1302 works fine powering Arduino but seems inefficient. Realized it needs a high current burst to start.
-Current burst to start the boost converter is 1.2A. They only provide about 800mA from their regulator (TPS63031)to their box and our box, which means we will not get nearly enough current.
Conclusion: can't use their power, need battery.
-figuring out LM317 for 5v from 9V battery
-board is delayed until tomorrow...
-considering using a 10,000 mAh USB battery pack which can output 5V making the need for a regulator unnecessary
-possible circuit to keep battery pack on, in case pack shuts off at low current
-Tested battery pack and was able to power Arduino off 5V line
-Updated by Barrett:
	-Their system will not be done by June 1
	-Asking us to make dummy breadboard back box with GPS/memory/arduino/RTC/RJ45 to test our box
	-Reduced the possible number of boards needed to minimum 2
	-we are considering how to proceed given this information.

----------------------------------------------------------------------------------------------------
4/14/2015

Robert and Ali

-decided to use 5V USB battery packs to power box
-the battery packs typically switch off at low current, so we are looking at implementing a small circuit to use pulses to keep the pack on
-Decided to only make 2 front boxes, and 2 dummy back boxes since we would just need to use the parts we already have and we need to make a box anyway to demo, just need GPS added which we ask Barrett to provide
-Finalizing PCB and removing boost converter circuit while adding mini USB input for battery pack.

-----------------------------------------------------------------------------------------------------
4/15/2015

Robert, Ali, Meng

-Barrett responded by saying he will let us know about the dummy back boxes.
-went over code and worked out some details
-we will be running the pulse sensor at all times with intermittent interrupts between pulse sensor readings.
-testing ways to keep 5V USB battery pack powered with low current using a transistor circuit. The circuit is designed to send quick intermittent pulses of high current to keep the battery pack on. Ineffective with battery pack Ali provided.
-Printed full scale version of PCB on paper and checked to make sure all parts fit. System checked out.
-PCB finalized by Robert and sent to OSH Park.
-OSH Park replied by upgrading our order for free! More time for testing!
-Ali purchased new battery pack online for testing.

-------------------------------------------------------------------------------------------------
4/19/2015

Robert, Ali, Meng, Pedro

-Ali's battery pack arrived for testing
-continuing to test battery and how long it can stay on
-managed to keep battery on with 100mA load which our circuit will be drawing more than. Concluding that we can use this battery.
-The drawback is that the battery will not turn on automatically and needs someone to push the button to start it.
-Realized that the battery actually supplies higher current at the cost of lower voltage at higher currents making it unusable for our system
- Ali updated Wiki
- Will continue brainstorming power options
- Ali will email Barrett and say that we would like to pursue dummy back box
- Meng will work on memory programming
- Meng will work on serial transmission programming

-----------------------------------------------------------------------------------------------
4/22/2015

Robert, Ali, Meng

-Ali purchased Ni-MH 7.2V RC battery rated at 3300 mAh and we are planning on using that for power
-Tested battery and it provides consistent voltage and consistent current using the linear regulator
-We are set on power!
-Looking into relays to use as a switch to power on when the 3.3V signal comes in from the back box
   -Barrett said he finds it important to have this feature, so we are incorporating it with a daughter board
   -Tested alternative transistor circuits to see if it would be better than using a relay but the relay proved to be more efficient.
-Meng wrote and tested memory chip program which functioned perfectly
-Ali sent email to Barrett explaining that we would like to move forward with 2 front boxes and 2 dummy back boxes.

--------------------------------------------------------------------------------------------
4/26/2015

Robert, Ali, Meng, Pedro

-Boards have arrived and we are beginning assembly
-Pedro began soldering components to one board
-Ali is planning on purchasing a second battery
-Barrett has confirmed that our plan is good and has asked for a data characterization model
-Ali is working on putting together model for Barrett
-Coming up with tests for test plan
-Meng realized the program used for testing SRAM was incorrect, having issues testing the chip
   -discovered that we are running the memory chip select pin to ground, when it needs to be pulled low,
   then high. We'll need to modify the board to fix this issue.
-Emailed Barrett with data characterization and told him we would like a f2f meeting on Wednesday evening to hopefully get GPS sensors and discuss some points
- Meng modified memory expansion design and tested with grove sensor
- Meng worked on data formatting for memory expansion

------------------------------------------------------------------------------------------
4/29/2015

Robert, Ali, Meng, Prof. Jeske

-Met with professor Jeske and talked about our progress
-Need to begin thinking about presentation
-Testing power delivery in board
-Testing Arduino working without USB
-Adruino works fine for CO sensor without USB
-Tested power on board, switching power for CO sensor has issues
    -Realized that the diagrams on the board for the P-MOS were wrong and the transistors needed
    to be flipped. Removed the solder for the transistors and flipped them. Works fine now.
-Arduino works well on board for CO sensor circuit which was the most complex one. This is great.
-Meng is doing some research for communication between boards	
-Tested board with all sensors connected, test checked out perfectly.
-Code has a small problem with the CO sensor voltage regulator signal out that needs to be adjusted.

--------------------------------------------------------------------------------------------------------
5/3/2015

Meeting with sponsor:
Robert, Ali, Meng, Barrett

-demo'd board to Barrett with all sensors connected
-discussed some transmission details and memory storage and data size
-do we need month and year in data transmission or can we process that in the back end?
      -no year necessary, day, month, time.
-present on june 1st at global smart cities?
 -have something to show for them
 -connect with skip?
 -GSC hackathon may 16th.
-trying to finish a prototype and collect data by then to have stuff for hackathon. 
-page size about 32 bytes
-could we create a 32 byte buffer? yes but decided no need.
-possibility of using Edison or Yun for the back box for SD card and data storage for demo.
 -yun works? no
 -Barret is getting us SD data interface with real time clock from adafruit to make things simple.
 -Barrett is also getting RJ-45 breakouts to simplify things.
 -we will be using uno with the above breakouts.
-enclosure discussion
 -how will it look?
 -will airflow be an issue?
-testing, how will we do that?
-same setting burning things and test with fan how airflow affects it.

-----------------------------------------------------------------------------------------------------
5/6/2015

Robert, Meng, Ali, Barrett (briefly)

-Barrett has mentioned he will have the parts he ordered for us by later today, hoping he can stop
by at our meeting and drop them off if he has them.
-Brad has emailed us about us participating in the Global City Project challenge hackathon on the 16th,
we would like to do that if we can provide some data.
-Robert soldered memory chip to board and verified it works fine.
-Pedro has started to solder the second board.
-Robert verified RTC and memory work on board
-Ali finished soldering second board
-Meng found new way for serial transmission of data
-Meng working on mergin all code
-Ali working on enclosure which is now sized

---------------------------------------------------------------------------------------------------
5/10/2015

Robert, Ali, Meng, Pedro

-Hoping to be able to collect some data by the end of the week to present at hackathon
-Ali is working on making enclosure, completing daughter board for power regulation
-Robert and meng working on coding for test running
-Ali completed daughter board for power regulation
-Pedro soldered SD shield for back board to collect and save data
-Meng is working on adding error checking code including checksum
-Robert is working hard on coding for serial communication
-Having issues with data corruption while communicating

------------------------------------------------------------------------------------------------
5/13/2015

Robert, Ali, Meng

-Prof. Jeske dropped by and asked us to provide group updates which we have missed for a couple of weeks due to it being crunch time.
-Still pushing for hackathon
-Board is collecting data well.
-Enclosure put on hold to figure out board issues with serial communication
-One daughter board is having issues, Ali is working on fixing or making another
-Ali and Robert discussed code for turning CO output to PPM
	-Code is proving to be near impossible with our given resources as it would require a vacuum sealed box and controlled temp/humidity/co levels
	-Will have to settle for displaying relative rise and fall in CO levels
-Robert is having finding communication to be a problem
-Data is being transmitted inconsistently between front and back box through software serial
-Let Barrett know that it doesn't seem like we will be able to get successful data for the hackathon as there are still details that need work.

-------------------------------------------------------------------------------------------------
5/17/15

Robert, Meng, Ali

Ali put this schedule together

Ali -- 1)finish last daughter board  
2)Make poster outline  
3)finish test plan 
 4)Make enclosure plans for cutting  
5)Prepare to present in DC 
6)All other documentation/presentation
 7)UML diagrams

Meng -- 1)Finish error checking code  
2)Help with communication code 
 3)Help with test plan  
4)Help with all other documentation/presentation

Robert -- 1)Continue work on code  
2)Help with test plan  
3)Help with enclosure  
4)Help with all other documentation/presenation

Pedro -- Help with the above when possible

-Talked about changes to project.
-talked to brad
-robert will collect data and work on report and edit some code
-ali and meng on test plan 3 ish on monday
-ali will work on poster
-meng will help with ali

-----------------------------------------------------------------------------------------
5/20/15

Robert, Meng, Prof. Jeske, Ali briefly via skype

-Ali is in LA for a friends wedding and had to join via skype
- Robert showed data from ride with great results
- testing sensor individually on board
- Ali is making the poster for poster competition
- Robert is testing durability
- We will have to stick with making one box with enclosure and one prototype
- Ali will revise proposal
- Ali will send completed poster to prof. Jeske
- Robert will test demoing with live data

-----------------------------------------------------------------------------------------------
5/24/15

Ali, Meng, Robert

- Box is completed and is completely stand-alone
-There cannot be communication and memory and GPS. Software serial and hardware serial are proving to be problematic when working together. We will need to store data to SD card and keep everything in one box, which is fine. RJ45 is still available for future smart locks to communicate with which should be possible if memory is turned off.
- Enclosure is compelted and everything is assembled
- Robert collected data for several bike rides
- Robert used makercase and inkscape for enclosure design
- Robert made some minor modifications to program.
- Ali helped assemble and complete box in enclosure
- Ali completed poster and had it printed
- Ali working on presentation for global smart cities event in Washington DC on June 1st.
- Meng helped Robert by adjusting sensor programming
- Meng working on updating test plan based on modifications
- Meng did some helping with poster

--------------------------------------------------------------------------------------------------
5/27/15

Ali, Meng, Robert, Pedro (skype), Prof. Jeske

-Box with enclosure is completed, tested, and working
-Poster is completed and printed
-Test plan is almost completed
-Showed professor Jeske the completed box
-Talked about data and showed her poster
-Each member talked about what they've learned so far
-Scheduled presentation for Thursday (6/4) for 2:30 pm
-She suggested in the future, make poster bullets shorter
-Need to figure out who is presenting what
-Need to create slides for presentation (Ali)
-Need to create report (Robert)
-Edit wiki (Ali)

-----------------------------------------------------------------------------------------------
6/3/15

Robert, Meng, Ali, Pedro

- Preparing for presentation tomorrow by finishing slides
- Must finish documentation
- Robert found an error in sharp dust sensor code and fixed it
- Robert conducted Co test with candles and PM test with incense and collected great data
- Ali presented project in DC with great feedback
- Ali is updating wiki
- Ali, Meng, and Robert contributed to slides for tomorrow
- Meng will finish test plan
- Pedro made some edits to the schematic based on changes with memory and added daughter board and gps for presentation
