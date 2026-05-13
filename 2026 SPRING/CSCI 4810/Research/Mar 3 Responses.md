Here are the forms filled out for each paper based on the information provided and external knowledge.

### Paper 1: The Aliasing Problem in Computer-Generated Shaded Image

# Paper 1
Jason Dinh, Asher Oortman

- The Aliasing Problem in Computer-Generated Shaded Image
- Crow 1977

Intro:
- 1970s, more computer-shaded images
- problem: artifacts... jagged edges, and missing details
- paper: how to minimize this efficiently
- problem: graphic defects (Jagged Sharp Edges)
	- solution: Anti-Aliased Edges

- previous solutions
	- higher res displays

	- Problems:
		- computationally intensive and slow


	- Solution:
		- convolutional filtering: very computationally
		- apply low pass filter before sampling
		- remove high frequencies

	- Strategy:
		- treat each sample point as finite area rather than infinite spot
		- this allows for computation
		- we apply a 2D convolutional filter

2D Discrete Convolution and Separable Filter

Approximation
- done via filter


Results:
- added polygons

Strengths:
- with the filtering algorithm, no issue of smaller polygons disappearing and tagging areas allows for less computing which reserves the aliasing for creases and edges

supersampling

mipmapping

- Discussion Questions:
	- What do you think happens if you over filter an image?

### Form Questions

**1. List 3 keywords and concisely explain each keyword's role in the paper. For each keyword, write a concise sentence explaining how it connects to the paper's contribution.**

*   **Aliasing**: Visual artifacts like jagged edges and missing details due to undersampling, which is the main problem discussed in the paper to solve via newer techniques.
*   **Convolutional Filtering**: Technique to run across a low-freq-pass filter over the image before sampling in order to remove high-freq-artifacts that are responsible for aliasing.
*   **Supersampling**: A concept where a single pixel is taken from an image and "broadened," which can be made more computationally efficient through pre-filtering (via Convolutional Filtering). 

**4. What stood out to you about this paper? Must reference specific content from the paper (a technique, result, equation, or design choice). Generic or unrelated responses will not receive credit. 2–3 sentences.**

What stood out to me was the paper's design choice to "treat each sample point as finite area rather than infinite spot" to enable the application of a 2D convolutional filter. This strategy allowed for efficient computation of anti-aliasing, overcoming the performance limitations of simply using higher resolution displays, making for a practical technique for achieving real-time graphics.

**5. What's one thing you learned from this paper that you didn't know before? Be specific — name the concept, method, or result. Responses must relate directly to the paper's content. 2–3 sentences.**

I learned about the importance of applying a low-pass filter *before* sampling to effectively prevent aliasing. Prior to this, I primarily associated anti-aliasing with techniques like increasing resolution or post-processing, but this paper specifically details how removing high frequencies beforehand is a more fundamental and efficient solution for preventing artifacts. This pre-filtering concept is crucial for managing aliasing at its source.

**Pick one of the thought questions posed by the presenters and answer it in your own words.**
**State which question you are answering, then give your response. 2–3 sentences.**

**Question:** What do you think happens if you over filter an image?

**Response:** If an image is over-filtered, it means that too strong of a low-pass filter has been applied. This would result in the removal of not only unwanted high-frequency aliasing artifacts but also essential high-frequency details, leading to an excessively blurred or soft image. The image would lose its sharpness and fine texture, diminishing its overall quality.

**9. How does the paper you are reviewing connect to the other papers presented that week? Identify a shared theme, contrast, or relationship between this paper and at least one other paper from the same session. 2–3 sentences.**

This paper connects to "3D Transformations of Images in Scanline Order" through the shared theme of improving image quality and computational efficiency in computer graphics. While Crow's paper focuses on general aliasing prevention via filtering, the 3D transformations paper, which involves resampling, would inherently need to consider similar filtering techniques to prevent aliasing during its 1D pass operations. Both papers tackle fundamental problems that are critical for realistic image generation.

<!-- ... existing content ... -->
</smtcmp_block>

### Paper 2: 3D Transformations of Images in Scanline Order

<smtcmp_block filename="REPO/2026 SPRING/CSCI 4810/Research/Mar 3.md" language="markdown">
<!-- ... existing content ... -->

# Paper 2
**3D Transformations of Images in Scanline Order**
by canonicalizing light/viewer positions

- we want texture mapping, but we don't have hardwire-friendly way to do perspective like wraps

- ex:
	- wanting to put flat texture onto a 3d sphere mesh
	- want to warp image onto mesh with geometry and perspective

2 sweeps:
- horizontal sweep and vertical sweep

initial problems:
- inverse mapping was expensive
- simple sample can produce aliasing, holes, and overlaps
- perspective projection makes the mapping non-linear
- hardware prefers sequential reads, not scanline read

- Before scanline warping:
- inverse map every destination pixel to (u,v): leads to heavy math per pixel subdivide polygons itno many small pieces to approximate perspective

Key idea: 2 pass technique
- Pass1, horizontal: for each v scanline, warp along u to produce x'
	- write intermediate image to a frame bugger
