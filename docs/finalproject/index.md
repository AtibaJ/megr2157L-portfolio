# Final Project – [Headphone Holder]


## Research : 

## Spiral Design Process
The Spiral Design Process (originally introduced by Barry Boehm for iterative risk-driven development and widely adapted to engineering design) cycles repeatedly through core stages rather than treating design as a strictly linear waterfall.

Planning: Defines objectives, constraints, requirements, and scope for the upcoming cycle (such as manufacturability, print volume limits, or fit targets).

Risk Analysis: Identifies technical, material, or schedule risks early—such as warping, tight clearances, or brittle features—and tests or mitigates them before committing to full fabrication.

Engineering (Build/Prototype): Develops and refines the actual artifact or sub-assembly for that cycle, applying manufacturing rules and tolerances.

Evaluation: Tests the current iteration against real-world needs and feedback, then feeds lessons learned into planning the next spiral loop.

## FDM AnisotropyFused Deposition Modeling (FDM) 

builds parts layer by layer by extruding molten thermoplastic lines that fuse onto adjacent beads and prior layers. Because thermal bonding across layer 
boundaries is typically weaker than continuous polymer chains along the extrusion path, FDM parts exhibit anisotropic mechanical properties:

<ul> <li> Directional Behavior: Strength, stiffness, and elongation are generally highest along the extrusion/toolpath direction (X/Y in-plane) and lowest 
 perpendicular to the layers (Z build axis), where interlayer fusion is weaker and stress concentrations easily cause delamination.</li>
 
<li>Impact on Prototype Design: Snap tabs, thin cantilevers, or clips printed with layer lines running across the bend axis can split between layers under 
 tension or bending. Conversely, holes and cylindrical bosses can become slightly out-of-round or undersized due to extrusion spread and corner/seam 
 effects.Mitigation & Leverage Strategies:Orient critical load-bearing features so continuous extrusion paths run along primary tension/bending axes rather 
 than across layer seams.</li>

</ul>

## SLA Shrinkage
Stereolithography (SLA) cures liquid photopolymer resin layer by layer using light, followed by solvent washing and UV post-curing. Even though liquid-to-solid polymerization is relatively uniform compared to fused filament extrusion, dimensional changes still occur:

<ul>
 <li>Photopolymer resins experience polymerization shrinkage during initial curing and post-cure shrinkage during UV/thermal finishing—commonly on the order of roughly 1–2% linear / post-cure shrinkage
 </li>
<li>
 Different resins (standard, tough, flexible, or clear formulations) vary in stiffness, elongation at break, and shrinkage behavior, so clearances should be verified with the actual resin and post-cure routine used.
</li>
</ul>

## Laser Cut Kerf

Laser cutting removes material along a narrow path as the focused beam melts, burns, or vaporizes the stock. The width of material removed is the kerf, which typically ranges around 0.08–0.3+ mm depending on the material (such as acrylic vs. plywood/MDF), sheet thickness, laser power, speed, and focus.

<ul>
 <li>Impact on Fit, Joints, and Accuracy: Because the beam centers on or follows the cut path and removes material, cutouts/slots end up slightly larger and 
  cutout tabs/inserts end up slightly smaller than nominal CAD lines.</li>
</ul>
## Problem Definition : 

## Problem 1 
The things I found the most interesting were my lack of space on my desk. I often times have too much clutter on my desk due to a lack of space since moving
into the dorms on campus. 

## Problem 2
A way to keep below the knee prosthetics from locking  during motions such as going up the stairs. I was told by my father that his below the knee prosthetic
would sort of lock due to a screw in his leg from motions like climbing up stairs for example leading to slower assent. 

## Problem 3
Lastly a way to keep supplies out of your way when you need to focus on deep work sessions. I was told by my mother that she can't often focus at her desk 
because of the things that can clutter it and I think an interesting solution would be to find a way to make it out of sight and mind. 

## Selction

For my design I wanted to create something that could free up more space on my desk so I decided to create a headphone holder.
I did this because the headphones on my desk create the biggest problems with my own storage space and this is a problem, I've noticed
with a lot of people who play games often. To solve this I had to consider solving these factors. 
 - More space on the desk
 - Not adding anything that can be just thrown away
 - Works with my desk
 - Holds all weights of headphones 

## Part 1

## Cad Design for the first part 

I started with creating a basic shape of the holder using the outline of my desk as a reference as shown below, 

<figure>
  <img src = "Screenshot 2026-11-27 5.57.41 PM.png" width = "500" height = "500""
  <figcaption> Showing the first screenshot</figcaption>
</figure> 

Next I would extrude this shape and cut a hole in the center point to allow for the screw and thread to be inserted as shown below,

<figure>
  <img src = "Screenshot 2026-11-27 5.59.57 PM.png" width = "500" height = "500""
  <figcaption> Showing the first screenshot</figcaption>
</figure> 


