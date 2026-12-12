# L11 – Snap Fit Design 

## Snap Fit research - 
In Snap-Fit Joints for Plastics – A Design Guide, snap joints rely on the elastic deflection of a feature during assembly so it clears an undercut and recovers into engagement. For a two-part syringe (a barrel and plunger assembly), a cantilever snap-fit—such as cantilevered tabs/hooks at the plunger tip or barrel collar—is well suited because flexural bending along a beam allows controlled deflection and clear engagement/retention

<ul>
  <li> First pitfall, Deflection and permissible strain:excessive bending or too deep an undercut increases outer-fiber strain and risks permanent set or cracking.
  </li>
  <li> Second Pitfall, Undercut and mating force relationships: Shallow lead-in chamfers/angles ease assembly, while steeper retention faces increase resistance to separation.</li>
</ul>

## SLA Clear Resin Considerations

In SLA printing, photopolymer parts behave differently from injection-molded thermoplastics: resin curing and layer-by-layer photopolymerization can introduce
subtle dimensional shifts, volumetric shrinkage during UV post-curing, and lower elongation before fracture than tough unfilled thermoplastics. For a Clear Resin 
snap-fit syringe, I had to  design the cantilever beam with enough length and generous root filleting so it can deflect smoothly without snapping brittlely during 
assembly or disassembly.

## Cad 

To start and to create the plunger I did a basic sketch and revolve around the y axis as shown below. 

<figure>
  <img src = "Screenshot 2026-11-09 020911.png" width = "500" height = "500">
  <figcaption> Showing the first screenshot</figcaption>
</figure> 


Next I revolved it as shown below. 

<figure>
  <img src = "Screenshot 2026-11-09 021028.png" width = "500" height = "500">
  <figcaption> Showing the second screenshot</figcaption>
</figure> 

For the next section I started with a circle and extruded it as shown below. 

<figure>
  <img src = "Screenshot 2026-11-09 023330.png" width = "500" height = "500">
  <figcaption> Showing the third screenshot</figcaption>
</figure> 

Then I had to hollow out this circle to fit the plunger as shown below. 

<figure>
  <img src = "Screenshot 2026-11-09 023354.png" width = "500" height = "500">
  <figcaption> Showing the fourth screenshot</figcaption>
</figure> 

Then I began to redesign the plunger to have a better look before slicing as shown below. 

<figure>
  <img src = "Screenshot 2026-11-09 023607.png" width = "500" height = "500">
  <figcaption> Showing the fifth screenshot</figcaption>
</figure> 


Next I created the female coupling for the plunger as shown below, 

<figure>
  <img src = "plungerslot.png" width = "500" height = "500">
  <figcaption> Showing the new file </figcaption>
</figure> 

I would create this using parametric equations for the distance as well as the radius of the hole that would accept the plunger. I decided to name the radius 
plunger hole and the distance the length since it's the length of the plunger as well. 

<figure>
  <img src = "Plungerslot2.png" width = "500" height = "500">
  <figcaption> Showing the new parametric equations </figcaption>
</figure> 

Next, I would design a circle using the equations  

<figure>
  <img src = "plungerslot3.png" width = "500" height = "500">
  <figcaption> Showing the new parametric equations </figcaption>
</figure> 


Then extrude it to the height and round it. 

<figure>
  <img src = "plungerslot4.png" width = "500" height = "500">
  <figcaption> Showing the new parametric equations </figcaption>
</figure> 

Then finally shell it to the distance of the inner radius of the plunger. 

<figure>
  <img src = "plungerslot5.png" width = "500" height = "500">
  <figcaption> Showing the new parametric equations </figcaption>
</figure> 




## Preslicing 

<ul>
  <li> Printer used : Houmous petrol </li>
  <li> Resin used : Clear resin</li>
  <li> Layout : Long ways across the board </li>
  <li> Isotropic : since UV laser/light exposure cross-links layers chemically</li>
  <li> Clearance and Slicer: 0.100 mm in PreForm job settings</li>
</ul>

## Photos 

<figure>
  <img src = "prusa.png" width = "500" height = "500">
  <figcaption> Showing the sixth screenshot</figcaption>
</figure> 


## Post Processing 

## Baking

<figure>
  <video controls width="500" height="500">
    <source src="Baking.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  

## Printing 

<figure>
  <video controls width="500" height="500">
    <source src="Printing (1).mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  

## Curing 

<figure>
  <video controls width="500" height="500">
    <source src="Curing.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  

## Validation 

The fit worked perfectly snapped into place and exits with ease photo of the print below. 

<figure>
  <img src = "IMG_8223.jpeg" width = "500" height = "500">
  <figcaption> Showing the seventh screenshot</figcaption>
</figure> 

## Lessons Learned
Resin Flexibility & Clearance Challenges: Balancing snap-fit stiffness and allowable deflection in clear resin requires generous root fillets, controlled 
undercut depth, and realistic clearances that account for resin stiffness and post-cure shrinkage. SLA Tolerances & Orientation: Orientation and support
placement directly affect flatness, roundness, and snap-tab accuracy; inspecting for unsupported minima and cups in PreForm prevents print defects.
SLA vs. FDM Snap Fits: FDM parts rely on extruded thermoplastic beads with stronger interlayer anisotropy and often greater bending compliance in PLA, whereas 
SLA parts deliver finer geometry and smoother surfaces but require careful strain management so brittle/stiff resin tabs do not snap off.

## Total time 

- Rough Idea : 2 hours
- Cad Design : 2 hours
- Printing : 1 Hours
- Total time : 5 hours


