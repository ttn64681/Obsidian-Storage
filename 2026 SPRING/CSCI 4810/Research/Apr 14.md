```table-of-contents
```
# Deep Shadows Maps
Intro
- shadow maps store single depth val per pix, making them binary
- to fix, need visibility function for every pixel, representing fraction of light that penetrates to any given depth
- this technique provides a solution for:
	- fur,hair, etc.

Major Contributions
- **1: visibility function per pixel**
	- 
- **2: efficient compression alg**
	- greedy incremental alg
	- storage grows as O(N^1/4)
	- 4 pixels on avg
- **3: prefiltering & mip-mapping**
- **4: Volumetrix & Transparent Shadow Support**:
	- volume transmittence

Methods and Approach
- Overall Pipeline
- 1: Choose samples per pixel (e.g. 16x16 jittered grid = 256 samples)
- 2: For each sample point (x,y)

1. Visibility Function Filtering
2. Efficient Sweep Alg (O(n log n)) Instead of O(n^2)
3. Compression Alg Details

- pixar used this efficiency for rendering, which would've otherwise been impossible

Differences:
- prev shadow maps stored only depth of closest visible surface at each pixel
- deep shadow maps stores a fractional visibility function (records the approx amount of light penetrating to all possible depths through that pixel)
- high mem footprints due to compression alg
- traditional shadow maps, motion blurred shadows were expensive because of the large filter widths required

Key Concepts
- Transmittance - The fraction of light emitted from light source that is not attenuated by surfaces or volumetric scattering absorption
	- Pre filtering - each pixel summarizes multiple transmittance samples into a single visibility function
	- Mip-mapping - shadow lookups maintain a constant cost even when filter widths are very large or objects viewed at diff scales
	- tiling - maps are stored in a tiled format, allowing renderer to load and cache only specific portions of the map needed for a given frame
	- function image - broad, general data representation that underlies deep shadow maps. it is a 2d array of a piecewise linear one-dimension functions. it sotres the visibility function to save cost and size

- Motion Blur
	- deep shadow maps associate a random time w/ each sample during generation which are averaged into the visibility function. This makes motion blur come at no extra cost during shadow lookup phase
	- Filtering is performed during generation, dramatically reducing num of pixels that must be accessed during lookup
	- without motion blur, ...

- Semitransparency
	- important! deep shadow maps handle partially transparent surfaces, recording the gradual drop in light power as it passes through consecutive layers cut
	- Attenuation: light passing through semitransparent surface, reduces its power based on surface opacity
	- consecutive layers: as light passes through stack of semitrans objs, vis func records a "step down" in light power at each intersection
	- function starts at 1.0 and decreases to 0.0

Current relevance and impact
- was done specifically as research for pixar for animation like hair fur etc.
- helps cut costs
- deep shadow maps give ability to handle ordinary surfaces, volumetric objects, hair and fur, and motion blur w/ a single compact data structure
- deep shadow maps have superiror quality for compelx geometry and solved the "sparkling" noise artifact problem
- It supports motion blurred shadows at no extra cost
- They have drastic performance gains. They are faster to access and use much less storage than tradition maps of equivalent quality
- Implemented in real-time using linked-list data structure with limited resolution and computation cost of generating a shadow map
- Use w/ real-time Ray tracing to create more realistic graphics

Future Research
- 3D filtering: implementing 3d filtering, as adjacent data values in the z direction can be found w/o searching, and the representation in sparse in that direction
- Improved Compression
- Hybrid Representation
- Arbitrary Volumetric Data

Conclusion
- solved 3 big problems:
	- noise and dense prefiltering
	- volumetric effects (fog, smoke)
	- motion blur (temporal jittering)
- Asymptotic storage savings
	- O(N^1/4) vs O(N) for regular shadow maps
	- enabled realistic fur, hair, and clouds in feature animation (Monsters Inc)

# Rendering Synthetic Objects in Real Scenes
- Intro
- Motivation
- Background
- Main Idea
- HDR

Intro
- Goal: Seamlessly insert CGI into real scenes
- Challenge: Matching lighting, shadows, reflections
- Requires physically consistent lighting
- Even if geometry is perfect, bad lighting is apparent

