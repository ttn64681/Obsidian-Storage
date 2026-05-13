
### 3.List 3 keywords and concisely explain each keyword's role in the paper. For each keyword, write a concise sentence explaining how it connects to the paper's contribution.(Required.)
**Key Word 1: Parallel Pipeline**
Role: The core architectural design that distributes rendering tasks across many specialized processors (Geometry Engines, Fragment Generators, Image Engines).
Connection: This parallel architecture is the fundamental contribution that enabled the Reality Engine to achieve unprecedented rendering speeds and capabilities.

**Key Word 2: Multisample Anti-Aliasing (MSAA)**
Role: A technique that stores multiple sub-pixel samples for each pixel, then averages them to reduce jagged edges.
Connection: MSAA was a key innovation that allowed the Reality Engine to deliver high image quality with antialiasing in a single rendering pass, significantly improving on prior multi-pass methods.

**Key Word 3: Order Invariance**
Role: The property ensuring that the final pixel color remains consistent regardless of the drawing order of triangles.
Connection: This key insight facilitated the efficient, single-pass implementation of MSAA, contributing directly to both the performance and image quality of the Reality Engine.

### 4.What stood out to you about this paper? Must reference specific content from the paper (a technique, result, equation, or design choice). Generic or unrelated responses will not receive credit. 2–3 sentences.
What stood out to me was the usage of a 3 stage parallel pipeline with 335 independent processors, allowing for unprecedented speeds in geometry processing, parallel rasterization, and image rendering. This architecture served as the bedrock of modern GPUs which specialize in handling parallel processing.

### 5.What's one thing you learned from this paper that you didn't know before? Be specific — name the concept, method, or result. Responses must relate directly to the paper's content. 2–3 sentences.
Previously, I was not familiar with the difference between Multisample Anti-Aliasing vs other Anti-Aliasing methods such as Supersampling. The key insight is that, unlike with supersampling where you render the image at a large size and shrink it down, MSAA takes advantage of the sub-pixel samples and averages them out to determine the final pixel color. Since each sample coordinate is known, this allows for "order invariance," so that any triangle can be drawn in any order to achieve the final image.

### 7.Briefly explain your rating. What about the paper's content was covered well, or could be improved? Must relate directly to this paper's content — generic comments ('great slides', 'fun topic') will not receive credit (2-4 sentences)
I gave a 3 for content and visual quality due to the lack of visual images, or enough attention into making sure each concept presented was explained in a digestable way for a non-specialist audience. Because of this, I felt there wasn't enough time spent on explaining certain things, so the pacing felt off and somewhat rushed. 

### 8 .Pick one of the thought questions posed by the presenters and answer it in your own words.  
Question: Why does rendering an image in parallel across multiple processors result in such a large performance boost?  
Answer: Rendering in parallel distributes computationally intensive tasks like geometry transformations, rasterization, and pixel operations across numerous dedicated processors simultaneously. This parallel processing allows multiple parts of the scene or different stages of the rendering pipeline to be handled concurrently, drastically reducing the overall time required to generate a single frame.

### 9.How does the paper you are reviewing connect to the other papers presented that week?
