### Before starting

This tutorial is following:
- the [swirl tutorial](Swirl)

If you did not, you should read it first

And optionally, you can also read:
- the [triangles texture tutorial](Triangles-texture)

### Related shaders

You can play with these ![shader]() when reading this tutorial.

### Going further

This tutorial is used in these tutorials:
-

### Tutorial

For this section we are going to use the same method we used previously with
circles to make more swirls.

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

vec2 rotate(vec2 UV, float angle)
{
  return UV * mat2(cos(angle), -sin(angle),
                   sin(angle),  cos(angle));
}

vec3 trianglesTexture(vec2 UV)
{
  // First check texture
  float squares = 2.0;
  vec2 truncated_UV = floor(UV * squares);
  bool is_brighter = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;

  // Second check texture
  squares = sqrt(2.0);
  UV = rotate(UV, 0.7853);
  truncated_UV = floor(UV * squares);
  bool is_brighter2 = mod(truncated_UV.x + truncated_UV.y, 2.0) < 1.0;

  // Triangles texture
  return vec3(0.2 + (is_brighter ^^ is_brighter2 ? 0.2 : 0.0));
}

#define RADIUS 0.5

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
  // Uniformize coordinate system
  vec2 UV = fragCoord / iResolution.y;

  // Unzoom to get a 10 units height grid
  UV *= 10.0;

  // Center of the circle
  vec2 center = round(UV);

  // Initialize loop variables
  vec2 displacement;
  vec2 cell_center;
  vec2 displaced_cell_center;
  float dist;
  float angle;

  // Iterate over the current cell and its neighborhood
  for (int x = -1; x <= 1; x++)
  {
    for (int y = -1; y <= 1; y++)
    {
      // Center of one of the neighbor circle
      cell_center = center + vec2(x, y);

      // Generate values between -0.5 and 0.5 for current cell
      displacement = vec2(hash(cell_center, 0u), hash(cell_center, 1u)) - vec2(0.5);

      // Factorization variable
      displaced_cell_center = cell_center + displacement;

      // Translate UV to the origin
      UV -= displaced_cell_center;

      // Shape circled swirls
      dist = RADIUS - length(UV);

      // Smooth rotation angle of the circled swirl
      angle = smoothstep(0.0, RADIUS, dist);

      // Increase rotation for better visibility
      angle *= 2.23607;

      // Displace UV into a swirl
      UV = rotate(UV, angle);

      // And come back to its place
      UV += displaced_cell_center;
    }
  }

  // You can replace this function by your own texture
  vec3 rotated_texture = trianglesTexture(UV);

  fragColor = vec4(rotated_texture, 1.0);
}
```
