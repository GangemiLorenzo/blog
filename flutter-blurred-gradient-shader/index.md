---
title: "Blurred Gradients in Flutter With a Shader"
summary: "Three ways to draw a soft, blurred gradient in Flutter, with working code: RadialGradient, a blur filter, and a fragment shader that needs no blur pass."
date: 2026-12-18
ogImage: /blog/flutter-blurred-gradient-shader/og.png
locale: en
tags: [flutter, shaders, gradients]
draft: false
---

You want a soft glow of color behind a card or a whole screen. In Flutter there are three ways to do it: a plain `RadialGradient`, a blur filter, or a fragment shader.

![Three blurred spots of color, purple, orange and blue, glowing on a dark card](/blog/flutter-blurred-gradient-shader/glow.webp)

The shader in this post drew that image. You can copy it.

## Start with RadialGradient

If the glow doesn't need a real blur, you don't need a shader:

```dart
const DecoratedBox(
  decoration: BoxDecoration(
    gradient: RadialGradient(
      colors: [Color(0xFFA855F7), Color(0x00A855F7)],
    ),
  ),
)
```

Fade to the same color with zero alpha, not to `Colors.transparent`. That one is transparent black, and it can leave a gray edge.

The result is a cone: a bright point in the center and a visible end. Often that's enough. If it looks hard, you need a blur.

## Why a blur filter can be slow

The obvious next step is `ImageFiltered` with `ImageFilter.blur`. It works, and for one still glow it's fine.

The problem is many spots that move. The filter has to draw each spot into an image and then blur it, and it does that again every time something changes.

The benchmarks for [aura_box](https://pub.dev/packages/aura_box), my package for this kind of background, show it. In October, with 80 moving spots on an M5 Mac, blur filters ran at 77 frames per second. The shader in the package, which draws several spots at once, ran at 120, the limit of the screen. I have no numbers from a physical phone.

## Draw the blur with a fragment shader

A shader runs once for every pixel. So instead of drawing a spot and blurring it, you can calculate how the blurred spot looks at that pixel. Nothing gets blurred.

Create `shaders/glow.frag`:

```glsl
#version 460 core
#include <flutter/runtime_effect.glsl>

precision highp float;

uniform vec2 uCenter;
uniform float uRadius;
uniform float uBlur; // Same meaning as sigma in ImageFilter.blur. Must be > 0.
uniform vec4 uColor;

out vec4 fragColor;

// Expected value of max(z + n, 0), where n is normal noise.
float softRelu(float z) {
  float size = abs(z);
  float t = 1.0 / (1.0 + 0.2316419 * size);
  float poly = ((((1.061405429 * t - 1.453152027) * t + 1.421413741) * t
      - 0.284496736) * t + 0.254829592) * t;
  return max(z, 0.0) + exp(-0.5 * z * z) * (0.39894228 - 0.5 * size * poly);
}

void main() {
  vec2 delta = FlutterFragCoord().xy - uCenter;
  float d2 = dot(delta, delta);
  float s2 = uBlur * uBlur;

  // Average distance from the center after the blur, and how much it varies.
  float gap = 0.57079633 * s2 / (s2 + 0.5 * d2);
  float mean = sqrt(d2 + s2 * (1.0 + gap));
  float deviation = uBlur * sqrt(1.0 - gap);

  float ramp = softRelu((uRadius - mean) / deviation) - softRelu(-mean / deviation);
  float alpha = clamp(deviation * ramp / uRadius, 0.0, 1.0) * uColor.a;

  // Flutter expects premultiplied alpha.
  fragColor = vec4(uColor.rgb * alpha, alpha);
}
```

Add it to `pubspec.yaml`:

```yaml
flutter:
  shaders:
    - shaders/glow.frag
```

Then paint with it:

```dart
import 'dart:ui' as ui;

import 'package:flutter/widgets.dart';

class Glow extends StatefulWidget {
  const Glow({
    required this.color,
    required this.radius,
    required this.blur,
    this.alignment = Alignment.center,
    super.key,
  });

  final Color color;
  final double radius;
  final double blur;
  final Alignment alignment;

  @override
  State<Glow> createState() => _GlowState();
}

class _GlowState extends State<Glow> {
  static final Future<ui.FragmentProgram> _program =
      ui.FragmentProgram.fromAsset('shaders/glow.frag');

  ui.FragmentShader? _shader;

  @override
  void initState() {
    super.initState();
    _load();
  }

  Future<void> _load() async {
    final program = await _program;
    if (mounted) setState(() => _shader = program.fragmentShader());
  }

  @override
  void dispose() {
    _shader?.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final shader = _shader;
    return CustomPaint(
      painter: shader == null ? null : _GlowPainter(shader, widget),
      size: Size.infinite,
    );
  }
}

class _GlowPainter extends CustomPainter {
  _GlowPainter(this.shader, this.glow);

  final ui.FragmentShader shader;
  final Glow glow;

  @override
  void paint(Canvas canvas, Size size) {
    final center = glow.alignment.alongSize(size);
    // The indexes follow the order of the uniforms in the shader.
    shader
      ..setFloat(0, center.dx)
      ..setFloat(1, center.dy)
      ..setFloat(2, glow.radius)
      ..setFloat(3, glow.blur)
      ..setFloat(4, glow.color.r)
      ..setFloat(5, glow.color.g)
      ..setFloat(6, glow.color.b)
      ..setFloat(7, glow.color.a);
    canvas.drawRect(Offset.zero & size, Paint()..shader = shader);
  }

  @override
  bool shouldRepaint(_GlowPainter old) =>
      old.shader != shader || old.glow != glow;
}
```

Put a few of them in a `Stack`:

```dart
const Stack(
  fit: StackFit.expand,
  children: [
    Glow(color: Color(0xFFA855F7), radius: 190, blur: 45, alignment: Alignment(-0.7, -0.5)),
    Glow(color: Color(0xFFFF5A36), radius: 170, blur: 40, alignment: Alignment(0.1, 0.8)),
    Glow(color: Color(0xFF2563EB), radius: 200, blur: 50, alignment: Alignment(0.8, -0.4)),
  ],
)
```

## Three things to know

- **Use one `FragmentShader` per glow.** On the web, Flutter doesn't copy the values when you draw. If two painters share a shader, they can come out in the same color.
- **The first frame is empty.** The shader loads asynchronously. Load it before `runApp` if that bothers you.
- **The formula is an approximation.** It's very close while the blur is smaller than the radius. When the blur is much larger, the glow comes out too strong.

## Or use the package

[aura_box](https://pub.dev/packages/aura_box) does this with up to 8 spots in a single pass. It also handles the first frame, very large blurs, shapes, animation and grain:

```dart
AuraBox(
  decoration: BoxDecoration(borderRadius: BorderRadius.circular(24)),
  spots: const [
    AuraSpot(color: Color(0xFFA855F7), radius: 190, blurRadius: 45, alignment: Alignment(-0.7, -0.5)),
    AuraSpot(color: Color(0xFF2563EB), radius: 200, blurRadius: 50, alignment: Alignment(0.8, -0.4)),
  ],
  child: const Text('Hello'),
)
```

I let AI rewrite that package, and its first blur formula looked right but was wrong. [That story is here](/blog/ai-rewrite-flutter-package/).
