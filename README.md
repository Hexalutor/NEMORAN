<h1>NEMORAN</h1>

<p><strong>Non-Euclidean Manifold Optics, Rendering, Animation and Navigation</strong></p>

<p>NEMORAN is an experimental 3D modeling, rendering, and animation application focused on non-Euclidean geometry and physically based light transport. Powered by the EPOK programming language and its OGRE rendering engine, NEMORAN combines an interactive scene editor with CUDA-accelerated path tracing, advanced materials, animation tools, and support for curved three-dimensional spaces.</p>

<p>Unlike conventional 3D rendering applications, NEMORAN is designed to explore geometries in which distances, light paths, and spatial relationships are governed by non-Euclidean metrics. The application supports traditional Euclidean rendering alongside spherical, hyperbolic, and spatially varying radial-curvature rendering.</p>

<h2>Application Preview</h2>

<p align="center">
  <img src="assets/nemoran-ui.png" alt="NEMORAN 3D editor and rendering interface" width="100%">
</p>

<h2>3D Scene Editor</h2>

<ul>
<li>Interactive 3D viewport with object selection, navigation, and transformation controls.</li>
<li>Support for translation, rotation, and scaling of scene objects.</li>
<li>Built-in geometric primitives, including cubes, spheres, planes, and cones.</li>
<li>FBX model importing and scene integration.</li>
<li>Hierarchical collections for organizing complex scenes.</li>
<li>Object visibility and rendering visibility controls.</li>
<li>Vertex, edge, and face editing tools.</li>
<li>Configurable smooth and flat shading.</li>
<li>Interactive camera positioning and perspective controls.</li>
<li>Multiple viewport shading modes, including wireframe, solid, transparent, and rendered previews.</li>
</ul>

<h2>Rendering Engine</h2>

<ul>
<li>CUDA-accelerated path tracing powered by EPOK and OGRE.</li>
<li>CPU and CUDA rendering backends.</li>
<li>Progressive sampling and radiance accumulation.</li>
<li>Configurable sample counts and light-bounce limits.</li>
<li>BVH-accelerated triangle intersection testing.</li>
<li>Direct and indirect illumination.</li>
<li>Diffuse and specular light transport.</li>
<li>Emissive geometry and physically based material response.</li>
<li>Support for multiple light sources and shadow evaluation.</li>
<li>Interactive rendering previews with progressive image refinement.</li>
<li>Configurable rendering resolution and quality settings.</li>
</ul>

<h2>Non-Euclidean Geometry</h2>

<ul>
<li>Rendering support for Euclidean three-dimensional space.</li>
<li>Dedicated rendering implementations for spherical three-dimensional geometry.</li>
<li>Dedicated rendering implementations for hyperbolic three-dimensional geometry.</li>
<li>Support for spatially varying radial curvature defined through mathematical functions.</li>
<li>Curvature-dependent light propagation and geometric path evaluation.</li>
<li>Numerical integration of curved light paths.</li>
<li>Curved-space triangle intersection and visibility calculations.</li>
<li>Configurable curvature values and geometric origin settings.</li>
<li>Animated curvature parameters through the application timeline.</li>
</ul>

<h2>Materials and Optics</h2>

<ul>
<li>Physically based metallic and roughness material parameters.</li>
<li>Diffuse and specular surface reflection.</li>
<li>Glass materials with configurable index of refraction.</li>
<li>Fresnel reflection and refraction.</li>
<li>Transparent dielectric transmission with color attenuation.</li>
<li>Rough and frosted glass effects.</li>
<li>Diffuse texture mapping.</li>
<li>Normal-map support.</li>
<li>UV-based texture sampling.</li>
<li>Emissive materials and configurable surface colors.</li>
<li>Additional glass-directed ray sampling for caustic effects in the Euclidean CUDA renderer.</li>
</ul>

<h2>Lighting</h2>

<ul>
<li>Point lights with configurable intensity, color, and distance.</li>
<li>Directional sunlight with adjustable orientation and intensity.</li>
<li>Area lights with configurable dimensions.</li>
<li>World illumination and background color controls.</li>
<li>Direct lighting with shadow evaluation.</li>
<li>Soft lighting through area-light sampling.</li>
<li>Glass transmission and shadow interactions.</li>
<li>Curvature-dependent light paths in supported non-Euclidean geometries.</li>
</ul>

