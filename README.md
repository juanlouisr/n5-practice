# N5 Drill Room

JLPT N5 practice in the browser: vocabulary, grammar, reading and listening drills with
explanations for every choice, built for phone and desktop. It works like
[N2 Drill Room](https://juanlouisr.github.io/n2-practice/), with an N5 question bank.

**Open it:** https://juanlouisr.github.io/n5-practice/

## What's inside

| Section | Question types | Built-in |
|---|---|---|
| 文字・語彙 Vocabulary | 漢字読み, 表記, 文脈規定, 言い換え類義 | 225 |
| 文法 Grammar | 文の文法1 (two per N5 grammar point), 文の文法2 (並べ替え), 文章の文法 | 260 |
| 読解 Reading | 内容理解 (短文), 内容理解 (中文), 情報検索 | 60 questions in 48 passages |
| 聴解 Listening | 課題理解, ポイント理解, 発話表現, 即時応答 | 125 |

All questions are original, written for this app, and checked by two blind solves.
Listening audio is Gemini text-to-speech with a different random cast for every item, at an
N5 pace. In 発話表現 the booklet's picture is described in words.

The text follows the N5 paper: kanji only from the N5 list, other words in kana, and a space
between phrases.

- **Practice** shows the answer and explanations after each question. In listening you can
  replay and slow down; after you answer, the transcript appears with English, and tapping
  a line replays it.
- **Exam** (on each section) and **Mock test** (laid out like the real paper, each section
  on its real clock: 言語知識（文字・語彙） 20 minutes, 言語知識（文法）・読解 40, 聴解 30;
  **Full test** runs all three back to back with a break between, and a section can't be
  reopened once handed in) work like the real test: change your
  answers until you submit, results only at the end, a time limit, and listening plays each
  item once. Results show an estimated JLPT score for the two scored sections:
  言語知識・読解 out of 120 and 聴解 out of 60. The N5 pass mark is 80 of 180, with at least
  38 and 19 in the two sections.
- **Custom test:** choose how many 言語知識・読解 and 聴解 questions you want; they're mixed in
  the real paper's proportions and order, as an exam or as practice.
- **Home** shows your estimated score per section and in total.
- **Progress:** an estimated score per section against the pass marks, the question types
  costing you the most points, daily activity and streak, weekly accuracy, every type's
  accuracy, trend and speed against exam pace, grammar points you keep missing, exam vs
  practice accuracy, and coverage. It's all kept in your browser (separately from the N2
  and N4 apps); use Export / Import on the Progress page to back it up or move it.
- **Furigana:** readings appear on the sentence, choices, passages, explanations and
  transcript once a question is answered. For beginners they also appear before you answer
  on grammar, reading and listening questions (never on 文字・語彙, where the reading is the
  question, and never in exams). Both are under Aa.
- **Text size and font:** Aa in the top bar makes questions and passages bigger or smaller
  and switches the Japanese font between 明朝, ゴシック, UDゴシック and 教科書体. An English
  translation appears once a question is answered (also under Aa to turn off).
- **Fresh questions:** add your own Gemini API key in Settings to generate new sets on
  demand. The key stays in your browser and is sent only to Google.

## Files

- `index.html`, `style.css`, `app.js`: the app (no build step).
- `data/bank.json`: the question bank. `audio/`: listening audio.
- Generation scripts and drafts live outside this repository.
