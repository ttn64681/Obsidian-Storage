```table-of-contents
```

# 1. Ray Tracing Complex Scenes (HBV)
- hierarchical bounding volumes

Problem:
- want t ouse ray tracing to produce high quality renders w/ realistic lighting
- performance worsened linearly

Previous attempts at a fix
- rubin and whitted; wrap each object inside of a "simple bounding volume" w/ the hierarchy being built from these, but the volumes were too "loose" and required affine transformations

What paper did
- rather than organizing hieracrhy by partitioning space, objects are partitioned via a "Bottom-Up" approach
- each object has bounding volume made from an Extent

Object Extents
- the "Extent of an Object" is defined as "region of space occupied at"

Bounding Volume Description
- objects are bounded are defined by Parallelopipeds
- plane w/ normal pointing out
- idea:
	- we take direction of plane w/ that normal and we sandwich it in between the bounding volumes (the 2 planes) creating a slab

Computing Bounding Volumes
- key takeaway:
	- get a near plane and far plane

Ray-Volume Intersection
- A Ray intersect w/ a slab to yield an interval along the Ray which we compute with Ray Equation
- we run thru alls labs present around objects and
- we plug in Ray into t formula
- an object may have 5-6 diff slabs that we are interacting with
- we want to get the maximum and minimum intersection point to get near and far planes

The Cost of All of This
- turn division problem to multiplication problem

**Object Hierarchies**
- IMPORTANT
- used today and all in rendering algs
- we have all these bounding volumes
- if we have 1000 bounding volumes, that increases linear performance
- we take all volumes and separate them into hierarchy
- in a node tree, the leaves are the individual bounding volumes

A Node and its extent
- maximum of far values and minimum of near values
- we use this to create a tree
- create logarithmic search instead of linear search

Some Ways to Make Hierarchies
- Simple Bottom-Up Construction
	- objects
- Median Cut
	- very slow
	- will give you best results especially in modern algorithm
- Octree Based
	- octree are the different cells

Hierarchy Traversal
- we need a priority queue (heap), if its low

Why This Matters
- previous implementations spent too much time trying to sort the Candidates
- Heap provides an efficient and incremental ordering w/ minimal overhead
- This ensures that the Traversal always follows the correct order along the Ray
- The Traversal Order is independent of the quality of the Hierarchy with a poor Hierarchy only increasing the amount of object tests

Conclusion
- could render 110,000 objects could be rendered using ray tracing, which couldn't be done previously

Strengths and Weaknesses
- Able to eliminate unnecessary calculations
- Can be logarithmic in best case
- Uses a Heap to find the closest intersection which can be dynamic
- HBV by itself can be used for more dynamics Scenes

- The "Bounding Volumes" or extents are more complex than necessary
- "Extents" are not dynamic
- Heap Based traversal can be expensive
- You aren't always guaranteed a good Hierarchy
- Can be memory intensive

Impact
- While the use of "Slabs" for creation of "Bounding VOlumes" would wane in relevance especially in modern times being mostly replaced mostly by Axis Aligned Bounding Boxes
- The BVH on the other hand, would become practically the industry standard
- From NVIDIA RTX, to Intel, to AMD, Unreal Engine, Unity, Cycles, HLHBV .. The list goes on and on
- The Traversal methods discussed w/in these slides along w/ Heaps could become the industry standard as well. This is because of how well they can handle both Dynamic and Static scenes (or even a mix of both)

What is minimum num of "Slabs" needed to create a "Bounding Volume" that is compelte?
	3
Why do we precompute pane-set normals to make ray-volume intersection faster?
	once we have tested a dot-product of ray against the pane-set normal, we don't have to test it again for that ray, and objects will need to use it again
How does Bounding Volume Hierarchy improve performance for Ray Tracing a scene
	it allows us to not deal the dynamic aspects and not process the static assets
What is advantage of using a heap?
	not precomputed
	at runtime
	sorted by distance from 

# 2. Distributed Ray Tracing
- Intro
- Ray Tracing by 1984
- The Problem
- Pre-1984 Limitations
- Distributed Ray Tracing

Intro
- ray tracing had few applications at the time except for research
- lucasfilm wanted to use it for films to create photorealistic renders
- Light sand shadows always looked too sharp and unrealistic
	- because of that, ambient lights looked off, makes things look like everything was lit up
	- motion blur was expensive and frames looked mashed together
	- background objects never appeared hazy

Ray Tracing by 1984
- Whitted's recursive tree-based ray tracing (1980) enabled high quality rendering of images/landscapes
	- all shadows look the exact same
	- reflections too sharp
