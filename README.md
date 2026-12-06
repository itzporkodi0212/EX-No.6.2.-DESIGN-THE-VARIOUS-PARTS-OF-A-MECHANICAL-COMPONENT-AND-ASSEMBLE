# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:04/12/2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
Steps
New Design, set the units to mm, and save it as Chair.
Seat
Create a sketch on the XY (top) plane.
<img width="650" height="852" alt="create sketch" src="https://github.com/user-attachments/assets/4cb2e54d-ff58-4748-9b88-54b316535035" />

Draw a Center Rectangle at the origin, 47 wide (X) × 55 deep (Y).
Press E and extrude 6 mm.
Use Construct → Offset Plane at 40 mm first if you want the seat at its true height. Otherwise extrude the seat now and set the height in step 3.

Legs
Create a sketch on the underside of the seat.
Draw a 6 × 6 square at each of the four corners, flush with the seat edges.
Press E and extrude all four squares 40 mm downward with Join.
The seat top is then at height 46.
Back posts
Create a sketch on the side face of the seat (the face at the left edge of the 47 width).
Draw the post as a parallelogram: the base is the 6 wide back edge of the seat top. Go straight up 56, but shift the top 9 toward the back, so the post leans backward.
Press E and extrude 6 mm inward (toward the seat) with Join.
Use Create → Mirror to copy the post to the other side, with the YZ mid-plane as the mirror plane.
<img width="588" height="338" alt="Screenshot 2026-12-01 091201" src="https://github.com/user-attachments/assets/7f7d21ed-2f30-43ba-afea-9d15834448e1" />

Top corners
Use Fillet (F) on the top edges of the posts. Apply R3 to the outer corner and R2 to the inner corner, as marked on the side view.
<img width="772" height="385" alt="fillet" src="https://github.com/user-attachments/assets/cefa5a26-e34a-4350-8402-0d3d18e0775b" />

Back rails
Create a sketch on the YZ mid-plane.
Use Project → Include on the slanted edges of one post, so the rail follows the lean.
Draw horizontal lines at 20 and 24 above the seat top for the lower rail, and at 40 and 44 for the upper rail. Close each one between the projected post edges.
Press E, set the distance to 35 mm with Symmetric (full length), and use Join. The rails then run exactly between the inner faces of the posts.
Finish
<img width="740" height="212" alt="finish sketch" src="https://github.com/user-attachments/assets/2983301d-d20b-4a2a-ad5e-72ed4463df92" />

Set the view cube to Home (isometric).
Apply a wood appearance with A if you like.

Drawing sheet (if your lab requires it)
Go to File → New Drawing → From Design.
Add the front, side and isometric views, then dimension them (35, 43, 64, 6, 40, 56, 12, 4, 16, 4, 20).

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="983" height="692" alt="Screenshot 2026-12-06 154530" src="https://github.com/user-attachments/assets/8e022607-46c5-4e15-84c6-ec79c95a678c" />
<img width="993" height="683" alt="Screenshot 2026-12-06 153815" src="https://github.com/user-attachments/assets/553a9cc3-376d-41e1-9d4d-598bf2dc6404" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
