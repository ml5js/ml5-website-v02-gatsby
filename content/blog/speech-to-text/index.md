---
templateKey: blog-post
title: "Whisper: Speech to Text Transformer Model in ml5.js"
author: Liyah Coleman
description: Deep dive into speech to text transformer model added to ml5.js.
keywords: Speech to Text, Transformer Model, Whisper, ml5.js
image: "./images/thumb.jpg"
externalLink: (none)
date: "2026-12-08"
tags:
  - SpeechToText
featured: false
---

ml5.js already supports many kinds of input, such as bodies and images. This fall, I worked on adding a model that takes speech as input. I integrated `whisper`, a transformer model that transcribes speech to text. `Whisper` is an automatic speech recognition model developed by [OpenAI](https://openai.com/index/whisper/).

We use speech-to-text every day, from dictating a message while texting to voice search in our browsers. Now your voice can be an input in your creative sketches too. It supports multilingual transcription in [99 languages](https://github.com/openai/whisper#available-models-and-languages).

To learn more about the model, see the original [Whisper model docs on Hugging Face](https://huggingface.co/openai/whisper-base).

## Demo

<video controls muted width="100%">
  <source src="./images/sttdemo.mp4" type="video/mp4" />
</video>

## Choosing a Model

The `Whisper` models differ in size. From smallest to largest, they are `WhisperTiny`, `WhisperBase` (the default), and `WhisperSmall`. Larger models transcribe more accurately, but they also use more energy. In the spirit of building energy literacy and awareness around AI, we encourage you to start small: try the smallest model first and move up only if it doesn't meet your needs.

```js
//Here when declaring the model is where you can specify which Whisper model to use
// WhisperBase is the default 
speechToTextModel = await ml5.speechToText("Whisper"); 
```

Each model takes a moment to download the first time you use it in your browser. After that it is cached, so later load times are much faster.

## Transcription

To transcribe a different language, set it when you create the model:

```js
speechToTextModel = await ml5.speechToText("Whisper", {
  language: "French", // English is the default. You can switch to any supported language:
  progress_callback: logProgress,
});
```

The `language` option tells the model which language it will hear. If you leave it out, it defaults to English.
Note that Whisper processes audio in [30-second chunks](https://huggingface.co/openai/whisper-base), so longer recordings are handled in segments. 

## Creative Implementation

Now you can use speech in all of your creative sketches. Here are three examples:

- **Telephone Game:** players take turns saying a phrase out loud, and each transcription becomes the next player's phrase, see how far the message drifts. [Telephone Game sketch](https://editor.p5js.org/colemanliyah/sketches/mrxGgBCP0)
- **Note to Self:** an intimate sketch where users speak their thoughts out loud to themselves. [Note to Self sketch](https://editor.p5js.org/colemanliyah/sketches/13vScGYHZ)
- **Mad Lib:** users record their responses to build a silly story. [Mad Lib sketch](https://editor.p5js.org/colemanliyah/sketches/0_E5VOu57)

## Under the Hood

I built `ml5.speechToText` on top of [Transformers.js](https://huggingface.co/docs/transformers.js), which runs Hugging Face models right in the browser. No audio ever leaves the user's machine. The ml5 layer maps friendly names (`WhisperTiny`, `WhisperBase`, `WhisperSmall`) to Hugging Face model IDs. Recording goes through the browser's `MediaRecorder` API. `transcribeStart()` opens the mic and collects audio chunks. `transcribeStop()` puts them into a Blob, transcribes it in 30-second windows with a 5-second overlap so words aren't cut off at the edges, then releases the mic so the browser's recording indicator turns off. The API supports both callbacks and promises, to match ml5's existing models.

Performance was the main design challenge. By default the library runs on WebGPU with half-precision (`fp16`) weights, and falls back to WebAssembly with 8-bit quantized (`q8`) weights. While testing, I found that some browsers, like Brave, report WebGPU support but don't actually provide a GPU or `shader-f16`, which makes the model fail. I'm currently working on a check that tests for both and switches to WASM automatically. The models range from 39M parameters (tiny) to 244M (small), so the first download can take a while. To handle that, I passed Transformers.js's `progress_callback` through to the user, so sketches can show a real loading bar instead of a frozen screen.

## Conclusion

Speech-to-text adds a new kind of input to ml5.js: your voice. With support for many languages, you can make sketches to share with friends around the world. It also opens up new ways to build accessible work and new ways for participants to interact with your piece.

This project was developed under the mentorship of [Daniel Shiffman](https://github.com/shiffman), with code reviews from [Nasif Rincón](https://github.com/nasif-co), [Bairui Su](https://github.com/pearmini), and [Gottfried Haider](https://github.com/gohai). You can see the full implementation in [PR #321](https://github.com/ml5js/ml5-next-gen/pull/321) and [documentation](https://docs.ml5js.org/#/reference/speech-to-text).

Share your sketches made with this model with us. We'd love to see them!

---
<span style="color: gray;">[Liyah Coleman](https://www.liyahcoleman.studio/) is a creative technologist avid about open source and system design. She is part of ml5's research team as a graduate student at NYU ITP.</span>