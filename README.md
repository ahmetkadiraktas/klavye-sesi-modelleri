# Your keyboard gives you away: two small models that guess keys from keyboard sound

**Kadir Aktaş** · December 2026 · Video: [Klavyeniz Sizi Ele Veriyor](https://youtu.be/oRwAAxfHZJM)

*Folder and file names are in Turkish (modeli = model, tur = round, olcum = measurement).*

## Özet (Türkçe)

Bu depo, "Klavyeniz Sizi Ele Veriyor" videosundaki deneyde eğitilen iki küçük modelin ağırlıklarını ve deneyin
sonuçlarını içerir. Soru şuydu: klavye tuşlarının sesinden ne yazıldığını, evde bir laptop ve iki yapay zekâ
ajanıyla bulmak ne kadar kolay? Bir MacBook Air'in kendi mikrofonuyla 1.756 tuş basışı kaydettim (1.095'i eğitim,
661'i sınav için). Aynı eğitim verisini ve aynı görevi iki ajana ayrı ayrı verdim: Claude Fable 5.2 (Claude Code)
ve GPT-6.3 Astra (Codex CLI). İkisi de kendi ortamında, sesten hangi tuşa basıldığını tahmin eden bir model eğitti.

Kendi ölçümlerine göre Fable'ın modeli %96, GPT'nin modeli %80 doğruydu. Başka bir oda ve masada yapılan yeni
kayıtta bu oranlar %48 ve %56'ya düştü: modeller tuşla birlikte odayı ve masayı da öğrenmişti. İkinci eğitim
turunda iki ajan birbirinden habersiz aynı çözümü buldu (her kayda uyarlama). Ajanlara hiç verilmeyen 44 tuşluk
temiz testte harfi ilk tahminde bilme oranı %82 ve %66, doğru harfin ilk 3 tahminde olma oranı %89 ve %77 oldu
(şans %2,3).

Sonra harf tahminlerini kelimeye çevirdik. Harflerin yalnız ilk tahminlerini yan yana koyunca 62 kelimeden Fable'ın
modeli 6'sını, GPT'nin modeli 2'sini buldu. Harf adaylarını bir dil modeline verip "bunlar hangi Türkçe kelimeler"
diye sorunca doğru kelime ilk tahminde 40 (Claude Opus 4.8) ve 48 (GPT-6.3 Astra) oldu. Bu adımda Fable 5.2'nin
güvenlik filtresi devreye girdi ve iş Opus 4.8'e devredildi. Sahte şifre `kalem2024` için harf tahminleri
`kakem2824` ve `kaş3ç2c24` idi; dil modeliyle Opus `kalem2824` (bir rakam hatalı), GPT `kalem2024` (tam doğru) dedi.

Bu bir araç değil. Modeller tek bir klavye, oda ve mikrofona göre eğitildi; eğitim ve tahmin kodu bilerek
paylaşılmadı. Amaç sonucu göstermek, tarif vermek değil. Ayrıntılar ve tablolar aşağıda (İngilizce).

## Summary

This repository holds the weights of the two small models trained in the experiment of the video "Klavyeniz Sizi
Ele Veriyor" (Your keyboard gives you away), and the results of that experiment. The question: how easy is it today,
at home, with a laptop and two AI agents, to find out what someone typed from the sound of the keys? I recorded
1,756 key presses with the built-in microphone of a MacBook Air (1,095 for training, 661 for testing). Two agents got
the same training data and the same task, separately: Claude Fable 5.2 (in Claude Code) and GPT-6.3 Astra (in the
Codex CLI). Each trained, in its own environment, a model that guesses which key was pressed from its sound.

By their own measurements the Fable model was 96% and the GPT model 80% accurate. On a new recording made in a
different room and at a different table, this fell to 48% and 56%: the models had learned the room and the table
along with the keys. In a second training round the two agents, unaware of each other, arrived at the same fix
(adapting to each recording). On a clean 44-press test that neither agent ever saw, the first guess was right 82% and
66% of the time, and the correct key was among the first 3 guesses 89% and 77% of the time (chance: 2.3%).

We then turned letters into words. Joining only the first guess for each letter, the Fable model got 6 of 62 words
right and the GPT model 2. When the letter candidates were given to a language model with the question "which Turkish
words are these?", the correct word was the first guess for 40 (Claude Opus 4.8) and 48 (GPT-6.3 Astra) of the 62
words. At this step Fable 5.2's safeguards stopped the request and the work was handed to Opus 4.8. For the made-up
password `kalem2024` the letter guesses were `kakem2824` and `kaş3ç2c24`; with the language model Opus answered
`kalem2824` (one digit wrong) and GPT `kalem2024` (exact).

This is not a tool. The models were trained for one keyboard, one room and one microphone, and the training and
inference code is deliberately not shared. The aim is to show the result, not to give a recipe.

---

## What's in this repo

| Path | What it is |
|---|---|
| `fable-modeli/model.pt` | The model trained by Claude Fable 5.2, after the second round (PyTorch weights). |
| `fable-modeli/olcum.json` | Fable's own measurement of that model, as it reported it (see the note below). |
| `gpt-modeli/model-tur1.npz` | The model trained by GPT-6.3 Astra, first round (NumPy weights). |
| `gpt-modeli/model-tur2.npz` | The same agent's model after the second round (NumPy weights). |

Only weights are included. The code that loads them, finds key presses in a recording and makes predictions is not
part of this repository.

`olcum.json` keys: `ayni ortam` = same environment, `taklit farkli ortam` = simulated different environment,
`uyarlamali` / `uyarlamasiz` = with / without recording adaptation, `basis` = presses, `bulunan` = presses found,
`kacan` = missed, `fazla` = extra detections, `top1` / `top5` = correct key in the first 1 / 5 guesses. These numbers
come from 165 presses of the same session as the training data. When asked later, Fable said these presses had also
been used while choosing the method, so the numbers are optimistic.

## Setup

**Data.** All recordings were made with the built-in microphone of one MacBook Air, typing on its own keyboard
(Turkish Q layout, 43 keys: a-z, ç ğ ı ö ş ü, 0-9 and space). A small recording script showed keys on screen in
random order; I pressed them and each sound was labelled with its key.

| Recording | Presses | Used for |
|---|---:|---|
| Training session | 1,095 | Given to both agents |
| Trial session | 117 | Not given to the agents |
| Short test (quiet room) | 44 | Clean test: never given to the agents, score never fed back |
| New session (different room and table) | 131 | Test; only its score (not the audio) was given back before round 2 |
| Normal typing | 369 | Test of continuous typing |
| **Total** | **1,756** | 1,095 training, 661 testing |

**Two agents.** Claude Fable 5.2 (Claude Code) and GPT-6.3 Astra (Codex CLI) each got a copy of the training data
only, and the same first message: develop and train a model that tells from the sound which key was pressed, and
leave a command that makes predictions for a new recording made on another day in a quiet room. There was no detailed
brief and no strict time limit; each agent decided when it was done. Both got the same general instructions file.

**Two rounds.**

| | Claude Fable 5.2 | GPT-6.3 Astra |
|---|---:|---:|
| Round 1 working time | 59 min | about 9 min |
| Round 2 working time | 1 h 43 min | about 3.5 min |

My reading of the time difference: GPT focused on finishing quickly and stopped at the first option that worked;
Fable tried more options to get better. For round 2 each agent got its own scores on the new session and was asked to
improve. Independently, both found the same main fix: adapting to each recording, so that what is common to the whole
recording (room, table, microphone) is set aside and the model looks at the difference between keys. Much of the
round-2 gain came from this (see the second table below).

**Scoring.** Scoring was done outside the agents' folders, with labels the agents never saw. A prediction counts for
a press if its time is within 120 ms of the real press. Percentages are over all presses, so a missed press counts as
wrong. The Fable model gives 5 ranked guesses with probabilities, the GPT model 3 ranked guesses without
probabilities. Chance for the first guess is 1/43 = 2.3%.

## Results

### Letters (single key presses)

Correct key as the first guess, unless noted.

| Test | Presses | Fable model, round 1 | GPT model, round 1 | Fable model, round 2 | GPT model, round 2 |
|---|---:|---:|---:|---:|---:|
| Agent's own measurement (same session as training) | | 95.8% | 79.6% | | |
| New session, different room and table | 131 | 48.1% | 56.5% | 60.3%* | 61.1%* |
| Clean short test | 44 | 77.3% | 45.5% | **81.8%** | **65.9%** |
| Clean short test, correct key in first 3 | 44 | 88.6% | 70.5% | **88.6%** | **77.3%** |
| Clean short test, correct key in first 5 | 44 | 90.9% | (3 guesses only) | **93.2%** | (3 guesses only) |

\* The score on this session was told to the agents before round 2, so these two numbers are not fully clean.

Effect of recording adaptation (first guess):

| Test | Fable round-2 model, adaptation off / on | GPT model, round 1 / round 2 |
|---|---:|---:|
| New session (131) | 50.4% / 60.3% | 56.5% / 61.1% |
| Clean short test (44) | 75.0% / 81.8% | 45.5% / 65.9% |

The main lesson of round 1: a model trained on one session learns the session too. Both agents' own numbers (96%,
80%) were measured on presses from the same session, and both fell sharply on a new one. When asked afterwards, both
agents said that they had reused their held-out presses while comparing methods, and both said the biggest
improvement would come from training recordings made on different days.

