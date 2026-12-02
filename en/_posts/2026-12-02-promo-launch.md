---
layout: post
title: "I Asked Claude to Promote My Finished Game, and It Came Back With a Rulebook"
date: 2026-12-02 12:10:00 +0900
category: ai-work
tags: [AI collaboration, decisions, measurement, promotion]
image: /assets/img/posts/promo-launch/og.webp
summary: I handed promotion to Claude and got a table of community rules first; then we cut a trailer and Shorts from real gameplay and fixed the stutter and the music over two days.
---

After almost two months of building a free web game, it was finally time to show it to people. Small problem: I'm not a professional programmer, and I had never promoted a game in my life. So I just handed it to Claude, my partner through the whole build. "I want to promote the game in a big way. Tell me what needs my hands." Honestly, I expected a few slick taglines to start with.

<figure><img src="/assets/img/posts/promo-launch/talk-en.webp" alt="A table of five conversations over the two promo days: date and scene, what I said, Claude's answer, what changed" loading="lazy"><figcaption>The two days, squeezed into five conversations. Three of them started with me grumbling.</figcaption></figure>

## I asked for promo and got homework

The first thing Claude brought back wasn't copy. It was a table of each community's self-promotion rules. One Korean board wants five dev logs before you're allowed a launch post, another really dislikes AI-made key art, and one charges money to post promotion at all. I asked for marketing and got assigned the rulebook. Reading it properly, though, it was the right order. If I'd pasted the same post everywhere, my first day would have brought deletion and ban notices instead of players.

<figure><img src="/assets/img/posts/promo-launch/rules.webp" alt="A table (in Korean) of the rules of six communities and what we decided for each" loading="lazy"><figcaption>The rules we read before writing a single post (in Korean). Two places were out the moment we read them.</figcaption></figure>

## No fake trailer, just me getting boiled with potatoes

Next up was video. I thought about generating flashy scenes with an AI video tool, then pictured new players calling it bait the second they opened the game, and dropped it. Instead we ran the real game at phone and PC sizes and recorded the screen as it is, with captions in the game's own handwriting fonts. Pushing a troll off the notebook like a paper doll, poking a customer's coin purse to raise the price, getting boiled alive with potatoes in an ogre's pot: all of it is real play.

With a draft in hand, I showed Claude a write-up of a GDC talk with a blunt title: "No one cares about your game." The gist: if people can't tell what your game is within the first few seconds, they scroll on. So we ripped out the opening. The title card I'd been proud of went, and the video now starts straight on gameplay with one line of caption. Cutting it stung a little, but when have I ever waited through an unknown indie logo?

<figure><img src="/assets/img/posts/promo-launch/shorts.webp" alt="The first frames of eight Shorts, each with a yellow sticky-note caption over real gameplay" loading="lazy"><figcaption>The first frame of each of the eight Shorts. The goal: you know what's happening within one second.</figcaption></figure>

## "The fight board especially feels choppy"

I polished the captions once more with Gemini, and Claude checked every line against the actual footage and fixed only four. When version two came back, my first words weren't praise. The minigames stuttered, I said, and the fight board was the worst. Claude measured the raw recordings frame by frame and came back with numbers: when the recording machine got busy it grabbed frames unevenly, so more than half of the moving fight footage was the same picture held for two or three frames.

That can't be fixed in the edit, so we shot it again. Freeze the game's clock, step it 1/60 of a second, take one frame, repeat: **stop-motion, basically**. Sound went the same way. I said "if the background music keeps changing within one video, it'll feel weird," and Claude came back with one track cut to the beat. When that track felt too epic, it laid seven lighter game tracks under the same clip so I could compare. I only listened and picked, and the winner was the game's cover theme.

<figure><img src="/assets/img/posts/promo-launch/smooth.webp" alt="Bar chart (in Korean): smooth frames on the fight board rose from 45% to 96.2%, and on the haggling board from 70% to 97.5%" loading="lazy"><figcaption>Before and after the re-shoot. The stutter my eyes felt showed up in the numbers too.</figcaption></figure>

## Not views: 100 people who live a whole life

Every link carries its own tag, like `?from=rd-webgames`. I care less about clicks than about which community sent people who actually played one life to the end. The goal is 100 of them in two weeks. Is that a big number or a small one? No idea. But if around a hundred people roll a whole life through, that's a fine first report card.

Oh, and the link preview image only arrived now. Pasting the address used to show a lonely URL; now the notebook cover pops up. I kept putting it off while fixing the game and scrambled for it right before launch.

<figure><img src="/assets/img/posts/promo-launch/og.webp" alt="The link preview image that appears when the game's address is pasted: the notebook cover and the game's title" loading="lazy"><figcaption>Paste the address now and this shows up.</figcaption></figure>

## Not a hero, but care to be born once?

*Adventure Notebook: DO NOT READ!!* is a text-first roguelite life sim where you're born not as the hero but as an ordinary resident of a fantasy world, and roll one life with a D20. You start at random as a serf's child, a tenant farmer's child, a goblin grunt or a slum orphan, and you see the odds on your choices. The doodled-notebook art is cute; the outcomes are not. Jobs come with small minigames (haggling, gate inspection, the forge, farming, nursing, burglary), and fights are paper-doll shoves where you push the foe off the notebook twice. If tapping gets tiring, hand the pencil over and just watch at your chosen speed. When you die you get an official-looking death record, and the next volume inherits heirlooms, karma, and sometimes a nemesis.

<figure class="narrow"><video src="/assets/img/posts/promo-launch/trailer.mp4" controls muted playsinline preload="none" poster="/assets/img/posts/promo-launch/trailer.jpg"></video><figcaption>The 44-second vertical trailer (Korean captions). All real play, ending with a death and the opening of Volume 2.</figcaption></figure>

It's free: no ads, no payments, no install, no sign-up. It opens right in the browser on phone or PC. Drop by, live one life, and if anything feels off, the in-game "Feedback" button is the place to tell me.

▶ [https://rpgbook.page](https://rpgbook.page/?from=blog-launch-en)

The versions with sound are on YouTube: [horizontal trailer](https://youtu.be/eyIqx5zyGZs) · [Short: shoving the troll](https://youtube.com/shorts/k0QPfCp_k0k) (Korean captions).

Solo project. I wrote the code and text together with an AI assistant (Claude). Some character/monster sprites and some music/SFX were drafted with generative AI, then picked and edited by hand. Most backgrounds, props and UI are drawn in code. All stories are pre-written; no AI generates text while you play.

## Three-line summary

1. I asked for promotion, and Claude brought each community's rules before any tagline.
2. The videos are real gameplay re-shot one frame at a time, with no logo up front: the game from the first frame.
3. Every link is tagged, and the goal is 100 people who play a whole life within two weeks.
