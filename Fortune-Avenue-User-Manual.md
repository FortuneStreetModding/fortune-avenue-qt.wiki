## By NikkiWritesCode

## Table of Contents

* [Introduction](#introduction)
* [The Basics](#the-basics)
   * [Required Tiles](#required-tiles)
   * [Explanation of Global Map Values](#explanation-of-global-map-values)
   * [Map Limitations](#map-limitations)
   * [Districts](#districts)
   * [Information Tab](#information-tab)
   * [Vacant Plots](#vacant-plots)
   * [Suits](#suits)
   * [Change of Suits](#change-of-suits)
   * [Other Event Spaces](#other-event-spaces)
   * [Backstreets](#backstreets)
   * [One Way Alley Doors](#one-way-alley-door)
   * [Lifts](#lifts)
* [Position](#position)
   * [Origin Point](#origin-point)
   * [Add Square](#add-square)
   * [Table of 64](#table-of-64)
   * [Example Workflow](#example-workflow)
* [Waypoints](#waypoints)
* [Advanced Pathing](#advanced-pathing)
   * [Angular Maps](#angular-maps)
   * [One-Way Streets](#one-way-streets)
* [Conclusion](#conclusion)
* [Next Steps](#next-steps)

## Introduction
This guide was originally written by @TigerHelper on the GameFAQs forum. We have converted this document to Wiki format, and in the process, we have rewritten it for accuracy, clarity, and suitability to the new format. If something is unclear and you would like to refer to the original document, you can find the original upload here, on [Google Drive](https://drive.google.com/file/d/1Vmd0CPar7lAUAWDIMNAJNdf28069aE16/view?usp=sharing).

## The Basics
### Required Tiles 
To get a map to work, you will always need at least one of each of the following:

<table>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--000.jpg"></td>
   <td>A Bank tile</td>
</tr>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--001.jpg"></td>
   <td>A Take-A-Break tile</td>
</tr>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--002.jpg"></td>
   <td>An Arcade tile</td>
</tr>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--003.jpg"></td>
   <td>A Boon tile</td>
</tr>
</table>

The **Bank** square will automatically appear as Square ID 0. _(The number in the upper-right corner of the tile is its ID number.)_ These squares are required because chance cards depend on them: for example, Card 45 will warp you to the **Take-A-Break** space if you roll a 1, 3, or a 5, but will warp you to an **Arcade** square if you roll a 2, 4, or a 6. Similarly, Card 125 may warp you to a **Boon** square, depending on your dice roll.

### Explanation of Global Map Values
<table>
<tr>
   <td width = 150em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--009.png"></td>
   <td><b>Initial Cash</b> is the amount of Ready Cash each player begins the game with. It can be set to any value between 0 and 65,000.</td>
</tr>
<tr>
   <td width = 150em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--063.jpg"></td>
   <td><b>Target Amount</b> is the Net Worth required to win the game on this map. This value is actually unused by the game.</td>
</tr>
<tr>
   <td width = 150em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--007.png"></td>
   <td><b>Base Salary</b> is the minimum amount your character will receive for bringing all Suits to the bank.</td>
</tr>
<tr>
   <td width = 150em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--008.png"></td>
   <td><b>Salary Increment</b> is the number added to Base Salary for each level reached. For example, if your Base Salary is 500 and your Salary Increment is 200, then Level 1 would be 700, Level 2 would be 900, Level 3 would be 1100, and so on.</td>
</tr>
<tr>
   <td width = 150em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--062.jpg"></td>
   <td><b>Maximum Dice Roll</b> is the highest number that players can roll on your map. This number can be any whole number less than 9. (Note: the number *can* be 9, but this setting is known to crash the game.)</td>
</tr>
</table>

### Map Limitations
**Limitations** are important to keep in mind as going over these limits can cause the game to freeze.

Each map must have:
* Fewer than 85 tiles
* Fewer than 12 districts
* No fewer than 3, and no greater than 6, properties or vacant plots per district.

Additionally, each square must not be linked with more than four other directions, or [Waypoints](#waypoints) will crash.

### Districts
<table>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--012.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--013.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--014.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--015.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--016.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--017.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--018.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--019.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--020.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--021.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--022.png"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--023.png"></td>
   </tr>
   <tr>
      <td width = 200em, align=center><b>A</b></td>
      <td width = 200em, align=center><b>B</b></td>
      <td width = 200em, align=center><b>C</b></td>
      <td width = 200em, align=center><b>D</b></td>
      <td width = 200em, align=center><b>E</b></td>
      <td width = 200em, align=center><b>F</b></td>
      <td width = 200em, align=center><b>G</b></td>
      <td width = 200em, align=center><b>H</b></td>
      <td width = 200em, align=center><b>I</b></td>
      <td width = 200em, align=center><b>J</b></td>
      <td width = 200em, align=center><b>K</b></td>
      <td width = 200em, align=center><b>L</b></td>
   </tr>
</table>

### Information Tab
<table>
   <tr>
      <td width = 200em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--010.png"></td>
      <td>To set the <b>District</b> of the Shop or Vacant Plot, enter a number <b>between 0 and 11</b> into the <b>District / Destination Square ID</b> field.</td>
   </tr>
   <tr>
      <td width = 200em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--011.png"></td>
      <td>The property then can be configured via the <b>Shop Model dropdown</b>. Click on <b>(empty)</b> and select something in the scrolling list. Doing so will automatically fill the <b>Initial Value</b>, <b>Initial Shop Payment Price</b>, and <b>Yield</b> fields.</td>
   </tr>
   <tr>
      <td width = 200em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--024.png"></td>
      <td>Though the fields are filled automatically, both the <b>Initial Value</b> and the <b>Initial Shop Payment Price</b> fields can be modified independently from here.</td>
   </tr>
</table>

### Vacant Plots
<table>
   <tr>
      <td width = 100em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--025.jpg"></td>
      <td><b>Vacant Plots</b> do not need a Shop Model entry -- simply leave it set to <b>(empty)</b>.</td>
   </tr>
</table>

### Suits
When a player walks over these squares, they obtain the associated suit. When a player lands on these squares, they are allowed to choose a chance card.
<table>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--027.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--028.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--029.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--030.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center>Suit: Spade</td>
      <td width = 200em, align=center>Suit: Heart</td>
      <td width = 200em, align=center>Suit: Diamond</td>
      <td width = 200em, align=center>Suit: Club</td>
   </tr>
</table>

### Change of Suits
When a player walks over these tiles, they are granted the suit shown. In addition, the suit shown changes to the next shape in order. The shapes change in the order shown, from left to right: **Spade becomes Heart**, **Heart becomes Diamond**, **Diamond becomes Club**, and **Club becomes Spade** again. Just like the usual Suit square, a player is allowed to choose a chance card when they land on this space.
<table>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--031.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--032.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--033.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--034.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center>Change of Suit: Spade</td>
      <td width = 200em, align=center>Change of Suit: Heart</td>
      <td width = 200em, align=center>Change of Suit: Diamond</td>
      <td width = 200em, align=center>Change of Suit: Club</td>
   </tr>
</table>

### Other Event Spaces
The below spaces require specific settings when being added to your board. These settings are:

<table>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--042.png"></td>
      <td><b>District / Destination Square ID</b>: 255<br><br>
          <b>Shop Model</b>: (empty)<br><br>
          <b>Initial Value</b>: 65535<br><br>
          <b>Initial Shop Payment Price</b>: 65535<br><br>
      </td>
   </tr>
</table>

<table>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--026.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--035.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--036.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--037.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center>Venture</td>
      <td width = 200em, align=center>Take-A-Break</td>
      <td width = 200em, align=center>Boon</td>
      <td width = 200em, align=center>Boom</td>
   </tr>
</table>

The **Venture** square allows a player to choose a Chance Card upon landing. The **Take-A-Break** square closes your shops until next turn. Players who land on the **Boon** square obtain a dividend of 25% on all other players' sells until the next turn, and the **Boom** square is similar, but the dividend is 50%.

<table>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--038.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--039.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--040.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--041.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center>Stockbroker</td>
      <td width = 200em, align=center>Roll Again</td>
      <td width = 200em, align=center>Arcade</td>
      <td width = 200em, align=center>Cannon</td>
   </tr>
</table>

When a player lands on the **Stockbroker** square, they are allowed to buy stocks. When a player lands on the **Roll Again** square, they are granted another dice roll and are allowed to move again. The **Arcade** square, upon a player landing on it, allows the player to play one of three mini-games to win money, and the **Cannon** square sends you to the square of an opponent of your choice.

### Backstreets
<table>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--043.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--044.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--046.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--045.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--047.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center><b>A</b></td>
      <td width = 200em, align=center><b>B</b></td>
      <td width = 200em, align=center><b>C</b></td>
      <td width = 200em, align=center><b>D</b></td>
      <td width = 200em, align=center><b>E</b></td>
   </tr>
</table>

**Backstreets** are very useful in spicing up your maps. Five of them are available: **A**, **B**, **C**, **D**, and **E**. These squares are teleporters that take you to any space you specify, other than another Backstreet. (Doing this will crash your game!)

To specify where the character is teleported, fill the District / Destination Square ID field with the Square ID of the space you're aiming for.

### One Way Alley Door

<table>
   <tr>
      <td width = 200em, align = center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--048.jpg"></td>
      <td width = 200em, align = center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--049.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align = center>Entrance<br><i>(A, B, C, D)</i></td>
      <td width = 200em, align = center>Exit</td>
   </tr>
</table>

The (A, B, C, D) designation means that you can have up to four One Way Door Entrances in your map, and up to as many Exits as you have Entrances. (Fewer Exits than Entrances does work as long as that additional Entrance still leads to an Exit.)

The Entrance square requires that the Square ID of the Exit is set in its Destination Square ID / District field to function. The Exit, in turn, **requires the District to which it is linked to be set in its Destination Square ID / District field**.

<table>
   <tr>
      <td width = 200em, align = center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--048.jpg"></td>
      <td width = 200em, align = center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--049.jpg"></td>
   </tr>
   <tr>
      <td width=200em, align=center>District: 4<br>Square ID: 32</td>
      <td width=200em, align=center>District: 6<br>Square ID: 56</td>
   </tr>
   <tr>
      <td width=200em, align=center>Destination Square ID / District field: 56</td>
      <td width=200em, align=center>Destination Square ID / District field: 6</td>
   </tr>
</table>

### Lifts

**Lifts** are not fully understood and are outside the scope of this guide until more is learned about their implementation.

## Position
### Origin Point
When you create a new map, your Bank is located on coordinate (0,0), the **origin point**. This point is a vector, where the first number represents X and the second number represents Y. It is easiest to leave the Bank on its origin point, however, there is no limitation for this. You are free to move the Bank as you see fit, though moving it will often cause more calculation to be needed in the long run.

Given that each space has a size of 64x64, this means that a [Table of 64](#table-of-64) is helpful when positioning your tiles.

### Add Square
<table>
   <tr>
      <td width = 200em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--052.png"></td>
      <td>The <b>Add Square</b> button will add a square at location (0,0). This will overlap if your Bank is still at its [origin point](#origin-point), so it is up to you to move it using the Position (X, Y) boxes.</td>
   </tr>
</table>

<table>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--050.png"></td>
      <td><b>X</b> represents <b>Longitude</b>, or <b>Horizontal</b> movement.<br><b>Y</b> represents <b>Latitude</b>, or <b>Vertical</b> movement.</td>
   </tr>
</table>

<table>
   <tr>
      <td align = center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--053.jpg"></td>
   </tr>
   <tr>
      <td align = center><i><sub>The Add Square / Bank overlap...</sub></i></td>
   </tr>
</table>

When you click on **Add Square**, the new square is placed at (0,0). The next available ID is given to it as well. In the above case, it was given an ID of 35. From here, you can move it wherever you would like next to another square, keeping in mind the aforementioned [limitations](#map-limitations).

### Table of 64
Since squares are 64x64, this table is a helpful reference tool for positioning new squares in a gridlike fashion.

<table>
   <tr>
      <td>64 X 1 = <br><b>64</b></td>
      <td>64 X 2 = <br><b>128</b></td>
      <td>64 X 3 = <br><b>192</b></td>
      <td>64 X 4 = <br><b>256</b></td>
      <td>64 X 5 = <br><b>320</b></td>
      <td>64 X 6 = <br><b>384</b></td>
      <td>64 X 7 = <br><b>448</b></td>
      <td>64 X 8 = <br><b>512</b></td>
      <td>64 X 9 = <br><b>576</b></td>
      <td>64 X 10 = <br><b>640</b></td>
   </tr>
   <tr>
      <td>64 X 11 = <br><b>704</b></td>
      <td>64 X 12 = <br><b>768</b></td>
      <td>64 X 13 = <br><b>832</b></td>
      <td>64 X 14 = <br><b>896</b></td>
      <td>64 X 15 = <br><b>960</b></td>
      <td>64 X 16 = <br><b>1024</b></td>
      <td>64 X 17 = <br><b>1088</b></td>
      <td>64 X 18 = <br><b>1152</b></td>
      <td>64 X 19 = <br><b>1216</b></td>
      <td>64 X 20 = <br><b>1280</b></td>
   </tr>
   <tr>
      <td>64 X 21 = <br><b>1344</b></td>
      <td>64 X 22 = <br><b>1408</b></td>
      <td>64 X 23 = <br><b>1472</b></td>
      <td>64 X 24 = <br><b>1536</b></td>
      <td>64 X 25 = <br><b>1600</b></td>
      <td>64 X 26 = <br><b>1664</b></td>
      <td>64 X 27 = <br><b>1728</b></td>
      <td>64 X 28 = <br><b>1792</b></td>
      <td>64 X 29 = <br><b>1856</b></td>
      <td>64 X 30 = <br><b>1920</b></td>
   </tr>
   <tr>
      <td>64 X 31 = <br><b>1984</b></td>
      <td>64 X 32 = <br><b>2048</b></td>
      <td>64 X 33 = <br><b>2112</b></td>
      <td>64 X 34 = <br><b>2176</b></td>
      <td>64 X 35 = <br><b>2240</b></td>
      <td>64 X 36 = <br><b>2304</b></td>
      <td>64 X 37 = <br><b>2368</b></td>
      <td>64 X 38 = <br><b>2432</b></td>
      <td>64 X 39 = <br><b>2496</b></td>
      <td>64 X 40 = <br><b>2560</b></td>
   </tr>
   <tr>
      <td>64 X 41 = <br><b>2624</b></td>
      <td>64 X 42 = <br><b>2688</b></td>
      <td>64 X 43 = <br><b>2752</b></td>
      <td>64 X 44 = <br><b>2816</b></td>
      <td>64 X 45 = <br><b>2880</b></td>
      <td>64 X 46 = <br><b>2944</b></td>
      <td>64 X 47 = <br><b>3008</b></td>
      <td>64 X 48 = <br><b>3072</b></td>
      <td>64 X 49 = <br><b>3136</b></td>
      <td>64 X 50 = <br><b>3200</b></td>
   </tr>
</table>

### Example Workflow

<table>
   <tr>
      <td>1. Let's begin with a blank map, having only a Bank:</td>
   </tr>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--054.jpg"></td>
   </tr>
</table>

<table>
   <tr>
      <td>2. Add a square. This square will be given Square ID 1.</td>
   </tr>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--055.png"></td>
   </tr>
</table>

<table>
   <tr>
      <td>3. Move the square by dragging it with the mouse or directly entering the coordinates.</td>
   </tr>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--056.jpg"></td>
   </tr>
</table>

<table>
   <tr>
      <td>4. Fill out the other fields in the <a href="#information-tab">Information tab</a>. This includes District, Shop Model, Initial Value, and Initial Shop Payment Price.</td>
   </tr>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--057.jpg"></td>
   </tr>
</table>

Repeat this process for all the squares you would like on your map. When you've got a map built, you're ready to give it [Waypoints](#waypoints).

## Waypoints
You've now put together a map. Great job! But something is still missing: **Waypoints**.

<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--058.jpg">

**Waypoints** are the pathing system of the game. Autopathing is a feature in Fortune Avenue, but it is not good enough on its own to support the most complex maps. The following are working Waypoints. Notice that the Bank square is highlighted, given the white border around its edges.

<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--059.jpg">

The Bank here has an ID of 0. Its Waypoints are configured such that players entering from Square 1 are able to exit toward Square 3 and vice versa. **Both Waypoint entries are needed for two-way travel**, and it follows that **one-way streets can be created by omitting one of those Waypoint entries**. This Waypoint system needs to be applied to every square on the entire map.

For each Entry Square ID, try to enter the Destination Square IDs in sequential order, from lowest to highest. This is because **255 represents a deactivated path**. 

Waypoints are not needed between two [Backstreets](#backstreets) since these squares are teleport squares, not pathing ones, and are governed instead by the Destination Square ID field. 

## Advanced Pathing
### Angular Maps
To make a map look more angular like this one, you will need your positioning to be a little less...gridlike. To achieve this, exploit a subtle rule: as long as one of the parameters is 64 over from the last one (either X or Y, it does not matter), the other direction doesn't have to be -- it can be between 0 and 64 to create more angular looking maps like this one:<br>
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--060.jpg"><br>

### One-Way Streets
In addition to allowing back-and-forth travel, you can also create **One-Way-Streets**! You can do this by implementing only _one_ of the usual Waypoints (as opposed to both of them).<br>
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--061.jpg"><br>
When you implement One-Way Streets, you can do far more complex maps!

## Conclusion
Now you have all the tools you need to make your own custom Fortune Street maps!!

## Next Steps
If you would like to learn how to create custom 3D environments, continue forward with our guide, [Creating Custom Environments with Blender and BrawlCrate](#Creating-Custom-Environments-with-Blender-and-BrawlCrate)!

If you would like to learn how to create custom music to pair with your new map, continue forward with our guide, [Creating Custom Looping Music with Audacity and BrawlCrate](Creating-Custom-Looping-Music-with-Audacity-and-BrawlCrate)!

If you need help with anything, feel free to reach out! The best place to reach out is on Discord: there are several active communities that can help with the various aspects of mod-making.

**Custom Street on Discord:**\
<https://discord.gg/DE9Hn7T>

**Additional Fortune Street discussion:**\
<https://gamefaqs.gamespot.com/boards/632973-fortune-street>