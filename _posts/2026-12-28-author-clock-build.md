---
layout: post
title: "Author Clock Build"
date: 2026-12-28
link_text: "Author Clock Build"
categories: blog-posts
---

This project started with a message from my girlfriend, Hailey. She is an avid reader, and hinted at [this author clock](https://www.authorandco.com/products/author-clock) as a gift idea for her birthday. 

<figure style="text-align: center;">
  <img src="{{ '/assets/blog_assets/author_clock_build/author_clock_inspiration.png' | relative_url }}" alt="The commercial version she showed me" style="max-width: 100%; height: auto;">
  <figcaption><em>The commercial version she showed me</em></figcaption>
</figure>

After I saw the price tag, I said, "That price is crazy. I could make one of those!" So, then I had to prove it. I started by researching e-ink displays and came across [this 7.5 inch display](https://www.amazon.com/dp/B075R69T93?ref=ppx_yo2ov_dt_b_fed_asin_title) and its [corresponding driver board](https://www.amazon.com/dp/B07M5CNP3B?ref=ppx_yo2ov_dt_b_fed_asin_title). These two parts are all I needed to buy to create my own author clock for over $100 less than the commercial version!

The code consisted of a few main parts:
1. The WiFi connectivity example provided within the Arduino IDE, slightly modified
2. The quote library, sourced from [open-author-clock](https://github.com/ambercaravalho/open-author-clock)
3. The time-getter and image generator

The first two parts were trivial, but the image generation gave me some trouble. It took some time to go from printing the time in the terminal to printing it on the screen and longer still to go from there to printing the correct quote with the time highlighted.

The image below showcases one of my biggest issues: refreshing the display. An e-ink display does not work like a digital display. It needs to do a periodic "hard refresh" to erase old information. This process flashes the screen with a distracting all-black to all-white alternation. I wanted to minimize this issue while keeping the display legible, so it took some trial and error to see how often the screen needed to reset. I ended up settling on every 15 minutes.

<figure style="text-align: center;">
  <img src="{{ '/assets/blog_assets/author_clock_build/refresh_issue.jpeg' | relative_url }}" alt="Refresh issue" style="max-width: 100%; height: auto;">
  <figcaption><em>Refresh issue</em></figcaption>
</figure>

Eventually, it was ready for a case. I found [this 3D-print file](https://makerworld.com/en/models/3180206-display-stand-for-waveshare-800x480-7-5in-e-paper#profileId-3596819) on makerworld and thought it looked perfect for my project. I had just purchased a 3D printer from my friend, so I thought it was a great time to try it out. The result was exactly as I had hoped.

<figure style="text-align: center;">
  <img src="{{ '/assets/blog_assets/author_clock_build/final_product.jpeg' | relative_url }}" alt="Finished product" style="max-width: 100%; height: auto;">
  <figcaption><em>Finished product</em></figcaption>
</figure>

Now that I know how to create this screen, I can think of all different types of uses for it: a weather display, a reminder board, or even a digital picture frame (you can actually display images with some e-ink displays). I would also like to improve upon it by installing a battery and a phone companion app or website of some kind.

In the end, Hailey loved her gift, and I learned a lot about working with hardware and 3D printing. I hope to create similar projects in the future.
