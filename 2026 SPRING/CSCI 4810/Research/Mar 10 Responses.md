# Presentation
PARTICLE SYSTEMS-A TECHNIQUE FOR MODELING A CLASS OF FUZZY OBJECTS

Youssef, Vick

Introduction to the Paper

• This paper outlines how to create a system of particles to model non-rigid, irregular objects

• Modeling objects like clouds, smoke, fire, water is difficult with surface-based primitives.

• Advantage of the particle system approach: • Particles are simpler than polygons

• Easier to motion blur to remove temporal aliasing • Getting detailed models is easier

How are fuzzy objects represented?

• Made up of clouds of primitive particles that define its volume

• Amount and location of particles changes with time

• Stochastic processes are used to change the fuzzy object’s appearance

• Zooming in on a fuzzy object reveals more detail

Particle System frame computation

|   |   |
|---|---|
|Step 1|New particles are created and placed in the particle system|
|Step 2|The new particles are assigned attributes|
|Step 3|Expired particles are removed|
|Step 4|Update particles according to their attributes|
|Step 5|Image of the particles are rendered into frame buffer|

• Can use any kind of computational model for the dynamics of the particle system (e.g. Particle attributes described using statistical mechanics)

Particle Initial Attributes

1. Initial position: world space coordinates represented as a 3-D vector [𝑥, 𝑦, 𝑧]

2. Initial velocity (speed & direction): represented as a 3-D vector [𝑣 , 𝑣 , 𝑣 ]

3. Initial Transparency (Alpha): Scalar ranging from 0 (transparent) to 1 (opaque)

4. Particle Shape: Polygons such as a sphere, circle, rectangle, etc.

5. Lifetime: measured in frames. When lifetime exceeds the particle’s expiration time, the particle is removed

6. Initial size: Scalar value bigger than 0

7. Initial color: represented using a color format such as RGB, Hexadecimal, HSL

𝑥𝑦𝑧

Particle Generation  
• Particles are generated using stochastic processes

• Number of particles generated at frame 𝑓: • 𝑁𝑃𝑎𝑟𝑡𝑠 = 𝑀𝑒𝑎𝑛𝑃𝑎𝑟𝑡𝑠 + 𝑅𝑎𝑛𝑑() × 𝑉𝑎𝑟𝑃𝑎𝑟𝑡𝑠

𝑓𝑓𝑓  
• Mean number of particles generated per frame:

• 𝑀𝑒𝑎𝑛𝑃𝑎𝑟𝑡𝑠 = 𝐼𝑛𝑖𝑡𝑖𝑎𝑙𝑀𝑒𝑎𝑛𝑃𝑎𝑟𝑡𝑠 + 𝐷𝑒𝑙𝑡𝑎𝑀𝑒𝑎𝑛𝑃𝑎𝑟𝑡𝑠 × 𝑓 − 𝑓 𝑓0

Particle Generation

• 2nd Method where the number of new particles depends on the screen size of the object

• 𝑁𝑃𝑎𝑟𝑡𝑠 = (𝑀𝑒𝑎𝑛𝑃𝑎𝑟𝑡𝑠 + 𝑅𝑎𝑛𝑑() × 𝑉𝑎𝑟𝑃𝑎𝑟𝑡𝑠 ) × 𝑆𝑐𝑟𝑒𝑒𝑛𝐴𝑟𝑒𝑎 𝑓 𝑠𝑎𝑓 𝑠𝑎𝑓

• 𝑀𝑒𝑎𝑛𝑃𝑎𝑟𝑡𝑠 = 𝐼𝑛𝑖𝑡𝑖𝑎𝑙𝑀𝑒𝑎𝑛𝑃𝑎𝑟𝑡s + 𝐷𝑒𝑙𝑡𝑎𝑀𝑒𝑎𝑛𝑃𝑎𝑟𝑡𝑠 × 𝑓 − 𝑓 𝑠𝑎𝑓 𝑠𝑎 𝑠𝑎0

Generation Shapes

• The particle system’s generation shape determines initial direction in which new particles move.

• 𝐼𝑛𝑖𝑡𝑖𝑎𝑙𝑆𝑝𝑒𝑒𝑑 = 𝑀𝑒𝑎𝑛𝑆𝑝𝑒𝑒𝑑 + 𝑅𝑎𝑛𝑑() × 𝑉𝑎𝑟𝑆𝑝𝑒𝑒𝑑 • Examples: Spheres, Rectangles, Cylinders

Particle Generation

- Initial position, velocity, color, opacity for each new particle can also be determined stochastically
    
- Initial position, velocity, color (RGB) are represented as a 3d vector
    
- 𝑃os0 = 𝑀𝑒𝑎𝑛𝑃𝑜𝑠0 + 𝑅𝑎𝑛𝑑() × 𝑉𝑎𝑟𝑃𝑜𝑠
    
- 𝑉 = 𝑀𝑒𝑎𝑛𝑉 + 𝑅𝑎𝑛𝑑() × 𝑉𝑎𝑟𝑉 00
    
- 𝐶𝑜𝑙𝑜𝑟 =𝑀𝑒𝑎𝑛𝐶𝑜𝑙𝑜𝑟 +𝑅𝑎𝑛𝑑()×𝑉𝑎𝑟𝐶𝑜𝑙𝑜𝑟 00
    
- 𝑂𝑝𝑎𝑐𝑖𝑡𝑦0 = 𝑀𝑒𝑎𝑛𝑂𝑝𝑎𝑐𝑖𝑡𝑦0 + 𝑅𝑎𝑛𝑑() × 𝑉𝑎𝑟𝑂𝑝𝑎𝑐𝑖𝑡𝑦
    