- Looked like this b/c built on equations/models which applied to all rays in a scene uniformly
	- light sources are single points
	- reflective surfaces are perfect mirrors for light
	- all objects in a scene have the "same distance" from the pinhole camera

Problem:
- aliasing
- fuzzy phenomena
	- gloss, refractions
- previously used oversampling 
	- expensive

Pre-1984 Limitations
- sharp shadows, reflections and Refractions (perfect quality on all certain objects, hard shadows and crisp edges)

Distributed ray tracing
- render the "soft" phenomena
- uses antialiasing approaches to enable averaging multiple rays over an itnerval
- take the multiple rays shot at pixel and distribute it over multiple things
- can sample:
	- reflect ray (gloss)
	- transmitted ray (transparency)

How Shading Works
- the intensity of light at any point is the integral of...
- you have millions of rays passing at any given point
- whitted made assumptions about this integral:
	- we replicate oversampling methods used by Whitted's patch
	- average them to create an antialiased result
	- distribute rays so they sample more than space. distribute across
		- time
		- lens
		- light sources (shadow rays)
		- reflection directions

Gloss
- distributed ray tracing makes the reflected gloss as fuzzy and not as perfectly reflected light rays
- instead of passing single ray, we pass thousands at a pixel, and that gives this hazy look
- use specular distribution formula to see how glossy it should be

Translucency
- can do transparent objects, but we want haziness like translucency
- we change reflectance function R to a transmittance function T
	- cast bunch of rays to each pixel and average the result

Penumbras
- it casts more rays from the surface towards the light source
- penumbra;
	  gradient where you have area of true shadow and little lighter shadow and then light
	  rays are shot from surface to light
	  if light can't reach it, its a shadow

Depth of Field
- Real cameras have convex lens
- on computer we don't have that, we use pinhole camera
- we can simulate a real camera (certain things in focus, certain things not)

Motion Blur
- Ray tracing does not do motion blur, but distributed ray tracing can
- we cast rays from same point in different frames (over time)
- we integrate them together to create motion blur
- better than other motion blur effects which existed but had lots of post processing
	- this is real time, and can capture all the gloss, translucency and depth of field
	- since this is just averaging the rows over time

Current Relevance
- we don't use distributed ray tracing as in the past
- we have better gpu power and more advancements
- distributed ray tracing was forefather of modern ray tracing
- pioneered the averaging of several rays to get more photorealism
- we see this in games and movies and etc.

How does temporal anti-aliasing differ b/w film and computer generated movement?
- film: has exposure time
- here we simulate that and we average out over multiple frames

what are downsides?
- incredibly expensive
- a lot fo times when casting rays, a lot of them aren't going to be important
- if you cast a million diff rays, you have wasted computing power

how to improve performance of ray tracing scenes?
- bounding volumes
- hybrid techniques
- diff sampling approaches
	- monty
- with modern game sand movies using ray tracing, does that take way from stylistic graphical choices and reduce creativity?
	- raytracing shouldn't be a crutch or selling point

# 3. The Rendering Equation
Overall
- in past, rendering was done w/ separate formulas to create visuals
	- direct lights
	- indirect lighting
	- reflection
- this rendering formula combined them into one way to track what is lit and what color
- Moved the industry toward calculating light via actual simulation
- set up for all modern rendering

Formula
- all terms take points of surface and reflect that from surface towards one point 

- Can't do this, too many reflections
- we'd have to calculate an infinite amount of raycast
- how to do this in most accurate way?

previous approximations
- whitted ray tracing ignored reflections that were not perfectly shiny surfaces
- distributed ray tracing cast some sampled rays
	- calculate only the specular element
- radiosity assumes all surface diffuse light perfectly which makes the viewing angle not matter
	- simplified by ignoring specular lighting
- we DON'T wnat to ignore infinite part

how do we do this?
- let rays bounce multiple times
- fills out area instead of caluclating every 
- this still makes the fomrula unreasonably large
- what to do?

- we need to cast a minimal amount of rays
- as each ray bounces, multiply its color by the color of the surface it hits
	- this makes it get dimmer, and absorbs the color
- called Path Tracing, checking the bounces to track colors of objects that wwe follow as we move
- limits infinite nature by tracking what the light of the object would be with the traced ray bouncing

where to cast rays?
- can't shoot ray at every pixel
- if you shot rays randomly or in middle of pixel
- subpixel sampling
- how to do this 

some solutions
- stratified smapling
- make pixels into grid of subpixels cells
- ssample each cell
- now were doing a million ray shoots...