Motivation
	- Problem:
	- real world lighting complex and unpredicatable
	- traditional methods like manual light placement, reference object method, and reflection/env mapping rely on manual setup and approximations
	**- bad at environment mapping shadows**

Main Idea:
- stop using approximations
- capture real lighting via HDR images. Use them to directly illuminate CGI objects simulate.

Why HDR Matters (High Dynamic Range)
- Real scenes have a huge brightness range
- Normal images lose 

How it Works
1. capture real light
	1. take mult photos at diff exposures
	2. combine into hdr radiance map
	3. stores true intensity and color
2. use it as a light source
3. simulate physics

Light Probe
- Mirror ball captures the full environment 
- Records:
	- Direction Color Intensity
- The mirrored sphere reflects the entire scene
	- Allowing us to capture lighting from every direction

Global Illumination - The Math
- Rendering equation (not heavily referenced by Debev but assumed common knowledge)
- Components
	- L_o -> outgoing light
	- L_i -> incoming light, light arriving from all directions
	- F_r -> Material, how the surface reflects the light - Shiny, dull, or reflective
	- (n * w_i) -> Angle factor, dot product between 
The Big Picture Method
- Three-Part Scene Model
	- Distant Scene
		- Provides lighting only
		- No material modeling needed
	- Local Scene
		- Approx geo + materials
		- receives shadows and reflections
	- Synthetic Objects
		- fully modeled
		- interact w/ light physically
- Why this works better
	- 1. avoids full scene reconstruction
		- no need to model entire env
	- 2. uses real measured lighting
		- more accurate than manual lights
	- 3. captures indirect lighting

Differential Rendering
- compute only lighting changes from objects
- Formula: Final = Background + (With - Without)
	- Background -> Original real photo (real scene, so we trust this completely)
	- With (object) -> Rendered image of the scene w/ the synthetic object
	- Without -> same rendering setup, but w/o object
	- with / without -> result is only changed by object?

Limitations
	- Requires HDR capture setup
	- Needs approximate geometry
	- Hard to estimate material properties (BRDF)
		- BRDF = Bidirectional Reflectance Distribution Function
			- how object reflects if its dull shiny and whatnot
	- **Expensive computation**

Current Relevance
- Used in 
	- Game Engines (HDR lighting)
	- Movie VFX

Other Connections
- foundational theory
	- rendering equation
- ray tracing and simulation pipeline
	- distributed ray tracing enables realistic effects light soft shadows and indirect lighting
	- bounding vol hierarchy makes global illum computationally feasible on complex scenes
- Evolution of lighting models
	- irradiance environ mapping compresses hdr lighting for real time rendering
	- deep shadow maps extends realistic shadow modeling for complex scenes

Questions
- why is lighting more important than geometry for realism
	- slightly off lighting will dictate our opinion more than slightly off geometry
- what are the limitations of using hdr images?
	- not used as much, not flagship way of handling rendering
- how would this method change w/ modern GPUs or real-time rendering?
	- helps with it more with gpus
- why does method separate the scene into distant and local parts?
	- 
- what would happen if the HDR capture is inaccurate?
	- 
- why is global illumination necessary instead of just direct lighting?
- 
# Floating-Point Tricks
- IEEE 754 floating point review
- key insight: bits as integers
- fast log_2 and pow_2 approximations
- square root and inverse tricks
- fast inverse square root (quake 3)
- magic constant 0x43523
- new

IEEE 754 Floating-Point Format
- Mantissa hides leading 1
	- precision
		- 1.24 x 10^4
		- 1.24 is mantissa
- 8 bit exponent offset by 127
- Sign bit

- interpolates/draws a line 
- allows for tricks like square roots without lines of division

Fast Logarithm & Exponential (Blinn)
- trick: reinterpret the bits of a float as an integer - that integer value becomes...

Square Root, Inverse & Inverse Square Root (Blinn)

Newton-Raphson Refinement
- the bit trick gives a fast initial guess. One Newton step dramatically reduces error
- For f(y) = 1/y^2 - x, Newton gives: y_(n+1) - ½ * y_n \* (3)

