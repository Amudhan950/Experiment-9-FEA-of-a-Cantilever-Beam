AIM:

To perform static finite element analysis of a cantilever beam.

PROCEDURE:

Open 3D Parts Creator and model the beam (cantiliver_beam) by sketching the cross-section and padding it to the beam length.

Open the Structural Model Creation app and create a new Finite Element Model from the beam part.

Apply the material Aluminium to the beam.

Create the mesh by selecting the element type (tetrahedral) and the element size, then generate it.

Open the Structural Scenario Creation app and create a new Structural Scenario (static analysis).

Apply a Clamp (fixed) restraint on the face at one end of the beam.

Apply the Force (load) on the free end of the beam, specifying its magnitude and direction.

Click Simulate to run the analysis.

After the solution is complete, open the results and plot the Displacement and von Mises Stress.

Note the maximum values from the plots, then save the simulation.

RESULT:

The given simulation was completed.

IMAGE:

<img width="1376" height="731" alt="image" src="https://github.com/user-attachments/assets/aa4a6d6b-ecca-491a-bff2-f2a06fcd5323" />

FILE:
https://drive.google.com/file/d/16tsYExdI9Mz5V8hr8zZwPb-2cBjoaqgt/view?usp=drive_link