- Pass2, vertical: for each x' column, warp along v to produce y'
- handles affine and many perspective mappings
- designed for stream processors: sequential read, sequential writes


2 pass pipeline
1. define mapping

each pass is a 1d resampling problem:
- Each pass is a 1D resampling problem (interpolate or filter along a line).

- Forward warping can leave gaps; integrate over source intervals to avoid holes.

- Intermediate is an approximation — choose decomposition to reduce distortion.

- Clipping is required when the mapping passes through infinity.

Typical 1D interpolation (conceptually):
`I = (1-y) * I0 + t*I1`
![[Mar 3.png]]
- t is the fractional position between neighboring samples.


How is this relevant today?
- GPUs typically do inverse mapping (compute (u,v) per pixel), but separable passes still
matter.
- Many post-processing operations use two 1D passes (separable filters) for speed.
- Image warps still rely on intermediate buffers + careful sampling to avoid holes/aliasing.
Conceptually: an early, hardware-driven answer to “how do we sample a warp efficiently?”



- create edge table as you sweep back and forth
- then use edge table to 
- similar to convolution kernels

- 1st phase of scanline: get edges
- 2nd phase of scanline: go back and forth on x-axis

- Discussion Questions:
1. When does the 2-pass decomposition fail (non-invertible / foldover cases)?

2. How would you choose filtering kernels in each pass to minimize aliasing?

3. Compare forward warping (this paper) vs inverse mapping (modern texturing).

4. What would you store in the intermediate buffer to avoid expensive inverses?

5. Where do you still see scanline-order constraints in today’s pipelines?

### Form Questions

**1. List 3 keywords and concisely explain each keyword's role in the paper. For each keyword, write a concise sentence explaining how it connects to the paper's contribution.**

*   **Two-Pass Technique**: The fundamental approach decomposing a 2D perspective transformation into two simpler 1D operations (horizontal then vertical). The paper's contribution is demonstrating that this two-pass method allows for efficient 3D transformations suited for existing hardware.
* The technique to decompose 2D perspective warps/wraps transformation into 2 simpler 1D operations (horizontal then vertical). The paper's contribution is showing that this 2-pass method allows for efficient 3D transformations suited for existing hardware.
*   **Scanline Order**: The principle of processing image data sequentially along horizontal and then vertical lines. This design choice connects to the paper's contribution by leveraging hardware preferences for sequential reads and writes, making complex warps feasible.
*   **Forward Warping**: The method of mapping source pixels to destination pixels, rather than vice-versa. While it can introduce gaps, the paper's contribution details how this method can be managed to achieve desired transformations, especially when hardware for inverse mapping is limited.
* the method of mapping source pixels to destination pixels, rather than the other way around. While it can introduce gaps, the paper details how this method can be managed to achieve desired transformations, as it works hand in hand with sequential processing to allow for less computationally-intensive processing than inverse-mapping at the time.

**4. What stood out to you about this paper? Must reference specific content from the paper (a technique, result, equation, or design choice). Generic or unrelated responses will not receive credit. 2–3 sentences.**

What stood out was the key idea of the "2-pass technique" to handle 3D transformations. By breaking down a complex 2D warp into two 1D resampling problems (horizontal then vertical), the paper provided an elegant and hardware-friendly solution to a computationally intensive problem. This decomposition allowed for practical texture mapping on early stream processors, showcasing innovative problem-solving for hardware constraints.
- the idea of the "2-pass technique" to handle 3D transformations stood out to me the most, as I still am having a hard time grasping why exactly it's less intensive for the hardwire. I understand that it is, but not exactly sure how/why?

**5. What's one thing you learned from this paper that you didn't know before? Be specific — name the concept, method, or result. Responses must relate directly to the paper's content. 2–3 sentences.**

I learned about the challenges of "forward warping" and how it can inherently leave gaps in the destination image. The paper highlights that this is mitigated by "integrating over source intervals," a technique necessary to ensure complete coverage. This contrasts with modern "inverse mapping," which naturally avoids gaps by querying source pixels for each destination pixel.

**Pick one of the thought questions posed by the presenters and answer it in your own words.**
**State which question you are answering, then give your response. 2–3 sentences.**

**Question:** Compare forward warping (this paper) vs inverse mapping (modern texturing).

**Response:** Forward warping, as used in this paper, projects source pixels to their new positions, which can lead to unsightly gaps or overlaps if not carefully managed. In contrast, inverse mapping, common in modern texturing, determines the color of each destination pixel by sampling the corresponding point in the source image. This inverse approach inherently avoids gaps and offers more precise control over anti-aliasing, making it generally preferred today.

**9. How does the paper you are reviewing connect to the other papers presented that week? Identify a shared theme, contrast, or relationship between this paper and at least one other paper from the same session. 2–3 sentences.**

This paper connects to "The Aliasing Problem in Computer-Generated Shaded Image" through a shared concern for image quality and computational efficiency. Both papers address fundamental challenges in computer graphics that were limited by hardware capabilities of their time. While this paper focuses on efficient 3D transformations, its "1D resampling problem" in each pass implicitly requires careful filtering (as discussed in Crow's paper) to avoid aliasing artifacts in the warped images.
</smtcmp_block>