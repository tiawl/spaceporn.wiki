This is a tutorial to explain how I made starfield from this
[shader](https://www.shadertoy.com/view/fsjBzy). I will follow same steps from
this [tutorial shader]() but I will go further to describe GLSL details.

**Before starting**

If you did not, you should read the [home page](home) first.

**Prerequites**

The author assumes:
- you have maths knowledges (or at least curious and not afraid about
maths),
- you know what is a fragment shader,
- you already have basic knowlegde of GLSL shaders. At least about specific
types (*vec2*, *vec3*, *vec4*, *ivec2*, *uvec2*, *mat2*, ...) and built-in
functions (*abs()*, *sin()*, *floor()*, *fract()*, *length()*, ...).

If not, you can follow this tutorial but it will not be easy. So the authors
advise you to do some reading/testing first.

**Authors**

- tiawl/trapped_in_a_while_loop

# 0. Setup

In this tutorial we will only write a fragment shader. We do not need any
other shader to make it. We will write this shader on
[Shadertoy](https://www.shadertoy.com/new). It is one of the online tool
letting you play interactively with WebGL 2.0 shaders. You can get the same
result on your own Shadertoy session. There are very minor changes between
Shadertoy's shaders and GLSL shader. So it will not be hard to translate for
your own needs.

**Synchronize our viewports**

Here is our main function:
```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
}
```
This function will be called for each pixel of our viewport:
- `fragColor` is the pixel color where each of its `vec4` channel match to a
RGBA channel. Each one of the `fragColor` channel has to be between `0.0` and
`1.0`. If a `fragColor` channel value is not in this interval, **the visual
result is clamped**. `fragColor` is the ouput of our fragment shader.
- `fragCoord` is the pixel coordinates. So if your viewport is your entire
screen and your screen's resolution are **1920x1080**, your first pixel
coordinates are `(0.0, 0.0)` and your last pixel coordinates are
`(1919.0, 1079.0)`. `fragCoord` is the input of our fragment shader.

Before displaying something on our viewport the very first step will be to
uniformize our coordinate system. Depending of our viewport size, the
coordinates system of our shaders are not the same. My viewport is my
entire screen and its resolution is **1920x1080**. Maybe your viewport is
only a **640x360** pixels square of your **1280x1024** screen. Or maybe
its your entire **1280x1024** screen. Whatever our hardware and our viewport
we are using we have to find a way to see the same thing on our screens. For
this reason we can't work with `fragCoord`, we have to translate this system
in UV system. The better way to achieve this, is to add this line in our
`mainImage()` function:
```glsl
  vec2 UV = fragCoord / iResolution.y;
```
`iResolution` is a Shadertoy specific variable. It is defined as: "The
viewport resolution". So `iResolution.y` is our height resolution and now
instead of this coordinate system:

|![fragcoord_sys](https://user-images.githubusercontent.com/87819933/201039499-5e845f05-54d3-430b-899e-9db38b2687b3.png)|
|:--:|

We have this one:

|![uvcoord_sys](https://user-images.githubusercontent.com/87819933/201039576-50bf3ab7-3e78-4690-9f25-c0b161c3f28b.png)|
|:--:|

And we have the same Y axis. It is time to draw something !

# 1. Circles

## 1.1. A circled light

For this shader, we have to draw a lot of circled light. So before going
further we need to understand how to draw a lonely circled light. One of the
easier way to achieve this is to use the `length(v)` builtin function. This
function returns the
[length of the vector](https://onlinemschool.com/math/library/vector/length/)
`v`. Giving the UV coordinates of the current pixel to the `length(v)`
function will return the distance between our pixel and the origin. So the
further is a point from the origin, the greater is the `length(v)` returned
value. For this script:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Compute the distance between the current pixel and the origin
  float dist = length(UV);

  // Dislay the distance value
  fragColor = vec4(vec3(dist), 1.0);
}
```

What you should see (the nearer is the point from the origin, the darker it
is):

|![dist](https://user-images.githubusercontent.com/87819933/201040690-46fc0059-7d8a-4ebd-b9ae-85463923a528.png)|
|:--:|

First we need to center the result. We saw `iResolution` was the viewport
resolution. So we just uniformize this value, half it and substract it to our
pixel's UV coordinates to center the light. Finally, we have to revert the
color. To achieve this, we multiply the `length(UV)` function by `-1.0`. Now
the color value is between `0.0` and `-∞`. So if we display something,
we will see a black screen. We have to add a value to increase the maximum
color value (which is right now `0.0`). The greater will be this value, the
greater will be the maximum color value and the bigger will be our circle.
This value is our circle radius.

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Uniformize viewport resolution
  vec2 res = iResolution.xy / iResolution.y;

  // Half it
  res /= 2.0;

  // Substract it to the pixel's UV coordinates
  UV -= res;

  float radius = 0.5;

  // Revert color value and give a radius to the light
  float dist = radius - length(UV);

  // Multiply dist by 2.0 for better visibility
  fragColor = vec4(vec3(dist * 2.0), 1.0);
}
```

|![light](https://user-images.githubusercontent.com/87819933/201040584-2184bdc6-a0c8-40ce-a54e-c6dcdf86fb24.png)|
|:--:|

## 1.2. Circles grid

We saw in the last section of this tutorial that drawing a circle can be
done with the `length(v)` builtin function. But what if we want to draw 2
circles ? We can duplicate the `length(v)` function call. But for 3 circles ?
And for 100 circles or more ? We can not duplicate the `length(v)` function
call for each circle we need to draw. We need to find a more flexible (and
faster) way to draw our circles without comparing each pixel coordinates to
each circle we want to draw. An usual way to achieve this is to draw a grid of
primitives (here our primitive is a circle).

As mentioned in the last section of this tutorial, the `length(v)` builtin
function returns the length of its parameter: the vector `v`. A vector is
expressed by the substraction between its 2 points. Until now, the center of
our circle was the origin. So the other point of each of our vectors was the
origin and we used `length(UV)` as a simplified version of
`length(UV - vec2(0.0))`. But now we are drawing more than 1 circle and each
of them has an unique center. For each circle, its center will be an integer
point of our viewport. We will call this point `i`. So for each pixel of our
shader we will compare it to the nearest integer:
- for `vec2 v = vec2(0.2, 5.3)`, the nearest integer to `v.x` is `0` and the
nearest integer to `v.y` is `5`. So `vec2 i = vec2(0.0, 5.0)`,
- for `vec2 v = vec2(1.7, 2.3)`, the nearest integer to `v.x` is `2` and the
nearest integer to `v.y` is `2`. So `vec2 i = vec2(2.0, 2.0)`,
- for `vec2 v = vec2(8.8, 4.6)`, the nearest integer to `v.x` is `9` and the
nearest integer to `v.y` is `5`. So `vec2 i = vec2(9.0, 5.0)`.

The `round(x)` builtin function returns the nearest integer to `x`. This is
exactly what we need to find the center of our circles.

For this tutorial we need a 10 units height grid. First before drawing
anything, we are going to apply an unzoom to fully display this grid. After
this unzoom, we have to include our new way to draw circles:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Unzoom to get a 10 units height grid
  UV *= 10.0;

  // Center of the circle
  vec2 center = round(UV);

  float radius = 0.5;

  float dist = radius - length(UV - center);

  fragColor = vec4(vec3(dist * 2.0), 1.0);
}
```

And we have a beautiful circles grid:

|![grid](https://user-images.githubusercontent.com/87819933/201041827-9b5027ff-40f3-45af-9f65-4423677fef5d.png)|
|:--:|

## 1.3. Randomize the circles grid

The next step of this tutorial is to give our grid a less "well-organized"
aspect. We need to randomize some parameters (mainly radius and position of
our circles). Unfortunely, GLSL does not provide a `rand()` builtin function.
However, many people worked on this subject to build `hash()` functions which
simulate random. For this reason we are going to pick one of them. I choosed
this one:

```glsl
uvec3 pcg3d(uvec3 v)
{
  v = v * 1664525u + 1013904223u;

  v.x += v.y * v.z;
  v.y += v.z * v.x;
  v.z += v.x * v.y;

  v ^= v >> 16u;

  v.x += v.y * v.z;
  v.y += v.z * v.x;
  v.z += v.x * v.y;

  return v;
}

float hash(vec2 s, uint hash_seed)
{
  float res;
  uvec4 u = uvec4(s, uint(s.x) ^ uint(s.y), uint(s.x) + uint(s.y));
  uvec3 p = pcg3d(uvec3(u.x, u.y, hash_seed));
  res = float(p) * (1.0 / float(0xffffffffu));
  return res;
}
```

Because this subject is out of the scope of this tutorial and also because I
will fail to explain what is really happening in these functions, I am not
going to try. However if you want answers, you can follow those links and come
back later:
- [How to build a hash function ?](https://nullprogram.com/blog/2018/07/31/)
- [How to evaluate a hash function ?](https://www.jcgt.org/published/0009/03/02/)
- [How PCG hash function works ?](https://www.pcg-random.org/paper.html)

I choosed this function because:
- it is a 3D function and we are working with 2D coordinates. So I can use the
Z axis parameter to simulate the seeding of the `hash()` function,
- the "How to evaluate a hash function ?" article evalutes this `hash()`
function as a good one.

What does really matter is that you can choose the `hash()` function you want.
So if you do not like mine you can replace it by yours.

Whatever the `hash()` function you choosed, with those lines (and minor
modifications depending of your `hash()`):
```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  fragColor = vec4(vec3(hash(fragCoord, 0u)), 1.0);
}
```

You should see this:

|![hash](https://user-images.githubusercontent.com/87819933/201043246-43fe18ff-f7b9-4239-8bfc-f73aab3a0816.png)|
|:--:|

Now we can use this on our grid and displace our circles:
```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Unzoom to get a 10 units height grid
  UV *= 10.0;

  vec2 center = round(UV);

  // Generate values between -0.5 and 0.5
  vec2 displacement = vec2(hash(center, 0u), hash(center, 1u)) - vec2(0.5);

  float radius = 0.5;

  // Displace the center of our circle
  float dist = radius - length(UV + displacement - center);

  fragColor = vec4(vec3(dist * 2.0), 1.0);
}
```

The `hash()` function generates a float between `0.0` and `1.0`. Even if it
will not change the final result, we also want to display circles' center with
negative values. So we substract `hash()` results by `0.5`. We are giving
`center` variable to the `hash()` function to displace each pixel of a circle
with the same value. We are using `hash()` function two times with two
different seed parameter (`0u` and `1u`) to displace circles center with two
different values. And here the result:

|![error1](https://user-images.githubusercontent.com/87819933/201043151-22b07ae7-d622-4922-9e35-3f7268a202d6.png)|
|:--:|

This is not really what we expected, so what is happening ? The problem is
that we are using the `round()` function. Because of this, our circles are
only considering points with distance less than `0.5`. If a point exceeds
this limit, it is not considered for the current circle. And this is what we
are facing now: The maximum radius of a circle is `0.5`. The maximum
displacement is `0.5` horizontally and `0.5` vertically so
![](media/maths8.png). So the maximum distance for a point is
![](media/maths7.png), which is greater than `0.5`. This is what this GIF is
highlighting:

|![error](https://user-images.githubusercontent.com/87819933/201043052-a8cb6ca9-407d-4709-8661-21ef86aa77e4.gif)|
|:--:|

We need to increase this radius. To achieve this, for each pixel we will visit
the current cell and its 8 neighbours to check if it is part of one of their
circles. The current cell is `vec2(0.0, 0.0)`, so the bottom-left one is
`vec2(-1.0, -1.0)` and the top-right one is `vec2(1.0, 1.0)`.

|![neighbours](https://user-images.githubusercontent.com/87819933/201042885-dd6c6ab9-beb5-47a1-9ad7-ce105a21e2d5.png)|
|:--:|

But is it enough ? If we take the 8 neighbours around the current cell, the
maximum covered distance is now `1.5` in each direction (`0.5` for the current
cell and `1.0` for the neighbour). So yes it is enough ! Here our new code:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Unzoom to get a 10 units height grid
  UV *= 10.0;

  vec2 center = round(UV);
  vec2 cell_center;
  vec2 displacement;
  float radius = 0.5;

  // Initialize this variable with a minimum value
  float dist = 0.0;

  // Iterate over the current cell and its neighborhood
  for (int x = -1; x <= 1; x++)
  {
    for (int y = -1; y <= 1; y++)
    {
      cell_center = center + vec2(x, y);

      // Generate values between -0.5 and 0.5 for current cell
      displacement = vec2(hash(cell_center, 0u), hash(cell_center, 1u)) - vec2(0.5);

      // Keep the maximum light value
      dist = max(dist, radius - length(UV + displacement - cell_center));
    }
  }

  fragColor = vec4(vec3(dist * 2.0), 1.0);
}
```

And the displayed result is:

|![displaced](https://user-images.githubusercontent.com/87819933/201042726-87b85c9b-e88b-42fb-9905-78e4bc925ca2.png)|
|:--:|

We can also randomize the radius by adding this line in the main loop:

```glsl
      radius = 0.25 + hash(cell_center, 2u) * 0.5;
```

## 1.4. Parametrize circles grid

Now we found a way to display a lot of circles. But it is not enough. We have
to make this script parametrable to use it as a function. For now our script
is not easily readable or reusable. The goal is:
- avoiding some headaches when reading what we done,
- to help us when drawing another circles grid.

Here is our new `circles()` function:

```glsl
float circles(vec2 UV, float r, uint seed)
{
  vec2 center = round(UV);
  vec2 cell_center;
  vec2 displacement;
  float radius;
  float dist = 0.0;

  for (int x = -1; x <= 1; x++)
  {
    for (int y = -1; y <= 1; y++)
    {
      cell_center = center + vec2(x, y);
      displacement = vec2(hash(cell_center, seed), hash(cell_center, seed + 1u)) - vec2(0.5);
      radius = r / 2.0 + hash(cell_center, seed + 2u) * r;
      dist = max(dist, radius - length(UV + displacement - cell_center));
    }
  }

  return dist;
}
```

There are nothing new in this function except the 2 new parameters:
- `r` allows us to control circles radius without manipulating `UV`,
- `seed` to select a new "random" circles grid.

Now the main idea is to use the method described in this
[article](https://iquilezles.org/www/articles/fbmsdf/fbmsdf.htm) to write a
new function which will use our newly written `circles()` function:

```glsl
float fbmCircles(vec2 UV, uint seed)
{
  float strength = 1.0;
  float new;
  float dist = -1.;
  uint octaves = 2u;
  for (uint i = 0u; i < octaves; i++)
  {
    // Evaluate new octave
    new = strength * circles(UV, 0.5, seed + i);

    // Add
    dist = smax(dist, new, 0.3 * strength);

    // Prepare new octave
    UV *= 2.0;
    strength *= 0.5;
  }
  return dist;
}
```

What those lines are just doing is adding a new circles grid with smaller
radius after each looping:

|![fbm](https://user-images.githubusercontent.com/87819933/201044115-d80dee50-cddf-4bd8-b500-24d2bc1f2242.gif)|
|:--:|

Here the `smax()` function used by `fbmCircles()` function:

```glsl
float smax(float a, float b, float k)
{
  float h = max(k - abs(a - b), 0.0);
  return max(a, b) + h * h * 0.25 / k;
}
```

You can find more details about this function in this
[article](https://iquilezles.org/www/articles/smin/smin.htm). This new
function is an interpolation function. This allow us to smooth intersections
between circles:

|![max](https://user-images.githubusercontent.com/87819933/201044259-bdbaa265-293c-41ac-af41-73ccd4dbf83b.png)|![smax](https://user-images.githubusercontent.com/87819933/201044293-94effa20-ee8e-4c04-99df-511452b1557b.png)|
|:--:|:--:|
| with `max()` | with `smax()` |

This is why we are going to include also this new function in `circles()`
function instead of `max()` usage. We are going to replace this line:

```glsl
      dist = max(dist, radius - length(UV + displacement - cell_center));
```

with this line:

```glsl
      dist = smax(dist, radius - length(UV + displacement - cell_center), 0.3);
```

With those 3 new functions, drawing circles can be achieved with only some
calls. Here is our new `mainImage()` function:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Unzoom to get a 10 units height grid
  UV *= 10.0;

  // Draw 2 layers of circles grid
  float dist = max(fbmCircles(UV, 0u), fbmCircles(UV, 5u));

  fragColor = vec4(vec3(dist), 1.0);
}
```

And the expected result:

|![2layerscircles](https://user-images.githubusercontent.com/87819933/201044432-7aeea2c9-ad67-4725-bbc4-758483f72265.png)|
|:--:|

And that is it: we drew more circles than before but with a smaller
`mainImage()` function. Drawing a circles grid is now as simple as calling the
related function !

## 1.5. Shape the circles grid

Ok, we drew enough circles in this tutorial ! The goal of this step is to give
the circles a cloudy shape. For this task I am going to use a voronoi pattern
because it is commonly use to draw clouds but you can use any other noise
function you want and apply same principles. Here the voronoi function we are
going to use:

```glsl
float voronoi(vec2 UV, float smoothness, uint seed)
{
  vec3 col;
  vec2 i = floor(UV);
  vec2 f = fract(UV);
  vec2 displacement;
  vec2 p;

  float dist = 8.0;
  float tmp;
  float h;

  for (int x = -1; x <= 1; x++)
  {
    for (int y = -1; y <= 1; y++)
    {
      p = vec2(x, y);
      displacement = vec2(hash(i + p, seed), hash(i + p, seed + 1u));
      tmp = length(p + displacement - f);

      col = 0.5 + 0.5 * sin(hash(i + p, seed + 2u) * 2.5 + 3.5 + vec3(2.0));
      h = smoothstep(0.0, 1.0, 0.5 + 0.5 * (dist - tmp) / smoothness);
      dist = mix(dist, tmp, h) - h * (1.0 - h) * smoothness / (1.0 + 3.0 * smoothness);
    }
  }
  return 1.0 - dist;
}
```

As you can see this function has some similarities with the `circles()`
function, we wrote in the last step of this tutorial. If you want more details
about what is different with the function we wrote, you can read this
[article](https://iquilezles.org/www/articles/smoothvoronoi/smoothvoronoi.htm).

As we already do in the last step of this tutorial, we are going to make a
fractional brownian motion version of this function to get a cloudy shape
looking. Below what this function is looking for different octaves:

|![voronoi_oct1](https://user-images.githubusercontent.com/87819933/201045218-e79d9095-1e32-4cab-9d5a-39d929cd53c9.png)|![voronoi_oct2](https://user-images.githubusercontent.com/87819933/201045237-bc80ccd2-f1b4-424c-a194-8aeb8072890d.png)|![voronoi_oct3](https://user-images.githubusercontent.com/87819933/201045261-9c3c40dd-5d97-473c-8494-851ba426044f.png)|
|:--:|:--:|:--:|
|1 octave|2 octaves|3 octaves|

And that is it. We do not need more octaves, this is what we are looking for:
a cloudy shape. Here the function to get this image:

```glsl
float fbmVoronoi(vec2 UV, uint seed)
{
  return voronoi(1.5 * UV, 0.3, seed) * 0.625      // first octave
    + voronoi(3.0 * UV, 0.3, seed + 1u) * 0.25      // second octave
    + voronoi(6.0 * UV, 0.3, seed + 2u) * 0.125;    // third octave
}
```

We are going to modify the `mainImage()` function we used in the last step.
First of all we are going to increase contrast of the clouds. The
`fbmVoronoi()` function returns a value between `0.0` and `1.0`. So if we
multiply the returned value by itself, more this value is near from `1.0`,
less this value should decrease:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 uv = fragCoord / iResolution.y;

  float fv = fbmVoronoi(uv, 2u);

  // Increase contrast
  fv *= fv * 1.5;

  fragColor = vec4(vec3(fv), 1.0);
}
```

And this is what the clouds looks:

|![voronoi_contrast](https://user-images.githubusercontent.com/87819933/201045108-04e3fb2a-68fb-4da9-9cad-5ca3b64d6ab3.png)|
|:--:|

Our next goal is to increase light of the circles we drawn in the 1.4 section
of this tutorial. To achieve this we could add a constant like this:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Unzoom to get a 10 units height grid
  UV *= 10.0;

  float dist = max(fbmCircles(UV, 0u), fbmCircles(UV, 5u));

  dist += 0.3;

  fragColor = vec4(vec3(dist), 1.0);
}
```

Instead, we could use the `smax()` function we already used before. The
goal is to take advantage of the interpolation propriety of this function to
get a more smoothy light. For this we need to replace this line:

```glsl
  dist += 0.3;
```

by this line:

```glsl
  dist = smax(-1.0, dist, 3.2);
```

The `-1.0` magic number is a minimum value with what we interpolate the
circles grid.

To be faithful to the shader tutorial, we need to apply the cloudy shape on
the circles grid and reduce color number. To apply cloudy shape to the circles
grid we just need to multiply the two values between them. To reduce color
(here a color is only white intensity) number we are going to use the
`floor(v)` builtin function. This function truncates the float parameter `v`.
Let suppose we only want 4 colors in our shader. The only thing we have to do
is to apply this formula: `floor(v * COLOR_NUMBER) / COLOR_NUMBER`. So if the
`v` value is in:
- the `[0.0; 0.25[` interval, this formula will return `0.0`,
- the `[0.25; 0.5[` interval, this formula will return `0.25`,
- the `[0.5; 0.75[` interval, this formula will return `0.5`,
- the `[0.75; 1.0[` interval, this formula will return `0.75`,

And this is how we have our 4 different colors:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 uv = fragCoord / iResolution.y;

  // Unzoom UV cordinates system for the circles grid
  vec2 UV = 10.0 * uv;

  // Draw the circles grid
  float dist = max(fbmCircles(UV, 0u), fbmCircles(UV, 5u));

  // Draw a cloudy shape
  float fv = fbmVoronoi(uv, 2u);

  // Increase contrast and add a little bit of light on the cloud
  fv *= fv * 1.5;

  // Add a smooth light on the circles grid
  dist = smax(-1., dist, 3.2);

  // Apply cloudy shape on the circles grid
  dist = dist * fv;

  // Reduce colors number to 18
  dist = floor(dist * 18.0) / 18.0;

  fragColor = vec4(vec3(dist), 1.0);
}
```

Here the expected result:

|![final_1_5](https://user-images.githubusercontent.com/87819933/201044980-63ac6891-8e2f-402b-bad4-dd22c71f1e8e.png)|
|:--:|

# 2. Swirls

## 2.1. Check pattern

This new chapter is also a fresh start: I swear we are not going to draw a
circle again. Instead, we are going to draw swirls. A lot of swirls. And what
we have already done before, will really speed up the process. But before
drawing swirls, we will draw a check pattern. For this shader we will draw
swirls to displace pixel's UV coordinates so we will only see our swirls if we
have something to displace. I choosed a check pattern because it gives our
swirls a nice looking but we are not going to use this check pattern in the
main result of this tutorial. So you can use any pattern you want to highlight
your swirls and skip this section.

Drawing a check pattern can be done with the `floor(v)` builtin function. I
already talk about it in the last section of this tutorial. This allow us
to split UV coordinates system into squares because this function returns the
integer part of its parameter `v`. To draw squares with alternating colors we
need to check `S` the sum of the two axis of the truncated UV. If the result
is even the current pixel will be brighter otherwise it will be darker. To
check the mathematic parity of the result, we can use the `mod(v, b)` builtin
function which returns `v` modulo `b` (where `v` is `S` and `b` is `2.0`. If
`mod(S, 2.0)` is less than `1.0`, `S` is even, so the current pixel is
brighter otherwise its odd and the pixel is darker:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Number of squares vertically
  float squares = 2.0;

  // Split UV cordinates system into squares
  vec2 truncated_UV = floor(UV * squares);

  // Check mathematic parity of the sum of the 2 axis of the truncated UV
  bool is_brighter = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;

  // If sum is odd, color is darker
  fragColor = vec4(vec3(0.2 + (is_brighter ? 0.2 : 0.0)), 1.0);
}
```

This is the first version of our check pattern:

|![check1](https://user-images.githubusercontent.com/87819933/201046761-2b42e40e-f5e5-4cf6-b896-8c99e1551f64.png)|
|:--:|

To improve this check pattern, we also want to display alternating colors for
squares' diagonals. To achieve this task, we are going to draw another check
pattern above the first one with a 45° rotation. A common way to make a
[2D vectorial rotation](https://en.wikipedia.org/wiki/Rotation_(mathematics)#Two_dimensions)
is to define this function (`angle` parameter is in radians not in degrees):

```glsl
vec2 rotate(vec2 UV, float angle)
{
  return UV * mat2(cos(angle), -sin(angle),
                   sin(angle),  cos(angle));
}
```

Secondly, we need to find the number of squares with a size equal to the
diagonal length of a square from the first check pattern. Before computing
this, we need to find the size of a square from the second check pattern.
Thanks to the **Synchronize our viewports** part from the
[0. Setup](0_setup.md) section of this tutorial, we know that the viewport
vertical axis is equal to `1.0`. Hopefully for us the diagonal of the square
we are searching is equal this vertical axis (so it is equal to `1.0`):

|![diag_check](https://user-images.githubusercontent.com/87819933/201046665-cd641607-cb9e-48a5-8499-e30c123695a0.png)|
|:--:|

Thanks to this information, now we should be able to compute the size of a
square from the second check pattern. For this we only need to apply
Pythagorean theorem on `ABD` isoceles right-angled triangle:

![maths1](https://user-images.githubusercontent.com/87819933/201046492-1d779db5-367b-4b4b-87a5-0a999fc0b0c9.png)

Because we know that: ![maths4](https://user-images.githubusercontent.com/87819933/201046559-0f1ba86e-0e81-4d67-ab09-8440ee63b0be.png)

We can symplify this equation like this:

![maths2](https://user-images.githubusercontent.com/87819933/201046475-0ec58a46-2a7e-415f-b39a-28570ce19e09.png)

And because we know that: ![maths5](https://user-images.githubusercontent.com/87819933/201046576-4faf2109-ba11-4238-9438-659def84b472.png)

We can symplify this equation like this:

![maths3](https://user-images.githubusercontent.com/87819933/201046424-69d2e7fd-ab20-44d8-8bfb-41d2d7dd7170.png)

Then, we are going to divide the vertical size of our viewport (which is
`1.0`) by the size of a square from the second check pattern. We should find
the number of squares with a size equal to the diagonal length of a square
from the first check pattern:

![maths6](https://user-images.githubusercontent.com/87819933/201046345-15494128-ab6a-49cc-ab80-fb3c77452df4.png)

Finally we use this number to draw the second check pattern:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // 45° rotation
  UV = rotate(UV, 0.7853);

  // Number of squares with a size equal to the diagonal length of a square from the first check pattern
  float squares = sqrt(2.0);

  // Split UV cordinates system into squares
  vec2 truncated_UV = floor(UV * squares);

  // Check mathematic parity of the sum of the 2 axis of the truncated UV
  bool is_brighter = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;

  // If sum is odd, color is darker
  fragColor = vec4(vec3(0.2 + (is_brighter ? 0.2 : 0.0)), 1.0);
}
```

And we have this result:

|![check45](https://user-images.githubusercontent.com/87819933/201046246-766fcf4b-ec65-487f-bedc-a12e78796478.png)|
|:--:|

Now we have to merge the two check patterns we previously drawn:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // First check pattern
  float squares = 2.0;
  vec2 truncated_UV = floor(UV * squares);
  bool is_brighter = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;

  // Second ckeck pattern
  squares = sqrt(2.0);
  UV = rotate(UV, 0.7853);
  truncated_UV = floor(UV * squares);
  bool is_brighter2 = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;

  // If sum1 is even OR sum2 is even, color is brighter
  fragColor = vec4(vec3(0.2 + (is_brighter || is_brighter2 ? 0.2 : 0.0)), 1.0);
}
```

But that is not really what we expected:

|![check_error](https://user-images.githubusercontent.com/87819933/201046143-220e29d0-ddcd-4b59-a1af-d65abc0b2cc6.png)|
|:--:|

This is happening because we are using OR boolean operator. When the two check
patterns are brighter, their intersection is also brighter. Because we want to
display alternating colors, this is not the behavior we are expecting. We only
want to display white if only one of the two check patterns is white. To
achieve this we need to use the XOR boolean operator.You need to replace those
lines:

```glsl
  // If sum1 is even OR sum2 is even, color is brighter
  fragColor = vec4(vec3(0.2 + (is_brighter || is_brighter2 ? 0.2 : 0.0)), 1.0);
```

with those lines:

```glsl
  // If sum1 is even XOR sum2 is even, color is brighter
  fragColor = vec4(vec3(0.2 + (is_brighter ^^ is_brighter2 ? 0.2 : 0.0)), 1.0);
```

And here we are, our check pattern is done:

|![check_final](https://user-images.githubusercontent.com/87819933/201046062-752f0404-2e74-43d3-b582-3eba90101c9e.png)|
|:--:|

## 2.2. A swirl

It is time to draw our first swirl. Because we are going to use swirls to
displace things we drawn, we are not really drawing them. We are going to
displace UV and then we will draw something (which will look swirly). For this
task we are going to use a function we already used before: the
`rotate(UV, angle)` function. I used this function in the
[2.1. Check pattern](2_1_check_pattern.md) section. If you did not follow this
section because you want to displace something you drawn by yourself, here the
function I am talking about:

```glsl
vec2 rotate(vec2 UV, float angle)
{
  return UV * mat2(cos(angle), -sin(angle),
                   sin(angle),  cos(angle));
}
```

If you have no idea how this function was built, here
[the Wikipedia page of the 2D vectorial rotation](https://en.wikipedia.org/wiki/Rotation_(mathematics)#Two_dimensions)
(Don't be afraid: unlike some other heavy maths article on Wikipedia, the
linked section of this Wikipedia page is short and maths are simple).
Reminder: `angle` parameter is quantified in radians (not in degrees).

Alright, now if we use this `rotate(UV, angle)` function, how to fill `UV` and
`angles` parameters ? For `UV`, we are going to use centered UV coordinates to
display our swirl. For `angle`, we have to give it the swirl angle, but how to
find it ? It depends of the shape of our swirl. Here we want to display a
circled swirl. So we are going to use the `length(v)` builtin function we used
before to draw circles (if you want an other shape for your swirl, you can use
any other
[signed distance function](https://iquilezles.org/articles/distfunctions2d/)
and adapt the script we are writting). Because we want that the nearer is a
point from the swirl's center, the more displaced it is, we have to revert the
`length(v)` returned value. But now the returned value is between `0.0` and
`-∞`. We have to add a value to increase the maximum returned value (which is
`0.0` right now). The greater will be this value, the greater will be the
swirl radius. Then we have to take care about negative values of the
`length(v)` returned value because an angle can be negative. For this we are
going to use the `max(x, y)` builtin function to keep the returned value to
`0.0` when a pixel is outside of the swirl. This is what the script looks:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Centering the swirl (if you do not remember why we are doing this to
  // achieve this centering, we are following the same steps we did in 1.1.
  // section of this tutorial)
  UV -= 0.5 * iResolution.xy / iResolution.y;

  // Swirl radius
  float radius = 0.5;

  // Rotation angle of the circled swirl
  float rotation = max(radius - length(UV), 0.0);

  // Increase rotation for better visibility
  rotation *= 5.0;

  // Displace UV into a swirl
  UV = rotate(UV, rotation);

  // Check pattern: you can replace those lines by your own drawing
  float squares = 2.0;
  vec2 truncated_UV = floor(UV * squares);
  bool is_brighter = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;
  squares = sqrt(2.0);
  UV = rotate(UV, 0.7853);
  truncated_UV = floor(UV * squares);
  bool is_brighter2 = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;
  fragColor = vec4(vec3(0.2 + (is_brighter ^^ is_brighter2 ? 0.2 : 0.0)), 1.0);
}
```

And what you should see:

|![swirl](https://user-images.githubusercontent.com/87819933/201047262-ad2920b3-9884-41b4-b123-955a0aac0368.png)|
|:--:|

This swirl looks good but we can improve the result by a smoother result. For
this I am going to introduce a new builtin function: the
`smoothstep(a, b, v)`. This function:
- returns `0.0` if `v < a`,
- returns `1.0` if `v > b`,
- performs Hermite interpolation if `a < v < b` (it returns a value between
`0.0` and `1.0`).

What is our `a`, `b` and `v` parameters ? To define `a` and `b`, we need to
define `v` before (which is the value we want to interpolate). If we look at
our current `rotation` variable, the value we are trying to keep greater than
`0.0` is `radius - length(UV)`. So this is going to be our `v` parameter. Now
for `a` and `b` parameters, we have to wonder between which values we want to
keep `v`. For `a`, this is `0.0` (this is why we used `max()` function
before). For `b`, this is `radius` (because this is maximum value for `v`).

Here what our current swirl rotation function looks and what it looks with
`smoothstep(a, b, v)` function. On those plots, X-axis is
`radius - length(UV)`):

|![swirl_func_rotation](https://user-images.githubusercontent.com/87819933/201047335-12da05c0-f953-4936-984b-83c62d8c6f17.png)|![smooth_swirl_func_rotation](https://user-images.githubusercontent.com/87819933/201047377-6bd28962-6252-4b6a-95b6-362fe7fb510d.png)|
|:--:|:--:|
|with Y-axis: `max(radius - length(UV), 0.0)`|with Y-axis: `smoothstep(0.0, radius, radius - length(UV))`|

Here, the adapted version of our script:

```glsl
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Centering the swirl
  UV -= 0.5 * iResolution.xy / iResolution.y;

  // Swirl radius
  float radius = 0.5;

  // Smooth rotation angle of the circled swirl
  float rotation = smoothstep(0.0, radius, radius - length(UV));

  // Increase rotation for better visibility
  rotation *= sqrt(5.0);

  // Displace UV into a swirl
  UV = rotate(UV, rotation);

  // Check pattern: you can replace those lines by your own drawing
  float squares = 2.0;
  vec2 truncated_UV = floor(UV * squares);
  bool is_brighter = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;
  squares = sqrt(2.0);
  UV = rotate(UV, 0.7853);
  truncated_UV = floor(UV * squares);
  bool is_brighter2 = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;
  fragColor = vec4(vec3(0.2 + (is_brighter ^^ is_brighter2 ? 0.2 : 0.0)), 1.0);
}
```

And the expected result:

|![smooth_swirl](https://user-images.githubusercontent.com/87819933/201047474-70540ca1-ddd2-4afd-bf91-fd19e2b12402.png)|
|:--:|

## 2.3. Swirls grid

# 3. Stars

## 3.1. A cross

## 3.2. Crosses grid

## 3.3. Randomize the crosses grid

## 3.4. Star types

# 4. Details
