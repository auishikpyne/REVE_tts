# Bangla TTS Corpus Analyzer

Tools that check whether a Bangla recording script is a good base for training a text-to-speech (TTS) voice. I built them in 2022 while working on speech technology at REVE Systems.

## In simple words

A TTS model learns to speak from recorded sentences. If a sound rarely appears in those sentences, the model will probably say it badly. This project reads the script **before** recording and counts the words, letters and sounds in it, so gaps can be found and fixed early.

## How it works

```mermaid
flowchart LR
    A[Bangla script] --> B[Clean text and<br/>count words]
    B --> C[G2P service:<br/>words to phonemes]
    C --> D[Sound analysis]
    B --> E[Letter analysis]
    D --> F[CSV reports]
    E --> F
```

**G2P** (grapheme-to-phoneme) turns written words into the sounds used to say them. For example, আমার becomes `a.mar`.

## What it measures

| Analysis | Question it answers | Script | Report in `output/` |
|---|---|---|---|
| Word frequency | Which words appear, and how often? | `word_dist.py` | `word_freq.csv` |
| Phonemes | Is every sound covered? | `phone_dist.py` | `phone_dist.csv` |
| Syllable patterns | Which consonant-vowel shapes appear? | `cv_phoneme_analyzer.py` | `cv_dist.csv` |
| Onset and coda | Which sounds start and end syllables? | `coda_onset.py` | `onset_dist.csv`, `coda_dist.csv` |
| Diphthongs | Which vowel pairs appear? | `dipthong_finder.py` | `dipthong_dist.csv` |
| Letters | How often does each letter appear? | `grapheme_dist.py` | `mono_graph.csv` |
| Letter pairs and triples | Which combinations appear? | `bi_graph.py`, `tri_gram_grapheme.py` | `bi_gram_dist.csv`, `char_tri_gram.csv` |
| Consonant clusters | Which joined consonants (যুক্তবর্ণ) appear? | `contextual_cluster_finder.py` | `cluster_dist.csv` |
| Nasal and visarga signs | Are ঁ and ঃ covered? | `chandra_bindu_analysis.py` | `chandrabindu.csv`, `bisorgo.csv` |
| Prefixes | Which common prefixes appear? | `inflection_finder.py` | `prefix_dist.csv` |

## Sample results

From the included script, `script_text_v2.txt`:

- **4,156** unique words
- Most common syllable pattern: **consonant + vowel** (15,016 occurrences)
- Most common syllable-ending sound: **r** (2,260 occurrences)

## Running it

```bash
git clone https://github.com/auishikpyne/tts-analyzer.git
cd tts-analyzer/analyzer
pip install pandas numpy nltk requests tqdm openpyxl
python3 generator.py
```

`generator.py` runs every step in order. The text normalization and G2P steps call services that are not included here, so a full run needs your own replacements for them. The finished reports are already in `analyzer/output/`.

## Tools

Python · pandas · NumPy · NLTK · regular expressions · IPA phonemes

## Author

**Auishik Pyne** · [Portfolio](https://auishikpyne.github.io) · [LinkedIn](https://www.linkedin.com/in/auishikpyne/)
