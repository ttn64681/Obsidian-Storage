# 1. Illumination
Illumination for Computer Generated Pictures (Bui Tuong

Phong, 1975)

By: Zach S and Gabriel G CSCI 4810  
March 17, 2026

Introduction to the Paper

This paper introduces a model for simulating how light reflects off a 3D object. This paper specifically focuses on the relationship between object modeling and the quality of the generated image. This paper tries to achieve visual realism with computational efficiency.

Key Motivation: Previous research at the time was mainly focused on quick hidden surface removal, but this paper moved more towards enhancing the visual quality and realism of the image. This paper tried to represent smooth or curved surfaces more effectively compared to previous models which made the objects look flat or faceted appearance.

Paper Significance: This paper redefines graphics creating higher realism based on human visual perception. It addresses the major limitations to previous methods like the Gouraud method and how this method does not accurately represents highlights and displays a prominent Mach Band effect.

Major Contributions

Specular Reflection Component: This addition made 3D shapes go from looking like a matte chalk or clay material to a shiny smooth material. To find which parts need the specular reflection you use this equation

Sp =  
W(i) is a function that takes the incident angle and based on the material it returns

a value.

The S in cos(s) is the angle of the light source to the camera and n is the specular characteristics of the material a higher n means sharper more concentrated light.

Major Contributions

Normal Vector Interpolation: Previously in the Gouraud method you would interpolate the color between the normals of the vertices and kind of blend the colors. Phong instead interpolated between the vertices normals giving a unique normal value to each pixel. This allows for much more accurate highlights because each pixel will be evaluated by its own normal not a interpolated normal.

Here you can see that the flat uses one surface normal to find the value of the whole face. Gouraud looks smoother but the highlights look more rigid and the ball looks rougher than the phong ball.

Major Contributions

Reduction of the Mach Band Effect: Phong’s shading rule made it so the first derivative of the intensity function did not jump up or down abruptly when going from triangle to triangle in the 3D shape. By adding the normal vector interpolation this ensured a continuous first derivative. Before this because of the Mach Band Effect shapes would look like there were little black rubber bands wrapped around the surface.

You can see next to the highlights it appears darker in the Gouraud shading.

Methods and Approach

The "Heuristic" Philosophy

- ●  Goal: Achieve visual realism without requiring computationally expensive physical simulations.
    
- ●  Approach: A heuristic model based on optical intuition and human visual perception rather than strict thermodynamic accuracy.
    
    2. Theoretical Modeling (The Illumination Equation)
    

● The Summation Model: Light intensity (I) at a point is modeled as the sum of three independent components:

- ○  Ambient: Background light to avoid pitch-black shadows.
    
- ○  Diffuse: Lambertian reflection based on light incident angle (i).
    
- ○  Specular: Glossy highlights based on viewer angle (s) and material shininess (n).
    

Methods and Approach

3. Algorithmic Innovation (Normal Interpolation)

- ●  Beyond Gouraud: Unlike earlier methods that interpolated color (causing Mach Band Effect), this algorithm linearly interpolates the surface normal vector (N) across the polygon.
    
- ●  Per-Pixel Calculation: By calculating the illumination equation at every pixel, the method ensures smooth transitions and accurate specular highlights.
    
    4. Computational Efficiency
    

- ●  Infinity Assumption: Light source and observer are placed at "infinity," keeping vectors constant across the surface.
    
- ●  Scan-Line Optimization: Uses incremental updates to normals during rendering to maintain real-time performance on 1970s hardware.
    

Difference From Previous Works

- ●  This paper was a major shift away from treating shading as a secondary process and focusing on realism instead of hidden surface removal. Phong argued that shading is the primary driver of realism.
    
- ●  Phongs method also moved away from interpolating color/intensity and instead interpolate the surface normals across the polygon. This reduced the mach band effect and made the highlights more accurate since it was based per pixel now.
    
- ●  Specular reflection allowed computers to simulate distinct materials unlike before. Now you could simulate the difference between dull plastic and polished metal. Previous works mostly relied on ambient and diffuse shading.
    

Results

How did he prove it worked? He just showed pictures.

●He took the exact same cone and vase from older papers and re-rendered them with his method  
●The cone: old shading made it look blocky and fake. His version had a smooth shiny tip

●The vase: old shading had weird blobs of light in the wrong spots. His version looked like actual glass  
●The big one: he put a computer-generated sphere next to a real photograph of a sphere and they looked almost identical

●No math scores or benchmarks, back then if it looked real, it worked

Strengths & Limitations

What it did well

- ●  Shiny highlights finally looked right round and smooth, not blocky
    
- ●  You could make objects look like different materials (plastic, metal, or glass) just by
    
    changing one number
    
- ●  Got rid of the dark ring effect (Mach Bands) that made curved surfaces look like they had
    
    rubber bands around them
    
- ●  Still fast enough to run on 1970s hardware with some clever tricks
    
    Where it falls short
    

- ●  It’s not real physics the numbers are just guessed/tuned until it looks good, not based on actual light behavior
    
- ●  No shadows, no reflections between objects and light doesn’t bounce off the table onto a nearby cup
    
- ●  Slower than Gouraud, needs 3x the hardware to run at the same speed
    

Current Relevance

This 1975 paper is still in every game and movie you watch

●Every GPU ever made has Phong shading baked in. If you’ve written a fragment shader, you’ve implemented this paper  
●Unreal Engine, Unity, and Godot all still ship with a version of this as the default material

●In 1977 someone made it even faster (Blinn-Phong) a small tweak that made the math cheaper. That version is what most games actually use today

Discussion & References

Questions

1.Phong’s model isn’t real physics, the numbers are just eyeballed. Does that matter if it looks good? When would you care?

2.If you turn up the shininess on a sphere, what do you think happens to the highlight?

3.Phong shading was made in 1975, can you think of something in a movie or show today that phong shading can not do?

References

●Phong, B.T. (1975). Illumination for Computer Generated Pictures. Communications of the ACM, 18(6), 311–317.  
●Gouraud, H. (1971). Computer Display of Curved Surfaces. IEEE Trans. C-20(6), 623–629. ●Blinn, J.F. (1977). Models of Light Reflection for Computer Synthesized Pictures. SIGGRAPH ’77.

# 3 Particle Systems For Fuzzy Textures