- sequential uniform sampling
	- randomly distribute samples across the space
	- only lucky

- adaptive sampling:
	- decide what has the most compelxity
	- whats the best place to sample before we start checking the rays
	- authors didn't know the best place lol

- hierarchical sampling:
	- keep splitting in half if it looks bad (has most variance)
	- avoids wasting rays on uninteresting areas of the scene
	- stop when variance is low enough

impact today:
- most rendering engines do some form of path tracing to create lighting
- most rendering engines use this formula as base of their rendeirng structure and extend to add features
- blender, unreal, autodesk
- basically anything that offers realistic lighting is path tracing and sampling to create the lighting for the scene

- why can't we perfectly run the rendering equation?
	- infinity
- what is workaround to solving this problem?
	- cast rays from camera and use sampling techniques to get minimum number of rays whiole getting accurate picture
- why not just sample once per pixel?
	- you'd miss the finer details like sub pixel objects

# 4. Efficiency Issues for Ray Tacing
- Intro to efficiency in ray tracing
- principles of optimization
- overview of bounding volume hierarchies
- optimizations of bvh
	- speed up box intersections
	- differentiate ray queries
	- tree traversal differently
	- caching objects
- results
- conclusion
- discussion questions

intro
- ray tracing
	- optimization problem
- smit's approach
	- focus on mid-level optimization issues for bounding hierarchy volumes

principles of optimizations
- smitt acknowledges that while optimization can be relatively enticing, it's important to only optimize code that makes a significant effect on final system
- we need code for benchmark first before optimization
- profilers give valuable insight into knowing when we should optimize it or not
- complexity is bad, if you try to optimize everything, it makes it more unpredictable on new data sets
- this is like a car assembly process, need each step before doing the next

- preprocessing is good
	- have millions of rays
	- if you preprocess, since it can descrease ray casting time of each ray, even by a little bit
- compute only what you need, need algs/optimizations with a prupsoe


overview of bounding volume hierarchies
- cube that surrounds object
- if ray passes through there, it knows that it is hitting those objects
- create hierarchy tree

spatial subdivision view

tree structure view
- if you hit one box, you can skip the other branch of items from outside box

optimizations for bvh (bounding box intersections)
- strategic optimization
	- most of the time in ray tracing is spent checking whether rays hit bounding boxes, so speeding up that step improves the whole algorithm the most
- bounding boxes vs spheres
	- smit advocates using bounding boxes instead of spheres for improved intersection efficiency

optimizations for bvh (ray queries)
- 3 kinds of ray queries
	- closest hit: first object that a ray hits (reflection)
	- any hit: checks if there is anything in the way (shadows)
	- all hit: asks for every intersection along ray (CSG)
- Separation strategy
	- due to the stark differences b/w all 3 queries, Smit recommends that we keep them separate so that each query can only compute what it needs to reduce the overhead
- Shadow ray optimization:
- Trial findings:

Optimizations for bvh (tree travesal)
- traversal implementation
- stores left most child, sibling, and parent
- whenver hit bounding box, you go to its child, if miss, skip entire branch
	- if its hits, you go to sibling
- everytime you go to next node, you calculate the next node (takes time and processing)

- instead of using tree, it stores tree in **depth first order array**
- if bounding volume is intersected, it jumps to next node
- then also have skip pointers, pointing to next tree (2 pointers) saving time and very efficient memory wise

Optimizations for bvh (caching objects)
- whenever you hit a bounding volume, you cache it for the obejcts most recently hit
- however, it doesn't't always work correctly:
	- only works if the rays travel in similar directions
	- when the rays do not behave this way, it adds overhead and extra complexity
	- some people found caching to work

Results and Key Findings
- polygons are unevenly distributed so harder to calculate the amount of intersections
- structured scenes have more open space so will finish a lot quicker

- we use the slabs for bounding boxes for optimization
- separate queries for shadow rays, optimizing it a lot

- every scene is different, so different methods will work better for different scenes
- depends on how many objects, how much empty space

Conclusions
- based on result we viewed, optimizations may not justify added complexity
- smits says these optimizations are not a replacement for creating better algs that are inherently more efficient and optimized

Discussion questions:
- why do we look to optimize ray tracing algs?
	- theyre slow
- why is it important that we separate ray queries?
	- each query has its own math
	- if we have one general formula, it ;eads
- when is caching not useful much
	- when lights go in different directions
	- when scene has a lot going on
- why do actual scenes render much faster than polygons
	- more empty spaces