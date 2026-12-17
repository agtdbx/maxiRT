**English** · [Français](README.fr.md)

# maxiRT — Advanced Ray Tracer

<p align="center">
  <strong>High-fidelity ray tracer with advanced optics</strong><br>
  42 School graphics project | C • CPU Ray Tracing
</p>

---

## 📖 Overview

**maxiRT** is a complete real-time ray tracer written in pure C, which renders images using ray tracing. The project explores advanced 3D rendering techniques and physically realistic optics.

Unlike real-time rasterization engines (OpenGL, Vulkan), ray tracing faithfully simulates the path of light to achieve unmatched visual realism: reflections, refractions, shadows, ...

**Philosophy:** High-quality CPU rendering — Every pixel is computed by physically simulating light.

---

## 🖼️ Screenshots

![All objects](readme-data/objects.png)
*Every object available in maxiRT*

![Reflection](readme-data/reflexion.png)
*Partial reflection on a teapot*

![Refraction](readme-data/refraction.png)
*Refraction through a sphere, with the menu visible*

![Skybox](readme-data/skybox.png)
*Skybox and texture with a normal map*

![Complex scene](readme-data/complexe.png)
*Complex scene*

![Complex scene, cartoon](readme-data/complexe-cartoon.png)
*Complex scene with the cartoon effect*

![Complex scene, reflection](readme-data/complexe-reflexion.png)
*Complex scene where every wall is a mirror*

---

## ✨ Features

### Mandatory part

- ✅ **Primitive geometric objects** — Sphere, plane, cylinder, cone (mathematical equations)
- ✅ **3D transformations** — Translation and rotation for all objects
- ✅ **Configurable camera** — Adjustable position and orientation
- ✅ **Lighting** — Multiple spotlights, variable intensity, cast shadows
- ✅ **Specular** — Shine effect (specular highlights)

### Implemented options

- 🌅 **Ambient light** — Basic global illumination
- ☀️ **Directional light** — Parallel light (sun)
- 💡 **Point light** — Localized light sources
- 🔲 **Bounded objects** — Parallelograms, disks, hemispheres, tubes
- 🗺️ **Bump mapping** — Relief simulated by perturbing normals
- 🎨 **Color disruption** — Procedural textures (checkerboard, noise)
- 📄 **External scene files** — Scenes loaded from .rt files
- 🪞 **Reflection** — Mirrors, metallic surfaces
- 💎 **Transparency** — Glass, liquids (refraction)
- 🌫️ **Modified shadows** — Shadows depending on transparency (basic caustics)
- 🧊 **Composite objects** — Cubes, pyramids, tetrahedrons (CSG)
- 🖼️ **Textures** — Texture mapping on objects (UV mapping)
- 🎭 **Conditional textures** — Transparency driven by the texture

### Advanced bonuses

- ⚡ **Multi-threading** — Parallel computation across CPU cores
- 📸 **Anti-aliasing (MSAA)** — Supersampling to remove aliasing
- 🌌 **Skybox / Environment mapping** — HDRI sky for realistic lighting
- 📊 **Video export** — AVI (ffmpeg)
- 🚀 **Real time** — Adaptive resolution reduction to keep rendering in real time while moving

---

## 🎮 Usage

### Build

Requirements: **GCC**, **CMake**, **Make**

```bash
# Clone the repository
git clone https://github.com/agtdbx/maxiRT.git
cd maxiRT

# Build the project
cmake -B build; cmake --build build

# Run the ray tracer with a scene
export LD_LIBRARY_PATH=lib/ffmpeg
./MaxiRT maps/file.rt
```

### Sample scene file (.rt)
```rt
# Camera
C 0,0,20 0,0,-1 70

# Ambient light
A 0.2 255,255,255

# Light
L -40,40,30 0.6 255,255,255

# Sphere (center, radius, color)
sp 0,0,0 5 255,0,0

# Plane (point, normal, color)
pl 0,-5,0 0,1,0 200,200,200

# Cylinder (center, axis, diameter, height, color)
cy 10,0,0 0,1,0 4 10 0,255,0
```

### Scene file format (.rt)

#### Mandatory, unique lines
Camera
```rt
C <position> <direction> <fov>
```

Ambient light
```
A <intensity> <color>
```

#### Optional, unique lines
Skybox
```rt
S <texture>
```

#### Optional lines
Sphere
```rt
sp <position> <diameter> <color>
sp-ck <position> <diameter>
sp-sn <position> <diameter>
sp-pn <position> <diameter>
sp-t <position> <diameter> <texture>
sp-tn <position> <diameter> <texture> <normal map>
```

Plane
```rt
pl <position> <direction> <color>
pl-ck <position> <direction>
pl-sn <position> <direction>
pl-pn <position> <direction>
pl-t <position> <direction> <texture>
pl-tn <position> <direction> <texture> <normal map>
```

Cylinder
```rt
cy <position> <direction> <diameter> <height> <color>
cy-ck <position> <direction> <diameter> <height>
cy-sn <position> <direction> <diameter> <height>
cy-pn <position> <direction> <diameter> <height>
cy-t <position> <direction> <diameter> <height> <texture>
cy-tn <position> <direction> <diameter> <height> <texture> <normal map>
```

Cone
```rt
co <position> <direction> <diameter> <height> <color>
co-ck <position> <direction> <diameter> <height>
co-sn <position> <direction> <diameter> <height>
co-pn <position> <direction> <diameter> <height>
co-t <position> <direction> <diameter> <height> <texture>
co-tn <position> <direction> <diameter> <height> <texture> <normal map>
```