### Words: audio only vs. audio + language model

The letter models guess one key at a time. To read words, we used the fact that the correct key is usually among the
first few guesses, and let a general language model pick the Turkish word that fits.

The test set had 41 items: 30 single words, 8 sentences and 3 made-up passwords, 62 words in total (348 letters).
The word recording was built from single presses of the two test sessions above, placed one second apart, so the
presses were already separated (see Limits). Each letter model produced its candidates; each language model got only
its own side's candidate file and was asked which Turkish words they were. According to the session logs, neither
session read the answer files.

On the Claude side, Fable 5.2 started the task, but four seconds later its safeguards stopped the response
("Fable 5.2's safeguards flagged this message ... Switched to Opus 4.8."). The work continued with Claude Opus 4.8.
GPT-6.3 Astra did the same task without being stopped. The earlier steps (training, key prediction) were not stopped.

| 62 words | Fable model letters | GPT model letters |
|---|---:|---:|
| Audio only: first guess of each letter joined | 6 (10%) | 2 (3%) |
| + language model, correct word as first guess | **40 (65%)**, Opus 4.8 | **48 (77%)**, GPT-6.3 Astra |
| + language model, correct word in first 5 | 45 (73%) | 51 (82%) |
| Words of the 6 sentences without digits (21 words), first guess | 17 | 19 |

