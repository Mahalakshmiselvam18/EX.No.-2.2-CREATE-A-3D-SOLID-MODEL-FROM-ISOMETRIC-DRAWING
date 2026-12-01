# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :01-12-2026

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP-1: Set up the design

Open Fusion 360 and start a new design.
Set the units to mm and save the file as Ex 2.2.

STEP-2: Sketch the base plate

Select Create Sketch and pick the XY (top) plane.
Draw a vertical centerline, then two circles of R18 with their centres 56 mm apart on it.
Join them with tangent lines on both sides to form the slot shape.
Click Finish Sketch.

STEP-3: Extrude the base

Press E and select the slot profile.
Enter the base thickness (about 8 mm) and press Enter.

STEP-4: Cut the base holes

Create a sketch on the top face of the base.
Draw two Ø20 circles at the centres of the rounded ends.
Extrude them with the Cut operation, using All or Through.

STEP-5: Sketch the vertical block

Create a sketch on the top face of the base.
Draw a 40 mm wide rectangle across the middle of the slot, using the dimensions from the top view.
Finish the sketch and extrude it 22 mm upwards with Join.

STEP-6: Add the sloped rib

Create a sketch on the Right plane (side view).
Draw a triangle that starts at the left end of the base and rises to the top of the block.
Extrude it 40 mm symmetrically so it matches the block width, with Join.

STEP-7: Draw the arm

Create a sketch on the top face of the block.
Draw the arm profile running to the right, tapering with tangent lines towards the round boss.
Extrude it to the arm height shown in the front view with Join.

STEP-8: Add the top boss

Create a sketch on the top face of the arm.
Draw the Ø40 circle at the boss centre, then extrude it 10 mm upwards with Join.

STEP-9: Drill the boss hole

Sketch a Ø20 circle at the centre of the boss.
Extrude with Cut through the full height of the boss and arm.

STEP-10: Check the model

Use the Measure tool to confirm the overall height of 40 mm and length of 83 mm.
Rotate the model and compare it with the isometric view.

STEP-11: Create the drawing sheet

Go to File > New Drawing > From Design and choose ISO, A3, 1:1.
Insert the Front, Top, Right and Isometric views.
Add dimensions and centrelines, and fill in the title block (Ex 2.2).
Export as PDF.
## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

Output:
<img width="1503" height="1046" alt="edm 2 2" src="https://github.com/user-attachments/assets/c8fc2dad-9b42-4eff-8513-e457e03c3ace" />

## RESULT: 
Thus, the 3D model is created from given isometric drawing.


