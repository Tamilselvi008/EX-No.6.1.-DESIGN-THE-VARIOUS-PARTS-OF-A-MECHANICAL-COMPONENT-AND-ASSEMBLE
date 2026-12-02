# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:18-11-2026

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
### 1. Start a Hybrid Design

1. Create a new Fusion design.
2. Choose **Hybrid Design** as the design type. 
3. In **Document Settings**, set the units to **mm**.
4. Save the file with a clear name before building the parts.
<img width="1920" height="1004" alt="Screenshot (427)" src="https://github.com/user-attachments/assets/90b54d94-f2d5-4e6d-86e9-a00ba7312ad4" />

### 2. Sketch and extrude the base plate

1. Activate the root component.
2. Start a sketch on the **XY plane**.
3. Use **Line** to draw the outside profile, closing the shape.
4. Add the dimensions that can be read:
   - Side sections: **30.30 mm**
   - Upper vertical offset: **14.10 mm**
   - Lower vertical offset: **17.60 mm**
   - Sloped edge: **20.00 mm**
   - Lower hole spacing: **22.00 mm**, centered on the vertical axis
5. Use **Circle** to add the large center opening at **Ø17.00 mm**.
6. Add the six small holes at **Ø3.00 mm**. Place their centers using the sketch dimensions and alignment.
7. Apply horizontal, vertical, coincident, and symmetry constraints as appropriate. Fully constrain the profile and hole locations where the dimensions are known.
8. Finish the sketch.
   <img width="1920" height="1080" alt="Screenshot (461)" src="https://github.com/user-attachments/assets/5825bcc2-cc37-498e-9a51-519657b4a42c" />

9. Select the plate profile and choose **Extrude**.
10. Set the distance to **3 mm** and the operation to **New Component**. Confirm the extrusion.
11. Rename the component **Base Plate**. Hide the sketch if it obscures the part; keep the base plate visible.

<img width="1920" height="1080" alt="Screenshot (463)" src="https://github.com/user-attachments/assets/2f3679c2-b2d2-45f3-8300-38a22cd7a5b0" />

### 3. Create the spur gear with the add-in

1. Start a sketch on the same plane used for the base layout.
2. Open **Utilities → Scripts and Add-Ins**, select **SpurGear**, and run it. 
3. Enter the values :
   - Part name: **Spur Gear 24 teeth**
   - Standard: **Metric**
   - Pressure angle: **20°**
   - Module: **12.70 mm**
   - Number of teeth: **24**
   - Backlash: **0.00 mm**
   - Root fillet radius: **2.00 mm**
4. Confirm the gear preview and click **OK**.
 <img width="1920" height="1080" alt="Screenshot (465)" src="https://github.com/user-attachments/assets/053102ee-63b2-4fc3-982a-a9caede5eb2b" />

6. If the add-in creates a sketch profile, finish the sketch and extrude the gear to the thickness specified in your assignment. 
7. Ensure the gear is a separate component. Rename it **Spur Gear 24 teeth**.
8. Position its center at the intended shaft or pivot location on the base. Hide it temporarily if needed while creating other parts.
<img width="1920" height="1080" alt="Screenshot (466)" src="https://github.com/user-attachments/assets/0852ed90-720d-4a33-9c61-1265c32713d1" />

### 4. Create the small screw cylinder

1. Create a new component named **Screw Cylinder**.
2. Extrude using **New Component** if Fusion offers that operation; otherwise create a new component first and model the body inside it.
3. Rename the body and component clearly.
4. Hide the screw cylinder while you work on the next component.
<img width="1920" height="1080" alt="Screenshot (467)" src="https://github.com/user-attachments/assets/e5fb6ecf-8e9c-4882-b8d3-6df90e920650" />
<img width="1920" height="1080" alt="Screenshot (468)" src="https://github.com/user-attachments/assets/7b3f2009-2cba-4fb6-9b08-8707c36684f5" />

### 5. Create the lower extension

1. Create a new component named **Lower Extension**.
2. Start a sketch on the plane shown in the step images.
3. Draw the extension outline with **Line** and **Circle** tools.
4. For the two-hole link, use:
   - Pivot center spacing: **31.00 mm**
   - End holes: **Ø3.00 mm**
   - End pads: **Ø9.00 mm**,
5. For the angled-arm profile shown in another screenshot, use:
   - Pivot holes: **Ø3.00 mm**,
   - End radius: **R5.00 mm**
   - Included angle: **157.7°**
   <img width="1920" height="1080" alt="Screenshot (469)" src="https://github.com/user-attachments/assets/ded97924-b2ef-4299-b041-40ddd7ce14b3" />

 
6. Finish the sketch and extrude to the specified thickness as a new component.
7. Rename the component and hide it temporarily.
<img width="1920" height="1080" alt="Screenshot (470)" src="https://github.com/user-attachments/assets/4d8143a4-09f5-467d-a8d8-9e0cb80deb05" />


### 6. Copy the screw and lower extension

1. In the Browser, select the **Screw Cylinder** component and use **Copy**.
2. Use **Paste New** if you need an independent screw component that can be positioned or edited separately.
3. Repeat for the **Lower Extension**.
4. Rename each copy so it is easy to tell which instance is which, for example **Screw Cylinder:2** and **Lower Extension:2**.
5. Turn visibility back on for the parts needed in the assembly.
<img width="1920" height="1080" alt="Screenshot (471)" src="https://github.com/user-attachments/assets/45f85b02-5ed8-47f9-a4a5-e9405fed655a" />

### 7. Position and assemble the parts

Use **Assemble → Joint** to position components and set their allowed motion. 

1. **Ground the base plate.** Right-click the Base Plate component in the Browser and choose **Ground** or **Ground to Parent**.
2. Place the gear over its intended base pivot. Start a joint, select the gear’s center bore and the matching base pivot, and choose **Revolute**.
3. Repeat for the other rotating gear or shaft if present.
4. Join each arm to its pivot using **Revolute** joints at the matching holes.
5. Join the two-hole link to the relevant arm or gear pin with **Revolute** joints at each shared pivot.
6. Use **Rigid** joints for parts that must stay fixed together, such as a screw cylinder fixed to a crank or a pin fixed to an arm. A screw that spins independently would need its own **Revolute** joint instead.
7. Add a **Motion Link** between the two gear revolute joints if the gears are intended to drive one another. 
8. Drag the moving parts or use **Drive Joint** to check the mechanism.

<img width="1920" height="1080" alt="Screenshot (460)" src="https://github.com/user-attachments/assets/ff96ec36-5c1d-4db7-acda-d488087f7fa1" />



### 8. Create the drawing

1. Save the assembly.
2. Choose **Drawing → From Design**. 
3. Choose **Manual** if you want to place views yourself, or **Automatic** if you want Fusion to generate views from the drawing settings.
4. Choose **Full Assembly** to include the complete assembly. 
5. Place the main assembly view, then add projected top, side, or isometric views as needed.
6. Add dimensions for the base plate, hole locations, gear, links, and extensions.
7. Check that the views and dimensions are readable, then save or export the drawing in the required format.
## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:
<img width="1920" height="1017" alt="Screenshot (559)" src="https://github.com/user-attachments/assets/d4e704c7-8cf4-4940-9f92-140f7cbf5be5" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