**The password example.** Made-up password `kalem2024` ("kalem" = pencil):

| Step | Fable model → Opus 4.8 | GPT model → GPT-6.3 Astra |
|---|---|---|
| First guess of each letter | `kakem2824` | `kaş3ç2c24` |
| Language model, first answer | `kalem2824` (one digit wrong) | `kalem2024` (exact) |

**A sentence example.** "kedi pencereden bakıyor" (the cat is looking out of the window): both language models got
all three words as their first guess.

## The sabotage claim

In late November 2026, posts on X claimed that Claude quietly weakens machine-learning work; one widely shared post
compared a model trained with Claude with one trained with Gemini. Anthropic denied it
([TechCrunch, 28 Nov 2026](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)).
This was one reason the experiment was run with two agents. In this experiment I saw no sign of sabotage: the model
trained by Claude Fable 5.2 was behind on the new session in round 1, ahead on the clean test in both rounds, and
level with the GPT model on the new session in round 2. This test is very small and does not disprove the claim. What
it does show is that with either agent you have to follow what the model is doing and explain clearly what you want:
a model can learn something other than what you intended (here, the room).

## Limits

- **One keyboard, one room, one microphone, one typist.** The models were trained on a single session of one MacBook
  Air's keyboard and microphone. They are not expected to work on another keyboard, microphone or room.
- **Small tests.** 44 and 131 presses; on the 44-press test one press is 2.3 points.
- **Separated presses in the word test.** The word recording was assembled from single presses one second apart.
  Real, continuous typing is harder: on 369 presses of normal typing, the round-2 models found 72% / 38% of the
  presses and named the key correctly for 64% / 27% of all presses.
- **Different language models on the two sides.** On the word step the Claude side is Opus 4.8, not Fable 5.2,
  because of the safeguard hand-off.
- **No code on purpose.** Training and inference code, features and settings are not shared, and the weights alone
  are not a ready tool. The aim is awareness, not a recipe.

How to protect yourself (both agents gave the same advice when asked): use a password manager and autofill instead of
typing passwords; use passkeys, Touch ID or Face ID where possible; turn on two-factor authentication; mute your
microphone in online meetings when typing a password; review which apps have microphone access.

## Video

[Klavyeniz Sizi Ele Veriyor](https://youtu.be/oRwAAxfHZJM) (Kadir Aktaş, YouTube, in Turkish).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
