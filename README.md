<div align="center">

# WalawAya Datasets

### Data for *WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors*

[![Paper](https://img.shields.io/badge/Paper-arXiv-B31B1B?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.29162)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![🤗 Base dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-walaw--aya--base--dataset-FFD21E)](https://huggingface.co/datasets/eyadnnasr/walaw-aya-base-dataset)
[![🤗 Tajweed dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-walaw--aya--tajweed--dataset-FFD21E)](https://huggingface.co/datasets/eyadnnasr/walaw-aya-tajweed-dataset)
[![Language: Arabic](https://img.shields.io/badge/language-Arabic-green.svg)](#)
[![Task: ASR](https://img.shields.io/badge/task-ASR%20%7C%20Tajweed%20detection-blue.svg)](#)

</div>

---

## Table of contents

1. [Overview](#overview)
2. [Awards & Recognition](#-awards--recognition)
3. [What is in this repository](#what-is-in-this-repository)
4. [Training & validation audio datasets (Hugging Face)](#1-training--validation-audio-datasets-hugging-face)
5. [Tajweed annotation files (`.xlsx`)](#2-tajweed-annotation-files-xlsx)
6. [User study](#3-user-study)
7. [Quick start](#quick-start)
8. [Relation to the paper](#relation-to-the-paper)
9. [Responsible use](#responsible-use)
10. [License](#license)
11. [Citation & acknowledgements](#citation--acknowledgements)

---

## Overview

**WalawAya** is a free, offline Android app that listens to a Quran recitation and reports recitation and **Tajweed** errors in near real time, entirely on-device. It is powered by two Whisper-tiny models:

- a **base model** that transcribes fully-diacritized Quranic (Imlaei) text, and
- a **Tajweed model** that additionally emits **Tajweed rule tokens** (e.g. `مد_طبيعي`, `قلقلة`) inside the transcription, aligned to the position where the rule applies.

This repository hosts the **data resources** behind the paper:

| Resource | What it is | Where |
|---|---|---|
| **Base dataset** | 477.68 h of verse-level recitation audio + normalized Imlaei text (full Quran) | [🤗 Hugging Face](https://huggingface.co/datasets/eyadnnasr/walaw-aya-base-dataset) |
| **Tajweed dataset** | 24.40 h of verse-level recitation audio + Tajweed-annotated Imlaei text | [🤗 Hugging Face](https://huggingface.co/datasets/eyadnnasr/walaw-aya-tajweed-dataset) |
| **Uthmani → Imlaei Tajweed annotations** | Our manually produced Tajweed labels, in *raw* and *clean* form | `.xlsx` files in this repo |
| **User-study verse pool** | The full test design (correct/incorrect text per test case) | `user-study-verse-pool.xlsx` |
| **User-study recordings** | Anonymized recordings from everyday Muslims reciting correct and incorrect versions | `user-study-recordings/` |

> No publicly available dataset previously provided paired *correct / incorrect* Quranic recitations from everyday readers, nor an Uthmani-to-Imlaei Tajweed alignment. These are the gaps this release is meant to fill.

---

## 🏆 Awards & Recognition

- 🥇 **1st Place Winner** in Computer Science at the American University of Sharjah College of Engineering Senior Design Projects Competition.

---

## What is in this repository

```text
.
├── LICENSE                                              # CC BY 4.0
├── README.md
├── uthmani-tajweed-to-imlaei-tajweed-raw.xlsx           # 6,236 verses · raw labeling
├── uthmani-tajweed-to-imlaei-tajweed-clean.xlsx         # 585 verses · cleaned labels used for training
├── user-study-verse-pool.xlsx                           # 51 test cases and their verses (the user study design)
└── user-study-recordings/
    ├── user_01/
    │   ├── Letters__Error_1__L1_1__correct.wav
    │   ├── Letters__Error_1__L1_1__incorrect.wav   (example names, see naming scheme below)
    │   └── ...
    ├── user_02/
    ├── ...
    └── user_16/
```

---

## 1. Training & validation audio datasets (Hugging Face)

The audio used to train and validate both models is hosted on Hugging Face. Click through for the dataset cards, schema, and loading code:

<table>
<tr>
<td align="center" width="50%">

### 🤗 Base dataset
[**eyadnnasr/walaw-aya-base-dataset**](https://huggingface.co/datasets/eyadnnasr/walaw-aya-base-dataset)

Full Quran, fully-diacritized Imlaei text

</td>
<td align="center" width="50%">

### 🤗 Tajweed dataset
[**eyadnnasr/walaw-aya-tajweed-dataset**](https://huggingface.co/datasets/eyadnnasr/walaw-aya-tajweed-dataset)

Imlaei Tajweed-annotated verses · text contains Tajweed tags

</td>
</tr>
</table>

| | Base dataset | Tajweed dataset |
|---|---|---|
| Train samples / hours | 108,979 / 382.51 h | 11,664 / 19.11 h |
| Validation samples / hours | 26,285 / 95.17 h | 2,912 / 5.29 h |
| **Total** | **135,264 / 477.68 h** | **14,576 / 24.40 h** |
| Text target | Normalized Imlaei (diacritized, no dagger alif) | Normalized Imlaei **+ Tajweed tags** |
| Used to train | WalawAya Base model | WalawAya Tajweed model |

**How they were built (short version)**

- **Audio source:** verse-level recitations from the [Quran-MD](https://arxiv.org/abs/2601.17880) dataset, restricted to **25 professional reciters** in the *Hafs An Asim* style. Reciters using other styles (e.g. Warsh) and teaching-format recordings (child repeating after a teacher) were removed.
- **Filtering:** corrupted files skipped; clips **longer than 30 s removed** (Whisper's input limit), which disproportionately drops long verses.
- **Split:** **by reciter** (80% train / 20% validation), so validation always uses voices unseen in training.
- **Text:** a normalization pipeline (dagger-alif removal + validation against a plain-Imlaei reference) produces fully-diacritized Imlaei compatible with the Whisper tokenizer; for the Tajweed set, Tajweed tags are inserted at the positions where each rule applies (see the next section).

---

## 2. Tajweed annotation files (`.xlsx`)

Quranic text is normally printed in the **Uthmani** script, which contains glyphs that the Whisper tokenizer does not support. ASR systems therefore use the **Imlaei** script (standard Arabic orthography). Tajweed annotations exist for Uthmani text, but **no public Uthmani→Imlaei Tajweed alignment existed**, so we converted the annotations by hand and checked the positions of every tag relative to the normalized Imlaei text for the last volume of the Quran (Juz 30), along with selected verses from other volumes required for our user study.

Two versions are provided: **raw** (what the team labeled) and **clean** (what the Tajweed model was trained on).

### 2.1 Columns (identical in both files)

| Column | Type | Description |
|---|---|---|
| `chapter_num` | int | Surah number (1–114) |
| `verse_num` | int | Verse (Aya) number within the surah |
| `uthmani_transcription` | str | Verse in Uthmani script, no Tajweed markup |
| `uthmani_tajweed_transcription` | str | Verse in Uthmani script **with** Tajweed markup (source annotations) |
| `imlaei_transcription` | str | Verse in Imlaei script, no Tajweed markup |
| `imlaei_tajweed_transcription` | str | Verse in Imlaei script **with** Tajweed tags, *the main label we produced* |

### 2.2 Tag syntax

Tags are wrapped in the angle-brackets `⟪ ... ⟫` (U+27EA / U+27EB).

**Raw markup** uses an *opening tag … enclosed characters … closing tag* pattern:

```text
⟪مد طبيعي⟫⁧ا⁩⟪التجويد⟫      ←  tag "مد طبيعي" applied to the letter "ا", closed by ⟪التجويد⟫
```

**Clean markup** keeps only a single **self-contained tag placed immediately before the character(s) it applies to**, with underscores instead of spaces (so each tag is one token):

```text
⟪مد_طبيعي⟫ا
```

**Note:** Please refer to the `.xlsx` files for the correct formatting and appearance of the annotations, as GitHub Markdown may incorrectly render Arabic text mixed with LTR tags, causing letters and tags to appear misplaced.

### 2.3 Raw vs. clean

<table>
<tr><th></th><th>Raw</th><th>Clean</th></tr>
<tr>
<td><b>File</b></td>
<td><code>uthmani-tajweed-to-imlaei-tajweed-raw.xlsx</code></td>
<td><code>uthmani-tajweed-to-imlaei-tajweed-clean.xlsx</code></td>
</tr>
<tr>
<td><b>Rows</b></td>
<td>6,236 (entire Quran)</td>
<td>585 verses</td>
</tr>
<tr>
<td><b>Uthmani Tajweed column</b></td>
<td>filled for all 6,236 verses</td>
<td>kept as in raw (for reference only; not cleaned)</td>
</tr>
<tr>
<td><b>Imlaei Tajweed column</b></td>
<td>filled for <b>571</b> verses (Al-Fatiha + Juz 30); empty for the rest</td>
<td>filled for all 585 verses (Al-Fatiha + Juz 30 + selected user study verses from other volumes)</td>
</tr>
<tr>
<td><b>Closing tags <code>⟪التجويد⟫</code></b></td>
<td>present</td>
<td><b>removed</b></td>
</tr>
<tr>
<td><b>Non-Tajweed-model tags</b><br>(<code>⟪همزة الوصل⟫</code>, <code>⟪لام شمسية⟫</code>, <code>⟪سكون⟫</code>, <code>⟪غنة⟫</code>)</td>
<td>present</td>
<td><b>filtered out</b></td>
</tr>
<tr>
<td><b>Tag spelling</b></td>
<td>spaces, e.g. <code>⟪مد طبيعي⟫</code></td>
<td>underscores, e.g. <code>⟪مد_طبيعي⟫</code></td>
</tr>
<tr>
<td><b>Empty-span tags</b></td>
<td>kept</td>
<td><b>removed</b> (see below)</td>
</tr>
<tr>
<td><b>Use it for</b></td>
<td>auditing, re-deriving other schemes, research on the labeling</td>
<td><b>training / evaluating Tajweed-aware ASR</b></td>
</tr>
</table>

**What the cleaning step did**

1. **Removed closing tags** `⟪التجويد⟫`, since the model only needs to know *where* a rule applies.
2. **Filtered tags that are not part of the supported rule set** — e.g. `⟪لام شمسية⟫` (sun-letter lam), `⟪همزة الوصل⟫` (hamzat al-wasl), `⟪سكون⟫` (sukoon), and the standalone `⟪غنة⟫` (ghunnah) mark.
3. **Dropped empty-span tags (edge case).** When going from Uthmani to Imlaei some characters (e.g. dagger alif / small letters) disappear, so a tag can end up directly followed by its closing tag with **no character enclosed between them**. There is nothing left in the Imlaei text for such a tag to point at, so it was removed. Keeping it might teach the model to emit rule tokens at positions with no corresponding sound/letter and break the consistency of the pattern *tag → letter*.

**Worked example — Al-Fatiha, verse 1** (`1:1`)

```text
Imlaei text
بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ

RAW   imlaei_tajweed_transcription
بِسْمِ ⟪همزة الوصل⟫ا⟪التجويد⟫⟪لام شمسية⟫ل⟪التجويد⟫لَّهِ ⟪همزة الوصل⟫ا⟪التجويد⟫⟪لام شمسية⟫ل⟪التجويد⟫رَّحْمَ⟪مد طبيعي⟫ا⟪التجويد⟫نِ ⟪همزة الوصل⟫ا⟪التجويد⟫⟪لام شمسية⟫ل⟪التجويد⟫رَّحِ⟪مد جائز⟫ي⟪التجويد⟫مِ

CLEAN imlaei_tajweed_transcription
بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِ⟪مد_جائز⟫يمِ
```

> The clean file is a *consistent subset of the raw labels* for the rules the Tajweed model can predict, plus **14 additional verses outside Juz 30** that are needed by the user study (see §2.5).

### 2.4 Supported Tajweed tags (clean file)

13 tags are used. "Verses" is not counted here; the counts below are **occurrences in the clean file**'s `imlaei_tajweed_transcription` column.

| Tag in text | Rule (paper name) | Short description | Count |
|---|---|---|---:|
| `⟪مد_طبيعي⟫` | Mad Tabeei | Natural elongation (2 counts) | 247 |
| `⟪قلقلة⟫` | Qalqala | Echoing bounce on stop consonants | 200 |
| `⟪مد_جائز⟫` | Mad Jaiz | Permissible elongation (2, 4 or 6 counts) | 175 |
| `⟪إخفاء⟫` | Ikhfa | Partial nasal concealment | 140 |
| `⟪مد_واجب⟫` | Mad Wajib | Elongation due to a hamzah (4–5 counts) | 132 |
| `⟪إدغام_بغنة⟫` | Idgham Ghunnah | Merging with nasalization | 93 |
| `⟪إدغام_بغير_غنة⟫` | Idgham NoGhunnah | Full merging without nasalization | 34 |
| `⟪إقلاب⟫` | Iqlab | Noon sakinah/tanween becomes meem, with ghunnah | 12 |
| `⟪إخفاء_شفوي⟫` | Ikhfa Shafawi | Meem sakinah hidden with the letter baa (ب), with ghunnah | 9 |
| `⟪إدغام_شفوي⟫` | Idgham Shafawi | Meem sakinah merged into voweled meem | 8 |
| `⟪مد_لازم⟫` | Mad Lazem | Obligatory elongation (6 counts) due to sukoon | 5 |
| `⟪إدغام_متقاربين⟫` | Idgham Mutqaribain | Merging of letters close in articulation point and characteristics | 3 |
| `⟪إدغام_متجانسين⟫` | Idgham Mutjanisain | Merging of letters with same articulation point, different characteristics | 3 |
| | | **Total** | **1,061** |

The distribution is strongly skewed (Mad Tabeei vs. the rarest tags ≈ **82×**), and several tags (`Idgham Mutqaribain`, `Idgham Mutjanisain`) are among the rarest in the whole Quran. Verses in Juz 30 are short: in the clean file the average is ≈1.8 tags per verse (max 11), and 102 of the 585 verses carry no supported tag.

**Mad equivalence classes.** Some Mad rules allow several valid durations, so the paper's *Flexible* Tajweed F1 (FTFS) treats the following predictions as acceptable for a given reference tag:

| Reference tag | Also accepted |
|---|---|
| `مد_جائز` (Jaiz) | `مد_جائز`, `مد_طبيعي`, `مد_لازم`, `مد_واجب` |
| `مد_طبيعي` (Tabeei) | `مد_طبيعي`, `مد_جائز`, `مد_واجب` |
| `مد_لازم` (Lazem) | `مد_لازم`, `مد_جائز` |
| `مد_واجب` (Wajib) | `مد_واجب`, `مد_جائز`, `مد_طبيعي` |

### 2.5 Which verses are in the clean file?

The 585 clean verses are:

- **564** verses of **Juz 30** (surahs 78–114), the Tajweed model's training scope;
- **7** verses of **Al-Fatiha** (surah 1);
- **14** verses from other surahs that appear as **user-study test cases** (they are in `user-study-verse-pool.xlsx`): 3:83, 5:80, 5:118, 12:12, 18:20, 23:93, 23:97, 37:8, 37:126, 47:31, 54:15, 74:14, 76:21, 77:20.

All 51 verses of the user-study pool are therefore present in the clean file with Tajweed labels.

### 2.6 Rules *not* covered

Only rules that can be expressed as discrete tokens inserted at a position in the text are annotated. Rules that depend on subtle articulation or performance choices — such as **Tafkhim** (emphasis) and **Waqf** (stopping) — are **not** included.

---

## 3. User study

To evaluate WalawAya under realistic conditions we ran an **IRB-approved user study** with everyday Muslims (not professional reciters). Participants recorded, over an online session with facilitators, **pairs of correct and incorrect recitations** of selected verses. Sessions were remote, so microphones and environments vary naturally. To understand what constitutes an "incorrect" recitation, please refer to the table below and our paper.

> **Public subset.** The paper analyses **21 participants**. Only participants who **consented to public release** of their recordings are included here: **16 participants (`user_01` … `user_16`)**. All 16 public participants are **male**. Recordings are anonymized (participants appear only as `user_XX`). Consequently, numbers computed on this public subset (including any gender analysis) will not match the paper's 21-participant results exactly.

### 3.1 The test design: `user-study-verse-pool.xlsx`

The pool contains **51 candidate test verses** — each defined by a category, a subcategory, and a verse ID — built with the help of an expert Qari. The recording filenames refer directly to this file.

**Columns**

| Column | Description |
|---|---|
| `Category` | `Letters`, `Diacritics` or `Tajweed` |
| `Subcategory` | Letters/Diacritics: number of errors (`Error_1`, `Error_3`, `Error_5`). Tajweed: the specific rule (e.g. `Mad_Tabeei`) |
| `Verse_ID` | Candidate verse ID (e.g. `L1_1`, `D3_2`, `T9_3`); three candidates per subcategory |
| `Correct_Text` | Reference text, diacritized Imlaei (*Hafs An Asim*) |
| `Incorrect_Text` | Text of the intentionally-incorrect version |
| `Correct_Text_Tajweed` | Correct text with Tajweed tags |
| `Incorrect_Text_Tajweed` | Incorrect text with Tajweed tags (the tag removed or replaced) |
| `Chapter_num`, `Verse_num` | Location in the Quran |

**Categories and subcategories**

| Category | Subcategories | Verse IDs | How the "incorrect" version was made |
|---|---|---|---|
| **Letters** | `Error_1`, `Error_3` (1 or 3 wrong letters per verse) | `L1_1`–`L1_3`, `L3_1`–`L3_3` | An authentic **variant from another recitation style** (e.g. Abu Ja'far, Ibn Kathir) — a valid variant, but considered "*incorrect*" with respect to *Hafs An Asim* |
| **Diacritics** | `Error_1`, `Error_3`, `Error_5` (1, 3 or 5 wrong diacritics) | `D1_1`–`D1_3`, `D3_1`–`D3_3`, `D5_1`–`D5_3` | Same: variant from another recitation style |
| **Tajweed** | 12 rules (below) | `T1_1`–`T12_3` | The corresponding **Tajweed rule is removed or replaced** (i.e. the reader should *not* apply it) |

| Verse-ID prefix | Tajweed subcategory | Verse-ID prefix | Tajweed subcategory |
|---|---|---|---|
| `T1` | `Mad_Tabeei` | `T7` | `Qalqala` |
| `T2` | `Mad_Lazem` | `T8` | `Idgham_Ghunnah` |
| `T3` | `Mad_Wajib` | `T9` | `Idgham_NoGhunnah` |
| `T4` | `Iqlab` | `T10` | `Idgham_Shafawi` |
| `T5` | `Ikhfa_Shafawi` | `T11` | `Idgham_Mutjanisain` |
| `T6` | `Ikhfa` | `T12` | `Idgham_Mutqaribain` |

Row count: 6 Letters + 9 Diacritics + 36 Tajweed = **51 verses**.

> For `Tajweed` rows the *plain* text of the correct and incorrect versions is identical (the difference is a tag, not a letter), so use the `*_Tajweed` columns to see the manipulation. Example (`T9_2`, surah 78 verse 36): the correct text contains `مِ⟪إدغام_بغير_غنة⟫نْ`, the incorrect text has that tag removed — the participant is asked to recite *without* the merge.

**Per-participant allocation.** Each subcategory has three candidate verses; verses are distributed across participants for balanced coverage. Every participant gets **one verse per subcategory = 17 test cases** (2 Letters + 3 Diacritics + 12 Tajweed), each recorded **correct and incorrect → 34 recordings per participant**.

### 3.2 Recordings: `user-study-recordings/`

```text
user-study-recordings/
├── user_01/
│   ├── <Category>__<Subcategory>__<Verse_ID>__<correct|incorrect>.wav
│   └── ...
├── user_02/
└── ... user_16/
```

**File-naming scheme**

```text
{Category}__{Subcategory}__{Verse_ID}__{mistake_type}.wav
   │            │             │            │
   │            │             │            └─ correct | incorrect
   │            │             └─ Verse_ID column in user-study-verse-pool.xlsx
   │            └─ Subcategory column
   └─ Category column
```

Fields are separated by a **double underscore (`__`)**; single underscores are part of a field's value (`Mad_Tabeei`, `Error_1`).

| Filename | Category | Subcategory | Verse_ID | Type | Meaning |
|---|---|---|---|---|---|
| `Diacritics__Error_1__D1_2__incorrect.wav` | Diacritics | Error_1 | D1_2 | incorrect | verse 89:25, one-diacritic error |
| `Letters__Error_3__L3_1__correct.wav` | Letters | Error_3 | L3_1 | correct | verse 3:83, correct reading |
| `Tajweed__Qalqala__T7_2__incorrect.wav` | Tajweed | Qalqala | T7_2 | incorrect | verse 81:23, Qalqala not applied |

To get the **reference text** of a recording, look up the row with matching `(Category, Subcategory, Verse_ID)` in the pool and take `Correct_Text`(`_Tajweed`) for `correct` files or `Incorrect_Text`(`_Tajweed`) for `incorrect` files. Note that not every participant read every candidate verse: **each user has a single verse per subcategory** (so a given `Verse_ID` appears for only some users).

**Important label caveat.** An `incorrect` recording is incorrect *relative to Hafs An Asim*. For Letters/Diacritics it is an authentic reading from another style, **not** a mispronunciation or misreading of the Quran.

### 3.3 Statistics at a glance

| | |
|---|---|
| Participants in paper / released | 21 / **16** |
| Released participants' gender | all male |
| Test cases per participant | 17 (2 Letters, 3 Diacritics, 12 Tajweed) |
| Recordings per participant | up to 34 (17 correct + 17 incorrect) |
| Session environment | online, 40–60 min, with a same-gender facilitator |
| Candidate verses in the pool | 51 (3 per subcategory) |

---

## Quick start

```bash
pip install pandas openpyxl datasets soundfile
```

### Load the Tajweed annotation files

```python
import re
import pandas as pd

clean = pd.read_excel("uthmani-tajweed-to-imlaei-tajweed-clean.xlsx")
raw   = pd.read_excel("uthmani-tajweed-to-imlaei-tajweed-raw.xlsx")

print(clean.shape, raw.shape)            # (585, 6) (6236, 6)

TAG = re.compile(r"⟪([^⟫]+)⟫")

def tags(text):                           # list of tag names, in order
    return TAG.findall(text)

def strip_tags(text):                     # plain Imlaei text
    return TAG.sub("", text)

row = clean.iloc[0]
print(row.imlaei_tajweed_transcription)           # بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِ⟪مد_جائز⟫يمِ
print(tags(row.imlaei_tajweed_transcription))     # ['مد_جائز']
```

### Pair user-study recordings with their reference text

```python
from pathlib import Path
import pandas as pd

pool = pd.read_excel("user-study-verse-pool.xlsx")

rows = []
for wav in Path("user-study-recordings").glob("user_*/*.wav"):
    category, subcategory, verse_id, label = wav.stem.split("__")
    rows.append(dict(user=wav.parent.name, path=str(wav), Category=category,
                     Subcategory=subcategory, Verse_ID=verse_id, label=label))

recs = pd.DataFrame(rows).merge(pool, on=["Category", "Subcategory", "Verse_ID"], how="left")

# pick the right reference for each recording
recs["reference"]         = recs.apply(lambda r: r.Correct_Text if r.label == "correct" else r.Incorrect_Text, axis=1)
recs["reference_tajweed"] = recs.apply(lambda r: r.Correct_Text_Tajweed if r.label == "correct" else r.Incorrect_Text_Tajweed, axis=1)

print(recs.groupby(["Category", "label"]).size())
```

### Load the training/validation audio

```python
from datasets import load_dataset

base    = load_dataset("eyadnnasr/walaw-aya-base-dataset")      # splits: train / valid
tajweed = load_dataset("eyadnnasr/walaw-aya-tajweed-dataset")   # splits: train / valid
```

See each Hugging Face dataset card for the full schema and a Whisper fine-tuning preprocessing example.

---

## Relation to the paper

📄 **Paper:** [WalawAya on arXiv](https://arxiv.org/abs/2612.29162)
| Paper element | Where it lives |
|---|---|
| Base dataset (Table III) | [Hugging Face base dataset](https://huggingface.co/datasets/eyadnnasr/walaw-aya-base-dataset) |
| Tajweed dataset (Table III) | [Hugging Face Tajweed dataset](https://huggingface.co/datasets/eyadnnasr/walaw-aya-tajweed-dataset) |
| Manually constructed Imlaei Tajweed dataset (contribution 2), tag distribution (Fig. 6) | `uthmani-tajweed-to-imlaei-tajweed-clean.xlsx` |
| Test case categorization (Fig. 3, Table VI) | `user-study-verse-pool.xlsx` |
| User-study dataset (contribution 3) | `user-study-recordings/` (public, consenting subset) |
| Mad equivalence classes (Table VII), ETFS / FTFS metrics | §2.4 above, and the paper |

---

## Responsible use

- The Quran is a sacred text. Please handle the text and audio with the respect it deserves, and **do not alter the text** when redistributing.
- The system and data are meant to **complement, not replace**, a qualified teacher (Qari). Automatic feedback can be wrong, especially for rare Tajweed rules.
- User-study recordings were shared with **explicit participant consent** and anonymized. **Do not attempt to identify participants**, and do not use the recordings for speaker identification or voice cloning.
- Models trained on these sets only saw correct recitations by professional reciters (male voices); expect lower accuracy on other voices and recording conditions (see the paper's discussion).

---

## License

The data created by this project is released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)**. Underlying training and validation audio originates from the Quran-MD dataset; please also respect the terms of the original source.

---

## Citation & acknowledgements

If you use these resources, please cite the paper:

```bibtex
@article{nasr2026walawaya,
      title={WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors}, 
      author={Eyad Nasr and Muhammad Zaid Dar and Furqan Sajjad and Reham Mohamed Aburas},
      year={2026},
      eprint={2612.29162},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2612.29162}, 
}
```

Also consider citing the training and validation audio source:

```bibtex
@misc{salman2026quranmdfinegrainedmultilingualmultimodal,
      title={Quran-MD: A Fine-Grained Multilingual Multimodal Dataset of the Quran}, 
      author={Muhammad Umar Salman and Mohammad Areeb Qazi and Mohammed Talha Alam},
      year={2026},
      eprint={2601.17880},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2601.17880}, 
}
```

**Acknowledgements.** Supported by the Undergraduate Research Fund at the American University of Sharjah. We thank the expert Qari and Hafith who helped design and facilitate the study, and every participant who participated in the user study. The base model is fine-tuned from [`tarteel-ai/whisper-tiny-ar-quran`](https://huggingface.co/tarteel-ai/whisper-tiny-ar-quran).

<div align="center">

**Contact:** b00095634@alumni.aus.edu

</div>
