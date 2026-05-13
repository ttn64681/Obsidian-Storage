# 1. Simulation of Wrinkled Surfaces
Fatima and Vika

Intro:
- bump mapping, shading technique to make surfaces look more detailed
	- texture, wrinkles, dents, and roughness
- early on, surfaces looked perfectly smooth
- Blinn's idea was to create appearance of surface detail w/o increasing geometric complexity
- Instead of modifying shape of object, method modifies how light reflects off object
 - more efficient approach

Problem: + Prior Approach
- Computer generated shaded images were becoming more realistic. 

Bump Mapping:
- look detailed w/o actually its shape
- Instead of adding real geometric bumps, method adjusts how light interacts w/ surface. These small lighting changes create the appearance of wrinkles, roughness, or texture

Surface Normals and Lighting:
- surface normal is direction that shows which way a surface is facing
- bump mapping works by tilting these normal arrows

Bump vs Normal vs Displacement
Bump:
	Changes how light react to surface
	no actual shape change
Normal:
	stores surface direction using normals
	surface still smooth
Displacement:
	changes surface and light reflection
	real geometric details

Problems w/ bump mapping + normal mapping:
- NO REAL TEXTURE, still actually smooth. shadows expose this!
- Aliasing - affecting areas where texture pattern maps into a small screen region. we could fix this by light sampling and averaging out those areas???

Perturbed Normal Vector
- we add a texture function on surface of object, calculate new Normal N', used for calculating the light intensity

Math Behind It:
- each surface point P is displaced to P' = P + F(u,v) * N-hat, where F is bump function and N-hat is unit normal

Generating Bump Functions:
- video frame buffer technology, which allows you to draw out your texture pattern via painting program
- black areas produce small values of F, appearing as dents, while white areas appear as bumps

Scale Affect:
- scaling up an object, scales up the wrinkle pattern as well
- this is bc normal vector |N| and perturbation amount, |D|, scales up by a different amount

Impact and Legacy:
- Normal mapping is more advanced than bump mapping
- but still used

Questions:
- what is main goal of bump mapping?
- why might we prefer bump or normal mapping instead of displacement mapping in real time graphics?
- What might happen if lighting is removed? Would bump mapping still look realistic?
	- no, b/c whole point of bump mapping is lighting to convey roughness etc
- What would happen if average the bump texture, rather than the intensities, to fix aliasing?
	- it would blur the texture


# 2 Image Quilting and Texture Synthesis and Transfer
Intro
- bpatch based method for 
	- textue synthesis (creating new tectue)
	- texture transger (applying texture to new images)
- Importance
	- Image editing
	- computer graphics

Problem
- pixel by pixel synthesis is slow and expensive
- small errors accumulate over time "growing garbage"

Prior Approaches


Image Quilting: Concept & Method
- Core idea:
	- generate new textures by stitching together square patches from an existing image
	- each patch preserves local structure, leading to more realistic results
	- Forms the basis for texture synthesis and texture transfer
- Image Quilting Algorithm

- take input texture, brandom placement of blocks

Patch-based texture synthesis
- divides inpput into square patches
- place pathces in output image
- places it in random order to create texture

Texture Transfer
- extends image quilting to apply texture from one image onto another
- preserves structure of target image using correspondence map
- this enables style based rendering

	problems:
- prior ways was per-pixel edit, super slow, growing garbage
- patches significantly reduces computation time
- more stable
- introudces texture transfer

Results, Strengths & Limitations
- Results:
	- produces realistic visually consistent textures across a wide variety of inputs.
	- Performs especially well on structured and semi-structured textures

Impact:
- demonstrates simple based methods can outperform complex statistical models
- improved stability and efficiency

In:
- image editing
- medical imaging

Summary:
- Introduced image quilting for texture synthesis
- Uses patches instead of pixels for efficiency
- Produces high quality textures

Questions:
- what problem does image quilting solve compared to pixel by pixel synthesis?
	- image quilting is faster, more efficient, less growing garbage
- texture transfer?
	- process of applying textures to another image (cut and paste)
- why do patches need to overlap in image quilting algorithm
	- so it can compare with nearby existing textures to create consistent smooth texture

# 3 Volume Rendering
- 3d rendering is hard, given we have yet to make holograms standard
- need way to display volumetric data, like in CT scans, on a 2d screen while still giving insights into 3d structure

- uses ray casting

- before 3d rendering, ct scans: slices of body
- after, 3d rendering
- each voxel (cubes) is some percentage of all of its composite materials
- voxel is a weighted combination of blood,tissue,muscles
	- could be composed of half red paint and half blue paint.
	- other attributes can be opaqueness oand luminousness
- surfaces:
	- surfaces
- each material is given a p val or density val
	- to compute total voxel's total p value in p volume, the collectino of all these p values
	- if all voxels have same density, then they are same material essentially
- a strong gradient, or large magnitude of change, b/w 2 densities of materials

- Matting:
	- useful to look at slices or sections of a volume. to do this, paper outlines idea of matting volume. 

- Lighting:
	- Light intensity is influenced by 3 things: Translucency, Luminosity, and Scattering
		- Scattering, light is scattered in diff or same directions based on surface texture

- To account for surfaces, we chop voxel into 3 parts, front, back and surface
	- lower density material is front

Colors w/ surfaces
- Now for surface color, we get into Specular and Diffuse light. Let's look at equation for it:
	- Cs = (f(N->L->))
- color surface is diffuse + specular weighted by how ___ the surfaces are

Transformations:
- we transform volume instead of camera.
- we rotate by z, by y, then by z

Projection:
- shading and transformations are complete, we need to actually view the image. this is done by projecting it onto viewing plane. To make this process efficient they transform the volume so that it's front face lines up properly w/ viewing plane

Strengths:
- more accurate than prior, don't need to calculate all polygons inside object
- does good job of eliminating aliasing, but still has some jagged lines
- only accounts for single scattering (no internal light reflecting)

Impact:
- videogames use it for rendering clouds
- any volume rendering
- faster rendering

Question:
- if 2 materials are assigned same p-val, what would happen?
	- mixture of 2 component materials
- When might accuracy of multiple scatterin gbe desirable?
	- for accuracy of smokes or clouds and tornadoes, or weather patterns
- Why do they only rotate about y and z-axys, instead of all 3axes?
	- computationally compelx to find 3 planes. and we only need y and z and if we rotate about them, we get x anyways