- 𝑆𝑖𝑧𝑒0 = 𝑀𝑒𝑎𝑛𝑆𝑖𝑧𝑒0 + 𝑅𝑎𝑛𝑑() × 𝑉𝑎𝑟𝑆𝑖𝑧𝑒
    

Particle Dynamics & Extinction

• Each frame, velocity is added to position to move the particle • Gravity can bend paths into parabolic arcs  
• Color, size, and transparency change over time

• Particles die when their lifetime expires, intensity fades, or they drift too far

Particle Attribute Update Equations

|   |   |
|---|---|
|Position|𝑃f+1=𝑃f+𝑉𝑡|
|Velocity|𝑉f+1 =𝑉f +𝐴f|
|Acceleration|𝐴f|
|Color|𝐶 𝑓+1 =𝐶 𝑓 +ΔColor|
|Opacity|𝑂𝑝𝑎𝑐𝑖𝑡𝑦 𝑓 + 1 = 𝑂𝑝𝑎𝑐𝑖𝑡𝑦 𝑓 + Δ𝑂𝑝𝑎𝑐𝑖𝑡𝑦|
|Size|𝑆𝑖𝑧𝑒 𝑓+1 =𝑆𝑖𝑧𝑒 𝑓 +Δ𝑆𝑖𝑧𝑒|

Rendering & Hierarchy

• Particles act as tiny light sources - light adds up, no sorting needed

• Split the image of a particle system into sub-images based on clipping planes

• Motion blur: draw a streak between two positions per frame

• Particle systems can contain other particle systems (tree hierarchy)

• A parent controls the overall look while children add fine detail

Application: Wall of Fire (Star Trek II)

The Genesis Effect:

- Abombhitsaplanetandfirespreadsoutwardinexpandingrings
    
- Eachringismadeofmanysmallexplosionparticlesubsystemsplaced randomly in the ring
    
- Theaveragecolor,velocity,generationcircleradius,ejectionangle attributes were inherited from the parent and varied stochastically
    
- Overlappingredparticlesadduptoyellow/whiteatthecore
    
- Containsupto400particlesystemsandupto750,000particlesperframe - all motion-blurred
    

Extension: Surface Modeling with Oriented Particle Systems

1992 Paper by Szeliski and Tonnesen:

• Extends particle systems to allow for interaction with forces and to allow particle systems to form deformable surfaces.

• Discretized surface: particles have an orientation vector so that as a collection they can form a surface.

• Allows the system to grow or shrink dynamically while filling gaps in the surface • Can be used in computer vision, animation, free form modeling

Limitations

• High computational costs for systems with many particles such as clouds.

• How do we handle forces?

• How do we get specific appearance for the fuzzy object by tuning the stochastic parameters?

Applications & Current Relevance

• Fireworks, grass

• Static image drawn using trajectory of particle.

• Modeling natural phenomena

• Since Star Trek II, particle systems has been the standard in VFX for fire, smoke, and explosions.

• Used in modern game engines (Unreal, Unity) to create effects like smoke, rain, etc.

Conclusions

• Laid the foundation of simulating non-rigid fuzzy objects used in games engines and CGI

• Particle systems can model fuzzy objects that surfaces cannot • Randomness creates realistic detail without manual effort  
• Simple particles are cheap to render and easy to motion-blur • Good dynamics are the key to making things look real

Discussion Questions

• What is the role of an “emitter” in a particle system? • How would we add randomness to a particle system? • How would we model clouds?

References

- Reeves,W.T.(1983).Particlesystems—atechniqueformodelingaclassoffuzzy objects. ACMTransactions on Graphics, 2(2), 91–108. https://doi.org/10.1145/280811.280996
    
- Szeliski,R.,&Tonnesen,D.(1992).ComputerGraphics(SIGGRAPH'92),26(2),185– 194. https://doi.org/10.1145/133994.134045
    
    • Meyer,N.(Director).(1982).StartrekII:ThewrathofKhan[Film].ParamountPictures.


# Response

- 3 keywords + role/contribution:
	- Particle Systems - The core technique for modeling fuzzy objects. This keyword is the novel algorithm introduced by the paper.
	- Fuzzy Objects - Refers to irregular, non-rigid objects (e.g., clouds, fire, smoke) that traditional surface-based methods struggle to represent. The particle system technique provides a unique and effective solution for modeling these specific objects, which was a significant challenge prior to this paper.
	- Stochastic Processes - Processes to introduce randomness and variation in particle generation and attribute updates, ensuring realistic and dynamic appearance. These processes are fundamental to the algorithm's ability to create detailed, ever-changing, and non-repeating fuzzy object simulations.

- What stood out? cite specific content 2-3 sentencs
	- The application of particle systems in the "Wall of Fire (Star Trek II)" sequence truly stood out. Specifically, the design choice to use "many small explosion particle subsystems placed randomly in the ring" and the visual result of "overlapping red particles add up to yellow/white at the core" effectively demonstrated the power and visual impact of this technique. This real-world example illustrates how the system can achieve complex, dynamic visual effects on a grand scale for something as iconic as Star Trek.

- What's one thing I learned?
	- I learned about the hierarchical structure of particle systems, where "A parent controls the overall look while children add fine detail." This concept, allowing particle systems to contain other particle systems, was new to me. It highlights a sensible method for achieving intricate details and complex behaviors within a broader simulation w/o requiring every individual particle to be managed globally.