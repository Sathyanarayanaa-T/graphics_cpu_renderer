# Ray Tracing in One Weekend

An implementation of Peter Shirley's [_Ray Tracing in One Weekend_](https://raytracing.github.io/books/RayTracingInOneWeekend.html) in C++.

## Final Render

![Final Render](builds/finalrender.jpg)

## Features
- Vector mathematics library (`vec3`, `point3`, `color`)
- Rays and ray-sphere intersection testing
- Diffuse (Lambertian), metallic, and dielectric (glass) materials
- Defocus blur (depth of field) and movable camera
- Antialiasing and gamma correction

## Building and Running

### Requirements
- C++17 compatible compiler (e.g., `g++` or `clang++`)

### Compile
To compile the final scene:
```bash
g++ -std=c++17 -O3 -Iinclude src/finalrender.cpp -o finalrender
```

### Run
Render the scene and pipe to a PPM image:
```bash
./finalrender > output.ppm
```
