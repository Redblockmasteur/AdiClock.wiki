
# 📜 Welcome to the AdiClock build tutorial
In this section you will find all the necessary information to build your very own Adiclock!

## 🧱 Table of material
    +----+---------------+----------+----------------------------------------------------------+
    | n° |     Name      | Quantity |                           Note                           |
    +----+---------------+----------+----------------------------------------------------------+
    |  1 | SG90          |       35 | Servo motor                                              |
    |  2 | Segment       |       35 | 3D print segment.stl                                     |
    |  3 | Holder        |       35 | 3D print holder.slt                                      |
    |  4 | Base board    |        5 | Size 390x200*10mm place holes according to baseboard.dxf |
    |  5 | PCA9685       |        3 | See code to place solder bridge                          |
    |  6 | M4X20         |       70 | Used to secure the holder to the base board              |
    |  7 | M4 nuts       |       70 | Used to secure the holder to the base board              |
    |  8 | M3X8          |       40 | Used to secure the stud to the base board                |
    |  9 | angle bracket |       20 | Used to secure the stud to the base board                |
    | 10 | 5V 20W PSU    |        1 | Used to power the clock                                  |
    | 11 | ESP 32        |        1 | Controls everything                                      |
    +----+---------------+----------+----------------------------------------------------------+

## 🛠️ Tools
### Necessary
* Small flat head screwdriver
* Philips head screwdrivers
* Soldering iron + soldering essentials
* Black paint or black spray paint can
* Yellow vinyl
* Utility knife
* Wire cutters
* Wire Stripers
* Wood saw
* Drill with small wood drill bit
* 3D printer

### Nice to have
* Laser cutter or CNC machine
* Automated vinyl cutter / sticker maker

# 🏗 Assembly
## 1. 🔧 Print or build the segments and holders according to segment.slt or segment.pdf paint them if necessary
## 2. 🔩 Assemble the segments and holders according to [Segment assembly part list.pdf](https://github.com/Redblockmasteur/AdiClock/blob/main/blueprints/Segment%20assembly%20part%20list.pdf)
## 3. 🪚 Cut 5 baseboard according to [baseboard.pdf](https://github.com/Redblockmasteur/AdiClock/blob/main/blueprints/baseboard.pdf). 
### Use a CNC machine or laser cutter to make life easier
## 4. 🖌️ Paint the base board in the colors of your choice 
## 5. Apply the vinyl on the exposed side of all 35 segments
## 6.🔩 Bolt the complete segments to the base board
### Take time to pass the wires before bolting
## 7. 🪛 Screw the PCA9685 to the back of the baseboard
### If you want to reuse our code be sure to report to [AdiClock part list.pdf](https://github.com/Redblockmasteur/AdiClock/blob/main/blueprints/AdiClock%20part%20list.pdf).
## 8. 🔌 Plug all servos to theirs respective driver.
### To see were the servos are connected use the picture below
![Servo mumbering](https://github.com/Redblockmasteur/AdiClock/blob/main/img/mumbering%20schematics.png)

Apply this principle to the first and last too modules. Wire the middle one last and use the same numbering scheme from 1 to 7