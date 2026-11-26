<p align="center"><img src="logo.svg" alt="Speller logo" width="132" height="132"></p>

# Speller

**Best with:** 2 to 20 spellers · one big screen and a host · 20 minutes

A spelling bee for game night. The crowd sees the word. The speller doesn't.

### [Play Speller → datakyle.github.io/speller](https://datakyle.github.io/speller/)

<p align="center"><img src="docs/word.png" alt="The word supersede on screen with its letters, definition, an example sentence and a spelling trap" width="800"></p>

## Why this exists

It started at a holiday dinner, when a nine-year-old challenged the whole table to a spelling bee and an uncle spelled "definitely" with an a. With total confidence. In front of everyone.

The word list was on a phone, so the host kept squinting, nobody could agree on what "supersede" means, and the kids wanted to play against the grown-ups without getting crushed. So the screen does the reading. The word, the definition and a sentence go up big enough for the back of the room, the speller faces the wall, and the crowd gets to watch them sweat.

## How to play

1. Add your spellers and pick a level for each one. A second grader and a grandparent can play in the same bee.
2. Put the screen where the crowd can see it. The speller stands with their back to it.
3. The host taps **Show the word** and reads it out. Asked for the definition or a sentence? It's right there.
4. The speller spells it out loud. The host taps **Correct** or **Incorrect**.
5. Miss too many and you're out at the end of the round. Last speller standing is the champion. Everyone else was robbed.

It plays like a slide deck: click, or press `→` or `Enter`, to move to the next slide.

**On a keyboard, during a word:** `C` correct · `X` incorrect · `N` new word · `Space` say the word · `D` read the definition · `E` read the sentence

## Levels

Each speller gets words at their own level. Harder words are worth more points.

| Level | Who it's for | Words | Points |
|---|---|---|---|
| Beginner | Grades K–1 | 40 | 1 |
| Easy | Grades 2–3 | 40 | 2 |
| Medium | Grades 4–5 | 40 | 3 |
| Hard | Grades 6–8 | 40 | 4 |
| Expert | Grades 9–12 | 40 | 5 |
| Adult Everyday | Common words that trip people up | 90 | 6 |
| Food & Drink | Menus and kitchens | 30 | 6 |
| Borrowed Words | French, German, Italian and more | 30 | 6 |
| Science & Medicine | Labs and doctor's offices | 30 | 6 |
| Money, Law & Work | The office and the courtroom | 30 | 6 |
| Places & Names | Maps and famous people | 30 | 6 |
| Adult Mix | Every adult category at once | 240 | 6 |

## Features

- **440 words**, each with a definition, an example sentence and a spelling trap for the crowd
- **Kids and adults in one bee.** Everyone plays their own level.
- **Returning spellers get new words.** Speller remembers the words each person has had, so game night #5 still feels fresh.
- Strikes, live standings, a champion slide and a hall of champions
- Optional timer per word, and an option to make words harder every two rounds
- Reads words, definitions and sentences out loud
- Light and dark mode, no accounts, no tracking, one HTML file

<p align="center"><img src="docs/champion.png" alt="The champion slide showing Aunt Rosa with 42 points" width="800"></p>

<details>
<summary><b>Under the hood</b></summary>

### Scoring and rankings

- A miss is a strike. Choose 1, 2 or 3 strikes before a speller is out.
- Spellers are only knocked out at the end of a round. If everyone still in misses in the same round, everyone stays in.
- The game runs until one speller is left, or for a set number of rounds.
- Rankings go by who lasted longest, then points, then words spelled, then fewest strikes.

### Word history

- Every word that gets marked correct or incorrect is saved under the speller's name.
- Names are matched loosely: capitals, spaces, accents and punctuation are ignored, so "Aunt Rosa" and "aunt rosa!" are the same speller.
- New words always come first. Once a speller has had every word at their level, repeats get a "Seen before" tag.
- History and the hall of champions are saved in the browser on the device running the game. The setup slide has a button to clear it.

### Add words

All the words live in `index.html`, in the `WORDS` list, one line per word:

```js
["supersede","verb","To take the place of something older.","The new rules supersede the old ones.","The only common English word ending in -sede."],
```

The fields are: word, part of speech, definition, example sentence, spelling trap.

### Run it locally

Open `index.html` in a browser. That's it.

### Host your own copy

Fork this repo, then go to **Settings → Pages → Source: GitHub Actions**. The included workflow publishes the game on every push to `main`.

</details>

---

<p align="center">
  <a href="https://github.com/datakyle">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="brand/k-dark.svg">
      <img src="brand/k.svg" alt="K" width="29" height="26">
    </picture>
  </a>
</p>

<p align="center">Built by <a href="https://github.com/datakyle">Kyle</a> · <a href="https://kylebautista.com">kylebautista.com</a><br>Little games and tools that get people back to what matters.</p>

<p align="center"><sub>Also made: <a href="https://github.com/datakyle/5-in-3">Name 3 in 5</a> · <a href="https://datakyle.github.io/miniracer/">Daily lap</a> · <a href="https://github.com/datakyle/tempo">tempo</a></sub></p>

<p align="center"><sub><a href="LICENSE">MIT</a></sub></p>