Cube
```rt
cu <position> <direction X> <direction Y> <width> <height> <depth> <color>
cu-ck <position> <direction X> <direction Y> <width> <height> <depth>
cu-sn <position> <direction X> <direction Y> <width> <height> <depth>
cu-pn <position> <direction X> <direction Y> <width> <height> <depth>
cu-t <position> <direction X> <direction Y> <width> <height> <depth> <texture>
cu-tn <position> <direction X> <direction Y> <width> <height> <depth> <texture> <normal map>
```

Triangle
```rt
tr <point> <point> <point> <color>
tr-ck <point> <point> <point>
tr-sn <point> <point> <point>
tr-pn <point> <point> <point>
tr-t <point> <point> <point> <texture>
tr-tn <point> <point> <point> <texture> <normal map>
```

3D object from a .obj file
```rt
ob <position> <direction X> <direction Y> <size> <obj file> <color>
ob-ck <position> <direction X> <direction Y> <size> <obj file>
ob-sn <position> <direction X> <direction Y> <size> <obj file>
ob-pn <position> <direction X> <direction Y> <size> <obj file>
ob-t <position> <direction X> <direction Y> <size> <obj file> <texture>
ob-tn <position> <direction X> <direction Y> <size> <obj file> <texture> <normal map>
```

Parabola
```rt
par <position> <direction> <height> <color>
par-ck <position> <direction> <height>
par-sn <position> <direction> <height>
par-pn <position> <direction> <height>
par-t <position> <direction> <height> <texture>
par-tn <position> <direction> <height> <texture> <normal map>
```
#### Special lines
Adds a cartoon effect
```rt
cartoon
```

Comment
```rt
# <anything you want>
```

### Controls

| Key                 | Function                                             |
|---------------------|------------------------------------------------------|
| **Escape**           | Quit                                                 |
| **Tab**             | Open/close the menu                                |
| **R (long press)** | Start/stop video recording (bottom-left indicator) |
| **WASD/ZQSD**       | Movement                                             |
| **Space/Lshift**   | Go up/down                                     |
| **Lctrl**           | Sprint                                               |
| **Arrows**         | Rotate the camera                                    |

Once the menu is open, click any object to edit it.

---

## 🧮 Technical details

### Ray tracing algorithm

Ray tracing works by **reversing** the path of light:

1. **Primary ray generation** — One ray per pixel, from the camera
2. **Ray-object intersection** — Solving mathematical equations (quadrics)
3. **Lighting** — Phong model (ambient + diffuse + specular)
4. **Secondary rays** — Reflection, refraction (recursive, max depth 16)
5. **Shadows** — Shadow rays towards each light (occlusion)

### Geometric intersections

Each primitive has its own intersection equation:

- **Sphere:** \((P - C) \cdot (P - C) = r^2\) → quadratic equation
- **Plane:** \((P - P_0) \cdot N = 0\) → linear intersection
- **Cylinder:** Implicit equation of the infinite cylinder + height clipping
- **Cone:** Infinite cone equation + clipping

### Physical optics

- **Snell's law:** Refraction \(n_1 \sin \theta_1 = n_2 \sin \theta_2\)
- **Fresnel equations:** Reflection coefficient depending on the angle (water, glass)
- **Beer-Lambert:** Light absorption in transparent media
- **Phong model:** \(I = I_a + I_d (\mathbf{N} \cdot \mathbf{L}) + I_s (\mathbf{R} \cdot \mathbf{V})^n\)

### Optimizations

- **Bounding Volume Hierarchy (BVH)** — Tree of bounding boxes (AABB)
- **Multi-threading** — 1 thread per image region (tiles)
- **Early exit** — Stop when the ray leaves the scene
- **Computation cache** — Precomputed normals and UV mapping

### Memory management

- **C data structures** — Malloc/free, no memory leaks (Valgrind clean)
- **Object pool** — Block allocation to avoid fragmentation
- **Robust parsing** — Full validation of .rt files

---

## 📂 Project structure

```text
maxiRT/
├── imgs/               # Images for the provided scenes
├── lib/                # Required dependencies
├── maps/               # .rt scene files
├── obj/                # .obj files for the provided scenes
├── readme-data/        # Readme images
├── src/                # C source code
├── CMakeLists.txt      # Build
└── README.md           # This file
```

---

## 🎯 Learning objectives (42)

This 42 School project aims to master:

- ✅ **3D rendering algorithms** — Ray tracing, intersections, lighting
- ✅ **3D math** — Vectors, matrices, surface equations
- ✅ **Geometric optics** — Reflection, refraction, Fresnel's law
- ✅ **Advanced C programming** — Structures, pointers, parsing, memory management
- ✅ **Optimization** — Multi-threading, BVH, cache

---

## 📦 Dependencies

- **GCC 9.0+** (C99 or C11)
- **Cmake**

---

## 📚 Useful resources

- [Intersection equations](https://hugi.scene.org/online/hugi24/coding%20graphics%20chris%20dragan%20raytracing%20shapes.htm)
- [Fresnel equations](https://en.wikipedia.org/wiki/Fresnel_equations)
- [The .obj format](https://paulbourke.net/dataformats/obj/)
- [Ray Tracing in One Weekend (Peter Shirley)](https://raytracing.github.io/)
- [Great video on ray tracing](https://www.youtube.com/watch?v=Qz0KTGYJtUk)

---

## 📜 License

42 School educational project — For educational use only.

---

## 👥 Authors

**Auguste Deroubaix** (agtdbx) 🔗 [GitHub](https://github.com/agtdbx) • 🎓 42 Student</br>
**dguillau** (damienglld) 🔗 [GitHub](https://github.com/damienglld) • 🎓 42 Student</br>
**Thibaut Dubois** (thibautdbs) 🔗 [GitHub](https://github.com/thibautdbs) • 🎓 42 Student
