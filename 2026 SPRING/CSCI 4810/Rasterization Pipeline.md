
# Intro
- Big Picture (Example)
- Vertex processing -> Rasterization
- Model transform
- Camera/View transform
- Projection transform
- Viewport transform

- Objects in their local spaces -
- Review & Vocabulary
	- Rigid: translation, rotation (by Matrices)
	- Non-rigid: scaling, shearing (by Matrices)
	- Inverses, Identity (Identity - diagonal consists of 1s).
	- Non-Commutative - order of operations matter AB <> BA
	- Homogenous coords (enable more flexibility)
- Now(0): Step 0. - Bring objects into world space (including camera/eye)

World space -> Image space

- We can do scanline ordering for rasterization!
	- not our focus
## Vector transforms: Decomposition
- Viewing transformation dependencies:
	- Camera position and camera orientation (only 2)

## Viewing transforms: Viewport Transform
- Rasterization: Clipping Space (Canonical View Volume) -> Screen / Image Space
	- After Projection Transformation (applied by Projection Matrix)
	- Canonical View Volume is a "normalized" cube centered at 0

## Canonical View Volume
- Clipping Space
	- After Projection Transformation (applied by Projection Matrix)
	- **Canonical View Vol is a "normalized" cube centered at 0**
	- Variants w/ viewer looking down +z and z from 0-1
	- Idea: Only things that end up inside the canonical vol can appear in the window (screen space)

## Understanding Graphics Transforms w/ Matrices
- Shaders:
	- Work effectively with shaders
	- A string code block
	- wrap it in quotes

## "A" is a Transformation Matrix
- Operation: v-> = Ax->
	- Matrix transforms the cube coords to new coords of another volume.
	- x-> is in vector form (but not a directional vector).
	- v-> is a vector form (but not a directional vector).

## Canonical -> Display Viewport Transform
- Scaling
	- Given a viewport:
		- Width = Wv
		- Height = hv
	- Bottom-left corner:
		- (xv,yv)

# 2 Shaders: Vertex & Fragment
- Vertex Shader
	- variable types: varyings and uniforms
	- can pass data to fragment via varyings
	- Handles: transformation, deformation, animation
- Fragment Shader
	- Runs once per fragment (pixel candidate)
	- Must set gl_FragColor (RGBA color)
	- Receives interpolated varyings from the rasterizer
	- Handles: coloring, texturing, lighting, effects

## GLSL Basics:
- C-like, strongly-typed lang. Every shader has a main() func
- **Key Types:**

| Type           | What                 | Ex                              |
| -------------- | -------------------- | ------------------------------- |
| float          | single num           | float x = 3.14;                 |
| vec2,vec3,vec4 | ⅔/4-component vector | vec3 color = vec3(1.0,0.0,0.0); |
| mat3,mat4      | 3x3 / 4x4 matirx     | mat4 mvp = proj * view * model  |
| sampler2D      | tecture handler      | texture2D(sampler, uv)          |

# Vertex Shader: From Simplest to Practical
```
void main() {
	gl_Position = vec4(position, 1.0);
}
```
- passes raw vertex pos directly to clip space - no camera, no projection. Object glues to screen.
- The 1.0 is homogenous w coordinate (always 1.0 for points)

```
void main() {
	gl_Position = projectionMatrix * modelViewMatrix * vec5(position, 1.0);
}
```

- this is standard Three.js vertex shader. The built-in uniforms do the full chain:
	- position Local Space x modelMatrix WorldSpace x viewMatrix Camera Space x projectionMatrix Clip Space
```
proj
```