Finally I would go to print this lead screw in FDM and the placement in SLA the videos are shown below, 


<figure>
  <img src = "screw.jpeg" width = "100" height = "100""
  <figcaption> Showing the first screenshot</figcaption>
</figure> 

<figure>
  <video controls width="500" height="500">
    <source src="resinprint.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure> 

<figure>
  <video controls width="500" height="500">
    <source src="sla.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  



## Feedback 

The Feedback I would get is shown below:

<ul>
 <li> Doesn't work on everydesk</li>
 <li> The screw is too slow for it to be practical</li>
</ul>



## Part 2

# Worksheet (Randy) 

Front of Randy's feedback 

<figure>
  <img src = "Randy_1.jpeg" width = "100" height = "100""
  <figcaption> Showing the first worksheet of Randy's feedback</figcaption>
</figure> 

Back of Randy's Feedback 

<figure>
  <img src = "Randy_2.jpeg" width = "100" height = "100""
  <figcaption> Showing the second part of worksheet of Randy's feedback</figcaption>
</figure> 

What I needed to fix according to Randy's feedback 

<ul>
 <li> Quicker time for the clamp to screw in, and I should have a better slicing software.</li>
</ul>

# Response 

<ul>
 <li>To fix the clamp time I just had to the thread count of the screws to cut down on the supports in the printer. The slicing software means from creo 
 to the printer I should fix the way the file is printed off so it would be smooth when printing out.</li>
</ul>


# Worksheet (maxwell's) 

Front of maxwell's worksheet

<figure>
  <img src = "Well_1.jpeg" width = "100" height = "100""
  <figcaption> Showing the first worksheet of maxwell's feedback</figcaption>
</figure> 

Back of maxwell's worksheet 

<figure>
  <img src = "Well_2.jpeg" width = "100" height = "100""
  <figcaption> Showing the first worksheet of maxwell's feedback</figcaption>
</figure> 


For the second go around I would create a thread that can be taken apart to fix the threading issue as shown below

I would also make the distrubtion of everything larger so I wouldn't have to worry about desk size anymore the final build can be 
shown below.

what I needed to fix according to maxwells feedback 

<ul>
 <li> Being able to adjust the table height, adjustable headphone slot</li>
</ul>

# Response

<ul>
 <li> Instead of  making it adjustable I'll just  make everything bigger as it will fix every single one of these problems</li>
</ul>


## Refinment

This is the changed of the screw 

<figure>
  <img src = "Long_Screw.png" width = "500" height = "500""
  <figcaption> Showing the second screw </figcaption>
</figure> 

As you can see this screw has a different handle for an easier use case, it also is a bit tighter on the threads to reduce the stoppage because of supports. 

<figure>
  <img src = "Long_hook.png" width = "500" height = 500""
  <figcaption> Showing the second hook </figcaption>
</figure> 

As you can see this is the longer hook it allows you to use this upon any surface, it also is a bit longer on the headphones side so you don't have to worry 
about the size of your headphones.


## Final Print Pics 


<figure>
  <img src = "Headphone_1.jpeg" width = "500" height = 500""
  <figcaption> Showing the final project </figcaption>
</figure> 

<figure>
  <img src = "Headphone_2.jpeg" width = "500" height = 500""
  <figcaption> Showing the final project </figcaption>
</figure> 

<figure>
  <img src = "Headphone_3.jpeg" width = "500" height = 500""
  <figcaption> Showing the final project </figcaption>
</figure> 

## One Slide

The one slide summary for the headphone holders creation. 

<figure>
  <img src = "One Slide.png" width = "500" height = 500""
  <figcaption> Showing the final project </figcaption>
</figure> 



## Video (split into 3, 30second videos) 

<figure>
  <video controls width="500" height="500">
    <source src="video1.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  

<figure>
  <video controls width="500" height="500">
    <source src="video2.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  

<figure>
  <video controls width="500" height="500">
    <source src="video3.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  



<figure>
  <video controls width="500" height="500">
    <source src="resinprintscrew.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  

<figure>
  <video controls width="500" height="500">
    <source src="3dprint.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  

## Curing

<figure>
  <video controls width="500" height="500">
    <source src="curing.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</figure>  

## Sla Print 


## Lessons Learned: 

I learned how hard it can be to create something to design specifications. The entire class has been just creating things we want to create
but trying to create things to fit what a customer can want can be a challenge that I understand now. I also learned how much of a pain it
can be to try to reprint something in the resin. This was only my third time using resin and I had to keep recreating the screw as it would
only recognize it as a cup and that was a problem throughout the entire final project. I was able to fix the issue by upping the print speed
but it would still lead to small little cracks at times.

## Total Project time 

- Rough Idea : 4 hours
- Cad Design : 2 hours
- Printing : 3 Hours
- Revisons : 5 hours
- Printing Change : 5 Hours
- Total time : 19 hours 
