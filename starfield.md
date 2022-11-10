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
  vec2 UV = fragCoord / iResolution.y;

  // Unzoom to get a 10 units height grid
  UV *= 10.;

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

# 2. Swirls

# 3. Stars

# 4. Details
