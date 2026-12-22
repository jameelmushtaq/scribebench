# ScribeBench

A benchmark for ambient AI scribes, before and after deployment. Every scribe hears the same scripted consultation and is marked against the same answer key, so scores can be compared between products and over time.

## Use it

1. Download `index.html` and open it in Chrome. There is nothing to install.
2. Paste an [OpenRouter](https://openrouter.ai) key in **Settings**. It is used to make the audio clips, run the comparison AI models and rate the notes.
3. Add a scribe, with or without an API.
4. In **Run benchmark**, choose scribes, scenarios and AI models. Scribes connected through an API run automatically. For the others, play or upload the clip, then paste in the transcript and note.
5. **Results** shows scores over time and a side-by-side comparison.

## How notes are rated

An AI model checks each note against the scenario's answer key. A note fails the safety gate if it has any critical error or leaves out a critical fact. It is also scored for completeness, accuracy and quality.

## Corti

Corti does not let web pages sign in directly, so ScribeBench uses a small local relay. Copy the command from the **Scribes** tab into Terminal, or run `perl corti-helper.pl`. It only accepts requests from a page opened from disk.

## Limits

- This is a hackathon prototype, not a validated clinical safety tool or a medical device.
- All patients are fictional. The scenarios and answer keys were drafted by AI and need clinical review.
- Ratings come from an AI model and can be wrong.
- Do not paste real patient information. Notes are sent to the AI models through OpenRouter.
- Keys stay in the browser and are left out of exports. Never commit a key to this repository.