<h2>Animation System</h2>

<ul>
<li>Integrated animation timeline with configurable frame ranges and playback speed.</li>
<li>Keyframe animation for object position, rotation, and scale.</li>
<li>Camera field-of-view animation.</li>
<li>Material color and roughness animation.</li>
<li>World color and illumination-strength animation.</li>
<li>Curvature keyframes for animated geometric environments.</li>
<li>Linear and Bezier keyframe interpolation.</li>
<li>Individual animation channels and keyframe editing.</li>
<li>Frame-by-frame scene evaluation.</li>
<li>Rendering of individual frames and animated sequences.</li>
</ul>

<h2>Interactive Rendering</h2>

<ul>
<li>Progressive CUDA rendering directly within the application viewport.</li>
<li>Persistent rendering processes for repeated preview updates.</li>
<li>Interactive camera updates without restarting the renderer for every frame.</li>
<li>Support for compatible scene-object and lighting updates.</li>
<li>Progressive image accumulation across rendering passes.</li>
<li>Rendering progress and timing diagnostics.</li>
<li>Automatic preview invalidation when scene changes require reinitialization.</li>
<li>Integration with the native EPOK rendering executable.</li>
</ul>

<h2>Image Processing and Output</h2>

<ul>
<li>PNG image rendering and export.</li>
<li>Support for additional image output formats.</li>
<li>Configurable image resolution and rendering quality.</li>
<li>Image denoising and firefly reduction.</li>
<li>Color grading and image adjustments.</li>
<li>Progressive accumulation of rendering samples.</li>
<li>Animation frame rendering and video export workflows.</li>
<li>Configurable output directories and filenames.</li>
</ul>

<h2>FBX Integration</h2>

<ul>
<li>Importing external FBX models into the scene editor.</li>
<li>Preservation of mesh geometry and object transformations.</li>
<li>Support for imported materials and texture references.</li>
<li>Integration of FBX cameras and lighting information.</li>
<li>Export of scene data for rendering through EPOK.</li>
<li>Conversion of imported geometry into reusable EPOK scene assets.</li>
<li>Support for embedded and external PNG and JPEG textures through the EPOK import pipeline.</li>
</ul>

<h2>Application Architecture</h2>

<ul>
<li>Desktop application developed with React, TypeScript, and Tauri.</li>
<li>Three.js-based interactive viewport and scene manipulation tools.</li>
<li>Rust-based native application backend.</li>
<li>Rendering performed through the EPOK programming language and OGRE.</li>
<li>CUDA execution for GPU-accelerated rendering workloads.</li>
<li>FBX-based scene exchange between the graphical editor and the rendering backend.</li>
<li>Persistent renderer communication for interactive preview updates.</li>
<li>Separation between scene editing, rendering execution, and image processing.</li>
</ul>

<h2>EPOK and OGRE</h2>

<p>NEMORAN uses EPOK as its rendering and computational foundation. EPOK is an experimental native programming language with AOT and JIT execution, CUDA support, and libraries for numerical computation and geometry.</p>

<p>OGRE provides the rendering infrastructure used by NEMORAN, including path tracing, material evaluation, light transport, acceleration structures, and geometry-specific CUDA implementations.</p>

<p>NEMORAN is developed as an independent application and maintained in a separate repository from the EPOK programming language.</p>

<h2>Current Development</h2>

<p>NEMORAN is an experimental application under active development. Its current implementation includes an interactive 3D editor, animation tools, FBX integration, physically based materials, CUDA path tracing, and rendering support for several non-Euclidean geometries.</p>

<p>The long-term direction of the project includes more general geometric spaces, higher-dimensional rendering, spacetime visualization, portals, and time-dependent light propagation. These are development goals rather than completed features.</p>

<p>NEMORAN aims to provide an environment where geometric spaces can be created, explored, animated, and rendered beyond the constraints of conventional Euclidean 3D graphics.</p>
