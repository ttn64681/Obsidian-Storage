```table-of-contents
```
# 1. Reyes Image Rendering Architecture
Intro:
- Reyes: iamge rendering arch deved at LucasFilm later used at Pixar
- Core idea is to convert objects into tiny micropolygons and then render them
- Main driving force is that rendering approaches that existed back then were not good for making animated films
	- too slow computationally
- paper presented full rendering arch, and combined many aspects like stochastic sampling, z buffer, and micropolygons into one coherent structure

Micropolygon Based Arch
- means that reyes rendering system breaks every 3D obj into common unit called a micropolygon
- by turning everything into ...

Natural Coordinate processing
- Natural coordinate processing means doing each rendering step in coordinate system where that step makes the most sense
- in reyes, its used for texturing in surface's own local coord
- **improves both speed and image quality**

Z-buffer as backdoor
- zbuffer: temp block of mem that stores the depth of the closest surface at each pixel while the image is being rendered

Main Principles
- Geometric Locality:  Works on small piece of geometry at a time rather than whole scene. mainly keeps mem manageable
- Point Sampling: as discussed before, point sampling causes aliasing, so reyes uses stoachastic sampling, more specifically...
- Micropolygons:
- Texture Locality:

Pipeline
- load object from scene into pipeline
- render computes screen space bounds
- check if bounds overlaps image, if not, no reason to process it
- alg tests if obj small or large enough to be into micropolgyons
	- if too alrge, then
- then surface converted to grid of micropolygons
- color and surface appearance computed
- screenspace samples to see how shaded micropolygons contribute to image
- sample surface is actuall ...

Differences from previous work
- actively seeked out new approaches to image synthesis
- stayed away from ray-tracing algs, deemed too poor performance

Key Concept: Micropolygons
- dicing happens from camera view
	- for performance
- 1 object shaded at same time, allowing for vectorization:
	- does it all in one row
	- prevents data thrashing

Stochastic Sampling & Jittering
- Stochastic Sampling & Jittering
- Stochastic sampling is type of anti aliasing that uses random points to avoid jagged edges
- uses Jittering: which is...

Impact
- impactful to field of 3D animation, as it made rendering efficient enough to be able to feasibly render a full 3D animated movie in a year

Current Relevance and Impact
- removed from RenderMan in 2016, in favor of RIS, using exclusively raytracing
- used in real time using GPU, helpful for video games
- developments in rendering w/ GPUs would lead the way for new ...

Conclusion
- no longer commonly used in 3d animation industry
- largely impactful to give artists and programmers....

Questions
- what use cases can you think of to use reyes to render images in real time
- why shade microplygons for areas not visible to camera?
- why use it to minimize ray tracing?
	- cheaper

# 2 An Improved Illumination Model for Shaded Display
- recursive raytracing

- Roadmap: 
	- intro to improved illumination
	- earlier shading not enough
	- why whitted's paper mattered
	- improved model
	- improve illumination equation

Intro to Improved Illumination
- before this paper: could add spectacular highlights
- lighting was always the problem:
	- sole focus is diffusion and shadows
- light bounces, refracts, 
- can't fake locality, needs lighting to be global

Earlier Shading not Enough
- Lambert and Phong were incomplete
- Lamberts good for matte surfaces
- Phong assumed light was infinitely far away
	- both mostly local lighting models:
	- could not naturally produce accurate mirror reflections

Why Whitted's Paper Mattered
- Whitted gives unified framework to handle reflections, refractions, and .... all at the same time
- depends on reflected light so surface can send light to viewer

Improved Model
- instead of stopping, model continues beyong the first visible surface
- once a ray hits object, renderer can generate additional rays for reflected light, transmitted light and visibility toward the light sources
- This recursive process makes the final color of a pixel depend on how light moves through the scene rather than only on one surface point

- When do you stop?
	- when you have barely any contribution from ....

Improved Equation
- compared to Phong, 2 new terms
- S = intensity of light incident from R direction
- k_t = transmission coefficient,
- T = intensity of light from the P direction

Ray Tree Structure
- The paper's most important ideas is the **ray tree.** A primary viewing ray hits a visible surface and from that point the renderer may generate new rays in reflected direction, the transmitted direction, and toward the light sources
- those rays can hit a multitude of different surfaces and continue recursively which means the final color of a single pixel may depend on multiple interactions throughout the entire scene

Visible Surface Processor
- visibility method traces rays from viewer into scene rather than from light source outward
- After finding the nearest visible intersection, the renderer continues by. generating new rays for reflected, transmitted, and shadow related contributions
- This makes the visible surface processor a essential part of rendering system and not just a separate calculation

Anti-Aliasing Approach
- Whitted includes anti-aliasing as part of the visibility process. Instead of sampling every region equally, the renderer checks if nearby

Differences Regarding Earlier Models
- Earlier methods such as Lambert and Phong focused mainly on local surface appearance. They produced useful approximations for diffuse and shiny materials, but...

