## Course & Group Details
- **Section:** BSARIN-1ST-1M (BS AI, 3rd Semester)
- **Instructor:** Sir Muzammil Ur Rehman
- **University:** The Islamia University of Bahawalpur

## Group Members
1. **Hassan Raza Abbasi** — `F25BARIN1M01353`
2. **Muhammad Aqib** — `F25BARIN1M01049`
3. **Abdul Rehman** — `F25BARIN1M01005`
4. **Muhammad Asad Shahid** — `F25BARIN1M01015`
5. **Muhammad Raouf** — `F25BARIN1M01009`
6. **Wasif Tahir** — `F25BARIN1M01025`

# Fall 2026 Semester Project — Text-to-Summarized English Speech

An AI-based Python project that takes document files (**PDF**, **DOCX**, or **TXT**), extracts the text, generates a concise summary, and converts the summarized text into spoken English audio (**MP3**).

## Open in Google Colab
You can view and run the notebook directly here:
[Open Colab Notebook](https://colab.research.google.com/drive/1lqV4KRAwdY4y7OpvIjHH5bE5PI2aMPuv)


## Features
- Extracts text from **PDF** (`PyPDF2`), **DOCX** (`python-docx`), and **TXT** files.
- Summarizes extracted content using Python / Transformer-based NLP workflow (`transformers`, `torch`, `roberta-base`).
- Converts the summary into downloadable English speech (`gTTS`).
- Supports audio/speech transcription expansion via `openai-whisper`.

## Libraries Used
- `PyPDF2` — PDF text extraction
- `python-docx` — Word document text extraction
- `transformers` & `torch` — NLP / model pipeline
- `gTTS` — Text-to-Speech (MP3 generation)
- `openai-whisper` — Future/optional speech-to-text support

## How to Run (Google Colab)
1. Open the notebook link above in Google Colab.
2. Run the installation cells to install required libraries.
3. Upload your `.pdf`, `.docx`, or `.txt` file when prompted.
4. Download the generated `.mp3` audio summary.

## Author
**Hassan Raza Abbasi** - **F25BARIN1M01353** — BS Artificial Intelligence 3rd 1M, The Islamia University of Bahawalpur
