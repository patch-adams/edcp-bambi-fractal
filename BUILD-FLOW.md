# Bambi Fractal — Build Flow
*For Mike S. Scope-minimized. No content, just structure.*

## What the app has to do

1. **Play video clips in order.** All audio (narration, dialogue, soundscape) is baked into each clip file. The app never controls voiceover or audio mixing.
2. **Show a UI overlay at 3 moments** (notification + 2 choices) and **wait for a tap**.
3. **Show 2 "Continue" prompts** mid-flow (grounding, tree) — simple tap-to-advance cards.
4. **Collect one text input** at the end (the aphorism) and submit to a gallery.

That's it. Seven video files + a handful of overlay cards + one text field.

---

## Flow

```mermaid
flowchart TD
    Start([▶ Begin]) --> C0[Clip 0 · Pretext]
    C0 --> Notif{{Notification<br/>Accept / Ignore}}
    Notif -->|Ignore| ExitEarly([Exit])
    Notif -->|Accept| C1[Clip 1 · Fire]

    C1 --> Choice1{{Interaction 1<br/>Stay / Go}}
    Choice1 -->|Stay| C2A[Clip 2A · Stay]
    Choice1 -->|Go| C2B[Clip 2B · Go]

    C2B --> Choice2{{Exit / Turn around}}
    Choice2 -->|Exit| ExitMid([Exit])
    Choice2 -->|Turn around| C2A

    C2A --> C3[Clip 3 · Grounding]
    C3 --> Cont1{{Continue}}
    Cont1 --> C4[Clip 4 · Tree]
    C4 --> Cont2{{Continue}}
    Cont2 --> C5[Clip 5 · Return]
    C5 --> Input[/Aphorism text input/]
    Input --> C6[Clip 6 · Posttext]
    C6 --> End([Fin])
```

---

## Asset list

| ID  | File              | Plays after       |
| --- | ----------------- | ----------------- |
| C0  | clip-0-pretext    | Begin             |
| C1  | clip-1-fire       | Notification→Accept |
| C2A | clip-2a-stay      | Choice1→Stay *or* Choice2→Turn around |
| C2B | clip-2b-go        | Choice1→Go        |
| C3  | clip-3-grounding  | C2A ends          |
| C4  | clip-4-tree       | Continue 1        |
| C5  | clip-5-return     | Continue 2        |
| C6  | clip-6-posttext   | Aphorism submit   |

## UI elements

| Trigger point     | Element         | Buttons / input                        |
| ----------------- | --------------- | -------------------------------------- |
| During C0 (POV)   | Notification    | `Accept` / `Ignore`                    |
| End of C1         | Choice card     | `Stay with Bambi` / `Follow the others`|
| During C2B        | Choice card     | `Exit` / `Turn around`                 |
| During C3         | Prompt card     | `Continue` (×2: ground, then green)    |
| During C4         | Prompt card     | `Capture` / `Continue`                 |
| End of C5         | Aphorism input  | text field + `Submit to the gallery`   |

**That's the whole build.** Seven clips, six overlay states, one text input. No audio logic.
