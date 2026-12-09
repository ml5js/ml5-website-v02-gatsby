---
templateKey: blog-post
title: "Whisper: Speech to Text Transformer Model in ml5.js"
author: Liyah Coleman
description: Deep dive into speech to text transfomer model added to ml5.js.
keywords: Speech to Text, Transformer Model, Whisper, ml5.js
image: "./images/thumb.jpg"
externalLink: (none)
date: "2026-08-12"
tags:
  - SpeechToText
featured: false
---

ml5.js already supports many kinds of input, such as bodies and images. This fall, I worked on adding a model that takes speech as input. I integrated `whisper`, a transformer model that transcribes speech to text. `Whisper` is an automatic speech recognition model developed by [OpenAI](https://openai.com/index/whisper/).

We use speech-to-text every day, from dictating a message while texting to voice search in our browsers. Now your voice can be an input in your creative sketches too. This implementation offers several `whisper` models to choose from: `whisper-tiny`, `whisper-base`, and `whisper-small`. It also supports multilingual transcription in [99 languages](https://github.com/openai/whisper#available-models-and-languages).

To learn more about the model, see the original [Whisper model docs on Hugging Face](https://huggingface.co/openai/whisper-base).

## Choosing a Model

The `whisper` models differ in size. From smallest to largest, they are `whisper-tiny`, `whisper-base` (the default), and `whisper-small`. Larger models transcribe more accurately, but they also use more energy. In the spirit of building energy literacy and awareness around AI, we encourage you to start small: try the smallest model first and move up only if it doesn't meet your needs.

Each model takes a moment to download the first time you use it in your browser. After that it is cached, so later load times are much faster.

## Transcription

To transcribe a different language, set it when you create the model:

```js
speechToTextModel = await ml5.speechToText("Whisper", {
  language: "French", // English is the default. You can switch to any supported language:
  // https://github.com/openai/whisper#available-models-and-languages
  progress_callback: logProgress, // Called by Transformers.js while model files download
});
```

The `language` option tells the model which language it will hear. If you leave it out, it defaults to English.

Note that Whisper processes audio in [30-second chunks](https://huggingface.co/openai/whisper-base), so longer recordings are handled in segments. 

## Creative Implementation

Now you can use speech in all of your creative sketches. Here are two examples:

- **Mad Lib:** users record their responses to build a silly story. [Mad Lib sketch](https://editor.p5js.org/colemanliyah/sketches/0_E5VOu57)
- **Note to Self:** an intimate sketch where users speak their thoughts out loud to themselves. [Note to Self sketch](https://editor.p5js.org/colemanliyah/sketches/13vScGYHZ)

## Conclusion

Speech-to-text adds a new kind of input to ml5.js: your voice. With support for many languages, you can make sketches to share with friends around the world. It also opens up new ways to build accessible work and new ways for participants to interact with your piece.

Share your sketches made with this model with us. We'd love to see them!