The Legendary Quake 3 Inverse Square Root
- Found in id Software's Quake III Arena (1999) source code. Attributed to Gary Tarolli / John Carmack

Breaking Down "The Magic Number" (0x5f3759df)
- we want 1/root x
- convert over to integer space

- exponent part:
	- 0x5f 01011111
	- R_1 = 190 = 0xBE, shifted
	- constrains error < 12.5%
- mantissa part
	- R_2 = .432, optimizes error shape

Lomont's Analysis: Can We Do Better?
- Lomont reduces initial bias error, while Newton didn't?

Improved Implementation (Lomont 2003)
- Lomont's recommend drop-in replacement:

Strengths of Bit-Level Floating Point Tricks
- Zero divisions or sqrt calls
	- The approximation uses only integer operations: a subtraction and a shift
- Composable
	- x^P for any real p with the same framework - just with a change of the constant
- Tunable accuracy
	- Each newton iteration roughly doubles the significant digits/accuracy
- Portable
	- Relies only on IEEE 754

Limitations of Bit-Level Floating Point Tricks
- Positive-only (basic version)
- Strict aliasing violation
- Approximate by design
- Superseded on modern hardware

Impact & Legacy
- Vector Normalization
	- 1/(root(x)) - primary use for the inverse square root in computing unit vectors in real-time lighting and reflection models
- Distance Calculations
	- sqrt(x^2 + y^2 + z^2) - used to determine attenuation and depth, essential for point-light source intensity
- Atmospheric Effects
- Specular Highlights
- Numerical Baseline

Questions:
- bit trick only works for positive numbers, why does it break for negative inputs?
- quake function uses on newton step. inw hat situation would you choose zero steps over one? 
	- if youre fine with 10% inaccuracy
- Why isn't best initial guess the best overall constant?
	- initial bias changes the shape
- gpus now have dedicated rsqrt hardware. What does that tell us about the relationship b/w clever software and hardware co-evolution?
- Blinn's log/exp approx has ~10 error. In what rendering contexts would this be acceptable?
	- fog
	- humans apparently can't detect less than 10% variance

# Efficient Representation for Irradiance Environment Maps
- real world lighting was very complex, pre-filtering very heavy, had to get integral of every pixel
- you just need 9 spherical harmonic coefficients (L <= 2) to represent lighting.
- The lighting

Harmonics
- a spherical harmonic = "fourier transform on a sphere" or a weighted average of lighting patterns over the sphere
- This breaks down lighting as frequencies
- Low freq -> smooth lighting
- High freq -> sharp details
- Irradiance naturally removes high freqs, meaningn that only low freq terms (L <= 2) matter when determining lighting
- it goes from constant to linear and then quadratic quadratic quadratic, which is much more computationally efficient rather than integral which is exponential

Math
- new simplified irradiance function: E(n) = n'Mn, where n is the surface normal and M is a 4x4 matrix built from the first 9 spherical harmonics

The Nine Coefficients
- in order to compute these 9 lighting coefficients of the environment, they used: asfdadsfasdfas
- to find 9 lighting coefficients of current env, sum RGB vals of each pixel weighted by the spherical harmonic
- This effectively allowed them to convert thousands of pixel values (most useless) into just 9 nums
- Each coeff measures how much the lighting matches a specific low-freq pattern, and doing this 9 times gives a good representation of the entire lighting environment

The effects
-  a lot faster with pre-filtering
- before with standard pre-filtering, you only ever go over a same pixel 9 times

limits
- only works for matte surfaces
	- not needing to calculate higher freqs for a matte surface anyways
- not accurate for shiny surfaces
- does not accurately represent sharp shadows

future
- as hardware improves, computation method can easily be adopted in IEM rendering
- coefficient method takes each integral computation as "moments of lighting"
	- this means image based rendering can be achieved for matter objects under varying illumination using this method
- We can compute the 9 basis functions/coefficients using a small number of photographs

questions
why are 9 params enough for computing irradiance?
- the minimum params to capture all the low freqs
what about first 0 spherical harmonics that make computation less heavy?
- only go to degree of 2, quadratic
why inefficient to use high freq light vals when computing irradiance?
- theres nothing shining, no reflections, were using matte vals as a base for optimal performance.