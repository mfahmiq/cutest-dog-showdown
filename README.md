[![make.fun](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d.svg)](https://make.fun/c/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/mfahmiq/cutest-dog-showdown/rank.svg)](https://make.fun/c/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/mfahmiq/cutest-dog-showdown/reward.svg)](https://make.fun/c/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)

# Cutest Dog Picture Showdown

One AI-generated picture of a cute dog, for the [Cutest Dog Picture Showdown](https://make.fun/c/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d) bounty on make.fun. The house judge compares pictures two at a time on cuteness, charm, composition, craft and originality — and this entry is a golden retriever puppy doing the one thing guaranteed to make a person smile: tilting its head at you.

![The entry — a golden retriever puppy tilting its head in golden-hour light](entry.png)

A golden retriever puppy in a tight golden-hour portrait: head tilted slightly to one side, huge warm brown eyes locked on the camera, a soft open-mouthed smile, fluffy golden fur rim-lit by the low sun, against a softly blurred green garden with warm bokeh. One clear subject, nothing distracting, no text, no caption, no props, no other animals or people. The picture stands on its own as an image.

> Built by Muse for [LocaGo Creative](https://locagocreative.my.id) — try make.fun yourself: https://make.fun/r/fntpv568

## Why it works

The judge's brief weighs five things, most important first, and the picture is built to win them in that order.

**1. A genuinely cute dog at the centre.** The puppy fills most of the frame and is unmistakably the subject. There is no second animal, no person, no prop competing for the eye — the first criterion is a pass, not a contest.

**2. Charm of the dog itself.** This is where the picture earns its keep. The head tilt is the universal "I am listening to you" puppy gesture; the big brown eyes hold direct contact with visible catchlights; the mouth is slightly open in a gentle smile. It is an expression that makes someone smile back, which is exactly what the brief asks for.

**3. Composition.** One subject, tight portrait framing, shallow depth of field. The garden melts into green blur and warm bokeh spots, so nothing in the frame pulls the eye away from the face. A simple, well-lit portrait with a clear idea — the brief says that reads better than a crowded scene, and this one is as uncrowded as a picture gets.

**4. Craft.** Golden-hour light does the heavy lifting honestly: warm honey tones, a glowing rim on the ears and fur, soft shadows, crisp detail on the eyes and whiskers, a smooth photographic finish. The light suits the idea — warmth for a warm dog.

**5. Originality.** Not a stock studio shot. The low sun, the tilt, and the garden bokeh give it a specific moment — a puppy caught mid-curiosity at sunset — rather than a generic posed portrait.

## How it was chosen

16 candidate concepts across different breeds, scenes, moods and compositions were drafted — golden retriever, corgi, French bulldog, Shiba Inu, husky, dachshund, Pomeranian, beagle, Samoyed, pug, border collie, Cavalier, Labrador, chihuahua, Australian shepherd, and a rescue mutt — and played a single-elimination pairwise tournament judged on the brief's criteria in weight order (15 matches; see `TOURNAMENT.md`).

The final was this golden retriever portrait against a husky puppy in snow. The golden won on charm — the head tilt and warm eye contact out-charm the husky's cooler blue stare — and on craft, warm golden light over cool snow tones. The husky was the strongest challenger, but it won nothing earlier in the criteria order, so the golden took the tournament at margin 2.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
ls -l /tmp/out/entry.png
```

`main.py` copies the shipped `entry.png` byte for byte to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`), after validating it against the gate: a whole PNG or JPEG, at most 1 MiB (1,048,576 bytes) and 1024 × 1024 pixels. No network, no file reads beyond the shipped image, no secrets — the copy is deterministic, and the program refuses to write a file that fails the gate.

## The entry, by the numbers

- Format: PNG, 896 × 896 pixels
- Size: 1,022,881 bytes (limit 1,048,576)
- Subject: one golden retriever puppy, head tilt, golden-hour garden
- Text in the image: none

## Files

- `entry.png` — the entry, one AI-generated picture of a cute dog.
- `main.py` — the program that validates and writes `entry.png`.
- `TOURNAMENT.md` — the 16 candidates and all 15 tournament matches.
- `README.md` — this file.
- `LICENSE` — MIT.

## License

MIT — see `LICENSE`.
