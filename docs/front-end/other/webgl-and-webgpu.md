# WebGL and WebGPU Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The WebGL answers target WebGL 2, which all major browsers support. The WebGPU answers target the W3C WebGPU spec and the WGSL shading language, as shipped in Chrome, Edge, Firefox and Safari.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is WebGL?](#1-what-is-webgl)
- [2: What is WebGPU?](#2-what-is-webgpu)
- [3: How is WebGPU different from WebGL at a high level?](#3-how-is-webgpu-different-from-webgl-at-a-high-level)
- [4: What is the role of the canvas element in WebGL and WebGPU?](#4-what-is-the-role-of-the-canvas-element-in-webgl-and-webgpu)
- [5: How do you get a WebGL 2 rendering context?](#5-how-do-you-get-a-webgl-2-rendering-context)
- [6: How do you get a WebGPU context?](#6-how-do-you-get-a-webgpu-context)
- [7: What is a shader?](#7-what-is-a-shader)
- [8: What is GLSL?](#8-what-is-glsl)
- [9: What is WGSL?](#9-what-is-wgsl)
- [10: What is a vertex shader?](#10-what-is-a-vertex-shader)
- [11: What is a fragment shader?](#11-what-is-a-fragment-shader)
- [12: What is a buffer in WebGL and WebGPU?](#12-what-is-a-buffer-in-webgl-and-webgpu)
- [13: What is a texture?](#13-what-is-a-texture)
- [14: What is a uniform?](#14-what-is-a-uniform)
- [15: What is an attribute in a vertex shader?](#15-what-is-an-attribute-in-a-vertex-shader)
- [16: What is a framebuffer?](#16-what-is-a-framebuffer)
- [17: What are the main stages of the rendering pipeline?](#17-what-are-the-main-stages-of-the-rendering-pipeline)
- [18: What is a draw call?](#18-what-is-a-draw-call)
- [19: What is clip space?](#19-what-is-clip-space)
- [20: What is a vertex array object in WebGL 2?](#20-what-is-a-vertex-array-object-in-webgl-2)
- [21: How do you compile and link a WebGL shader program?](#21-how-do-you-compile-and-link-a-webgl-shader-program)
- [22: How do you create a buffer and upload data in WebGL 2?](#22-how-do-you-create-a-buffer-and-upload-data-in-webgl-2)
- [23: What is the difference between ARRAY_BUFFER and ELEMENT_ARRAY_BUFFER?](#23-what-is-the-difference-between-array_buffer-and-element_array_buffer)
- [24: What is an adapter in WebGPU?](#24-what-is-an-adapter-in-webgpu)
- [25: What is a device in WebGPU?](#25-what-is-a-device-in-webgpu)
- [26: How do you request an adapter and a device in WebGPU?](#26-how-do-you-request-an-adapter-and-a-device-in-webgpu)
- [27: What is the queue in WebGPU?](#27-what-is-the-queue-in-webgpu)
- [28: What is a command encoder in WebGPU?](#28-what-is-a-command-encoder-in-webgpu)
- [29: What is a render pipeline in WebGPU?](#29-what-is-a-render-pipeline-in-webgpu)
- [30: What is a compute pipeline in WebGPU?](#30-what-is-a-compute-pipeline-in-webgpu)
- [31: What is a bind group in WebGPU?](#31-what-is-a-bind-group-in-webgpu)
- [32: What are GPUBufferUsage flags?](#32-what-are-gpubufferusage-flags)
- [33: What are texture filters?](#33-what-are-texture-filters)
- [34: What is mipmapping?](#34-what-is-mipmapping)
- [35: Why should you set the canvas width and height separately from its CSS size?](#35-why-should-you-set-the-canvas-width-and-height-separately-from-its-css-size)
- [36: What is the difference between varying in GLSL ES 1.00 and in and out in GLSL ES 3.00?](#36-what-is-the-difference-between-varying-in-glsl-es-100-and-in-and-out-in-glsl-es-300)
- [37: What is a uniform block?](#37-what-is-a-uniform-block)
- [38: What does gl.viewport do?](#38-what-does-glviewport-do)
- [39: What is the difference between clearing and drawing?](#39-what-is-the-difference-between-clearing-and-drawing)
- [40: What are texture coordinates?](#40-what-are-texture-coordinates)
- [41: Why do you call configure on the WebGPU canvas context?](#41-why-do-you-call-configure-on-the-webgpu-canvas-context)
- [42: What does navigator.gpu.getPreferredCanvasFormat return?](#42-what-does-navigatorgpugetpreferredcanvasformat-return)
- [43: When is a WebGPU command buffer run by the GPU?](#43-when-is-a-webgpu-command-buffer-run-by-the-gpu)
- [44: What is a sampler in WebGPU?](#44-what-is-a-sampler-in-webgpu)
- [45: What is premultipliedAlpha in WebGL context attributes?](#45-what-is-premultipliedalpha-in-webgl-context-attributes)
- [46: What is a vertex buffer layout in WebGPU?](#46-what-is-a-vertex-buffer-layout-in-webgpu)
- [47: How do the WebGPU and WebGL coordinate systems differ?](#47-how-do-the-webgpu-and-webgl-coordinate-systems-differ)
- [48: What is a GPUTexture?](#48-what-is-a-gputexture)
- [49: What are entry points in WGSL?](#49-what-are-entry-points-in-wgsl)
- [50: How do you check whether a browser supports WebGL or WebGPU?](#50-how-do-you-check-whether-a-browser-supports-webgl-or-webgpu)

### Moderate Questions (51-100)

- [51: How do you draw a triangle with WebGL 2 from start to finish?](#51-how-do-you-draw-a-triangle-with-webgl-2-from-start-to-finish)
- [52: How do you send a 4x4 matrix to a WebGL uniform?](#52-how-do-you-send-a-4x4-matrix-to-a-webgl-uniform)
- [53: How do you connect a buffer to a vertex attribute in WebGL?](#53-how-do-you-connect-a-buffer-to-a-vertex-attribute-in-webgl)
- [54: How do you give a texture to a sampler uniform in WebGL 2?](#54-how-do-you-give-a-texture-to-a-sampler-uniform-in-webgl-2)
- [55: How do you upload an image into a WebGL texture?](#55-how-do-you-upload-an-image-into-a-webgl-texture)
- [56: Why do WebGL 1 and WebGL 2 treat non-power-of-two textures differently?](#56-why-do-webgl-1-and-webgl-2-treat-non-power-of-two-textures-differently)
- [57: How do you handle a WebGL context loss?](#57-how-do-you-handle-a-webgl-context-loss)
- [58: How do you size a canvas correctly for high-DPI screens?](#58-how-do-you-size-a-canvas-correctly-for-high-dpi-screens)
- [59: How do you write a WGSL vertex shader that uses a struct for its output?](#59-how-do-you-write-a-wgsl-vertex-shader-that-uses-a-struct-for-its-output)
- [60: How do you write a fragment shader output in WGSL?](#60-how-do-you-write-a-fragment-shader-output-in-wgsl)
- [61: What is the difference between an explicit bind group layout and layout auto?](#61-what-is-the-difference-between-an-explicit-bind-group-layout-and-layout-auto)
- [62: How do you update a uniform buffer every frame in WebGPU?](#62-how-do-you-update-a-uniform-buffer-every-frame-in-webgpu)
- [63: What does a WebGPU render pass descriptor contain?](#63-what-does-a-webgpu-render-pass-descriptor-contain)
- [64: What does draw(3) do in WebGPU?](#64-what-does-draw3-do-in-webgpu)
- [65: How do you use an index buffer in WebGPU?](#65-how-do-you-use-an-index-buffer-in-webgpu)
- [66: What alignment rules apply to uniform data?](#66-what-alignment-rules-apply-to-uniform-data)
- [67: How do you declare and use a storage buffer in WGSL?](#67-how-do-you-declare-and-use-a-storage-buffer-in-wgsl)
- [68: How do you run a compute shader in WebGPU?](#68-how-do-you-run-a-compute-shader-in-webgpu)
- [69: What is workgroup_size in WGSL?](#69-what-is-workgroup_size-in-wgsl)
- [70: How do you read GPU results back to JavaScript?](#70-how-do-you-read-gpu-results-back-to-javascript)
- [71: Why does a buffer need MAP_READ to be read back?](#71-why-does-a-buffer-need-map_read-to-be-read-back)
- [72: How do you handle WebGPU errors and device loss?](#72-how-do-you-handle-webgpu-errors-and-device-loss)
- [73: What does pushErrorScope and popErrorScope do?](#73-what-does-pusherrorscope-and-poperrorscope-do)
- [74: How do you upload pixel data into a WebGPU texture?](#74-how-do-you-upload-pixel-data-into-a-webgpu-texture)
- [75: How do you sample a texture in WGSL?](#75-how-do-you-sample-a-texture-in-wgsl)
- [76: How do you add a depth buffer in WebGPU?](#76-how-do-you-add-a-depth-buffer-in-webgpu)
- [77: How do you turn on depth testing in WebGL 2?](#77-how-do-you-turn-on-depth-testing-in-webgl-2)
- [78: How does alpha blending work, and how do you turn it on?](#78-how-does-alpha-blending-work-and-how-do-you-turn-it-on)
- [79: How do you draw many copies of one mesh in WebGL 2?](#79-how-do-you-draw-many-copies-of-one-mesh-in-webgl-2)
- [80: How do you do instancing in WebGPU?](#80-how-do-you-do-instancing-in-webgpu)
- [81: Why should you avoid calling gl.getError every frame?](#81-why-should-you-avoid-calling-glgeterror-every-frame)
- [82: What does getExtension do in WebGL?](#82-what-does-getextension-do-in-webgl)
- [83: How do you render to a texture in WebGL 2?](#83-how-do-you-render-to-a-texture-in-webgl-2)
- [84: How do you render to a texture in WebGPU?](#84-how-do-you-render-to-a-texture-in-webgpu)
- [85: Why do you call context.getCurrentTexture each frame?](#85-why-do-you-call-contextgetcurrenttexture-each-frame)
- [86: How do you measure GPU time in WebGPU?](#86-how-do-you-measure-gpu-time-in-webgpu)
- [87: How do you ask for optional features and limits in WebGPU?](#87-how-do-you-ask-for-optional-features-and-limits-in-webgpu)
- [88: How do the WebGL drawElements index types differ?](#88-how-do-the-webgl-drawelements-index-types-differ)
- [89: What do adapter.limits tell you?](#89-what-do-adapterlimits-tell-you)
- [90: How do runtime-sized arrays work in WGSL?](#90-how-do-runtime-sized-arrays-work-in-wgsl)
- [91: How do you turn on multisampling (MSAA) in WebGPU?](#91-how-do-you-turn-on-multisampling-msaa-in-webgpu)
- [92: How do you upload an image to WebGPU without a manual copy?](#92-how-do-you-upload-an-image-to-webgpu-without-a-manual-copy)
- [93: How do you use a video as a texture in WebGPU?](#93-how-do-you-use-a-video-as-a-texture-in-webgpu)
- [94: How should a render loop use requestAnimationFrame?](#94-how-should-a-render-loop-use-requestanimationframe)
- [95: How do you debug a WebGL shader?](#95-how-do-you-debug-a-webgl-shader)
- [96: How do you debug WebGPU code?](#96-how-do-you-debug-webgpu-code)
- [97: Why are labels useful in WebGPU?](#97-why-are-labels-useful-in-webgpu)
- [98: How do you use WebGL in a web worker with OffscreenCanvas?](#98-how-do-you-use-webgl-in-a-web-worker-with-offscreencanvas)
- [99: Can you share a WebGPU device between the main thread and a worker?](#99-can-you-share-a-webgpu-device-between-the-main-thread-and-a-worker)
- [100: How do you pick between one large buffer and many small buffers?](#100-how-do-you-pick-between-one-large-buffer-and-many-small-buffers)

### Advanced Questions (101-150)

- [101: Why is the WebGL state machine expensive for performance?](#101-why-is-the-webgl-state-machine-expensive-for-performance)
- [102: How does WebGPU avoid the costs of global state?](#102-how-does-webgpu-avoid-the-costs-of-global-state)
- [103: What is a render bundle and when is it useful?](#103-what-is-a-render-bundle-and-when-is-it-useful)
- [104: Why is pipeline creation slow, and how do you avoid stalls?](#104-why-is-pipeline-creation-slow-and-how-do-you-avoid-stalls)
- [105: How does WebGPU handle synchronization between passes?](#105-how-does-webgpu-handle-synchronization-between-passes)
- [106: When should you use writeBuffer and when should you map a buffer?](#106-when-should-you-use-writebuffer-and-when-should-you-map-a-buffer)
- [107: How do you reduce draw calls in a large scene?](#107-how-do-you-reduce-draw-calls-in-a-large-scene)
- [108: What are indirect draws and dispatches, and why do they matter?](#108-what-are-indirect-draws-and-dispatches-and-why-do-they-matter)
- [109: How do WebGPU bind groups map to native APIs?](#109-how-do-webgpu-bind-groups-map-to-native-apis)
- [110: How does WGSL relate to SPIR-V and other shader formats?](#110-how-does-wgsl-relate-to-spir-v-and-other-shader-formats)
- [111: What are the implicit conversion rules in WGSL and why do they matter when porting GLSL?](#111-what-are-the-implicit-conversion-rules-in-wgsl-and-why-do-they-matter-when-porting-glsl)
- [112: What are address spaces in WGSL?](#112-what-are-address-spaces-in-wgsl)
- [113: How do workgroup memory and barriers work?](#113-how-do-workgroup-memory-and-barriers-work)
- [114: What are atomics in WGSL and when do you use them?](#114-what-are-atomics-in-wgsl-and-when-do-you-use-them)
- [115: How do you design bind groups within the limit of four?](#115-how-do-you-design-bind-groups-within-the-limit-of-four)
- [116: What are the security concerns for WebGL and WebGPU?](#116-what-are-the-security-concerns-for-webgl-and-webgpu)
- [117: How does WebGL protect against out-of-bounds reads?](#117-how-does-webgl-protect-against-out-of-bounds-reads)
- [118: Why does WebGPU zero-initialize buffers and textures?](#118-why-does-webgpu-zero-initialize-buffers-and-textures)
- [119: How do precision and float types differ between GLSL ES and WGSL?](#119-how-do-precision-and-float-types-differ-between-glsl-es-and-wgsl)
- [120: How do depth ranges differ, and how do you adapt your projection matrix?](#120-how-do-depth-ranges-differ-and-how-do-you-adapt-your-projection-matrix)
- [121: How do texture origins differ between WebGL and WebGPU?](#121-how-do-texture-origins-differ-between-webgl-and-webgpu)
- [122: How do dynamic uniform buffer offsets help scene rendering?](#122-how-do-dynamic-uniform-buffer-offsets-help-scene-rendering)
- [123: What are the main ways to handle device loss in WebGPU?](#123-what-are-the-main-ways-to-handle-device-loss-in-webgpu)
- [124: How do you handle WebGL context loss across a complex app?](#124-how-do-you-handle-webgl-context-loss-across-a-complex-app)
- [125: How do you build a G-buffer with several render targets?](#125-how-do-you-build-a-g-buffer-with-several-render-targets)
- [126: How do you implement shadow mapping in WebGPU?](#126-how-do-you-implement-shadow-mapping-in-webgpu)
- [127: What should you consider when choosing the canvas format and HDR output?](#127-what-should-you-consider-when-choosing-the-canvas-format-and-hdr-output)
- [128: How do you build a particle simulation with compute shaders?](#128-how-do-you-build-a-particle-simulation-with-compute-shaders)
- [129: What race conditions can happen in compute shaders, and how do you avoid them?](#129-what-race-conditions-can-happen-in-compute-shaders-and-how-do-you-avoid-them)
- [130: Can you run WebGPU code inside an OffscreenCanvas in a worker?](#130-can-you-run-webgpu-code-inside-an-offscreencanvas-in-a-worker)
- [131: How would you port a WebGL 2 app to WebGPU?](#131-how-would-you-port-a-webgl-2-app-to-webgpu)
- [132: What are the main pitfalls when converting GLSL to WGSL?](#132-what-are-the-main-pitfalls-when-converting-glsl-to-wgsl)
- [133: How do you choose a fallback when WebGPU is not available?](#133-how-do-you-choose-a-fallback-when-webgpu-is-not-available)
- [134: What is the browser support status for WebGPU as of late 2026?](#134-what-is-the-browser-support-status-for-webgpu-as-of-late-2026)
- [135: What is the standards status of WebGPU and WGSL?](#135-what-is-the-standards-status-of-webgpu-and-wgsl)
- [136: How do you choose between WebGL 2 and WebGPU for a new project?](#136-how-do-you-choose-between-webgl-2-and-webgpu-for-a-new-project)
- [137: What is the difference between WebGL 1 and WebGL 2?](#137-what-is-the-difference-between-webgl-1-and-webgl-2)
- [138: What are the limits of WebGL 2 compared with WebGPU?](#138-what-are-the-limits-of-webgl-2-compared-with-webgpu)
- [139: How do you use transform feedback as a compute step in WebGL 2?](#139-how-do-you-use-transform-feedback-as-a-compute-step-in-webgl-2)
- [140: How do you benchmark WebGL and WebGPU fairly?](#140-how-do-you-benchmark-webgl-and-webgpu-fairly)
- [141: How do you measure GPU time in WebGL 2?](#141-how-do-you-measure-gpu-time-in-webgl-2)
- [142: How do you manage shaders in a production app?](#142-how-do-you-manage-shaders-in-a-production-app)
- [143: How do you handle large scenes with frustum culling and level of detail?](#143-how-do-you-handle-large-scenes-with-frustum-culling-and-level-of-detail)
- [144: How do you build GPU-driven culling with compute and indirect draws?](#144-how-do-you-build-gpu-driven-culling-with-compute-and-indirect-draws)
- [145: How would you design a rendering library that supports both WebGL 2 and WebGPU?](#145-how-would-you-design-a-rendering-library-that-supports-both-webgl-2-and-webgpu)
- [146: What are the pitfalls of float precision on mobile GPUs?](#146-what-are-the-pitfalls-of-float-precision-on-mobile-gpus)
- [147: A WebGPU app renders a black screen on some Linux machines. How do you investigate?](#147-a-webgpu-app-renders-a-black-screen-on-some-linux-machines-how-do-you-investigate)
- [148: Frame times spike every few seconds in a WebGL app. What causes this?](#148-frame-times-spike-every-few-seconds-in-a-webgl-app-what-causes-this)
- [149: How would you draw millions of points in a data visualization?](#149-how-would-you-draw-millions-of-points-in-a-data-visualization)
- [150: How do you do GPU picking for clicks on 3D objects?](#150-how-do-you-do-gpu-picking-for-clicks-on-3d-objects)

---

# Easy Questions (1-50)

## 1: What is WebGL?

WebGL is a JavaScript API for drawing 2D and 3D graphics in the browser. It runs on the canvas element and uses the GPU through OpenGL ES. Most code you write for WebGL is shader code (GLSL) plus calls that set up buffers and draw triangles.

## 2: What is WebGPU?

WebGPU is the newer browser API for GPU work. It gives you rendering and general compute (running your own code on the GPU) with a design that is closer to modern native APIs like Vulkan, Metal and Direct3D 12. It is the successor to WebGL, but WebGL is still widely used.

## 3: How is WebGPU different from WebGL at a high level?

WebGL uses one big global state machine. You bind things, change settings, and then draw. WebGPU uses objects that you create ahead of time, such as pipelines and bind groups, and you record commands into a command buffer that the GPU runs later. WebGPU also supports compute shaders, and WebGL does not.

## 4: What is the role of the canvas element in WebGL and WebGPU?

The canvas element is the surface you draw on. You ask it for a rendering context, either a WebGL context or a WebGPU context. Everything you draw ends up in that canvas.

## 5: How do you get a WebGL 2 rendering context?

Call getContext with the string webgl2 on a canvas element. If it returns null, the browser or the device does not support WebGL 2.

```javascript
const canvas = document.querySelector("canvas");
const gl = canvas.getContext("webgl2");

if (!gl) {
  throw new Error("WebGL 2 is not supported here");
}
```

## 6: How do you get a WebGPU context?

Ask the canvas for a context named webgpu. Then request an adapter (a handle to a physical GPU) and a device (the logical connection you create resources with).

```javascript
const canvas = document.querySelector("canvas");
const context = canvas.getContext("webgpu");
const adapter = await navigator.gpu.requestAdapter();
const device = await adapter.requestDevice();
```

## 7: What is a shader?

A shader is a small program that runs on the GPU. A vertex shader runs once for each vertex and decides where it goes on screen. A fragment shader runs once for each pixel covered by a triangle and decides its color.

## 8: What is GLSL?

GLSL is the C-like shading language used by WebGL. WebGL 2 uses GLSL ES 3.00, which starts with the line `#version 300 es`. Shaders are written as text strings in JavaScript and compiled at runtime.

## 9: What is WGSL?

WGSL (WebGPU Shading Language) is the shading language for WebGPU. It has a Rust-like syntax with explicit types such as f32, u32 and vec4f. WGSL is the only shading language that WebGPU accepts in the browser.

## 10: What is a vertex shader?

A vertex shader receives per-vertex data, such as position, normal and texture coordinates. Its main job is to output a clip-space position. It can also pass extra values to the fragment shader.

## 11: What is a fragment shader?

A fragment shader runs for each pixel (fragment) that a triangle covers. It usually outputs a color. It can read textures, uniform values and values passed from the vertex shader.

## 12: What is a buffer in WebGL and WebGPU?

A buffer is a block of memory on the GPU. You store vertex data, index data or uniform data in buffers. In WebGL you create one with gl.createBuffer and fill it with gl.bufferData. In WebGPU you create one with device.createBuffer and fill it with device.queue.writeBuffer.

## 13: What is a texture?

A texture is an image or a grid of data stored on the GPU. Shaders read textures with sampling, which means picking values from the grid at a given coordinate. Textures are used for colors, normal maps and lookup tables, and sometimes for general data.

## 14: What is a uniform?

A uniform is a value that stays the same for every vertex or pixel during one draw call. Examples are a transform matrix, the time, or a light color. You set uniforms from JavaScript before drawing.

## 15: What is an attribute in a vertex shader?

An attribute is a per-vertex input to a vertex shader. In GLSL ES 3.00 you declare it with the in keyword, for example `in vec3 a_position;`. Each attribute reads its values from a buffer.

## 16: What is a framebuffer?

A framebuffer is a set of images that a draw call writes to. The default framebuffer is the canvas. You can also create your own framebuffer in WebGL 2 and attach textures to it, which is how you render to a texture.

## 17: What are the main stages of the rendering pipeline?

The pipeline takes vertex data and turns it into pixels. The vertex shader runs first and transforms each vertex. Then the GPU assembles triangles, clips them to the view, and rasterizes them into fragments. The fragment shader runs next, and then the GPU runs depth and blend tests before writing the final color.

## 18: What is a draw call?

A draw call is a command that tells the GPU to draw a set of vertices or triangles using the current settings. In WebGL 2 you call gl.drawArrays or gl.drawElements. In WebGPU you call draw or drawIndexed on a render pass encoder. Each draw call has some CPU overhead, so apps try to keep their number low.

## 19: What is clip space?

Clip space is the coordinate system the vertex shader writes to. Visible x and y values run from -1 to 1, and the center of the screen is at 0, 0. In WebGL, z values from -1 to 1 are visible. In WebGPU, z values from 0 to 1 are visible.

## 20: What is a vertex array object in WebGL 2?

A vertex array object (VAO) stores the attribute setup for a set of buffers. It remembers which buffer feeds which attribute and how to read it. You bind a VAO before a draw call, and it saves you from repeating the attribute setup each time.

```javascript
const vao = gl.createVertexArray();
gl.bindVertexArray(vao);
// set up buffers and attributes here
gl.bindVertexArray(null);
```

## 21: How do you compile and link a WebGL shader program?

Create a vertex shader and a fragment shader from source strings, compile each one, and attach both to a program. Then link the program. Check the compile and link status, because WebGL does not throw errors for bad shader code.

```javascript
function createShader(gl, type, source) {
  const shader = gl.createShader(type);
  gl.shaderSource(shader, source);
  gl.compileShader(shader);
  if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
    throw new Error(gl.getShaderInfoLog(shader));
  }
  return shader;
}

function createProgram(gl, vsSource, fsSource) {
  const program = gl.createProgram();
  gl.attachShader(program, createShader(gl, gl.VERTEX_SHADER, vsSource));
  gl.attachShader(program, createShader(gl, gl.FRAGMENT_SHADER, fsSource));
  gl.linkProgram(program);
  if (!gl.getProgramParameter(program, gl.LINK_STATUS)) {
    throw new Error(gl.getProgramInfoLog(program));
  }
  return program;
}
```

## 22: How do you create a buffer and upload data in WebGL 2?

Call gl.createBuffer, bind it to a target such as gl.ARRAY_BUFFER, and then call gl.bufferData with a typed array. The typed array sets the data type and size.

```javascript
const positions = new Float32Array([0, 0.5, -0.5, -0.5, 0.5, -0.5]);

const buffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
gl.bufferData(gl.ARRAY_BUFFER, positions, gl.STATIC_DRAW);
```

## 23: What is the difference between ARRAY_BUFFER and ELEMENT_ARRAY_BUFFER?

ARRAY_BUFFER holds vertex attribute data such as positions and colors. ELEMENT_ARRAY_BUFFER holds indices, which tell the GPU the order in which to use vertices. Indices let you reuse a vertex in several triangles without copying it.

## 24: What is an adapter in WebGPU?

An adapter represents a GPU that the browser can use. It is returned by navigator.gpu.requestAdapter. An adapter tells you what the hardware can do, through its features and limits. You get a device from the adapter.

## 25: What is a device in WebGPU?

A device is the connection you use to create resources and send work to the GPU. You get one from adapter.requestDevice. Buffers, textures, pipelines and command encoders all come from the device.

## 26: How do you request an adapter and a device in WebGPU?

Call navigator.gpu.requestAdapter first. It can return null, which means WebGPU is not available, so check for that. Then call requestDevice on the adapter. You can also ask for optional features at this point.

```javascript
if (!navigator.gpu) {
  throw new Error("WebGPU is not supported in this browser");
}

const adapter = await navigator.gpu.requestAdapter();
if (!adapter) {
  throw new Error("No suitable GPU was found");
}

const device = await adapter.requestDevice();
```

## 27: What is the queue in WebGPU?

The queue is device.queue. You use it to write data into buffers and textures, and to submit command buffers for the GPU to run. Commands in the queue run in the order they were submitted.

## 28: What is a command encoder in WebGPU?

A command encoder records GPU commands, such as render passes, compute passes and copies. When you call finish on it, you get a command buffer. You then pass that command buffer to device.queue.submit.

```javascript
const encoder = device.createCommandEncoder();
// record passes here
device.queue.submit([encoder.finish()]);
```

## 29: What is a render pipeline in WebGPU?

A render pipeline holds the settings for drawing: the vertex and fragment shaders, the vertex input layout, the primitive type, the blend state and the output formats. You create it once and reuse it. Changing many pipeline settings at draw time is not how WebGPU works.

## 30: What is a compute pipeline in WebGPU?

A compute pipeline runs a compute shader. A compute shader does general work on the GPU and does not produce triangles. You use it for things like physics, image filters and sorting. You start it with a dispatch call.

## 31: What is a bind group in WebGPU?

A bind group groups the resources a shader needs, such as uniform buffers, storage buffers, textures and samplers. The shader refers to each resource by its group and binding number. You bind a whole group in one call to the render or compute pass.

## 32: What are GPUBufferUsage flags?

Usage flags tell WebGPU what you plan to do with a buffer. For example, GPUBufferUsage.VERTEX lets you use it as vertex data, GPUBufferUsage.UNIFORM lets you use it as a uniform buffer, and GPUBufferUsage.COPY_DST lets you write to it. You must include every flag you need, because WebGPU checks them when you use the buffer.

## 33: What are texture filters?

A texture filter decides how the GPU picks colors when a texture is drawn at a size other than its original size. Nearest filtering takes the closest texel and gives a blocky look. Linear filtering blends the four closest texels and gives a smooth look. Both WebGL and WebGPU have samplers that set these filters.

## 34: What is mipmapping?

A mipmap is a set of smaller copies of a texture, each half the size of the one before. When a texture is drawn small, the GPU picks a smaller mip level. This reduces flickering (aliasing) and makes sampling faster. In WebGL you call gl.generateMipmap. In WebGPU you create the mip levels yourself or with a helper.

## 35: Why should you set the canvas width and height separately from its CSS size?

The canvas width and height attributes set the real pixel count of the drawing surface. The CSS size only sets how big the canvas looks on the page. If they do not match, the image is stretched. A common pattern is to multiply the CSS size by window.devicePixelRatio for the canvas size.

## 36: What is the difference between varying in GLSL ES 1.00 and in and out in GLSL ES 3.00?

In GLSL ES 1.00 (WebGL 1), you pass values from the vertex shader to the fragment shader with varying. In GLSL ES 3.00 (WebGL 2), you use out in the vertex shader and in in the fragment shader. The fragment shader also declares its own out variable for the final color.

## 37: What is a uniform block?

A uniform block groups several uniforms into one named block. In WebGL 2 you declare it with the uniform keyword and a block name. You can back the block with a single buffer, so one buffer upload updates many values.

## 38: What does gl.viewport do?

gl.viewport sets the rectangle of the canvas that drawing is mapped to. Clip space is stretched to fill that rectangle. You usually set it to the full canvas size, and you must set it again after you resize the canvas.

## 39: What is the difference between clearing and drawing?

Clearing sets every pixel of a target to one color, and it usually happens at the start of a frame. Drawing writes shapes onto the target. In WebGL you call gl.clear. In WebGPU you clear by setting loadOp to clear and giving a clearValue in the render pass.

## 40: What are texture coordinates?

Texture coordinates, often called UVs, are values from 0 to 1 that tell the shader where to read from a texture. The vertex shader usually passes them to the fragment shader. The fragment shader then uses them to sample the texture.

## 41: Why do you call configure on the WebGPU canvas context?

configure links the canvas context to a device and sets the format of the texture you draw to. You also set the alpha mode there. You call it once before rendering, and again if the canvas size or the format needs to change.

```javascript
const format = navigator.gpu.getPreferredCanvasFormat();
context.configure({
  device,
  format,
  alphaMode: "premultiplied",
});
```

## 42: What does navigator.gpu.getPreferredCanvasFormat return?

It returns the texture format that the browser prefers for canvas output on the current device. The value is usually bgra8unorm or rgba8unorm. You should use this value in configure, so the format matches what the compositor expects.

## 43: When is a WebGPU command buffer run by the GPU?

You record commands into a command buffer with an encoder, and then call device.queue.submit. The GPU runs the commands later, not during the call. The browser then presents the canvas texture on the next frame.

## 44: What is a sampler in WebGPU?

A sampler is a separate object that controls how a texture is read. It sets the filter mode (nearest or linear) and the address mode (what happens outside 0 to 1, such as clamp or repeat). You create it with device.createSampler and pass it in a bind group.

## 45: What is premultipliedAlpha in WebGL context attributes?

It is an option you pass to getContext, with a default of true. It tells the browser that the color values in the canvas have their alpha already multiplied in. If you draw semi-transparent images with alpha blending in WebGL, you should keep this setting in mind when you set up blending.

## 46: What is a vertex buffer layout in WebGPU?

A vertex buffer layout describes how one vertex buffer is split into attributes. It gives the stride (the number of bytes per vertex), the step mode (per vertex or per instance), and a list of attributes. Each attribute has a shader location, a format and an offset.

## 47: How do the WebGPU and WebGL coordinate systems differ?

Both use clip space with x and y from -1 to 1 and y pointing up. WebGPU uses z from 0 to 1, but WebGL uses z from -1 to 1. Texture data is also laid out differently, because WebGPU texture rows start at the top and WebGL images are often flipped on upload. You must adjust projection matrices and texture uploads when porting.

## 48: What is a GPUTexture?

A GPUTexture is a texture object created with device.createTexture. You set its size, format, mip level count and usage flags. The usage flags tell WebGPU whether you will sample the texture, write to it, or use it as a render target.

## 49: What are entry points in WGSL?

An entry point is a function marked with @vertex, @fragment or @compute. The JavaScript side picks the entry point by name when it creates a pipeline. A single WGSL module can hold several entry points.

```wgsl
@vertex
fn vs_main(@builtin(vertex_index) i: u32) -> @builtin(position) vec4f {
  let pos = array(vec2f(0.0, 0.5), vec2f(-0.5, -0.5), vec2f(0.5, -0.5));
  return vec4f(pos[i], 0.0, 1.0);
}

@fragment
fn fs_main() -> @location(0) vec4f {
  return vec4f(1.0, 0.4, 0.2, 1.0);
}
```

## 50: How do you check whether a browser supports WebGL or WebGPU?

For WebGL, call getContext on a canvas and check whether the result is null. For WebGPU, check whether navigator.gpu exists, then check whether requestAdapter returns an adapter. Always have a fallback path, because support also depends on the device and driver.

```javascript
function detectGraphics() {
  if (navigator.gpu) {
    return "webgpu";
  }
  const canvas = document.createElement("canvas");
  if (canvas.getContext("webgl2")) {
    return "webgl2";
  }
  return "none";
}
```

# Moderate Questions (51-100)

## 51: How do you draw a triangle with WebGL 2 from start to finish?

You compile a shader program, create a buffer with three positions, and set up a VAO that points the position attribute at the buffer. Then you set the viewport, clear the canvas and call drawArrays. Most of the work is setup. Each frame only needs a clear and a draw.

```javascript
gl.useProgram(program);
gl.bindVertexArray(vao);
gl.viewport(0, 0, canvas.width, canvas.height);
gl.clearColor(0, 0, 0, 1);
gl.clear(gl.COLOR_BUFFER_BIT);
gl.drawArrays(gl.TRIANGLES, 0, 3);
```

## 52: How do you send a 4x4 matrix to a WebGL uniform?

Get the uniform location with gl.getUniformLocation, then call gl.uniformMatrix4fv. The third argument is the transpose flag, which must be false in WebGL. Pass a Float32Array with 16 values in column-major order.

```javascript
const loc = gl.getUniformLocation(program, "u_matrix");
gl.useProgram(program);
gl.uniformMatrix4fv(loc, false, matrixFloat32Array);
```

## 53: How do you connect a buffer to a vertex attribute in WebGL?

Bind the buffer to gl.ARRAY_BUFFER, get the attribute location, turn it on with enableVertexAttribArray, and describe the layout with vertexAttribPointer. The last call tells WebGL the size of each vertex, the data type, the stride and the offset.

```javascript
const loc = gl.getAttribLocation(program, "a_position");
gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
gl.enableVertexAttribArray(loc);
gl.vertexAttribPointer(loc, 2, gl.FLOAT, false, 0, 0);
```

## 54: How do you give a texture to a sampler uniform in WebGL 2?

Choose a texture unit with gl.activeTexture, bind the texture to that unit, and set the sampler uniform to the unit number. The sampler uniform takes an index, not a texture object. Texture units start at gl.TEXTURE0.

```javascript
gl.activeTexture(gl.TEXTURE0);
gl.bindTexture(gl.TEXTURE_2D, texture);
gl.uniform1i(gl.getUniformLocation(program, "u_image"), 0);
```

## 55: How do you upload an image into a WebGL texture?

Create a texture, bind it, set the filter and wrap settings, and call gl.texImage2D with the image element. Set gl.UNPACK_FLIP_Y_WEBGL first if your image origin is at the top. WebGL images load asynchronously, so do the upload after the image has loaded.

```javascript
const image = new Image();
image.src = "cat.png";
await image.decode();

const texture = gl.createTexture();
gl.bindTexture(gl.TEXTURE_2D, texture);
gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, image);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
```

## 56: Why do WebGL 1 and WebGL 2 treat non-power-of-two textures differently?

WebGL 1 only allowed mipmaps on textures whose width and height were powers of two. Textures with other sizes had to use clamp-to-edge wrapping and no mipmaps. WebGL 2 removed this limit, so any size can use mipmaps and repeat wrapping.

## 57: How do you handle a WebGL context loss?

The browser can take the GPU context away, for example after a driver crash or a long time in the background. Listen for webglcontextlost and call preventDefault so the browser can restore the context. Then listen for webglcontextrestored and create all your buffers, textures and programs again.

```javascript
canvas.addEventListener("webglcontextlost", (event) => {
  event.preventDefault();
  cancelAnimationFrame(frameId);
});

canvas.addEventListener("webglcontextrestored", () => {
  setupResources(gl);
  frameId = requestAnimationFrame(render);
});
```

## 58: How do you size a canvas correctly for high-DPI screens?

Multiply the CSS width and height by window.devicePixelRatio and set those values as the canvas width and height. Then set the viewport to the new size. Recalculate on resize, and update the projection matrix when the size changes.

```javascript
function resizeCanvas(canvas, gl) {
  const dpr = window.devicePixelRatio || 1;
  const width = Math.floor(canvas.clientWidth * dpr);
  const height = Math.floor(canvas.clientHeight * dpr);
  if (canvas.width !== width || canvas.height !== height) {
    canvas.width = width;
    canvas.height = height;
  }
  gl.viewport(0, 0, width, height);
}
```

## 59: How do you write a WGSL vertex shader that uses a struct for its output?

Declare a struct with a field marked @builtin(position) for the clip-space position, and add any extra fields with @location numbers. Return the struct from the vertex function. The fragment shader then receives the same struct, with the @location fields as inputs.

```wgsl
struct VertexOut {
  @builtin(position) position: vec4f,
  @location(0) color: vec3f,
};

@vertex
fn vs_main(@location(0) pos: vec2f, @location(1) color: vec3f) -> VertexOut {
  var out: VertexOut;
  out.position = vec4f(pos, 0.0, 1.0);
  out.color = color;
  return out;
}
```

## 60: How do you write a fragment shader output in WGSL?

Return a vec4f from a function marked @fragment and give the return value @location(0). The number matches a color target in the render pipeline. If you have several targets, use a struct with one @location field for each target.

```wgsl
@fragment
fn fs_main(@location(0) color: vec3f) -> @location(0) vec4f {
  return vec4f(color, 1.0);
}
```

## 61: What is the difference between an explicit bind group layout and layout auto?

With layout set to auto, WebGPU builds the pipeline layout and bind group layouts from the shader code. This is quick to write, but the bind groups you create from the pipeline can only be used with that pipeline. An explicit layout lets you share one bind group across several pipelines, which is useful for shared resources like the camera.

```javascript
const bindGroupLayout = device.createBindGroupLayout({
  entries: [
    {
      binding: 0,
      visibility: GPUShaderStage.VERTEX,
      buffer: { type: "uniform" },
    },
  ],
});

const pipelineLayout = device.createPipelineLayout({
  bindGroupLayouts: [bindGroupLayout],
});
```

## 62: How do you update a uniform buffer every frame in WebGPU?

Write the new values with device.queue.writeBuffer. This copies data from a typed array into the buffer and is the simplest and fastest way for most small updates. You do not need to map the buffer for this.

```javascript
const uniformData = new Float32Array(16);
// fill uniformData with the new matrix values
device.queue.writeBuffer(uniformBuffer, 0, uniformData);
```

## 63: What does a WebGPU render pass descriptor contain?

It lists the color attachments, which are the textures the pass draws into. For each attachment you set the view, the load operation (clear or load), the store operation (store or discard) and the clear value. You can also add a depth stencil attachment.

```javascript
const pass = encoder.beginRenderPass({
  colorAttachments: [
    {
      view: context.getCurrentTexture().createView(),
      clearValue: { r: 0, g: 0, b: 0, a: 1 },
      loadOp: "clear",
      storeOp: "store",
    },
  ],
});
pass.setPipeline(pipeline);
pass.draw(3);
pass.end();
```

## 64: What does draw(3) do in WebGPU?

It draws three vertices with the vertices numbered 0, 1 and 2, which is one triangle for the triangle-list topology. The first argument is the vertex count, and the optional second argument is the instance count. Vertex data can come from the shader itself, using the vertex_index builtin.

## 65: How do you use an index buffer in WebGPU?

Create a buffer with the INDEX usage flag, write the indices into it, and call setIndexBuffer on the render pass with the index format. Then call drawIndexed with the index count. Use uint16 for up to 65,536 vertices and uint32 for more.

```javascript
pass.setVertexBuffer(0, vertexBuffer);
pass.setIndexBuffer(indexBuffer, "uint16");
pass.drawIndexed(indexCount);
```

## 66: What alignment rules apply to uniform data?

Uniform buffers in WebGL 2 use the std140 layout, and WGSL uniform buffers follow similar rules. A vec3 takes the space of a vec4, and arrays and structs are padded so each element starts at a multiple of 16 bytes. If the JavaScript data does not follow these rules, the shader reads the wrong values.

## 67: How do you declare and use a storage buffer in WGSL?

Declare a var in the storage address space with a binding number. Use an array type, and for a read-write buffer use var<storage, read_write>. The array size can be left out for a runtime-sized array, and the size comes from the buffer.

```wgsl
struct Particle {
  pos: vec2f,
  vel: vec2f,
};

@group(0) @binding(0) var<storage, read_write> particles: array<Particle>;
```

## 68: How do you run a compute shader in WebGPU?

Begin a compute pass, set the pipeline and bind groups, and call dispatchWorkgroups with the number of workgroups in x, y and z. The total number of threads is the workgroup count multiplied by the workgroup size from the shader.

```javascript
const pass = encoder.beginComputePass();
pass.setPipeline(computePipeline);
pass.setBindGroup(0, bindGroup);
pass.dispatchWorkgroups(Math.ceil(count / 64));
pass.end();
device.queue.submit([encoder.finish()]);
```

## 69: What is workgroup_size in WGSL?

workgroup_size is an attribute on a compute entry point that sets how many threads run together in one workgroup, for example @workgroup_size(64). Threads in a workgroup can share memory and synchronize with each other. Pick sizes that fit the GPU, and 64 or 128 is a common starting point.

## 70: How do you read GPU results back to JavaScript?

Copy the data into a buffer that has the MAP_READ usage, using copyBufferToBuffer. Then call mapAsync with GPUMapMode.READ, read the mapped range, and unmap the buffer. Readback is slow because it waits for the GPU, so avoid doing it every frame.

```javascript
const readBuffer = device.createBuffer({
  size: byteLength,
  usage: GPUBufferUsage.COPY_DST | GPUBufferUsage.MAP_READ,
});

encoder.copyBufferToBuffer(resultBuffer, 0, readBuffer, 0, byteLength);
device.queue.submit([encoder.finish()]);

await readBuffer.mapAsync(GPUMapMode.READ);
const result = new Float32Array(readBuffer.getMappedRange().slice());
readBuffer.unmap();
```

## 71: Why does a buffer need MAP_READ to be read back?

MAP_READ tells WebGPU the buffer can be mapped for reading by the CPU. A buffer without this flag cannot be mapped, so mapAsync fails. A buffer that uses MAP_READ can only be combined with COPY_DST, not with most other usages.

## 72: How do you handle WebGPU errors and device loss?

Most WebGPU errors are validation errors. They are sent to device.onuncapturederror if no error scope catches them. Device loss is reported by device.lost, which is a promise. Listen for both, and recreate the device and your resources if the device is lost.

```javascript
device.onuncapturederror = (event) => {
  console.error("WebGPU error:", event.error.message);
};

device.lost.then((info) => {
  console.warn("Device lost:", info.reason, info.message);
});
```

## 73: What does pushErrorScope and popErrorScope do?

pushErrorScope starts a scope that catches errors of a given filter type, such as validation or out-of-memory. popErrorScope ends the scope and returns a promise with the first error it caught, or null if there was none. Scopes nest, so you can check one section of work at a time.

```javascript
device.pushErrorScope("validation");
const buffer = device.createBuffer({ size: 0, usage: GPUBufferUsage.VERTEX });
const error = await device.popErrorScope();
if (error) {
  console.error(error.message);
}
```

## 74: How do you upload pixel data into a WebGPU texture?

Create a texture with the COPY_DST and TEXTURE_BINDING usages, then call device.queue.writeTexture. You give the texture, the data, the bytes per row and the size. Bytes per row must be a multiple of 256 in WebGPU.

```javascript
const texture = device.createTexture({
  size: [width, height],
  format: "rgba8unorm",
  usage: GPUTextureUsage.TEXTURE_BINDING | GPUTextureUsage.COPY_DST,
});

device.queue.writeTexture(
  { texture },
  pixels,
  { bytesPerRow: width * 4 },
  { width, height },
);
```

## 75: How do you sample a texture in WGSL?

Declare a texture_2d<f32> and a sampler in bind group entries, then call textureSample with the texture, the sampler and the UV coordinate. textureSample only works in fragment shaders and compute shaders that use uniform control flow. Use textureLoad when you want to read exact texels by integer coordinates.

```wgsl
@group(0) @binding(0) var tex: texture_2d<f32>;
@group(0) @binding(1) var samp: sampler;

@fragment
fn fs_main(@location(0) uv: vec2f) -> @location(0) vec4f {
  return textureSample(tex, samp, uv);
}
```

## 76: How do you add a depth buffer in WebGPU?

Create a texture with the depth24plus or depth32float format and the RENDER_ATTACHMENT usage. Add it to the render pass as depthStencilAttachment with a clear depth value of 1.0. The render pipeline needs a matching depthStencil state with depthWriteEnabled set to true and a depthCompare value such as less.

```javascript
const depthTexture = device.createTexture({
  size: [canvas.width, canvas.height],
  format: "depth24plus",
  usage: GPUTextureUsage.RENDER_ATTACHMENT,
});

const pass = encoder.beginRenderPass({
  colorAttachments: [/* color attachment */],
  depthStencilAttachment: {
    view: depthTexture.createView(),
    depthClearValue: 1.0,
    depthLoadOp: "clear",
    depthStoreOp: "store",
  },
});
```

## 77: How do you turn on depth testing in WebGL 2?

Enable the test with gl.enable(gl.DEPTH_TEST), and clear the depth buffer each frame with gl.clear(gl.DEPTH_BUFFER_BIT) together with the color bit. The default depth function is gl.LESS. The default canvas in WebGL usually has a depth buffer, but you can ask for one in getContext if you need it.

## 78: How does alpha blending work, and how do you turn it on?

Blending mixes the new pixel color with the color already in the target, using the alpha value. In WebGL 2 you call gl.enable(gl.BLEND) and gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA). In WebGPU you set the blend state on the color target of the render pipeline, with a color and alpha component.

```javascript
targets: [{
  format,
  blend: {
    color: { srcFactor: 'src-alpha', dstFactor: 'one-minus-src-alpha', operation: 'add' },
    alpha: { srcFactor: 'one', dstFactor: 'one-minus-src-alpha', operation: 'add' },
  },
}],
```

## 79: How do you draw many copies of one mesh in WebGL 2?

Use drawArraysInstanced or drawElementsInstanced. Put per-instance data, such as position or color, in a buffer, and set its attribute divisor to 1 with vertexAttribDivisor. Each instance then reads the next value instead of the next vertex.

```javascript
gl.bindBuffer(gl.ARRAY_BUFFER, instanceBuffer);
gl.enableVertexAttribArray(offsetLoc);
gl.vertexAttribPointer(offsetLoc, 2, gl.FLOAT, false, 0, 0);
gl.vertexAttribDivisor(offsetLoc, 1);
gl.drawArraysInstanced(gl.TRIANGLES, 0, 3, instanceCount);
```

## 80: How do you do instancing in WebGPU?

Add a vertex buffer layout with stepMode set to instance, and give it the per-instance attributes. Then call draw or drawIndexed with an instance count. The shader reads the per-instance values with the same @location numbers it uses for vertex data.

```javascript
buffers: [
  { arrayStride: 8, stepMode: 'vertex', attributes: [{ shaderLocation: 0, offset: 0, format: 'float32x2' }] },
  { arrayStride: 8, stepMode: 'instance', attributes: [{ shaderLocation: 1, offset: 0, format: 'float32x2' }] },
],
```

## 81: Why should you avoid calling gl.getError every frame?

gl.getError reports the last error and is a synchronous call. In some drivers it forces the CPU to wait until the GPU catches up, which stalls the frame. Check errors during development, and keep the checks out of the release render loop.

## 82: What does getExtension do in WebGL?

getExtension turns on an optional WebGL feature, such as float render targets with EXT_color_buffer_float. It returns null if the feature is missing. Always check the return value before you use the feature, and fall back to a simpler path when it is null.

```javascript
const ext = gl.getExtension("EXT_color_buffer_float");
if (!ext) {
  console.warn("Float render targets are not available");
}
```

## 83: How do you render to a texture in WebGL 2?

Create a framebuffer, create a texture with a size and format, and attach the texture to the framebuffer's color attachment. Bind the framebuffer, draw, and then bind null to go back to the canvas. The texture can then be sampled in a later pass.

```javascript
const fb = gl.createFramebuffer();
gl.bindFramebuffer(gl.FRAMEBUFFER, fb);
gl.framebufferTexture2D(
  gl.FRAMEBUFFER,
  gl.COLOR_ATTACHMENT0,
  gl.TEXTURE_2D,
  targetTexture,
  0,
);
// draw into the texture here
gl.bindFramebuffer(gl.FRAMEBUFFER, null);
```

## 84: How do you render to a texture in WebGPU?

Create a texture with the RENDER_ATTACHMENT and TEXTURE_BINDING usages. Use its view as the color attachment in a render pass. In a later pass, bind the same texture for sampling. You cannot use the same texture as a render target and a sampled input in one pass.

## 85: Why do you call context.getCurrentTexture each frame?

The canvas context gives you a new texture for each frame, and it is the one the browser will show. The texture is only valid for the current frame, so you should not keep a reference to it. Create the view from it inside the frame's render function.

```javascript
function frame() {
  const view = context.getCurrentTexture().createView();
  // use view in a render pass
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

## 86: How do you measure GPU time in WebGPU?

Use timestamp queries. Request the timestamp-query feature when you create the device, create a query set, and write timestamps at the start and end of a pass. Then resolve the query set into a buffer and read it back. Timestamps are not always available, because browsers may lower their precision or disable them.

## 87: How do you ask for optional features and limits in WebGPU?

Check adapter.features to see what is supported, then pass the names you want in requiredFeatures to requestDevice. For limits, check adapter.limits and pass larger values in requiredLimits when you need them. Requesting something the adapter does not support makes requestDevice fail.

```javascript
const device = await adapter.requestDevice({
  requiredFeatures: adapter.features.has("timestamp-query")
    ? ["timestamp-query"]
    : [],
  requiredLimits: {
    maxStorageBufferBindingSize: adapter.limits.maxStorageBufferBindingSize,
  },
});
```

## 88: How do the WebGL drawElements index types differ?

WebGL 2 supports UNSIGNED_SHORT and UNSIGNED_INT for index buffers. UNSIGNED_SHORT uses 16 bits per index and is limited to 65,536 vertices. UNSIGNED_INT uses 32 bits and needs WebGL 2 or the OES_element_index_uint extension in WebGL 1. Pass the matching type to drawElements.

```javascript
const indices = new Uint32Array([0, 1, 2, 2, 1, 3]);
gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, indexBuffer);
gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, indices, gl.STATIC_DRAW);
gl.drawElements(gl.TRIANGLES, indices.length, gl.UNSIGNED_INT, 0);
```

## 89: What do adapter.limits tell you?

adapter.limits lists the maximum values the GPU supports, such as the largest texture size, the maximum uniform buffer size, the number of bind groups and the number of storage buffers per stage. Use them to pick data sizes that will work on weaker devices. The default device limits are conservative, so you must ask for more if you need it.

## 90: How do runtime-sized arrays work in WGSL?

A storage buffer can end with an array with no length, such as array<f32>. Its length is taken from the size of the bound buffer, and you can read it with arrayLength. This lets one shader work on buffers of different sizes.

```wgsl
@group(0) @binding(0) var<storage, read> values: array<f32>;

@compute @workgroup_size(64)
fn main(@builtin(global_invocation_id) id: vec3u) {
  if (id.x >= arrayLength(&values)) {
    return;
  }
  let v = values[id.x];
}
```

## 91: How do you turn on multisampling (MSAA) in WebGPU?

Set sampleCount to 4 in the texture that you draw into and in the render pipeline's multisample state. Then draw into the multisampled texture and set resolveTarget on the color attachment to a normal texture. The GPU resolves the samples into the resolve target at the end of the pass.

## 92: How do you upload an image to WebGPU without a manual copy?

Use createImageBitmap to decode the image, then call device.queue.copyExternalImageToTexture. The source can be an ImageBitmap, canvas or video frame. The texture needs the COPY_DST and RENDER_ATTACHMENT usages for this call.

```javascript
const response = await fetch("cat.png");
const bitmap = await createImageBitmap(await response.blob());

const texture = device.createTexture({
  size: [bitmap.width, bitmap.height],
  format: "rgba8unorm",
  usage:
    GPUTextureUsage.TEXTURE_BINDING |
    GPUTextureUsage.COPY_DST |
    GPUTextureUsage.RENDER_ATTACHMENT,
});

device.queue.copyExternalImageToTexture({ source: bitmap }, { texture }, [
  bitmap.width,
  bitmap.height,
]);
```

## 93: How do you use a video as a texture in WebGPU?

Call device.importExternalTexture with the video element and use the result in a bind group. The imported texture is only valid for the current task or frame, so you must import it again for each frame. Use the texture_external type in WGSL, with textureSampleBaseClampToEdge.

## 94: How should a render loop use requestAnimationFrame?

Call requestAnimationFrame once per frame and schedule the next call at the start of your render function. Use the timestamp it passes to measure time between frames. Stop the loop when the canvas is hidden or the page is not visible, to save power.

```javascript
let last = 0;
function frame(now) {
  const dt = (now - last) / 1000;
  last = now;
  update(dt);
  render();
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

## 95: How do you debug a WebGL shader?

WebGL has no debugger for shader code, so you use indirect methods. Output intermediate values as colors, and use readPixels to read the color back. Check compile and link logs with getShaderInfoLog and getProgramInfoLog. Browser tools such as the Spector.js capture tool can show you draw calls and their state.

## 96: How do you debug WebGPU code?

WebGPU reports validation errors with clear messages, so read them first. Use error scopes to tie errors to a section of code. Browser developer tools also have WebGPU panels that show buffers and pipelines. Add shader output as colors, or write values to a debug buffer and read them back with mapAsync.

## 97: Why are labels useful in WebGPU?

Most WebGPU objects accept a label property. The label is shown in error messages and in browser developer tools, which makes errors much easier to trace. Give labels to buffers, pipelines, bind groups and passes, and they cost almost nothing.

```javascript
const buffer = device.createBuffer({
  label: "particle positions",
  size: 4096,
  usage: GPUBufferUsage.STORAGE,
});
```

## 98: How do you use WebGL in a web worker with OffscreenCanvas?

Create an OffscreenCanvas in the main thread from the canvas, and transfer it to a worker with postMessage. In the worker, call getContext on the OffscreenCanvas as you would on a normal canvas. The worker then draws without blocking the main thread.

```javascript
// main thread
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ canvas: offscreen }, [offscreen]);

// worker.js
self.onmessage = (event) => {
  const gl = event.data.canvas.getContext("webgl2");
  // draw with gl here
};
```

## 99: Can you share a WebGPU device between the main thread and a worker?

No. A GPUDevice belongs to the thread that created it, and it cannot be sent in a message. You create the adapter and device inside the worker, and then create the canvas context there from an OffscreenCanvas. Pass data, such as scene state, between threads with normal messages or shared buffers.

## 100: How do you pick between one large buffer and many small buffers?

One large buffer is easier to manage, and you can use dynamic offsets to bind parts of it. Many small buffers give you more freedom, but each one adds binding overhead. For data that changes together, such as per-object transforms, one buffer with offsets usually works best. For resources with very different lifetimes, use separate buffers.

# Advanced Questions (101-150)

## 101: Why is the WebGL state machine expensive for performance?

WebGL keeps a lot of global state, such as the bound program, buffers, textures, blend and depth settings. Each change goes through the driver and is checked for errors. Apps that switch state many times per frame spend CPU time on these changes, so the usual fix is to sort draws by state and reduce switches.

## 102: How does WebGPU avoid the costs of global state?

WebGPU packs most state into immutable objects: pipelines, bind groups and render bundles. Validation runs when you create these objects, not on every draw. A draw call then only sets a few references, which is cheap. This also lets the driver prepare work ahead of time.

## 103: What is a render bundle and when is it useful?

A render bundle is a list of draw commands that you record once and replay with executeBundles. It is useful for static scene parts that draw the same way every frame, such as a background or a level's geometry. You still must keep the bound resources valid, and bundles cannot change the render pass attachments.

```javascript
const encoder = device.createRenderBundleEncoder({
  colorFormats: [format],
});
encoder.setPipeline(pipeline);
encoder.setBindGroup(0, bindGroup);
encoder.draw(3);
const bundle = encoder.finish();

// each frame
pass.executeBundles([bundle]);
```

## 104: Why is pipeline creation slow, and how do you avoid stalls?

Creating a render pipeline compiles the shader for the GPU, and that can take a long time. createRenderPipeline blocks the caller until it is done. createRenderPipelineAsync returns a promise, so you can create pipelines in the background and draw only when they are ready.

```javascript
const pipeline = await device.createRenderPipelineAsync({
  layout: "auto",
  vertex: { module, entryPoint: "vs_main" },
  fragment: { module, entryPoint: "fs_main", targets: [{ format }] },
});
```

## 105: How does WebGPU handle synchronization between passes?

WebGPU tracks resource usage between passes inside a command buffer, and the driver inserts barriers where needed. You do not write barriers yourself. Commands in one queue run in order, but you must not use a resource as a writable target and a sampled input in the same pass. The API reports those conflicts as validation errors.

## 106: When should you use writeBuffer and when should you map a buffer?

writeBuffer is simplest and is good for data up to a few megabytes that changes often. Mapping lets you write directly into memory that the GPU can read, which avoids one copy for large uploads. Use mappedAtCreation for initial data, and keep mapping for large streaming uploads where a copy would cost too much.

```javascript
const buffer = device.createBuffer({
  size: data.byteLength,
  usage: GPUBufferUsage.VERTEX,
  mappedAtCreation: true,
});
new Float32Array(buffer.getMappedRange()).set(data);
buffer.unmap();
```

## 107: How do you reduce draw calls in a large scene?

Merge static meshes into one buffer, use instancing for repeated objects, and sort draws by pipeline and bind group. Use texture atlases so one bind group can cover many objects. Each step cuts CPU work, and the GPU often runs faster too.

## 108: What are indirect draws and dispatches, and why do they matter?

An indirect draw reads its draw arguments (vertex count, instance count and so on) from a GPU buffer instead of from JavaScript. WebGPU has drawIndirect, drawIndexedIndirect and dispatchWorkgroupsIndirect. A compute pass can write those arguments, so the GPU decides what to draw without a readback. This is the basis of GPU-driven rendering.

## 109: How do WebGPU bind groups map to native APIs?

WebGPU bind groups are a portable version of the descriptor sets in Vulkan, the argument buffers in Metal and the descriptor tables in Direct3D 12. The browser maps each one to the native concept. This is why WebGPU asks you to group resources by how often they change, with a small number of groups that each hold related data.

## 110: How does WGSL relate to SPIR-V and other shader formats?

WGSL is the source you write. Browsers translate it to the shader format of the native API. Chrome uses Tint for this, and Firefox uses Naga. Tint and Naga can output SPIR-V for Vulkan, MSL for Metal and HLSL for Direct3D 12, depending on the platform. This means shaders compile at run time on the user's machine, so compile errors show up in the browser.

## 111: What are the implicit conversion rules in WGSL and why do they matter when porting GLSL?

WGSL does not convert types implicitly. An int does not become a float without an explicit call such as f32(x). GLSL often does these conversions for you, so ported code can fail to compile. Also, integer division and bit operations follow their own rules, so check the results when you port.

## 112: What are address spaces in WGSL?

Address spaces say where a variable lives. The function space holds local variables. The private space holds module-level variables for each invocation. The workgroup space is shared by threads in one workgroup. The uniform and storage spaces hold data from bind groups, and the handle space holds textures and samplers.

## 113: How do workgroup memory and barriers work?

Variables in the workgroup address space are shared by all threads in one workgroup. Threads write to them, then call workgroupBarrier so every thread waits before reading. Without the barrier, the reads can see stale values. This is common in reductions and tile-based filters.

```wgsl
var<workgroup> tile: array<f32, 64>;

@compute @workgroup_size(64)
fn main(@builtin(local_invocation_index) i: u32) {
  tile[i] = f32(i);
  workgroupBarrier();
  let neighbor = tile[(i + 1u) % 64u];
}
```

## 114: What are atomics in WGSL and when do you use them?

Atomics are operations, such as atomicAdd and atomicMax, that update a value in one indivisible step. They work on atomic<u32> or atomic<i32> values in storage or workgroup memory. Use them when many threads update the same value, such as counting or building histograms. They are slower than plain writes, so avoid them when you can.

## 115: How do you design bind groups within the limit of four?

The default maxBindGroups limit is 4, although a device can ask for more if the adapter allows it. Put data that never changes, such as the camera, in group 0. Put per-material data in group 1 and per-object data in group 2, with dynamic offsets for objects. Keep the layout the same across pipelines when you can.

## 116: What are the security concerns for WebGL and WebGPU?

GPU code can read memory it should not, so browsers check bounds and zero-initialize memory. Timing data and GPU capabilities can be used to fingerprint a user. Some GPU drivers have had bugs that lead to crashes or data leaks. Browsers reduce risk with origin isolation, reduced timer precision and checks on resource access.

## 117: How does WebGL protect against out-of-bounds reads?

WebGL requires that reads outside a buffer or texture return zero or a clamped value, so reads cannot leak other memory. Some implementations enforce this in software. The WEBGL_robustness extension adds more guarantees for context loss and reset handling. WebGPU has the same goal and checks bounds in the shader when needed.

## 118: Why does WebGPU zero-initialize buffers and textures?

Without zeroing, a new buffer could show data from another page or process. WebGPU requires that new buffers and textures start with zeros, so the API does not leak data between apps. The cost is a small clear when you create a resource. Large buffers that you fill right away can skip this cost by using mappedAtCreation.

## 119: How do precision and float types differ between GLSL ES and WGSL?

GLSL ES has the precision qualifiers lowp, mediump and highp, and the GPU may use the lower precision if you ask for it. WGSL only has f32 by default, and 16-bit floats need the f16 extension and the shader-f16 device feature. On mobile GPUs, f16 can be much faster, but it has a small range and loses precision quickly.

## 120: How do depth ranges differ, and how do you adapt your projection matrix?

WebGL maps depth from -1 to 1 in clip space, and WebGPU maps it from 0 to 1. A standard OpenGL-style projection matrix gives the wrong depth in WebGPU. You can use a WebGPU projection matrix that writes z from 0 to 1, or remap your matrix in the shader. Make sure depth comparisons still match the range you chose.

## 121: How do texture origins differ between WebGL and WebGPU?

In WebGPU, the first row of texture data is the top of the image, and texture coordinates start at the top left. In WebGL, the first row uploaded is the bottom of the image unless you set UNPACK_FLIP_Y_WEBGL. Clip space is the same in both, with y pointing up. When you port UVs and uploads, check the vertical direction on a test image.

## 122: How do dynamic uniform buffer offsets help scene rendering?

You can put the data for many objects in one uniform buffer and bind it once with a dynamic offset for each draw. The offset must be a multiple of the minUniformBufferOffsetAlignment limit, usually 256 bytes. This cuts the number of bind group objects you create and switch between.

```javascript
const layout = device.createBindGroupLayout({
  entries: [
    {
      binding: 0,
      visibility: GPUShaderStage.VERTEX,
      buffer: { type: "uniform", hasDynamicOffset: true },
    },
  ],
});

pass.setBindGroup(0, bindGroup, [objectIndex * 256]);
```

## 123: What are the main ways to handle device loss in WebGPU?

When device.lost resolves, the device and its resources are gone. Your app should check the reason, and recreate the adapter, device, pipelines, buffers and textures. Keep the data needed to rebuild them on the CPU. Do not try to use old objects, because the calls will fail.

## 124: How do you handle WebGL context loss across a complex app?

Keep a registry of every resource you create, with the code to recreate it. On webglcontextlost, stop the render loop and mark resources as invalid. On webglcontextrestored, get the new context, recreate each resource from the registry, and start the loop again. Keep large textures on the CPU, or reload them from a source, to avoid long restore times.

## 125: How do you build a G-buffer with several render targets?

In WebGL 2, attach several textures to the framebuffer and call drawBuffers to list which attachments the fragment shader writes to. In the shader, declare one out variable for each target with a layout location. In WebGPU, give the render pass several color attachments and list one fragment target per attachment with a matching @location in the shader.

```wgsl
struct GBufferOut {
  @location(0) albedo: vec4f,
  @location(1) normal: vec4f,
};

@fragment
fn fs_main(@location(0) n: vec3f) -> GBufferOut {
  var out: GBufferOut;
  out.albedo = vec4f(1.0);
  out.normal = vec4f(normalize(n) * 0.5 + 0.5, 1.0);
  return out;
}
```

## 126: How do you implement shadow mapping in WebGPU?

Render the scene from the light's point of view into a depth-only texture. In the main pass, transform each vertex into light space, sample the shadow texture, and compare the depth. Use a comparison sampler with compare set to less so the GPU does the test. Add a small depth bias to avoid shadow acne, and use percentage-closer filtering for softer edges.

```wgsl
@group(0) @binding(2) var shadowMap: texture_depth_2d;
@group(0) @binding(3) var shadowSampler: sampler_comparison;

fn shadowFactor(uv: vec2f, depth: f32) -> f32 {
  return textureSampleCompare(shadowMap, shadowSampler, uv, depth - 0.005);
}
```

## 127: What should you consider when choosing the canvas format and HDR output?

The preferred canvas format is usually an 8-bit format, and it is the safest choice. Some browsers and displays support higher precision formats, such as rgba16float with an extended tone mapping mode in configure. Higher precision costs more memory and bandwidth. Pick the format from getPreferredCanvasFormat unless you have a clear need, and do your own tone mapping for HDR output.

## 128: How do you build a particle simulation with compute shaders?

Store particle state in a storage buffer, and run a compute pass that updates each particle. Use two buffers and swap them each frame, so the shader reads the old state and writes the new state. Then draw the particles with instancing, reading from the buffer you just wrote. This avoids race conditions and keeps all the work on the GPU.

## 129: What race conditions can happen in compute shaders, and how do you avoid them?

If two threads write to the same element without coordination, the final value depends on timing. You avoid this by giving each thread its own output index, by using two buffers (read and write) for simulation steps, or by using atomics when many threads must update one value. Use workgroup barriers when threads in a group depend on each other.

## 130: Can you run WebGPU code inside an OffscreenCanvas in a worker?

Yes. The worker can request its own adapter and device and call getContext('webgpu') on an OffscreenCanvas that was transferred from the main thread. The device lives only in that worker. This lets the main thread stay responsive while the worker renders, and the canvas output still appears on the page.

## 131: How would you port a WebGL 2 app to WebGPU?

Start by splitting the renderer into resource creation, state and draw code. Convert each GLSL shader to WGSL, and replace the global state calls with pipeline and bind group objects. Move uniform data into buffers with the right alignment, and check the depth range and texture origin. Keep the WebGL renderer working behind the same interface until the WebGPU version passes your visual tests.

## 132: What are the main pitfalls when converting GLSL to WGSL?

Check these first: WGSL has no implicit type conversions, and the built-in names have changed, such as texture functions and gl_FragCoord (which is @builtin(position) in WGSL). Uniform layouts need matching alignment in JavaScript. The depth range is 0 to 1, and texture rows start at the top. Also, uniform control flow rules limit where textureSample can be called.

## 133: How do you choose a fallback when WebGPU is not available?

Check for navigator.gpu and request an adapter. If either step fails, load a WebGL 2 renderer, or a simpler renderer if WebGL 2 is missing as well. Load the WebGPU code only when it is needed, so the fallback does not pay for a large bundle. Log which path was used, because bugs often show up on only one path.

```javascript
async function createRenderer(canvas) {
  if (navigator.gpu) {
    const adapter = await navigator.gpu.requestAdapter();
    if (adapter) {
      const { WebGpuRenderer } = await import("./webgpu-renderer.js");
      return new WebGpuRenderer(canvas, adapter);
    }
  }
  const { WebGl2Renderer } = await import("./webgl2-renderer.js");
  return new WebGl2Renderer(canvas);
}
```

## 134: What is the browser support status for WebGPU as of late 2026?

WebGPU is enabled by default in Chrome and Edge from version 113 on Windows, macOS and ChromeOS, and on newer Android devices from Chrome 121. Firefox ships it on Windows from version 141, and on macOS Tahoe with Apple silicon from version 145. Safari supports it from version 26 on macOS, iOS, iPadOS and visionOS. Linux and some older devices are still limited, so check the WebGPU implementation status page before you rely on it.

## 135: What is the standards status of WebGPU and WGSL?

WebGPU is a W3C spec that is still at the Candidate Recommendation Draft stage, and WGSL is at the same stage as a separate spec. The drafts can still change, so you should avoid features that are only in the drafts unless you can test them. Check the W3C spec pages before you rely on a new API.

## 136: How do you choose between WebGL 2 and WebGPU for a new project?

Choose WebGL 2 when you need the widest reach, such as older devices, and the app does not need compute shaders. Choose WebGPU when you need compute, want lower CPU overhead, or plan to use features that only the newer API has. Many teams ship WebGPU with a WebGL 2 fallback during the transition.

## 137: What is the difference between WebGL 1 and WebGL 2?

WebGL 2 is based on OpenGL ES 3.0. It adds GLSL ES 3.00, vertex array objects, instancing, 3D textures, uniform buffers, transform feedback, non-power-of-two mipmaps and more texture formats. WebGL 2 is now the normal baseline, and WebGL 1 is legacy.

## 138: What are the limits of WebGL 2 compared with WebGPU?

WebGL 2 has no compute shaders and no storage buffers that shaders can write to in general use. It has a single global state machine, fewer ways to synchronize, and less control over the GPU pipeline. It also has no good GPU timing in many browsers, because timer extensions are limited.

## 139: How do you use transform feedback as a compute step in WebGL 2?

Transform feedback lets a vertex shader write its outputs into buffers, without drawing pixels. You bind the output buffers to the transform feedback object, call beginTransformFeedback, and draw with rasterization turned off. This is a workaround for compute and is slower than real compute shaders.

## 140: How do you benchmark WebGL and WebGPU fairly?

Use the same scene, the same resolution, the same DPR and the same camera path. Warm up first so that shader compile time is not counted. Measure GPU time separately from CPU frame time, and report the median and the 95th percentile, not only the average. Run each test in a fresh tab, and test on several devices.

## 141: How do you measure GPU time in WebGL 2?

The usual way is the EXT_disjoint_timer_query_webgl2 extension, which many browsers limit or disable for security reasons. If it is missing, measure the frame time on the CPU and use gl.finish or readPixels only in test builds, because they stall the pipeline. Sampling frame times over many frames gives a useful estimate.

## 142: How do you manage shaders in a production app?

Keep shaders in separate files and bundle them with your build tool. Make a cache that keeps compiled pipelines keyed by their settings, so the same shader is not compiled twice. In development, hot reload the shader files and recreate only the affected pipelines. Use a shader prewarm step on startup to avoid stalls during play.

## 143: How do you handle large scenes with frustum culling and level of detail?

Build a bounding volume (such as a sphere or box) for each object, and skip objects outside the camera's frustum on the CPU. Pick a simpler mesh or lower texture mip for far objects. Stream textures in as the camera moves, and keep the most used ones in memory. This keeps the number of draw calls and the memory use under control.

## 144: How do you build GPU-driven culling with compute and indirect draws?

A compute pass reads the object bounds and the camera planes from buffers, and it writes one indirect draw command per visible object into a storage buffer. A counter tracks how many commands were written. The render pass then calls drawIndexedIndirect for each command. No readback is needed, so the CPU does not wait for the GPU.

## 145: How would you design a rendering library that supports both WebGL 2 and WebGPU?

Define a small renderer interface for the things the app needs, such as creating meshes, textures, materials and drawing a frame. Keep the scene logic independent of the backend. Put the WebGL and WebGPU code behind that interface, and test both with the same scenes. Leave out features that only one backend has, or mark them as optional.

## 146: What are the pitfalls of float precision on mobile GPUs?

Some mobile GPUs use lower precision for highp in fragment shaders, and they may give wrong results for large values or fine depth. Normals and positions stored in f16 lose detail quickly. Do the math in higher precision where it matters, keep world positions relative to the camera, and test on real devices. Use the right texture format for the data you store.

## 147: A WebGPU app renders a black screen on some Linux machines. How do you investigate?

First check whether navigator.gpu exists and whether requestAdapter returns an adapter. Then check the adapter's features and limits, and log any error from device.onuncapturederror. Linux support depends on the browser version and the driver, so compare with a known good machine. Add a fallback path and show a clear message, so users know the problem is the browser and not the app.

## 148: Frame times spike every few seconds in a WebGL app. What causes this?

Common causes are shader compilation on first use, texture uploads that block the thread, and garbage collection from creating objects every frame. Another cause is a large readback that stalls the GPU. Measure each part with timers, precompile shaders at startup, reuse typed arrays, and upload textures in small steps across frames.

## 149: How would you draw millions of points in a data visualization?

Use one buffer with the point positions and a single instanced or point draw, not one draw call per point. Filter and cull points on the GPU with a compute pass when the data changes. Use level of detail or density binning for zoomed out views. Keep the data in typed arrays and upload only the parts that change.

## 150: How do you do GPU picking for clicks on 3D objects?

Render each object into an offscreen texture using a unique ID as its color, and then read the pixel under the mouse. In WebGL 2, use readPixels. In WebGPU, copy that pixel into a buffer and read it with mapAsync. Reading only one pixel keeps the cost low, and you can run the copy a frame late to avoid waiting on the GPU.
