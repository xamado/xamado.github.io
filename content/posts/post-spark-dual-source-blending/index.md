+++
author = "Xavier Amado"
title = "Spark: Colored Glass with Dual-Source Blending"
date = "2026-12-10"
description = "Why alpha blending can't tint what's behind it, and how dual-source blending can"
tags = [
    "spark",
    "rendering",
    "graphics"
]
categories = [
    "spark",
]
series = ["Spark"]
+++

I've been playing around with making better-looking glass, and in my research I ended up learning the importance of dual-source blending (left) vs traditional alpha blending (right).

{{< figure src="glass-comparison.png" caption="The same red glass. Left: dual-source blending. Right: traditional alpha blending" >}}

# Why alpha blending can't make colored glass

A pixel shader can't read from the same target it's rendering to, so with traditional blending, colors are always blended on top of what's already in the target. You can add a red tint on top of a white background, and darken the background evenly, but you can't change its color: it stays white, like the core of the material sphere in the examples above.

The formula for traditional alpha blending is:

```
result = color × α + background × (1 − α)
```

The background can only be scaled by a single value, the same for red, green and blue. So the best a transparent surface can do is dim what's behind it and mix its own color in, which is why alpha-blended colored glass always looks like a milky film rather than a filter.

Real colored glass works the other way around: it adds very little light of its own, instead it absorbs some wavelengths and lets the others through. Red glass in front of a white wall makes it red, and in front of a green wall makes it almost black, because there's no red in green light to let through. That's a multiplication per channel, and alpha blending simply can't express it.

# The output merger

One stage of the graphics pipeline that is still fixed-function is the output merger. The OM's job is exactly to write the output of the pixel shader into the bound render target, and in doing so, it can be configured to apply a more complex formula when combining the source and destination colors. It's also the only part of the pipeline that gets to read the target, and it does so in draw order, even when many triangles overlap the same pixel.

With dual-source blending, the pixel shader outputs two colors instead of one: the surface's own color, and a per-channel factor that the OM multiplies the background by:

```
result = color + background × transmittance
```

The second color is never written anywhere, it only exists to be used as a blend factor. No extra render target, no extra memory, just one more value handed to the blend unit.

# What it looks like in code

On the shader side, both outputs go to the same render target, the second one marked as the second source (`vk::index(1)` in Vulkan, `SV_Target1` in D3D12):

```hlsl
struct PS_OUTPUT
{
    [[vk::location(0), vk::index(0)]] float4 color : SV_Target0;
    [[vk::location(0), vk::index(1)]] float4 transmittance : SV_Target1;
};
```

And the pipeline's blend state adds the first output as is, and multiplies what's already in the target by the second:

```
srcBlend = One
dstBlend = Src1Color
```

In Vulkan it's also a device feature (`dualSrcBlend`) that has to be enabled, though every desktop GPU supports it.

# Coverage and transmittance

Once the blend can filter, a glass material ends up with two separate ideas:

- **Coverage**: how much of the surface is covered by something that isn't glass, like dirt, grime or frost. This is the old alpha.
- **Transmittance**: the color the clear parts let through.

```
output.color         = surface lit with its albedo scaled by coverage
output.transmittance = (1 − coverage) × transmittance
```

# Stacking panes

Since each pane multiplies what's behind it, stacking glass just works. With a blue pane behind a red one:

```
background × blue × red  +  reflection_blue × red  +  reflection_red
```

The background gets filtered by both, and the far pane's reflection gets filtered by the near one, just like real glass. Red glass lets almost no blue through, so where the two overlap it goes nearly black. With alpha blending, the two colors just mix into magenta.

{{< figure src="glass-stacked.png" caption="A red pane in front of a blue one. Left: dual-source blending, the overlap goes nearly black. Right: alpha blending, the colors mix into magenta" >}}

And a nice property: multiplication doesn't care about order, so if two panes get sorted the wrong way (intersecting panes, or the front and back faces of the same mesh), the tint comes out the same. Only the added reflections depend on the order, and those are small. Missorted alpha blending is easy to spot, missorted dual-source glass mostly isn't.

# Putting it together

So I created a new blending mode that can be applied to a material, and this one allows the material author to specify a three-channel transmittance color that is applied when blending the output.

{{< figure src="glass-dual-source.png" caption="Dual-source blending: the background is filtered red, and the glass keeps its reflections" >}}

{{< figure src="glass-alpha-blending.png" caption="Alpha blending: the red is mixed on top, and the white core stays white" >}}
