# PVC Dice Tower

This repository has files needed to create and adjust the template files for a Dice Tower constructed of PVC pipe and fittings.

<img src="https://github.com/oelgern/dice_tower/wiki/images/play.jpg" width=240>

Constructed dice tower in play configuration shown with 19mm dice

---

## Why

The origins the dice tower project are in my paranoia and the attraction to the idea of diceware. See https://explainxkcd.com/wiki/index.php/936:_Password_Strength for an illustration and explanation.

This led down the rabbit hole of having a physical book. See https://hackaday.com/2017/02/09/correct-horse-battery-staple-the-book/ for one such solution. I ended up printing my own and took the easy way out on the binding:

<img src="https://github.com/oelgern/dice_tower/wiki/images/book.jpg" width=320>

Now that I had a book I needed some dice. Did you know that dice aren't exactly random? See the following if you're really interested:
 * https://www.insidescience.org/news/dice-rolls-are-not-completely-random
 * https://www.dakkadakka.com/wiki/en/That's_How_I_Roll_-_A_Scientific_Analysis_of_Dice
 * https://www.awesomedice.com/blog/353/d20-dice-randomness-test-chessex-vs-gamescience/

After deciding on casino-style dice (translucent, sharp corners, and solid pips) I needed something to roll my dice fairly. This economical tower from e-bay looked like it should work:

<img src="https://github.com/oelgern/dice_tower/wiki/images/cheap_tower.jpg" width=320>

Economy dice tower shown with 16mm dice

It turns out that it really isn't a good tower. I was able to manipulate a die such that I could throw a desired roll, through the tower, about one third of the time. This was due to the dice quite often not tumbling as they slid between baffles. As I desired the larger 19mm dice, I knew that this issue would be exacerbated.

It turns out that nearly all of the readily available commercial dice towers either have a nearly identical design, are really flashy, or are rather expensive. After some time I came up with the idea of constructing my own out of PVC. The curved baffles would encourage tumbling, and as opposed to having only four baffles, I could have as many as I desired.

<img src="https://github.com/oelgern/dice_tower/wiki/images/downward.jpg" width=480>

Looking down the "barrel" of the PVC dice tower

---

## How - Templates

The dice tower templates allow quick marking of drill holes. The resulting two tabloid-sized pages are to be fastened to a 4" Schedule-40 PVC pipe. Markings on
template indicate the:
 * Ends (length) of the pipe
 * Pilot holes and full-sized holes for flat, lower baffle's support as well as standard baffles (all constructed from 1/2" PVC pipe).
 * Dice exit gate

An additional template file for the lower baffle platform (made of paneling or thin plywood) is also included.

This repository also contains the generated files for convenience.

### Steps to Create Templates

If not modifying the templates skip to step 4.

1. The output of this step is commands that can be entered into LibreCAD's command window. At the bash shell type: **bc -l body_dimensions.bc > librecad_commands.txt** 

2. Paste the following set of commands from the commands file each into their own layer in LibreCAD using the Paste Multiple Commands function:
 * Paper Outline
 * Sheet 1
 * Sheet 2

Note that the Paste Multiple Commands function is not available in the LibreCAD version in the Ubuntu repository. It is available, however, in version 2.2.0-alpha.

3. Print PDFs from LibreCAD using the following options and functions in the following order for each sheet:
 * File -> Print Preview
    * Select a scale of 1:1 in the scale drop-down menu.
    * Select the Center to page option.
 * File -> Print
    * Select Print to File (PDF) from the Name drop-down menu.
    * Select Properties.
       * Select Ledger / ANSI B from the Page size drop-down menu.
       * Select Portrait (Ledger is landscape version of Tabloid, so this puts page into Landscape-esque mode).
       * Select OK.
 * Enter an appropriate name into the Output file field.
 * Select Print.

4. Use your favorite PDF viewer to print the resulting PDF files without changing paper size or scaling.

5. Tape sheet 1--the bottom portion of the template that includes the dice exit gate--to the bottom portion of the 4" pipe. Butt the bottom edge of sheet 2 against the top edge of sheet 1 and tape to the pipe. The 4" piece should now be ready for drilling and cutting.

6. Tape the baffle template to the paneling and use a sharp knife to cut through the template paper, scoring the paneling. This scoring can be marked with a pencil to provide a very visible line for cutting out the baffle.

<img src="https://github.com/oelgern/dice_tower/wiki/images/template_attached.jpg" width=240>

---

## How - Construction

The following are the steps to construct the dice tower:

1. Cut the 4" PVC pipe body of the tower to length. This cut needs to be precise and at an exact right angle as the cut edge will be what supports the tower. It might be possible to clean this edge up with a belt sander or other sander if necessary.

2. Optionally, remove printing from PVC using 100% acetone (acetone finger nail polish remover can be found at dollar stores) and cotton balls or napkins. Be sure to use gloves when doing this as the acetone will dry your fingers out to the point of cracking in no time. This will take a lot of cotton balls and time, but the author believes the results are worth the effort.

3. Follow the procedure above to optionally modify the templates, print them out, and attach them to the tower body.

4. Drill pilot holes for each of the stairs, and cut the exit gate template to score cutting guide marks in the tower body. Then remove the template from the body.

