## Base-62: Project Journal

> Records & notes of our progress by the hour
> Lowk forgot to make these hourly (going by lapse/github commits)
> The ANNOYING complexity of the OS resulted in the project being about 60% Fusion-ing | 39% VS Code-ing | 1% Losing my mind trying to find standardized Arduino (seemingly-proprietary) parts
> Some hourly activity for VS Code might be off (Question mark?) 'cause Github doesn't save time [Check Github / Hackatime for full history]

#### Hashikono:
1. VS Code
    - Setting everything up on both programs
    - 2 versions were made to account for arduino and tinkercad
    - Established basic imports for every theoretical module used
    - Made a to-do list to track everything in the code ('cause I'm lazy to port it somewhere else)
    - Made the unprogrammed tinker-cad design off camera 'cause I forgot to record my lapse session...
    <p align="left">
    <img src="./images/tinkercad.png" width="300" height="300" alt="Rough Draft - Home view">
    </p>
2. Fusion
    - (spent 1 hour)
    - Made a quick mock model
    - Designed it after a retro computer
    - Might end up making this parametric to fit a laser cutter
    - Small servo motor mechanism to shoot out the keyboard (though the mechanism might be faulty???)
3. Fusion / VS Code
    - (spent 1 hour mixed)
    - Finished the mock model of the calculator/computer to show to a friend (literally sped ran making the model)
    - Debating between using splines and parametric curves for the top
        - Splines are annoying to deal with in laser cutting so I'm good
    - Speed-runned learning how to use markdown
    - Setup the journal that you're reading right now
    - Mock model images
    <p align="left">
    <img src="./images/スクリーンショット 2026-09-18 1.png" width="300" height="300" alt="Rough Draft - Home view">
    </p>
    <p align="left">
    <img src="./images/スクリーンショット 2026-09-18 2.png" width="300" height="300" alt="Rough Draft - Front view">
    </p>
    <p align="left">
    <img src="./images/スクリーンショット 2026-09-18 3.png" width="300" height="300" alt="Rough Draft - Side view">
    </p>
    <p align="left">
    <img src="./images/スクリーンショット 2026-09-18 4.png" width="300" height="300" alt="Rough Draft - Inside view">
    </p>
    <p align="left">
    <img src="./images/スクリーンショット 2026-09-18 5.png" width="300" height="300" alt="Rough Draft - Functional view">
    </p>

4. Fusion
    - (spent 1 hour)
    - Began designing the base and general layout of the computer (on the cleaned parametric version)
    - Was trying to import stuff from Grab CAD etc.
    - Created the initial walls for the platform
    - Parameter tweaking for the size of the slots to piece the wood togetehr after
    <p align="left">
    <img src="./images/スクリーンショット 2026-09-20 1.png" width="300" height="300" alt="Cleaned - Initial placement">
    </p>
5. Fusion
    - (spent 1 hour)
    - Imported a servo motor to use for the keyboard dispenser (it moves 180 degrees which is perfect)
    - Created the servo horn brace (connects to the breadboard keyboard)
    <p align="left">
    <img src="./images/スクリーンショット 2026-09-20 2.png" width="300" height="300" alt="Motor placement tweaking">
    </p>
    - configuring rotational alignment to not scrape against the wood (was rotating it wayy too many times)
    - Made a custom horn extension to connect with the pin that moves the keyboard
    <p align="left">
    <img src="./images/スクリーンショット 2026-09-20 3.png" width="300" height="300" alt="Servo Motor custom horn extension">
    </p>
    - Added initial mechanism fo rolling-out keyboard (breadbaord latch, etc.)
6. VS Code
    - Began implementing some of the structure for the main calculation/conversion functions in Base-62 Pure (had to start over due to the previous algorithm not being optimized enough for 2kb of RAM)
    - Worked mainly on the conversion function
    - Conversion function originally relied on the base 2 system conversion like octal to hexadecimal 
7. VS Code
    - "Finished" the conversion function (I thought at least)
    - Began outputting correctly for Binary, Hexadecimal, Octal, Decimal, and any other base that's 2^x
    - Outputted some stuff for higher bases but they were wrong
    - Turns out arbitrary base converters are annoying because an algorithm for using binary as a median only works for binary type systems...sigh
    - Started thinking about another algorithm for the conversion platform
8. VS Code
    - Began by adding Unary support, still don't know why I decided to NOt give up on it
    - Many small bugs along the way (semi-colons are killing me)
