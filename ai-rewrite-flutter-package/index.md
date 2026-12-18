---
title: "I Let AI Rewrite My Flutter Package"
summary: "I let AI rewrite my old Flutter package. It got much faster, but some of the mistakes were hard to see."
date: 2026-12-18
ogImage: /blog/ai-rewrite-flutter-package/og.png
locale: en
tags: [flutter, ai, shaders, testing]
draft: false
---

When I worked at Young Platform, I built some gradients into the app. We used them in the widgets that promoted the different plans and the premium content. What stuck in my mind was how easy it was, and how much I could do with Flutter.

Later, in my own time, I came up with a way to replicate those nice gradients and animations with a few reusable widgets. I decided to make it a package, and in October 2023 I published [aura_box](https://pub.dev/packages/aura_box). It paints soft, glowing spots of color behind your widgets.

![Four shapes on a dark background, each filled with soft glowing spots of color](/blog/ai-rewrite-flutter-package/hero.webp)

Then I left it alone for a long time. Honestly, I picked it up again because of AI. I wanted to see if modern models could improve it.

They did, by a lot. Version 2.0.0 is out now, and it's a complete rewrite. I made the decisions, and the AI wrote most of the code.

I decided what to build: a 2.0 that could break the old API and change the look where the math asked for it, with animations, drifting spots and film grain. I didn't really disagree with the AI along the way. But it made mistakes, and some of them were hard to see.

## Why the old version was slow

Version 1 made two images for every spot, every time it painted: one for the gradient and one for the blur. With one box this was fine, and it ran at 120 frames per second even with moving spots. With 16 boxes and 80 moving spots, on a MacBook with an M5, it dropped to 37.

Version 2 makes no images for this. It uses one shader, a small program that runs on the graphics chip and works out the color of each pixel directly, for up to 8 spots at a time. In the same test it stayed at 120, which is the limit of the screen. These numbers are from October, before the last round of fixes.

## The AI's blur looked right, and the math was wrong

Without an image, there is nothing to blur. The shader needs a formula that says how a blurred spot would look at each pixel.

The AI's first formula treated the edge of the spot as a straight line, and in the screenshots it looked good.

Then the AI compared it with a real blur, calculated the slow way, and found its own mistake. At worst, the opacity was wrong by 57 percentage points.

![Opacity of a blurred spot by distance from its center: the first formula starts at 68%, while the real blur and the next formula both start near 14%](/blog/ai-rewrite-flutter-package/blur.svg)

The reason is simple once you see it. A spot is round. When the blur is as large as the spot, color escapes in every direction, and the center should become pale. The first formula kept it strong.

The next formula is off by less than 4 points in the worst case tested, and usually by much less. It was still too strong when the blur was much larger than the spot, so after the audit that case got its own formula.

If you want to see the code, I wrote about [how to draw a blurred gradient in Flutter with a shader](/blog/flutter-blurred-gradient-shader/).

## 100% test coverage, ten bugs

Before publishing, the package had 122 tests, and they ran every line of the code. The AI had written those too. Tests can prove that the logic is right, but this is a package about how things look, so it also has to be checked by eye. I didn't want to rely only on the tests, and I asked for a full audit.

It found ten bugs. Among them:

- An animation that started again every time its parent rebuilt.
- A crash in debug builds with curves that overshoot, like `Curves.easeOutBack`.
- Movement that ignored the Reduce Motion setting on iOS.

The tests ran all of that code, but none of them checked these cases.

## The AI audit was wrong too

The audit also had a good idea: create one shader and share it between all the boxes. It was cheaper, and it passed the tests.

In a browser, two boxes on the same screen came out in the same color. On the web, Flutter doesn't copy the shader's values when you draw, so the last box decided the color for both.

The audit had only tried this in the tests, and it did say to check it on the web first. Now each box keeps its own shader, and creating one is cheaper.

AI agents wrote the fixes, and a separate one reviewed them. It found new problems twice, and the tests were green both times.

## What I still don't know

Version 2 has never been tested on a physical phone. It has run on a Mac, in a browser, on the iOS simulator and on the Android emulator. The emulator shows that it works, but I can't measure the speed there. Windows and Linux are not tested yet either.

The case I would test first is a full-screen aura with many blurred spots on a cheap phone. If you try it, [tell me how it goes](https://github.com/GangemiLorenzo/aura_box/issues).

The package is [on pub.dev](https://pub.dev/packages/aura_box).
