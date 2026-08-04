# Copyright-Safe News Image Pipeline (n8n)

**Telegram → GPT-4o Vision → Flux → WordPress**

An n8n workflow that turns a news photo + caption into a published WordPress article with an **AI-generated, copyright-safe featured image**. The original photo (e.g. a news agency image) is **never published** — it is only analyzed by a vision model, which writes a scene description, and a fresh image is generated from that description.

Cost per article: roughly **$0.03** (GPT-4o vision call + Flux dev generation).

## How it works

```
Telegram (photo + caption)
        │
        ├──► Tavily research ──► GPT writes article ──► WP: create post ─┐
        │                                                                ├─► Merge ─► set featured image
        └──► GPT-4o Vision describes scene ─► build prompt ─► Flux ─► WP: upload media ─┘
```

The interesting part is the **vision prompt** (node: `Vision: Describe Scene`). It applies three decision rules to avoid the classic failure modes:

1. **Map / chart / screenshot?** → Don't describe the image. Build a real-world scene representing the story instead. (A strait story becomes "tankers passing through a narrow waterway", not a garbled fake map full of gibberish text.)
2. **Person / portrait?** → Never describe the person or face. Build a scene from the story's *location and institutional context* — matching geography (a Jerusalem story gets Mediterranean architecture, not a random European street).
3. **Actual event scene?** → Describe the content faithfully (setting, weather, light, atmosphere) but never copy the photo's composition.

Hard constraints in every prompt: no faces, no logos, no readable text. A `STYLE` switch in `Build Image Prompt` toggles between editorial-illustration and photorealistic output.

Every article gets an automatic transparency note: *"The image accompanying this article is an AI-generated illustrative depiction inspired by the actual scene of the event."*

## Setup

1. Import `copyright-safe-news-image-pipeline.json` into n8n.
2. Attach credentials to these nodes (none are included in the file):
   - **Telegram Trigger** → your bot token (create one via @BotFather)
   - **Research (Tavily)** → Tavily API key (free tier is fine)
   - **Write Article (GPT)** and **Vision: Describe Scene** → OpenAI API key
   - **Generate Image (Flux)** → Header Auth credential: name `Authorization`, value `Key YOUR_FAL_KEY` (fal.ai)
   - **WP: Upload Media** and **WP: Set Featured Image** → HTTP Basic Auth with a WordPress **Application Password**
   - **WP: Create Post** → n8n's WordPress credential (same application password)
3. Replace `https://example.com` with your WordPress URL in the three WP HTTP nodes.
4. Activate, then send your bot a **photo with a caption** in one message:

```
Title: Wildfires spread across southern France
Summary: Thousands evacuated as strong winds push fires toward coastal towns.
```

(The parser also accepts a plain caption: first line = title, rest = summary.)

## Notes

- Posts are created as **draft** by default — change `status` in `WP: Create Post` to `publish` when you trust it.
- `landscape_16_9` fits most news themes; switch to `portrait_16_9` for vertical/shorts use.
- The freshness rule in the article prompt stops the model from writing "in 2026..." retrospective narration about breaking news.
- Swap `fal-ai/flux/dev` for `fal-ai/flux-pro/v1.1` if you want higher image quality (~5x cost).

## License

MIT — use it, break it, improve it. If you build something interesting on top, I'd love to hear about it.