Reflection and Refraction
- major strength is that it handles both reflection and refraction in the same framework
- Reflected rays follow the law of reflection, while transmitted rays follow refraction behavior based on Snell's law.
- Due to this, shiny objects can reflect surrounding geometry and transparent objects can bend and transmit the bg in a way that appears much more physically believable than earlier methods

Efficiency and Bounding Volumes
- due to recursive ray tracing being computationally expensive, the paper uses bounding volumes tor educe unnecessary intersection tests
- each object is enclosed in a simple bounding sphere, and if. aray does not intersect that sphere then the object ...

Results
- can produce glossy reflections, transparent refraction, and realistic shadows that were difficult to achieve w/ earlier local shading methods
- object to object reflections

Limitations
- takes long time to generate image: 122 minutes
- long time, object to object reflection, ...
- still limited:
	- no diffuse inter-reflection, works best for sharp reflections and transparent materials rather than rougher, more broadly glossy surfaces.

Impact and Legacy
- foundational: establishes recursive ray teaching as a core graphics idea.

Current Relevance
- same core idea of tracing rays through. scene remains pivotal to modern rendering. Microsoft still provides official DirectX Raytracing samples that introduce DXR concepts and require current GPU support.

Conclusion:
- reframed rendering as a global light problem
- his contribution was foundational

Questions:
- why were older shading models like lambert and phong not enough?
	- no reflection or refraction
- What is main idea:
	- global scene info rather than local
- Why important in computer graphics:
	- unified framework for reflection, refraction, and diffusion
- How is paper still relevant today?
	- still used in Microsoft DXR


# 3. Reality Engine Graphics
- piece of hardware that does graphics rendering
- never mentioned GPU, but basically a GPU

- a first of a new generation of rendering hardware system

- **motivation: intended to drastically improve the performance of previous generations**
- significance: new benchmark for graphics perfromance and capability, showing hi fidelity was possible

Major Contributions:
- 353 independent processors in parallel to achieve rendering speeds faster than other graphics hardware at the time
- Fully featured graphics pipeline: includes existing features such as lighting, clipping, rasterization, texture mapping, depth buffering, and antialiasing
- Use in Professional Applications:

Methods and Approach:
- parallelization for high performance w/o sacrificing much visual quality
- each individual task is distribute across many processors at diff stages: geometry processing, rasterization, and pixel ops are handled by separated units, allowing multiple triangles and pixels to be processed simultaneously

System Architecture:
- Command Processors, sent to 
- Geometry Engines (First step of geometry transformations, lighting, clipping, projection) preparing for rasterization
- Triangle Bus broadcasts all vertex to fragment generators
- Fragment Generators: performs rasterization on raw vertex data, uses local memory to generate many fragments in parallel
- Image Engines: Receives fragments and performs final per-pixel ops such as depth testing, blending, and color updates
- display generator: takes pixel data and converts it into final image that can be made visible on screen

- allows to customize performance

Key Concepts:
- multisample anti aliasing MSAA
- each pixel stores multiple sub-pixel samples on fixed grid
- final pixel color determined by average of all subpixel samples
- key insight is order invariance, any triangle can be drawn in any order and produce the same final image
	- immediate resolution optimization means averaged color is updated on fly

Parallel Pipeline (Triangle Bus Architecture)
- different geometry engines getting transformation, lighting, and clipping
- every triangle sent to fragment gens at once
- sent to image engine to render final image
- each stage is independent
	- need more pixel filling 

Differences from Previous Work:
- only rendered basic wireframes, then shading and texturing (slow when combined)
- Reality Engine does all this at full speed at same time
- design built around OpenGL
- Improved on Prior algorithms for rasterization and antialiasing
- things are ran at once instead of multiple passes

- 1M+ antialiased texture-mapped triangles/sec and roughly 240 mil per sec versus 800k triangles/sec w/ no anti aliasing or texturing

Impact and Future Research
- before Reality engine, antialiasing required multiple rendering passes and application-side sorting. The single-pass MSAA approach demonstrated here removed. both constraints. Every major GPU vendor adopted this model and MSAA remains a standard rendering option in DirectX and OpenGL/Vulkan to this day
- Parallel Pipeline as GPU Template: RealityEngine

Current Relevance and Impact
- still used today
- used in games and 3D apps today
- in google maps
- surgical simulation softwares
- modern gpus have raytracing cores, which is same idea as realengine pipeline
	- instead of one thing handling it, we have parallelization
- biggest takeaway:

Conclusion:
- RealityEngine introduced 3 things that held up over time
	1. 3 stage parallel pipeline
	2. single pass antialising
	3. using texture mem and framebuffer for computation, not just storage

Discussion Questions:
- Why does rendering image in parallel across multiple processors result in such large performance boost
- What are some of design benefits of decoupling each stage of the rendering pipeline into its own unique processor
- what important rendering problem does msaa attempt to solve: antialiasing in just 1 pass versus multiple
