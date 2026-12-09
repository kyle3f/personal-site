---
title: KolAi - Software for denim design
published: 2026-01-21
lastModified: 2026-12-09
description: "A company I started to make laser finishing files for denim using machine learning. The technology was acquired by another company at the end of 2025."
tags: ["machine learning", "denim", "business"]
sort: 3
---

KolAi was a company I founded in 2021 with two colleagues ([Aydin Tuna Palabiyikoglu](https://www.linkedin.com/in/aydin-tuna-palabiyikoglu-71540515) and [Jack Payne](https://www.linkedin.com/in/jack-payne-phd)). We provided software for denim companies and manufacturers that would take in an image of a target garment and automatically extract a "dry process template" that could be used to replicate the wear pattern on the garment with a laser machine. 

![Alt example dry process template =400x](assets/images/dry_process.png "Example target garment and extracted 'dry process template'")

The technology was acquired by [Jeanologia](https://www.jeanologia.com/) at the end of 2025. It is based around neural networks trained for image-to-image translation. 

For a deep dive on the history of KolAi and the technology behind it, keep reading. 

## Background

### How it started: 7FAM

I first met Tuna in 2014 at the 7 For All Mankind factory in Los Angeles. He was head of "laser design." He showed us how carbon dioxide lasers are used to burn indigo away from denim to mimic a worn-in look. The idea was to make new jeans look old. People like the look of worn-in denim. They don't like waiting around for it to occur naturally. Hence, Tuna. Hence, lasers. He explained the basic design elements &mdash; whiskers, chevrons, honeycombs, knee blasts &mdash; and how he created these elements in Photoshop before loading them onto the laser machine. 

I was there as part of an academic cohort from the University of California, Irvine. I was almost done with my PhD. My advisor, Don Hoffman, split his time between conferences on consciousness (his passion) and consulting Fortune 500 companies on how vision science and evolutionary psychology could be profitably applied to marketing and product design. Denim was new for him. Apart from wearing it, it was new for all of us. But that's why we were at 7FAM that day, to discuss what, if anything, our peculiar academic pursuits could offer denim designers.

I spent the next several years getting intimately familiar with denim and laser design, working on special projects for Lee Jeans and Wrangler Jeans (see [[Butt Enhancing Jeans]]). I worked with Tuna on and off over those years, depending on the project. 

### Pix2Pix

Somewhere along the way, I came across Isola et al.'s Pix2Pix paper ([Image-to-Image Translation with Conditional Adversarial Nets](https://phillipi.github.io/pix2pix/)), a stunning early example of the power of deep neural networks for image processing. Pix2Pix is an image-to-image translation model that converts images of one type or style into another. For example, converting a sketch into a photorealistic image. It seems crude compared to the power of modern tools like Midjourney or Nano Banana, but this was 10 years ago. 

![Alt Pix2Pix examples =650x](assets/images/pix2pix_examples.png "Examples of image-to-image translation using Pix2Pix")

Pix2Pix is a supervised learning model, meaning it must be trained on a dataset of input-output image pairs. For example, a dataset of sketches of handbags with corresponding photorealistic images &mdash; the "ground truth" &mdash; for each input sketch. I immediately recognized how this could be applied to denim laser design. 

### Denim laser files

Every denim laser file starts with a physical garment. An inspiration piece. Collected on a shopping trip by a denim designer from places like the Rose Bowl Flea Market in Pasadena, Kojima Jean Street in Okoyama Prefecture, or De Negen Straatjes in Amsterdam. The designer may modify the garment with their our own rips, paint splashes, or abrasion. But they always start with a physical garment. 

Photos of this garment are then passed to the laser design team who edits the photos in Photoshop until they have a grayscale image the laser machine can understand (the "laser file"). More black means more laser time, more white means less laser time. You can see an example of an inspirational garment with its corresponding laser file in the image below. 

![Alt An inspirational garment (left) and its corresponding laser file (right)  =450x](assets/images/denim_laser_design.png "An inspirational garment (left) and its corresponding laser file (right)")

At first blush, it seems like the laser file would be easy to create from the image of the garment &mdash; simply grayscale the image, color-invert it, apply some global contrast adjustments, and boom, you got yourself a laser file. Of course, you *could* do this &mdash; any grayscale raster image file (like a .bmp) would work with the laser machine &mdash; but it wouldn't look natural. Any garment made from this laser file would look "flat" like it was made from a laser file rather than from natural wear. In other words, the transformation from garment image to good-looking laser design is non-linear. Any simple global transformations will give a crappy result. 

That's where laser designers come in. They trace over the design elements by hand in Photoshop and they've learned over time how much tracing they need to get a natural-looking result. The exact details are hard to articulate. They just learn through practice and experience. 

However &mdash; and this is the key insight &mdash; *once you have a dataset* of garment images and corresponding well-designed laser files, *you can use this to train an image-to-image neural network* like Pix2Pix. Once you have such a trained network, you could simply input a picture of your target garment and it would output a decent laser file *automatically*. 

## Pitching VF Corp.

Once I became aware of the Pix2Pix paper, I pitched this idea &mdash; training Pix2Pix with a database of laser designs &mdash; to VF Corporation, who was my employer at the time. The pitch was simple. 

I had personally spent months of time at various factories around the world, much of it simply waiting for the laser team to develop laser files that matched our target garments. If we could develop a system that transformed an image of a target garment to a laser file, it would save us a lot of time. Even if the results were only 80% of the way there, it would save the laser designer time &mdash; they would spend their time touching up a mostly done laser file rather than starting from scratch each time. 

We tried to make a demo, but didn't do a great job at it and VF passed on the idea. I never forgot about it. 

## Then came KolAi

A few notable things happened in 2020. Globally, there was a pandemic. Personally, I had a baby. I also lost my job. Not just me, my whole department, including my boss. I worked in "transformational innovation" which is hard to justify in a pandemic. I get it, no hard feelings. 

But not long after this, Tuna reached out. "Remember that idea about an A.I. that can make laser designs?" He asked. "You want to work on it with me?" He was offering his personal design collection as training data. Several thousand designs he had made over the course of a decade and a half designing denim laser files. I told Tuna I'd think about it. 

I reached out to another colleague, Jack, who I knew could help with the technical details. He was interested. So, we decided to give it the good ol' college try. Train up a model with Tuna's dataset, see if we could get results that met Tuna's exacting standards and go from there. 

By this time, there were several improvements on the original Pix2Pix model, but the basic process was the same &mdash; train the model with Tuna's designs and hold out a subset for testing. The hardest part was cleaning and normalizing the design files and waiting on training runs. 

We were all doing other things at the time, but after about a year of part-time work, we got a trained model Tuna was happy with and decided to go all in on it. We built a software product around the model, targeted to factories, denim companies, and laser designers. We called the company KolAi because *Kolay* is the Turkish word for easy or effortless, but done with "AI". We incorporated in 2021. 

@[youtube](https://www.youtube.com/watch?v=oq4kFnfmU_0) "Example KolAi testimonial"

We built out a website and hired a developer to make a Photoshop-like web interface for uploading garment images and interacting with our backend AI process. On the backend, we built a `fastAPI` application for route-handling on top of the trained model and hosted everything on a RunPod server (see [[Setting up RunPod]]). 

![Alt KolAi Designer interface  =650x](assets/images/KolA-Designer_Example.png "Interface for 'KolAi Designer', our SaaS product")

Tuna got the word out and I spent time making sales pitches at factories and denim conferences around the world, spending time in Vietnam, China, Columbia, and Bangladesh. 

@[youtube](https://www.youtube.com/watch?v=xcMI4C20UcE) "A presentation I gave at Denims and Jeans in Ho Chi Minh City"

Eventually, we got a stable base of customers, our largest being Gap, Inc. (parent company for Gap, Old Navy, and Banana Republic), Guess Jeans, and Crystal Group (one of the largest apparel manufacturers in China). 

In late 2025, we sold the technology to Jeanologia, the leading laser manufacturer for denim. 