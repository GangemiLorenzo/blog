---
title: "Building the App Was the Easy Part"
summary: "I made a small trading game to learn everything that comes after the code: store reviews, content and ads. Here is where I am, and what I used."
date: 2026-12-19
ogImage: /blog/building-was-the-easy-part/og.png
locale: en
tags: [flutter, ai, redline, marketing]
draft: false
---

I build apps for a living, so I already knew I could build one more. What I didn't know was everything around it: getting it into the stores on my own, promoting it, making content, running ads.

So I decided to launch an app that is completely mine. I also wanted it to be a fun little game, and not a copy of something that already exists.

It's called [Redline](https://redline.lorenzogangemi.com/), and it's on the App Store. I'm still in the middle of the rest.

<figure style="margin:2em 0">
<img src="/blog/building-was-the-easy-part/hero.webp" alt="Two hands holding phones with the two sides of the same Redline duel: Victory with 10,032.99 on the left, Defeat with 9,804.15 on the right" width="1600" height="1067" style="display:block;height:auto;margin:0">
<figcaption style="margin-top:.8em;font-size:14px;line-height:1.5;color:var(--text-dim);text-align:center">The screens are real. The hands are generated with AI.</figcaption>
</figure>

## The game came from an argument

My friends and I often talk about trades that happened to one of us. Somebody describes the situation, and everybody else explains what they would have done instead. It's easy to be right when nobody can check.

In Redline, two people play the same chart. You both start with the same 10,000 in simulated money, you go long or short, and whoever has more at the end wins. The charts are real pieces of crypto history, and in most modes you only find out which coin and which date when the duel is over.

<figure style="margin:2em 0">
<video controls muted loop playsinline preload="none" width="1080" height="1170" poster="/blog/building-was-the-easy-part/duel-poster.webp" aria-label="Screen recording of one Redline duel on two phones, from the last 45 seconds to the result" style="display:block;width:100%;height:auto;border-radius:var(--radius)"><source src="/blog/building-was-the-easy-part/duel.mp4" type="video/mp4"></video>
<figcaption style="margin-top:.8em;font-size:14px;line-height:1.5;color:var(--text-dim);text-align:center">One duel recorded on both phones, sped up 4x. Same chart, opposite results.</figcaption>
</figure>

You can even lose money and win, if the other player loses more.

<div style="display:flex;flex-wrap:wrap;align-items:center;gap:16px;margin:2em 0">
<img src="/blog/building-was-the-easy-part/icon.webp" alt="" width="64" height="64" style="width:64px;height:64px;margin:0;border-radius:14px;border:1px solid var(--line)">
<div style="flex:1 1 150px;line-height:1.4"><strong style="color:var(--text)">Redline: Trading Duels</strong><br><span style="font-size:14px;color:var(--text-dim)">Free on iPhone</span></div>
<a href="https://apps.apple.com/app/id6833073587" style="display:block"><img src="/blog/building-was-the-easy-part/app-store-badge.svg" alt="Download on the App Store" width="144" height="48" style="display:block;width:144px;height:48px;margin:0;border-radius:0"></a>
</div>

## The game feels better than I expected

I work with Claude Code: I decide what I want, try it and correct it, and the AI writes most of the code. I knew it could build a game. What exceeded my expectations was the quality.

A game has to feel right in your hands, and this one does. It's smooth, and it doesn't feel clunky or buggy. The chart keeps moving while you trade, the buttons answer with a vibration, and the sounds follow what happens in the match. Getting there wasn't particularly difficult either. That was my first surprise.

## The stores were the hard part

The biggest problem so far has been getting through the store reviews.

I sent Redline to Apple in the middle of November, and the first answer was no. They hadn't found a bug. They wanted more information: a screen recording made on a real iPhone, what the app is for, how to use it, and which external services it needs.

The recording also had to show how you report and block other players. In Redline, the only thing a player can write is their name, so I hadn't thought about it. I added both, recorded a full duel and sent everything on November 17.