5. 1/2" PVC pipe has an outside diameter of 0.840". Imperial spade bits can be found in 13/16" (0.813") and 7/8" (0.875"). 13/16" is definitely too small, and 7/8" is definitely too big (for sure it isn't--I cut and prepared the first body using it and had to throw it away and start over). Metric spade bits are very difficult to locally source in the US, but it doesn't matter as they make 20mm (0.787") and 22mm (0.866"). To solve this problem I used a bench grinder to grind the edge off of a 7/8" spade bit until it was small enough that a hole in the 4" fit the 1/2" pipe very snugly. I suggest using a piece of 4" scrap for the test holes, removing a small amount from both edges of the spade bit each time.
ground spade bit

6. Once you have your spade bit sized correctly, drill the holes in the body using the pilot holes.

7. Carefully cut the exit hole using the scoring you made previously as a guide. Do not cut all the way to the corners of the scoring as this will result in overshooting the corner. Instead, for the last small portion of the cut use an exacto knife to finish the cut. Note that a worn bearing in my rotary tool caused the cutting wheel to jump a couple of times when making these cuts, seriously gouging the tower body. As I result, I ended up widening my exit door by about a 1/2" to remove the sections that had gouges.

8. Cut the 1/2" PVC to length:
 * 15 * staircase baffles - 4 1/2" each
 * 4 * cage sides - 6" each
 * 1 * foot connector - 1 1/8"

9. Because the staircase baffles wouldn't be experiencing much torque or lateral force I decided to forgo using PVC primer which would leave a purple stain. I did, however, use the acetone finger nail polish (one of the two, and the main, ingredient in PVC primer) to clean and soften the edges of the glued surfaces. Glue staircase baffles in place, starting with the middle ones, as follows:
 * Using a cotton swab, apply a generous coat of acetone to the mating surface of each end of the baffle, and their corresponding holes in the body.
 * Place one end of the baffle through the hole, but not all the way to the other side.
 * Using a cotton swab, apply a small amount of pvc glue to both sides of the baffle.
 * Placing your hand into the tower body to grab the center of the baffle, push and twist the baffle into the other side, making sure it is flush with the outside of the tower body on both sides.
 * Any excess glues can be removed using a cotton swab and acetone.

10. Use the lower baffle template to cut the lower baffle platform. I used 1/8" pressboard. You'll probably want something less than 1/4" thick.

11. You'll likely find that the platform is slightly too large. Use a sander to sand down the edges required to angle the baffle into place. This will take multiple rounds of sanding and checking. Make sure that when you're done you can dry-fit a 1/2" PVC cage side into the tower body with the lower baffle platform in place.

<img src="https://github.com/oelgern/dice_tower/wiki/images/bottom_baffle.jpg" width=240>

12. Before glueing the lower baffle platform support (one of the cage sides), make sure that the lower baffle platform is in place. Because the cage could potentially experience some torque, I felt this lower baffle platform should be glued in using proper PVC primer. I glued the lower baffle platform support in place using the same procedure as used for the staircase baffle, with the addition of the primer application. I was careful to not spread the purple primer further than necessary and I also immediately followed up the glueing with acetone cleaning, using cotton swabs, to remove the small spots that inevitably resulted from the primer use.

13. To reduce the torque required to adjust the cage angle, the stubs of the lower baffle platform support that were protruding from either side of the base were sanded until a 90 degree elbow, while butted against the tower body, could swivel without too much torque. The amount of sanding performed here will depend on if you decide to install a locking pin or not. See the **Improvements** section below.

14. Glue together all pieces of the cage (excluding the lower baffle platform support) separate from the tower body. Assemble this subassembly on a flat surface to assist in getting the angles of the connections correct so that the cage will not rock. Note that the timing of the glueing and adjusting of these angles may be difficult as the glue will sit very quickly.

15. Allow the glue of the assembly to sufficiently set before installing it onto the lower baffle platform support as the subassembly needs to be flexed somewhat to perform this installation.

16. Glue the foot connector to a 90 degree elbow and dry fit the foot subassembly to the tower. The tower's hole for the subassembly is positioned such that some of the bottom of the foot will need to be removed in order for the tower to sit flat. Placing the upright tower on the edge of a table with the foot subassembly dry-fitted in place will allow you to determine how much of the foot needs to be removed. Remove less than the required amount (I used a rotary tool cutting wheel) and remove the final smaller portion with a sander (I used a belt sander) just a bit at a time, dry-fit testing each pass until the proper height was attained.

17. Glue the foot subassembly to the tower. As the subassembly was going to be butted against the tower body, the purple primer can be inconspicuously used for this connection.

18. Optionally, install a locking pin. To add further support I added this locking ring:
 * https://www.amazon.com/RanchEx-Locking-Round-Wire-Retainer/dp/B01NBIAFQA
 * I had to precisely measure and mark the drill hole as the width of the locking ring's retaining wire and the length of the lower baffle platform support protrusions made this a somewhat tight fit.
 * I place the tower on a flat table and positioned the cage at the precise angle for the normal play position.
 * After carefully manuevering the tower upside-down, making sure to not change the cage angle, I drilled the hole using a small bit.
 * I drilled the same hole using several bits, increasing the size each time to the full diameter of the locking ring shaft.
 * After cleaning up the hole with an exacto knife, I repeated the procedure for the stowed position drilling that hole on the opposite lower baffle platform support protrusion.

<img src="https://github.com/oelgern/dice_tower/wiki/images/stowed.jpg" width=240>

---

## Improvements

Having constructed this, I've thought of the following possible improvements:
 * It turns out that the dice tower is much more stable than I'd thought it'd be. So the locking pin is probably not necessary. Instead of the locking pin, less sanding of the lower baffle platform support protrusions should be performed so that there is a moderate amount of torque required to change the cage's angle relative to the tower body.
 * The amount of tumbling from a full revolution of the staircase, and 15 stairs is likely more than necessary. It is the author's opinion that a half a revolution (8 stairs, if each have the same angle relative to each other) would be more than sufficient. In addition to reducing the complexity and construction time of the dice tower design, the tower would be shorter and smaller.
