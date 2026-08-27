# Tesseract OCR for Kabyle / Amazigh (Latin script)

This repository contains the `kab.traineddata` language model for Tesseract OCR (v4.0.0 and v5+), dedicated to the **Kabyle language (Taqbaylit)** and standard **Amazigh** written in the Latin alphabet.

This model is a community contribution developed as part of the **Dawaliw-ⵣ-OCR** project.

## 🌟 Model Overview

- **Language Code:** `kab` (ISO 639-3)
- **Engine:** LSTM only
- **Base model:** Fine-tuned from `fra` (French)
- **Supported script:** Latin (with extended Amazigh characters)
- **Current Version:** v6.0 (August 2026)

## 🔤 Supported Characters

The model recognizes the 33 standard Amazigh letters, including the specific diacritics used in Kabyle linguistics, as well as their uppercase equivalents:

* **Base Latin:** a, b, c, d, e, f, g, h, i, k, l, m, n, q, r, s, t, u, w, x, y, z
* **Extended Amazigh (Special Characters):** 
  * `ɣ` (Gamma)
  * `ḥ` (h with dot below)
  * `ɛ` (Open E)
  * `ḍ`, `ẓ`, `ṭ`, `ṣ`, `ṛ` (Emphatic consonants with dot below)
  * `č`, `ǧ` (Caron)
  * `ţ` (t with cedilla - specific to Kabyle)
  * `ʷ`, `ᵒ` (Modifier letters for labiovelarization)

*(Note: The model correctly normalizes the Greek epsilon `ε` to the Latin open E `ɛ` to respect strict Unicode standards for Amazigh data).*

## 📊 Performance (v6)

The model was trained on both synthetic data (78k unique Kabyle words) and fine-tuned on real historical scans (e.g., *Dictionnaire Kabyle-Français J.M. Dallet*).

- **BCER (Character Error Rate):** 1.50%
- **BWER (Word Error Rate):** 3.42%
- On recent, clean, single-column documents, accuracy on special Amazigh characters reaches **95% - 100%**.

## 📥 Installation

1. Download the [`kab.traineddata`](kab.traineddata) file.
2. Place it in your Tesseract `tessdata` directory.
   - **Linux:** `/usr/share/tesseract-ocr/4.00/tessdata/` or `/usr/share/tesseract-ocr/5/tessdata/`
   - **Windows:** `C:\Program Files\Tesseract-OCR\tessdata\`
   - **macOS (Homebrew):** `/opt/homebrew/share/tessdata/` or `/usr/local/share/tessdata/`
3. Run Tesseract with the `-l kab` flag:
   ```bash
   tesseract input_image.png output_text -l kab
   ```

## 🧠 Using the Dawaliw Hybrid Mode

If your documents contain a mix of French and Kabyle, standard Tesseract might occasionally confuse Latin base characters. We have developed an open-source application, **Dawaliw-ⵣ-OCR**, which features a "Hybrid OCR" engine. It intelligently merges the outputs of `fra` and `kab` models to preserve special characters perfectly while maintaining flawless French orthography. 

🔗 You can find the application and training scripts here: [github.com/hamohand/tmz_ocr](https://github.com/hamohand/tmz_ocr)

## 📄 License

This model is released under the **Apache License 2.0**. You are free to use, modify, and distribute it in both commercial and non-commercial applications.