9. VS Code
    - Used a conversion method that uses constant division to piece together remainders (long process I didn't want to think about but it's the only way)
    - theoretically actually finished the conversion function, should work now??
    - Dealing with strings as inputs so made and rebugged digitsToBaseString()
    - Began coding the calculator function (basically setting up the operators etc.)
10. VS Code
    - Turns out the calculator function was NOT easy
        - Using decimal as a median for conversion  
        - Originally used truncation for decimals (NOT trying to deal with big numbers in the code)
    - Added several helped functions to aid with the procresses
        - validChar() was teh most prominent to deal with the weird inputs made through the physical keyboard median
11. VS Code
    - Created the screenSwitch() function to easily switch screens between different parts of the OS
    - Wrote down the manual for how to actually operate the computer (may add to the side panel later)
    - Cleaned up inconsistencies and parenthesis coded it
12. VS Code
    - Mainly dealt with potentiometer mapping
    - map() is so useful
    - Converted potentiometer changes to the active potentiometer
        - In an ideal system, there isn't any noise in the potentiometer
        - Tinkercad decided to simulate noise in button inputs but not potentiometers???
    - Continued/finished making the calculator function
13. VS Code
    - Why did I think I would need a "baseTo" in conversions???
        - Fixed the additional input place
    - potentiometer sets baseFrom and baseTo values now
    - potentiometer sets operation values now
    - minor bug fixes with semicolons and incorrect if statement conditions
