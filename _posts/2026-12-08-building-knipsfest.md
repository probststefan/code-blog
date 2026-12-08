---
layout: post
title: "Building Knipsfest: a wedding photo album without an app"
description: "Why I built a QR-code photo album for weddings, the stack behind it, and what browsers, old phones and guests taught me along the way."
---

At every wedding I've been to, the same thing happens. Dozens of guests take photos all evening, and afterwards the couple spends weeks asking for them in group chats. Some arrive as tiny, compressed WhatsApp copies. Most never arrive at all, especially the ones from the older relatives who don't use group chats.

[Knipsfest](https://knipsfest.de) is my attempt to fix that. It's my own product, built and run by me in Cologne. The couple puts a QR code on every table. Guests scan it, pick photos and videos from their phone and upload them straight into one shared album, in original quality. No app to install, no account to create. After the party the couple downloads everything at once.

This post is about how it's built and what surprised me along the way.

## The one rule: no friction for guests

Everything follows from one constraint. A guest at a wedding has a glass in one hand and a phone in the other, and maybe thirty seconds of patience. Every extra step loses people, and the people you lose first are exactly the ones whose photos the couple will miss most.

So guests get:

- a QR code that opens a plain web page,
- a big button to pick photos and videos,
- an optional name field, which they can fill in after the first upload (many do it that way round).

There's no login for guests. The server recognises a returning guest with an http-only cookie, so their name sticks to everything they upload from that phone. Only the couple has an account.

## The stack

- **[Astro](https://astro.build)** with server-side rendering on Node, and small React islands only where the page needs to be interactive: the uploader, the gallery, the slideshow.
- **Tailwind** for styling.
- **[Supabase](https://supabase.com)** for Postgres, auth and file storage, hosted in Frankfurt so the data stays in Germany.
- **Fly.io** to run the Docker image.
- **Stripe** for payments, with the price defined in code rather than as a product in the dashboard.

Every table has row-level security, and the tests check those rules directly against a local Supabase instance. That matters more than usual here: these are private photos from someone's wedding, and a bug that shows one couple another couple's album would be the end of the product.

## Uploads go straight to storage

Wedding videos are big, and wedding venues usually have bad Wi-Fi. Routing every file through my own server would have meant paying for the bandwidth twice and adding another place for uploads to fail.

Instead, the guest's browser asks the API for permission to upload one file. The server checks the basics (is it a photo or a video, is the file small enough, is the album still open and not full), then hands back a signed upload URL for a fresh path in storage:

```ts
const path = `${event.id}/${guestId}/${crypto.randomUUID()}`;
const { data, error } = await adminClient()
  .storage.from(MEDIA_BUCKET)
  .createSignedUploadUrl(path);
```

The browser uploads the file directly to that URL, then tells the API it's done. My server never touches the bytes.

## Previews are made on the guest's phone

An album full of original photos is slow to browse, so the gallery needs small preview images. The obvious approach is to generate them on the server. I ended up doing it in the browser instead: right after a guest uploads a photo, their phone draws it onto a canvas, scales it down and uploads the previews alongside the original. For videos it grabs a still frame, so the album shows a picture instead of loading a video for every tile.

The phone that took the photo has already decoded it once, and it scales the work naturally with the number of guests. But browsers, and Safari in particular, made this harder than expected:

- **Black previews.** A modern iPhone photo takes close to 100 MB of memory once decoded. When Safari runs out of canvas memory, `drawImage` silently draws nothing and `toBlob` returns a perfectly valid, completely black JPEG. No error anywhere. The fix was to check whether anything actually landed on the canvas before uploading the result: draw it into a tiny 8×8 probe and look for opaque pixels, since a real photo has no transparency.
- **Memory that never comes back.** Safari keeps a canvas's memory until you set its size to zero, so every canvas is explicitly shrunk once it's no longer needed. Files are processed one at a time, and the whole thing gives up after a timeout instead of freezing an old phone.
- **The first frame of a video is often black**, because many videos start with a fade-in. The still is taken a fraction of a second in.
- **Formats the browser can't decode**, such as HEIC in older Safari versions or HEVC video in some desktop browsers. Whatever the browser can't manage, a fallback on the server covers.

The guiding rule: the preview step may fail, but it must never get in the way of the upload itself.

## Things around the album

Once the album worked, most of the remaining work turned out to be about the wedding itself rather than the photos:

- **Printable table cards** with the album's QR code, rendered as PDFs by headless Chromium on the server, plus free templates for place cards, menu cards and seating plans.
- **A photo challenge**: small tasks for guests, like "the oldest and the youngest person together", which give shy guests a reason to start.
- **A live slideshow** for a screen at the venue, which picks up new photos while the party is still going.
- **One download** of the whole album as a ZIP once it's over.

None of it is technically hard, but each piece makes it a little more likely that guests actually use the album.

## What I'd tell myself at the start

- **The real questions aren't technical.** Will grandma manage it? Are the photos really in full quality? Where is the data stored? The answers matter more than any feature.
- **Test on old phones, not your own.** The guest with the oldest phone and the weakest connection is the real user.
- **Make the boring parts solid early.** Access rules, deletion, invoices and legal texts are not exciting, but people trust you with their wedding photos.

If you're getting married, or you know someone who is, have a look at [knipsfest.de](https://knipsfest.de). It's in German, and you can try it for free. And if you're building something similar and want to compare notes on Safari's canvas limits, I'm happy to hear from you.
