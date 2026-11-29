---
title: "What's for Canteen, on Qwen Go"
date: 2026-11-29 23:12:00 +08:00
categories:
  - life
tags:
  - qwen
  - qwen-go
  - mini-app
  - vibe-coding
  - canteen
  - experience
toc: true
---

I entered the [Qwen Go! mini-app track](https://b.qianwen.com/apps/KinRJzhzq/routes/contest?tab=coding) of the Qwen AI Creation Contest, on my own, and submitted today. The work is **食堂吃什么** — what's for canteen.

The gap is not a missing menu. The gap is matching "I want something light, not too expensive, and I am in building 3" when you are already hungry and do not want to think. I wanted the answer to show up in one step.

![食堂吃什么 poster: eat what, where, and how much](/assets/img/posts/qwen-go-2026-poster.jpg)

## Built in conversation, then sanded down

The track asks for an H5 you can actually open, made inside [Qwen Go!](https://b.qianwen.com/apps/KinRJzhzq/routes/contest?tab=coding) — talk, edit, run. Qwen's coding speed was already past what I had expected. A version I would submit still took grinding. This one is **v65**.

## What it actually does

The app is built around three questions: **what to eat, where to eat, and how much**. Four tabs sit at the bottom — dishes, map, wheel, and plate.

On the dish page you pick a canteen, then a floor, then a window. The list is that stall's current meal. You can sort by price or calories, and widen the pool from this window to the whole floor or the whole week. If you already know what you want, type it. If you only have a mood, type that too — *light, under 20 yuan, not spicy*, or *cut fat, under 500 kcal*. It tries to match all of it; if nothing fits, it tells you which constraint to drop, then offers three other picks.

If you would rather not decide, the wheel does it. The pool has three sizes: this window, this floor, or the whole campus. Spin until a dish lands, tap **就吃它**, and it goes on today's plate. Shake the phone and it does the same job without looking at the screen. Both keep a short history, so a bad spin is just another try.

The map is there for the other half of lunch: you know the dish, not the walk. Three buildings sit in a 3D campus you can drag, pinch, and reset. Search a name and it draws the route — which building, which floor, which window, left or right of the door after you go in.

The plate is the day you are looking at, not only today. The calendar flips backward and forward, so yesterday's meal stays, and tomorrow can be lined up before you are hungry. Add from the menu, or photograph a tray and let it guess the dishes and the calories. A balance score updates when you add; a seven-day calorie strip and a "most eaten" list sit under that. Eat at a window and it stamps a **食堂护照**. Fill enough of them and you get a title. At the end of a day you can bake a meal poster, save it, or copy a short report.

Around the edges I kept a few palettes, click sounds, haptic on phones that support it, and rolling numbers for price and calories. It is a single-file H5, so it still runs if the network drops.

![食堂吃什么 logo](/assets/img/posts/qwen-go-2026-logo.png)

You can try the current build [here](https://share.my.cn/claw/file_preview?qwcontainer=qk&viewer_type=html&file_name=%E9%A3%9F%E5%A0%82%E5%90%83%E4%BB%80%E4%B9%88-v65.html&html_fid=fbea954f17174e4090ce52168026b28c&uc_biz_str=OPT%3ATITLE_BAR_ENABLE%400%7COPT%3AIMMERSIVE%400%7COPT%3ABACK_BTN_STYLE%400%7COPT%3ATOOLBAR_STYLE%400%7COPT%3AW_PAGE_REFRESH%400%7COPT%3AS_DISABLE_INPUT_ACCESSORY%401%7COPT%3AFORCE_USER_SELECT%400&qk_doc_params=%7B%22resize_ios_webview%22%3A2%7D). I also posted a [Xiaohongshu note](https://www.xiaohongshu.com/explore/6b0c3809000000001c032821?xsec_token=YB7Ri1s32yD520uHZR5TKApIkQjgk6UKCdPILzftVIhI=&xsec_source=pc_creatormng).

I am looking forward to the rest of the contest, and I hope this one makes the finals.
