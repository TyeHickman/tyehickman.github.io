---
title: "Droidsmithin' Vibe"
summary: Building T3-M4's head as an over-engineered Raspberry Pi case, and learning where AI-assisted CAD still needs real measurements and print tests.
pathways:
  - robotics
  - creative-practice
---

When I tried to explain to my wife why I needed to build a droid, I came up with a handful of things it could do. A Raspberry Pi could already do most of them. I still wanted the droid.

I’ve played *Knights of the Old Republic* I and II for literal decades. If I had a ship of my own, it’d probably be the Ebon Hawk, defunct murder droid in the closet and everything. Funny thing is, I barely took T3-M4 out on my early playthroughs. Why bring the little utility droid when you could bring another lightsaber? To be fair, a whole party hacking away at things does get combat over pretty quick. It took me a few years to give the little guy and his toolkit their due.

In December 2026, talk of a Game Awards reveal picked up around the same time a few alleged remake screenshots surfaced, including one that appeared to show HK-47 on Tatooine. The images reportedly came from Aspyr’s shelved build, and the reveal was still a rumor when they surfaced. Apparently a grainy glimpse of the murder droid is enough to get me thinking about the Ebon Hawk again. [Reporting on the alleged screenshots](https://twistedvoxel.com/star-wars-kotor-remake-screenshots-leak/)

When I got my Ender 3 Pro, all those old Star Wars words came back. Slicer. Droidsmith. Meatbag. I felt like I could print just about anything on that little bed slinger. Then I spent enough of my printing time leveling the bed that learning CAD kept slipping down the list. How could I sit down and learn CAD when this bed *had to be leveled*?

Whatever. That’s an excuse. I sold the Ender to a friend, and the idea of printing T3 kept rolling around in my central processor.

## A very elaborate Raspberry Pi case

Then my wife upgraded my maker lifestyle with a Bambu Lab P2S. It outclasses my old setup *by a damn sight*. Around the same time, I dug up an old STL of a T3-M4 miniature. I couldn’t tell you what I downloaded it for. I loaded it into ChatGPT on my phone and had a rough plan within minutes. Build the head first, give it a few sensors, and run the whole thing off wall power. If I stopped there, I’d still have a very nice Pi case that looks like T3.

I used Chat to talk through what I wanted and Codex to make changes in Fusion. The miniature gave me the shape. Over several passes, the head picked up a removable camera cartridge, a bay for a circular display, and access panels. A panel looks simple when you’re staring at the outside of a droid. Put a circuit board behind it and suddenly you care which way the panel comes off and whether you can get a screwdriver in there.

The camera taught me how much I was leaving out when I said “make it fit.” An early pass used a corner of the camera board to position it. The board fit, but the lens was off-axis. A later pass lined it up using the optical center from the manufacturer’s drawing. Here’s how I’d ask for that pass now.

> Use the camera STEP model and the manufacturer’s drawing. Align the lens center with the opening in T3’s eye. Keep the outer shell as it is. Show me where the ribbon cable exits and whether I can reach its latch with the camera installed. Flag any dimensions you still need me to measure.

That gives me something to check. I can cut a section view through the assembly in Fusion and follow the path from the lens to the opening. I can check for interference and look at how the cartridge comes out with its neighbors installed. I still have to get my hands on the real cable and see how it behaves. Just enough to be dangerous, with a growing list of things to measure.

## Print the seam first

Before I print four shell sectors, I want to print a small section of the joint. A test piece like that is called a coupon. Mine will have the same curve and wall thickness as the shell, and I’ll print it in the same orientation. The plan is to try **0.25, 0.35, and 0.45 mm** of clearance around the piece that lines up the seam. I’ll put the numbers right on the prints so I can tell them apart after they come off the plate.

I want a seam that goes together by hand, sits flush, and holds its fit after I’ve taken it apart a few times. I’ll write down which filament and slicer profile I used, including layer height and orientation. If I turn the part on the plate or switch filaments later, I can rerun a coupon before committing to another set of shell pieces.

Gray PETG is the current plan for the shell and supports. The translucent purple PETG goes where I want light to come through. The camera and distance sensor get separate open apertures. If I add protective windows later, I can test what each sensor does with and without its cover. “Looks clear to me” is a pretty loose spec for the eye of a droid.

## What I’d put online

I can share the design decisions and the awkward bits as this unofficial fan build takes shape. A printable release is a milestone of its own. I’d want to give someone the files from a specific Fusion revision, the print settings I used, the hardware they’ll need, and the order I assembled it in. If a seam only fit after I filed it down, that belongs in the notes too. I also need to track down the original miniature’s creator and verify what I have permission to redistribute before including the mesh or files derived from it.

For now, I’m still building an over-engineered Pi case. I thought the bottom needed a hole for some wires. Now I’m figuring out how to carry the weight through an internal frame, where the wires go when the head turns, and how much of the body I need to draw before I can answer either question.

Apparently that’s how I get a whole droid.

_Editorial note: This is a living build essay. Update the relevant section when test results or design decisions change the story, and date substantial revisions. The Fusion prompt is a reconstructed example._
