# EX.No.2.1  CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date:12.10.26

## AIM
To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE
STEP 1: Start a new design and set units
1. Open Autodesk Fusion.
2. Select File > New Design if a blank design is not already open.
3. In the Browser on the left, find Document Settings.
4. Expand it and check the units. If they are not millimeters, click the units setting and choose Change Active Units > mm.
5. Save the design with a suitable name.
6.  <img width="292" height="227" alt="Screenshot 2026-11-17 203411" src="https://github.com/user-attachments/assets/78ab2408-2504-4e0b-82b3-c6e160c1f8e8" />

STEP 2: Sketch the main block’s footprint
1. Select Create Sketch.
2. Select the XY plane. This will be the bottom face of the block.
3. Select Create > Rectangle > Two-Point Rectangle.
4. Click once near the origin to set the first corner.
5. Move the pointer diagonally and click again to set the opposite corner.
6. To enter exact dimensions, press D to start Sketch Dimension.
7. Click one rectangle edge, move the pointer away from the rectangle, and click to place its dimension. Type the block’s length and press Enter.
8. Repeat for the adjacent edge to set the block’s width.
9. Click Finish Sketch.

   
STEP 3: Extrude the main block
1. Select Solid > Create > Extrude, or press E.
2. Select the rectangular profile.
3. In the Extrude dialog, enter the block’s height under Distance.
4. Set Operation to New Body, since this is the first solid.
5. Check the preview to make sure the block grows upward from the sketch plane.
6. Select OK.
7. <img width="692" height="126" alt="Screenshot 2026-11-17 215353" src="https://github.com/user-attachments/assets/c83b2865-8fc3-4f66-99a0-f2e15b7d410d" />

STEP 4: Sketch the large circle on the front face
1. Rotate the model so you can see the large front face.
2. Select Create Sketch.
3. Select the front face of the block. Fusion will look straight at that face while you sketch.
4. Select Create > Circle > Center Diameter Circle.
5. Click on the front face where the cylinder’s center should be. In the image, it is near the middle of the face.
6. Move the pointer to draw the circle and type its diameter. Use the assignment’s value if provided.
7. To position the circle accurately, press D, select its center point, then select a face edge or reference point and enter the required distance.
8. Select Finish Sketch.


STEP 5: Extrude the large front cylinder
1. Press E or select Solid > Create > Extrude.
2. Select the circular profile.
3. Enter how far the cylinder should extend from the front face.
4. In Operation, choose Join so the cylinder becomes part of the block.
5. Check the direction arrow. The cylinder should extend outward from the block. If it points inward, flip the direction.
6. Review the preview, then select OK.

STEP 6: Sketch the small round boss on top
1. Rotate the model so the top face is visible.
2. Select Create Sketch, then select the top face of the block.
3. Select Create > Circle > Center Diameter Circle.
4. Click on the right side of the top face, as shown in the image.
5. Draw the circle and type its diameter.
6. If you have placement dimensions, press D and dimension the circle’s center from the nearby edges.
7. Select Finish Sketch.
8.<img width="437" height="522" alt="Screenshot 2026-11-17 215440" src="https://github.com/user-attachments/assets/08a0a04a-37d3-40fa-93c6-61d23b3fa199" />

STEP 7: Extrude the round boss
1. Press E.
2. Select the circular profile on top of the block.
3. Enter the boss height.
4. Set Operation to Join.
5. Check that the preview shows the boss rising above the top surface.
6. Select OK.


STEP 8: Sketch the small rectangular boss
1. Select Create Sketch and click the top face of the block.
2. Select Create > Rectangle > Two-Point Rectangle.
3. Draw a small rectangle in the left-hand area of the top face, as shown in the image.
4. Press D to set its length and width if you know them.
5. Dimension its position from the top face edges if you have those measurements.
6. Select Finish Sketch.
7.<img width="760" height="505" alt="Screenshot 2026-11-17 215516" src="https://github.com/user-attachments/assets/b0448eca-18ad-4519-96aa-b18e6131c205" />


STEP 9: Extrude the rectangular boss
1. Press E and select the rectangular profile.
2. Enter its height.
3. Set Operation to Join.
4. Review the preview to make sure the boss rises from the top face.
5. Select OK.


STEP 10: Choose a plane for the sloped feature
1. Select Create Sketch.
2. Choose a vertical plane that shows the length and height of the raised feature clearly. The XZ plane may work, depending on how you oriented the block.
3. If the sketch is difficult to place on the block, use Create > Project/Include > Project to project the block’s top edge into the sketch as a reference.
4. Select Finish Sketch only after the profile is complete.

STEP 11: Draw the sloped feature’s side profile
1. Start the sketch’s Line tool.
2. Click a point on the top surface where the raised feature begins.
3. Click a higher point to form the sloping edge.
4. Click another point to form the short, flat top.
5. Click the point where the feature returns to the block’s top.
6. Draw a final line along the top surface back to the starting point so the profile is closed.
7. Press Esc to stop drawing lines.
8. Press D to add dimensions for the feature’s height, length, and sloped edge if those values are available.
9. Make sure the outline forms a closed shaded profile, then select Finish Sketch.
10.  <img width="677" height="427" alt="Screenshot 2026-11-17 215556" src="https://github.com/user-attachments/assets/eaf1a60f-bcb2-4cab-9bd5-3e7ef88c6ff4" />
   

STEP 12: Extrude the sloped feature across the block
1. Press E to open Extrude.
2. Select the closed side-profile region.
3. Set the extrusion distance so the feature extends across the intended width of the block.
4. If it should be centered, use the Direction option such as Symmetric or Two Sides, if available.
5. Set Operation to Join.
6. Check the preview from an isometric view. The feature should sit on the top of the block, with its sloped face visible.
7. Select OK.
   
STEP 13: Inspect the model from different views
1. Use the ViewCube to check the model from the front, top, side, and isometric views.
2. Confirm that the large cylinder is on the front face and extends outward.
3. Confirm that the round boss and rectangular boss sit on top of the block.
4. Confirm that the raised middle feature has a flat top and a sloping side.
5. If a feature is on the wrong face or points in the wrong direction, use Undo or edit its sketch or feature in the Timeline.

STEP 14: Save the finished design
1. Press Ctrl+S or select File > Save.
2. Enter a clear file name.
3. Save the design in the location and format required for your assignment.


## INPUT
<img width="751" height="652" alt="Screenshot 2026-11-16 025131" src="https://github.com/user-attachments/assets/1a649d24-a61d-4057-aa4c-659c47229d56" />


## OUTPUT
<img width="1210" height="673" alt="Screenshot 2026-11-16 025312" src="https://github.com/user-attachments/assets/218c9ff2-2582-40c0-ac7a-f26102dda787" />

## RESULT: 
 Thus, the 3D model is created from given isometric drawing.
