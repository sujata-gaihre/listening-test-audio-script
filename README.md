# Cambridge (example book: Cambridge 17 Listening Test 2) - Audio Generator for Dictation Practice

This repository contains a Python script to generate audio files for **Cambridge 17 Listening Test 2** or any custom list of words.  
The script uses Google Text-to-Speech (gTTS) and pydub libraries to produce clear, slow pronunciation of each word with a pause in between, making it ideal for IELTS listening and dictation practice.

## Features

- Option to **use a default word list** (Cambridge 17 Test 2) or **enter your own** words.
- Automatically adds a **3-second pause** between words for writing time.
- Allows you to **generate multiple audio files in one run**.
- Lets you **name each output file**.
- Easy to modify for other word lists or pause durations.

## Requirements

- Python 3.x
- [gTTS](https://pypi.org/project/gTTS/) (Google Text-to-Speech)
- [pydub](https://github.com/jiaaro/pydub)
- [ffmpeg](https://ffmpeg.org/) (required by pydub for audio processing)

## Installation

Install the required Python packages using pip:

```bash
pip install gTTS pydub