Eleven days later it was still waiting. In the meantime I had found some things to fix, so I withdrew it and sent it again, which put me back at the start of the queue. It went live on December 16, about a month after the first attempt.

![Timeline of the App Store review: first attempt in the middle of November, when Apple asked for more information; sent again on November 17; withdrawn and sent again on November 28 after 11 days; on the App Store on December 16 after 18 more days](/blog/building-was-the-easy-part/review.svg)

Android isn't out yet. With a new personal account, Google wants at least 12 testers who stay in the test for 14 days in a row before you can ask to publish. Writing the Android version didn't take twelve people. Releasing it does, and I'm still looking for them.

## Making content without a camera

The second surprise was how easy it is to make good content with Higgsfield.

I wanted a short video of the argument that started all this: two friends on a sofa, one complaining about a trade, the other sure he would have done better. The friends don't exist. I gave the tool a script and some recordings of the game, and the result was, in my opinion, incredible.

<figure style="margin:2em auto;max-width:340px">
<video controls playsinline preload="none" width="720" height="1280" poster="/blog/building-was-the-easy-part/prove-it-poster.webp" aria-label="Video ad: two friends on a sofa argue about a trade, then play the same chart in Redline. Dialogue is captioned." style="display:block;width:100%;height:auto;border-radius:var(--radius)"><source src="/blog/building-was-the-easy-part/prove-it.mp4" type="video/mp4"></video>
<figcaption style="margin-top:.8em;font-size:14px;line-height:1.5;color:var(--text-dim);text-align:center">The people and the sofa are generated with AI. The app screen at the end is real.</figcaption>
</figure>

What I couldn't generate was the place to put it. I just opened the Instagram page, [redline.duels](https://www.instagram.com/redline.duels/), and between accounts, permissions and verification codes, it took more patience than the video.

## What I used

**The app**

- [Flutter](https://flutter.dev), with the chart drawn by hand on a canvas instead of using a chart package.
- [Supabase](https://supabase.com) for accounts, matches and ratings. The rules of the game run in the database, so changing the app on your phone doesn't change the result.
- [flutter_soloud](https://pub.dev/packages/flutter_soloud) for the sounds, which are generated by code and not recorded.
- `flutter_quick_video_encoder` to turn a finished duel into a video you can share.
- `share_plus` for invites, `wakelock_plus` to keep the screen on, and `google_sign_in` and `sign_in_with_apple` for the accounts.

**The AI**

- Claude Code for most of the code, the website and the scripts around them.
- MCP servers, which let the AI use other tools directly: one to tap through the app on a phone or a simulator, Playwright to check the website in a browser, Cloudflare for the domain, and Higgsfield for images.

**The launch**

- An [open source scanner](https://github.com/mjmirza/app-store-compliance) that looks for common reasons for rejection before I submit. Many of its warnings were wrong for my app, but it also found real gaps.
- The App Store Connect API, to check the state of the review without opening the website every hour.
- Higgsfield for the video and the pictures in the store screenshots.
- A small script on my server that publishes the Instagram posts on schedule.

## What's next

Next come the ads, the part I know the least about. I haven't run a single one yet.

My goal is about a hundred players who arrive through ads. It's a small number for a game, but to get there I have to make every step work, not just the one I already knew. Then I could say that I can launch an app, and not only build it.

I don't know if the game will keep people playing. It's catchy, but the excitement can wear off quickly, and you need a friend for a real duel. I'll write again when the ads have run, whatever happens.

If you have an iPhone, you can [try Redline for free](https://apps.apple.com/app/id6833073587). If you have an Android phone, I need you even more: [write to me](mailto:lorenzo.gangemi.developer@gmail.com) and you can be one of the twelve.

*Redline is a game for players aged 17 or older. The money is simulated and has no value. It is not financial advice, and winning a duel does not mean you should trade with real money.*
