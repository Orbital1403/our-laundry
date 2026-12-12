# Our Laundry — machine status you can trust before going downstairs

Engineering notes for Our Laundry, a status app for a shared laundry
room. This repository shows how machine states are derived from power
measurements and how I checked them. The application source stays in a
private repository.

[Project page and simulated demo](https://gordangrgic.com/projects/our-laundry/)

> **Status, checked 12 December 2026:** home prototype. Two Shelly
> power meters monitor one washer and one dryer; residents use a
> private, invite-only web app. The public demo uses simulated machines.
> A shared-laundry pilot is the next step.

<img src="images/illustration.webp" width="520" alt="Illustration: a resident checks the laundry status on a phone">

<sub>Illustration from the project page. Photos of the meters will follow.</sub>

## 1. Problem

In a shared laundry room you only find out on arrival whether a machine
is free, still running, or finished with someone's laundry still inside.
"Running", "finished" and "collected" are different facts, and the app
must not mix them up.

## 2. Hardware

| Part | Role |
| --- | --- |
| Two Shelly power meters | Measure power drawn by the washer and the dryer |
| Bridge (currently a Mac, Raspberry Pi planned) | Reads the meters every 5–30 s and uploads readings |
| Phone or browser | Resident's view of all machines |

```mermaid
flowchart LR
    M[Shelly power meters] --> B[Bridge]
    B -->|HTTPS| D[(Database: cycles and usage)]
    D --> A[Resident web app]
```

## 3. System architecture

1. The bridge reads each meter in turn and uploads timestamped readings.
2. The database turns readings into cycles: a cycle starts above 20 W
   and ends after a measured quiet period.
3. The app shows each machine as free (green), busy (red) or waiting
   for collection (yellow), with a timer from the measured start or end.
4. Residents mark "I'm using this machine" and "I've collected my
   laundry"; only the person who started a cycle can close it.
5. Access is by private invitation: a 256-bit key that is valid once,
   for 7 days, and is stored only as a hash.

## 4. My contribution

- Defined the states and the rules for moving between them.
- Installed the meters and tested real washing and drying cycles at
  home.
- Decided what the screen may and may not claim when data is missing.
- AI coding assistants generated a substantial part of the code; I set
  the rules and verified the behaviour.

## 5. Testing and verification

- Automated: about 280 Node.js tests for the main app and 85 for the
  hosted app (12 December 2026).
- After each release: the live site answers, private data stays locked
  without sign-in, and the published files match the reviewed commit.
- Real cycles on the home washer and dryer are used to check thresholds
  and timers.

## 6. Problems and solutions

| Problem | What I did |
| --- | --- |
| The bridge computer went to sleep; next morning the dryer showed "Drying: 11 h 43 min" | Rule: a timer never adds hours without readings. A gap breaks the measurement chain and the card says so |
| A gap of more than 45 s between readings breaks the chain | Bridge accepts only 5–30 s spacing between readings |
| A dryer without heating draws little power and looks idle | It turns busy only after one minute of measured running |
| A resident could claim a machine that was already busy | "I'm using this machine" is offered only while the card is green |
| The end of a cycle can be uncertain after a data gap | Cycle marked "end uncertain"; no timer is shown until a new measured cycle |

## 7. Limitations

- The bridge still runs on a Mac; a sleeping Mac means no data. A
  Raspberry Pi bridge is planned.
- Tested on one washer and one dryer at home, not yet in a shared
  laundry room.
- The mobile view during a real cycle after sign-in is not yet
  confirmed.
- Monthly energy figures are estimates.

## 8. Demo and photographs

- [Simulated public demo](https://gordangrgic.com/projects/our-laundry/)
- Photos of the installed meters: to follow