14. VS Code
    - Established the default function (when the machine powers "off", it will reset all variables)
    - Scrolling works sometimes?? (original system was overcomplicated so potentiometer 1 maps only to the 2-4 level screens)
    - Apparently the screen automatically skips the home screen due to external power running through the system
    - Fixed tinkercad by getting rid of resistors for buttons (yes it's bad practice ik...but it works :/)
15. VS Code
    - LCD display errors (print function mess-ups)
    - Memory address swaps for the physical LCDs (apparently every library has a different way to establish it)
    - initialization/setup() issues
    - made row value functions and a few other functions to aid with scrolling
    - Redid some of the default values
16. VS Code
    - Literally spent mostly dealing with try to get scroll to work again 'cause of how messed up the code is...
        - included valueRow(), RowPrint(), and a few others to help with scrolling and display discrepancies 
    - Added minor servo motor support (the keyboard mover) to whenever the system turns on
    - Trying to find out why tinkercad keeps giving me a generic error
    - Fixed typos in comments (accidentally placed "*/" together to represent multiplication/division)
17. VS Code
    - Tinkercad keeps crashing everytime I try to run the calculator function with the conversion function
    - Added the Piezo support for button presses
    - Resorting to crossing my fingers and trying IRL on an actual arduino (hopefully nothing melts...)
    - Began porting tinkercad.ino to IRL.ino
18. VS Code
    - Finalized the program (cleaned up some stuff)
    - Fixed the to-do list and tried to recreate IRL
    - Quickly added noise reduction for potentiometers (during testing the noise kept making certain potentiometers constantly update over and disabling some of the keyboard)
    <p align="left">
    <img src="./images/IMG_20261014_134852695_HDR_preview.jpeg" width="300" height="300" alt="In real life circuit demonstration">
    </p>
19. Fusion
    - (spent 1 hour)
    - Finally got a motive to come back to this after taking some rest from coding...
    - Finalized the peg-movement thing that attaches to the servo motor
    - Used a single-horned ending for the servo motor to save on space
    - Added tolerance between the 3D printed parts to allow for gravity to keep the "keyboard" downn (the pins)
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 1.png" width="300" height="300" alt="Pin view for motor-keyboard system">
    </p>
    - Added bracers to the arduino to keep it in place
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 11.png" width="300" height="300" alt="Arduino bracer to keep it in place">
    </p>
    - Began filling up the remainder of the frames for the keyboard enclosure
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 2.png" width="300" height="300" alt="Motor keyboard system full">
    </p>
20. Fusion
    - (spent 1 hour)
    - Finished the keyboard container of the box (final top frame has an area for the cables to pass through)
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 3.png" width="300" height="300" alt="Keyboard container top view">
    </p>
    - Added anchors to the top to give space/connection to the screen/monitor section
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 4.png" width="300" height="300" alt="Screen enclosure anchors">
    </p>
    - Finalized the base of the screen portion of the model
    - Corrected a couple inconsistent (set) measurements along the way
21. Fusion
    - (spent 1 hour)
    - Added holes to the side panels of the keyboard enclosure to allow for the servo motor cable to pass through
    - Added the LCD placement and carving into the LCD panel
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 5.png" width="300" height="300" alt="LCD panel">
    </p>
    - Finished the side panels of the "screen enclosure" and added a flappable lid
    - the flappable lid genuinely took more geometry than necessary
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 6.png" width="300" height="300" alt="Screen enclosure lid">
    </p>
22. Fusion
    - (spent 1 hour)
    - Looked for some buttons and potentiometers (the arduino specifci potentiometers took WAYY too long to find)
    - Placed the buttons in their positions on the breadboard
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 7.png" width="300" height="300" alt="Circuit view with buttons">
    </p>
    - Added a hole on the side of one of the keyboard enclosure panels to act as the one/off button
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 8.png" width="300" height="300" alt="Power button on right panel">
    </p>
    - Had to quite literally re-assemble the potentiometer myself because the assemly file was broken...
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 9.png" width="300" height="300" alt="Disassembled view of the potentiometer">
    </p>
    - Placed the potentiometers and an additional piezo accordingly to the breadboards
    - made custom potentiometer knobs to accomodate the size of the keyboard enclosure
    <p align="left">
    <img src="./images/スクリーンショット 2026-10-20 10.png" width="300" height="300" alt="Custom shorted potentioemeter knob">
    </p>
23. Fusion
    - (spent about 1 hour) 
    - Added tolerance to the frames for easy attachments
        - I do NOT want to sand 50+ attachement locations due to poor wood quality
        <p align="left">
            <img src="./images/スクリーンショット 2026-10-20 12.png" width="300" height="300" alt="Tolerance example on a triangular panel">
            </p>
    - Created the exploded view GIF (maybe watching this in reverse would help with assembly)
        - Also to show how many absurd parts this thing annoyingly took
        <p align="left">
            <img src="./images/スクリーンショット 2026-10-20 13.png" width="300" height="300" alt="Exploded view creation & editting">
            </p>
    - Extracting sketches for laser cutting / porting into github
    - Was thinking about creating PRUSA slice files and CorelDraw files for easy porting/printing
        - I don't think anyone has an old MK-4 Prusa Printer that's compatible with the slice file anymore so I'll leave it as is
24. VS Code 
    - May have spent more than 4 hours but I lost track of times atp
        - Due to markdown, I can't put 24-28 as the numbered bullet point...
    - Spent about 5-10 minutes rendering the model and porting it to Github
    - This README/JOURNAL
    - Screenshotting and adding instructions to everything
    - Porting the models to the Github repository (so that you can actually make it...)
    - Fixing broken links and weird markdown rendering in Github
    - Fixing apparently all the alt texts and weird markdown stuff that was happening with lists in the JOURNAL
25. Fusion
    - (spent 0.5 hours)
    - I think I only spend like half an hour on this but whatever (I also started lapse late 'cause I was locked in)
    - Tried to revamp the exploded view as the old one kinda seemed clunky...
    - This new one shows the parts a lot more elegantly (can be used as visual instructions as assembly drawings crash my computer)
        - I did try for 5 minutes to make an assembly drawing...yeah that isn't gonna work with my GPU
    - original:
        <p align="left">
        <img src="./images/model original.gif" width="300" height="300" alt="The original video/gif">
        </p>
    - newly made:
        <p align="left">
        <img src="./images/model NEW.gif" width="300" height="300" alt="The NEW video/gif">
        </p>
    - BRUH THE CONVERSION SHRUNK IT ... re-exported/made:
        <p align="left">
        <img src="./images/model.gif" width="300" height="300" alt="The NEW FINAL NEW video/gif">
        </p>
        - yayy
25. IRL
    - technically this is hour 29 (spent 1 hour)
    - Fixed the sketches for the front screen and left keyboard panels
        - The tolerance wasn't enough apparently for the LCDs ```-_-```
        - Left panel nearly broke my servo motor's cable 'cause of the force I had to use to squeeze it through
        - My actual picture of the final drawing will have a sawed out hole to insert the cable more elegantly
            - try cutting wood with an exacto knife
    - Couldn't lapse at the workshop
        - Yes to clarify I am using my school's workshop to make this passion project...
        - FS please don't kill me
    - 3D printed all parts (pins, component bracing stuff, etc.)
    - laser cutting the frames
        - Gotta love that smell of burnt wood ```:>```
        <p align="left">
        <img src="./images/IMG_20261030_003222792_HDR.jpg" width="300" height="300" alt="Laser cut frame (initial placement)">
        </p>
    - Assembling the computer/calculator/whatever you will call this thing
    <p align="left">
    <img src="./images/IMG_20261030_015234513_HDR.jpg" width="300" height="300" alt="Beginning to (re)assemble the internal circuit">
    </p>
    <p align="left">
    <img src="./images/IMG_20261030_015234513_HDR.jpg" width="300" height="300" alt="Beginning to (re)assemble the internal circuit">
    </p>
    <p align="left">
    <img src="./images/IMG_20261030_021416543_HDR.jpg" width="300" height="300" alt="Signs of life...somehow working">
    </p>
    <p align="left">
    <img src="./images/IMG_20261030_021421128_HDR.jpg" width="300" height="300" alt="the messy workspace">
    </p>

    - Video Demo <a href="https://drive.google.com/file/d/1PXX1xwDs2nfNQW8c9PEKmnLDRVlhruzG/view?usp=sharing" target="_blank">here</a>

26. Fusion | VS Code (long journal)
    - technically hours 30, 31, and 32 (spent 3 hours mixed)
        - This took awhile due to constant remeasurements
        - I love my starrett digital caliper, dial calipers make me go insane
    - Fixed the laser cut sketches to match the original design more
        - Was too lazy to add the triangle originally for the LCD screen panel
        - Added the sawed out cable hole in to the design (very arbitrarily) so that the next person doesn't go breaking their servo motor
    - Fixed the following 3D models (basically all of them)
        - Arduino uno bracer wasn't extended enough and the arduino would literally dig itself into the box when the power cable was attempted to be used
        - Most of the flagship parts had incorrect measurements...
        - The potentiometer knobs had to be widened 'cause the original diameter was 2 times too small
            - editting this made me realize that parametric designs have the annoyance of "everything breaks whne you mess around with the timeline"
            <p align="left">
            <img src="./images\スクリーンショット 2026-11-07 220115.png" width="300" height="300" alt="Editted potentiometer knobs">
            </p>
        - Fixed the servo motor horn latch 'cause I forgot every manufacturer likes to make their own proprietary one
            - the new one should fit most single horned setups (I wonder if I added too much tolerance)
        - The Pin, pin ring, servo motor latch pin insert were all editted to accomodate a set diameter of 3 mm
            - Don't ask me why it wasn't the same before
        - The servo motor bracer now attaches from the side
            - 'cause my dumb ahh, didn't realize that there was absolutely no way to insert it irl
            <p align="left">
            <img src="./images/スクリーンショット 2026-11-07 220039.png" width="300" height="300" alt="editted servo motor bracer">
            </p>
        - Breadboard holder-gripper-thingy had the most edits
            - First, The sticker underneath every breadboard actually serves a purpose for once, it is now a cushion inside the latch (which I also had to increase in scale + tolerance) so that I can put an arbitrary amount of tolerance and everything should still be fine...
            - Reinforced the pin connector with a fillet because when I first printed it, the literal slot to the pin just snapped (it was basically hanging on a thread)
        <p align="left">
        <img src="./images/スクリーンショット 2026-11-07 220008.png" width="300" height="300" alt="Keyboard launching system">
        </p>
        <p align="left">
        <img src="./images/スクリーンショット 2026-11-07 220019.png" width="300" height="300" alt="Keyboard launching system (pin system only)">
        </p>
        <p align="left">
        <img src="./images/スクリーンショット 2026-11-07 220227.png" width="300" height="300" alt="supposedly finished interior (circuits)">
        </p>
        - Off camera wood gluing at the workshop ('cause I barely have any at home)
            - Picture of the final product with all of the printed parts will arrive "shortly"
27. IRL
    - technically hours 33-34 (spent 2 hours)
    - So basically during transportation to the workshop I completely forgot to wood glue the build...
        - Long story whort when I came home it looked like this:
        <p align="left">
        <img src="images\IMG_20261112_182227263_HDR_preview.jpeg" width="300" height="300" alt="project in disaster and squisheed">
        </p>
    - For the sake of laziness and a need for some sort of adhesive that dries fast...hot glue it is!
        - Midway apparently I made the hot glue too thin and it caused a mild jam where I had to heat up a portion of teh surface to try to apply the left keyboard enclosure panel
    - Genuinely spent almost half of this time trying to find out/re-contemplating how I managed to so badly screw up the measurement of the main keyboard mechanism
        - At least I pieced together the actual component, genuinely felt like slicing the wall even morejust to reposition the motor
        - Gave up after a bit 'cause I was WAYY too tired to continue dealing with this
        <p align="left">
        <img src="images\IMG_20261112_170435160_HDR_preview.jpeg" width="300" height="300" alt="Keyboard mechanism attached">
        </p>
        <p align="left">
        <img src="images\IMG_20261112_165101456_HDR_preview.jpeg" width="300" height="300" alt="Keyboard mechanism solo">
        </p>

28. IRL
    - Technically hour 35 (spent 1 hour)
    - Yeah I finally got the motivation to come back and try to fix the broken motor
        - After almost a week ```-_-```
    - Ok so I forgot to lapse this time which was unfortunate due to the absurdity I went about fixing this motor
        - To start, the drill (the one that drills holes) and its drill bits (mainly for wood but wood and plastic are basically the same rightt) went missing...I genuinely couldn't find it
        - Instead I found another drill (the one that only uses bits to screw holes)
        - I also found a bunch of construction screws lying around of varying sizes so me and my smart 6:00pm mind though
            - What if I drilled the screws in and out in varying sizes to expand the hole...
            - Literally started trying to drill them slowly using my hand as the vice to the torque
            - I really don't know what I was thinking looking back
        - The drilling was done on the servo motor horn's second hole after a very rough guess as the how close I would need to move the main breadboard/mechanism's pin to make the actual keyboard ejector work
            - turns out the entire covering for this horn was useless 'cause it moved the pin too far out causing it to quite literally explode the box or break off whenever it tried to eject the breadboard/keyboard
            - The screws in question
            <p align="left">
            <img src="images\IMG_20261116_175924523_HDR.jpg" width="300" height="300" alt="bag of screws to drill the hole">
            </p>
        - The keyboard ejector transitioned into a keyboard locker and somewhat works as an ejector?
            - maybe I'll make the opposite side's bracket in order to get the keyboard to actually pop out evenly when I get back to this project later
        - Why is it this project always gives me such a messy workspace, like literally this
        <p align="left">
        <img src="images\bruh.jpg" width="300" height="300" alt="messy workspace aftermath">
        </p>
        - The measurements of the holes are as follows (if someone wants to model this):
        <p align="left">
        <img src="images\IMG_20261116_185517776_HDR~2.jpg" width="300" height="300" alt="Servo motor horn measurement general width">
        </p>
        <p align="left">
        <img src="images\IMG_20261116_185553493_HDR~2.jpg" width="300" height="300" alt="Servo motor horn measurement hole width">
        </p>
        <p align="left">
        <img src="images\IMG_20261116_185634792_HDR~2.jpg" width="300" height="300" alt="Servo motor horn measurement hole placement distance">
        </p>
        - This was so fun to put together...
        <p align="left">
        <img src="images\IMG_20261116_174531839_HDR.jpg" width="300" height="300" alt="Image of disattached mechanism from motor">
        </p>

        - Video demonstrations of the actual keyboard ejection/locking mechanism
        
        <video width="300" height="300" controls><source src="images\locking demonstration.mp4" type="video/mp4"></video>
        - Video demonstrations of the interior mechanisms
        
        <video width="300" height = "300" controls><source src="images\locking interior.mp4" type="video/mp4"></video>
        - One random note about the positioning of the servo horn, it should be placed parallel to the surface when it is extended in the keyboard's activated position
            - Example
            <p align="left">
            <img src="images\IMG_20261116_185953055_HDR.jpg" width="300" height="300" alt="Servo motor horn activated with better view">
            </p>

29. VS Code (Finalizing the markdown files)
    - Technically hours 36 and 37 (depending on what hackatime says honestly at the end of this)
    - Yeah basically I just condensed (or chucked) everything useful for replicating this project into BUILD.md
    - Pictures are SOO annoying to add on markdown files, there should be a Hack Club proprietary Markdown file editor that looks like Google Docs...
    - Fell asleep while writing this oops
    - Bruh hackatime was tweaking out. Windows is killing me with how many actually useful processes it's just disabling...
    - I feel like I'm just making another readme atp with build, sigh
    - Finally done with this project SMH ```:l```
    - 11/20: Used the converting software to convert all the 3MF files into STEP... https://convert3d.org/3mf-to-stp/app
    - 11/21: Apparently forgot to add prices so I spent about 20 or so minutes doing so...
    - 12/19: Porting everything to this website journal..
    <p align="left">
    <img src="images\finalImage.png" width="300" height="300" alt="Finally done image...">
    </p>



#### arivvid27:
> However long he spent making the original simplified prototype for the conversion/calculation functions
- Was unfortunately scrapped due to insufficient (RAM) memory rationing...