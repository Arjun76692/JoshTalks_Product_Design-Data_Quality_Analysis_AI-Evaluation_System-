# JoshTalks PM Intern — Task Solutions

**Company:** JoshTalksAI (Humanness) &nbsp;|&nbsp; **Role:** Product Management Intern &nbsp;|&nbsp; **Tasks:** 3
---

## Overview

JoshTalksAI builds gold-standard datasets — speech, image, and text — to train AI models including ASR (Automatic Speech Recognition) and Vision-Language systems. This submission covers three PM intern tasks spanning platform design, data quality analysis, and AI evaluation system design.

| | Task | Deliverable |
|---|---|---|
| 01 | Image Collection Platform | PRD + contributor and admin flows |
| 02 | Identifying Low-Quality Transcribers | Python analysis + blocking recommendations |
| 03 | Voice AI Evaluation System Design | Evaluation framework + interface design |

### Repository Files

| File | Description |
|---|---|
| `Analysis.ipynb` | Python notebook — transcriber quality analysis (Task 2) |
| `Data_Check.xlsx` | 51,783 transcription task records across 48,875 users |
| `Shivarjun_JoshTalks_PM_Intern_Tasks_Solution.pdf` | Full written submission — all 3 tasks |
| `_Product_Challenge_-_PM_Intern_Task.pdf` | Original task brief from JoshTalksAI |

---

## Task 1 — Image Collection Platform (PRD)

AI models can identify the Eiffel Tower but fail to recognise a Durga Puja pandal or a handpump in rural Rohtak. To fix this, JoshTalksAI needs **1,000 images per district** across all Indian districts, each with a short text description, collected from field contributors across the country.

> **North Star Metrics:**  
> Approval percentage of images in dashboard · Number of districts with 1,000+ images across India

### User Roles

| Role | Who They Are | Core Job |
|---|---|---|
| Contributor | Field agents, NGO volunteers, individuals across India | Capture image → add description → submit |
| Admin | Internal JoshTalks team (desktop) | Verify quality, track district coverage, approve or reject |

### Assumptions

| Assumption | Rationale |
|---|---|
| Most contributors on Android | Dominant OS in Indian semi-urban and rural areas |
| Slow or intermittent internet | Rural connectivity is unreliable — offline-first is essential |
| Non-English speakers | App must support Hindi, Telugu, Tamil, and other regional languages |
| GPS available but inaccurate | Manual override required to prevent wrong district tagging |
| Admins on desktop | Image review requires a larger screen; keeps v1 scope manageable |

---

### Contributor Flow

![Contributor Flow](contributor_flow.svg)

**7 stages — Login to Submission:**

1. **Login** — Phone number + OTP. No email required. Language selection (Hindi, Telugu, Tamil, English, etc.)
2. **Location** — GPS auto-fills state and district. Contributor confirms. Manual dropdown override if GPS is wrong.
3. **Upload Photo** — Camera or gallery. App runs blur check before upload. Warning shown if too blurry. Auto-compressed to <5 MB. Offline: saved as draft.
4. **Description** — Minimum 200 characters. Submit button locked until met. Counter turns green at 200. Local language or English.
5. **Review Screen** — Shows photo, description, and location. Contributor can go back and edit. Cannot edit after submitting.
6. **Online check** — If offline, submission saved as draft and auto-submitted when app next opens with internet.
7. **Success Screen** — Shows images submitted, district progress toward 1,000-image goal. Option to submit another.

---

### Admin Dashboard Flow

![Admin Dashboard Flow](admin_flow.svg)

**4 views — Coverage tracking and image verification:**

1. **Summary View** — Total images, pending reviews, approved count, rejected count, approval rate (7 days / 1 month / 1 year)
2. **District Coverage View** — States dropdown with colour-coded progress bars. Red <100 · Yellow <600 · Green ≥1,000
3. **Gallery View** — Submitted images with description, contributor ID, district, status. Filterable by state/district/status
4. **Detail Panel** — Full image, caption, GPS, contributor ID. Three buttons: Approve / Flag for review / Reject. Rejection requires reason from dropdown: Blurry / Wrong district / Irrelevant content

---

### MoSCoW Priorities

| Feature | Priority | Key Trade-off |
|---|---|---|
| OTP login via mobile number | **Must Have** | No email needed — works for rural users without Gmail |
| Language selection (Hindi, Telugu, Tamil, English) | **Must Have** | App is unusable without this for non-English speakers |
| GPS detection with manual override | **Must Have** | GPS inaccuracy in rural areas makes override essential for data integrity |
| Camera/gallery upload with blur check | **Must Have** | On-device filtering saves reviewer time and keeps dataset clean |
| 200-character description minimum | **Must Have** | Short captions have no training value; quality over volume |
| Offline draft saving with auto-submit | **Must Have** | Without this, every rural submission in low-signal areas is permanently lost |
| Admin dashboard (desktop-only in v1) | **Must Have** | Keeps scope manageable; enables efficient review workflow |
| Duplicate image detection | Should Have | Prevents gaming but needs image similarity tech |
| Rejection reason shown to contributor | Should Have | Improves quality over time; needs consistent reviewer discipline |

### Success Metrics

| Metric | Target |
|---|---|
| Images submitted per day | 10,000+ |
| District coverage | 100% within 12 months |
| Approval rate | Above 80% |
| Average description length | Above 200 characters |
| Draft upload success rate | Above 90% |
| Contributor retention (month 2) | Above 70% |

---

## Task 2 — Identifying Low-Quality Transcribers

Transcribers on Josh Jobs listen to audio clips, review Whisper AI's draft transcription, and submit a corrected version. Some transcribers rush through tasks, make no edits, or use shortcuts — hurting dataset quality and wasting payment on bad work.

> **Dataset:** 51,783 transcription tasks · 48,875 users · Most users appear only once  
> **Analysis:** `Analysis.ipynb`

### Dataset Schema

| Column | Type | Description |
|---|---|---|
| `user_id` | float | Transcriber identifier |
| `recording_url` | string | URL to the audio file (MP3) |
| `whisper_text` | string / null | Whisper AI's initial transcription (null if Whisper couldn't process) |
| `user_text` | string | What the transcriber submitted as their final version |
| `is_edited` | Yes / No | Whether the user's submission differs from Whisper's output |
| `duration` | float (sec) | Length of the audio clip |
| `time_taken_by_user` | float (sec) | Time the transcriber spent on the task |
| `segment_character_per_second` | float | Non-space characters in `user_text` ÷ `time_taken_by_user` |

### Sample Input Data

Representative rows from `Data_Check.xlsx` — showing good, borderline, and flagged patterns:

| user_id | whisper_text | user_text | is_edited | duration | time_taken | verdict |
|---|---|---|---|---|---|---|
| 71275813 | सैल्वी उसमें आठ लिया रुपए | सैलरी उसमें आठ लिया रुपए | Yes | 4.83s | 20.8s | ✅ Good — Whisper wrote सैल्वी (wrong), user corrected to सैलरी (salary) |
| 71275781 | इन जॉब में तो बहुत पैसे कमा है आपने | इन जॉब में तो बहुत पैसे कमा है आपने | No | 2.94s | 15.0s | ⚠️ No-edit — clip under 5s, below threshold, low risk |
| 74139549 | गेम भी खेलनी है, तो भी हम लोग को कंप्यूटर ही | गेम भी खेलनी है, तो भी हम लोग को कंप्यूटर ही | No | 10.0s | — | ❌ Rush task — 10s clip, no edit, time_taken missing |
| 71274541 | — | [blank] | — | 0.15s | 293.6s | ⚠️ Placeholder on 0.15s clip — valid, genuinely inaudible |
| (10 users) | varies — up to 64 different clips | [blank] | No | varies | varies | ❌ Repeated shortcut — same user submitted [blank] 64 times |

### Warning Signs Identified

#### Signal 1 — No edits to Whisper output (`is_edited = No`)

**What it means:** 8,591 tasks (16.6%) had `is_edited = No`. Whisper makes regular errors on Indian accents and dialects. A user who never edits is not reviewing — they are passing Whisper's output as their own work.

**How to measure:** Check `is_edited = No` rate per user across their task history.

**Red flag:** No-edit rate above 50% across at least 10 tasks on clips longer than 5 seconds.

**When to ignore:** Whisper sometimes gets short simple clips right. Apply only to clips longer than 5 seconds.

---

#### Signal 2 — Submitted before audio finished playing (`speed_ratio < 1.0`)

**What it means:** `speed_ratio = time_taken_by_user / duration`. If below 1.0, the user spent less time than the clip is long — they could not have listened to the full audio. 5,957 tasks (11.5%) had speed_ratio below 1.0. Combined with Signal 1, this means no review occurred at all.

**How to measure:**
```python
df['speed_ratio'] = df['time_taken_by_user'] / df['duration']
# Flag: speed_ratio < 1.0 on clips longer than 5 seconds
```

**Red flag:** Speed ratio below 1.0 on more than 40% of tasks across at least 10 tasks.

**When to ignore:** Connectivity issues can affect timestamps. Short familiar clips can be processed fast. The 5-second filter and 10-task minimum absorb these cases.

---

#### Signal 3 — Same text repeated across different clips

**What it means:** 10 users submitted the exact same placeholder word up to 64 times across different audio clips. Repeated texts: `[blank]`, `ब्लैंक`, `ब्लेंक`, `Inaudible`. These are valid for genuinely inaudible clips but submitting them dozens of times across varied audio is not review work.

**How to measure:**
```python
repeated = df.groupby(['user_id', 'user_text']).agg(
    repeat_count=('user_text', 'count')
).reset_index()

repeated_summary = repeated[repeated['repeat_count'] > 10].groupby('user_id').agg(
    unique_shortcuts=('user_text', 'count'),
    total_shortcut_tasks=('repeat_count', 'sum')
).sort_values('total_shortcut_tasks', ascending=False)
```

**Red flag:** Same text submitted 15 or more times — investigate. 30 or more — conclusive.

**When to ignore:** Short responses like `हाँ` or `जी` appear naturally in conversational audio. The 15+ threshold and focus on placeholder words filters these out.

---

#### Signal 4 — High characters-per-second (NOT used for blocking)

CPS above 40 looks suspicious but is almost entirely explained by very short clips mathematically inflating the ratio. **Not supported as a reliable blocking signal in this dataset.** Included in `Analysis.ipynb` for transparency; excluded from recommendations.

---

### Full Analysis Code

```python
import pandas as pd
import numpy as np

df = pd.read_excel("Data_Check.xlsx", engine='calamine')

# Signal 1 — exact copies of Whisper output (no review performed)
exact_copy = df[(df['whisper_text'] == df['user_text'])].groupby(by='user_id').agg(
    count_unique=('user_id', 'count')
).sort_values('count_unique', ascending=False).head(10)

# Signal 2 — submitted before audio finished playing
df['time_duration_ratio'] = df['time_taken_by_user'] / df['duration']

rush_tasks = df[
    (df['is_edited'] == 'No') &
    (df['time_duration_ratio'] < 1) &
    (df['duration'] > 2)
].groupby('user_id').agg(
    flagged_tasks=('user_id', 'count'),
    avg_ratio=('time_duration_ratio', 'mean')
).reset_index().sort_values('flagged_tasks', ascending=False)

# Signal 3 — same text repeated across different clips
repeated = df.groupby(['user_id', 'user_text']).agg(
    repeat_count=('user_text', 'count')
).reset_index()

repeated_summary = repeated[repeated['repeat_count'] > 10].groupby('user_id').agg(
    repeated_text=('user_text', 'count'),
    times_repeated_total=('repeat_count', 'sum')
).sort_values(by='times_repeated_total', ascending=False)

# Signal 4 — avg characters per second (informational only, not used for blocking)
char_avg = df.groupby('user_id').agg(
    avg_time_taken_by_user=('time_taken_by_user', 'mean'),
    avg_segment_char_sec=('segment_character_per_second', 'mean')
).sort_values(by='avg_segment_char_sec', ascending=False)
```

### Blocking Recommendations

> **Principle:** Auto-block only in high-confidence scenarios. No action starts until a user has completed at least 10 tasks. Wrongly blocking a user directly affects their income.

#### Tier 1 — Reject the task (no account action)

**Condition:** On a single task — `speed_ratio < 1.0` AND `is_edited = No` AND clip longer than 5 seconds.

**Action:** Reject that task, do not pay. Show message: *"Please listen to the full audio before submitting."*

---

#### Tier 2 — Flag for human review

**Condition:** Across at least 10 tasks — no-edit rate above 50% on clips longer than 5s, OR speed ratio below 1.0 on more than 40% of clips, OR same text used 15 or more times.

**Action:** Pause new assignments. A human reviewer checks 10 recent submissions manually before any further action.

---

#### Tier 3 — Suspend account

**Condition A:** Across last 20 tasks, 30% or more have both `is_edited = No` AND `speed_ratio < 1.0` on clips longer than 5 seconds.

**Condition B:** Same text submitted 30 or more times across different clips.

**Action:** Suspend account with a plain explanation. Auto-blocking applies only in these high-confidence scenarios.

> ⚠️ **Do not auto-block on CPS alone.** Characters-per-second above 40 is almost entirely explained by very short clips mathematically inflating the ratio. Not supported as a reliable standalone signal in this dataset.

---

## Task 3 — Voice AI Evaluation System Design

Voice AI systems are used in customer support, booking systems, and conversational assistants. Human evaluators judge conversation quality — but different evaluators focus on different things, creating inconsistent scores that make it hard to compare model performance reliably.

### Evaluation Criteria

| Criterion | Scale | Role | Why It Matters |
|---|---|---|---|
| **Task Completion** ⭐ | Fully / Partially / Not completed | Primary metric — drives product decisions | An AI that sounds natural but fails the task is not useful |
| Comprehension Accuracy | 1–5 (evaluator notes timestamp of error) | Explains why task completion is high or low | One missed word can derail the whole conversation |
| Naturalness | 1–5 (1 = robotic · 3 = slightly natural · 5 = human) | Predicts adoption rate | An AI that completes tasks but sounds robotic will not be adopted |
| Error Recovery | N/A if no errors · otherwise 1–5 | Diagnostic — tells you where to improve | When something went wrong, did the AI recover? |

### Evaluator Interface

| Screen Area | What Appears | Purpose |
|---|---|---|
| Top | Task description · Duration · Date · AI model version | Sets context before listening |
| Middle | Audio player (pause/rewind/0.75x/1x/1.25x) · Synced transcript labelled `AI:` / `Human:` | Enables careful review at the evaluator's own pace |
| Right panel | Rating row per criterion with labelled scale · Notes field · General comments box | Structured scoring — Submit locked until all criteria are rated |

### Evaluator Workflow

1. Open assigned conversation
2. Read task description to understand what success looks like
3. Listen to audio while following synced, speaker-labelled transcript
4. Rate each criterion using the labelled scale inline
5. Add comments for anything the scale doesn't capture
6. Submit — next conversation loads automatically

### Reducing Rating Inconsistency

| Method | How It Works |
|---|---|
| Concrete rubrics | Every rating level has a description, not just a number. "1 = robotic · 3 = slightly natural · 5 = human." Each criterion includes 2–3 example audio clips evaluators listen to before starting. |
| Calibration sessions | Before starting, all evaluators independently rate the same 5 sample conversations, then discuss disagreements as a group. |
| Auto-flagging | If an evaluator's score deviates more than 2 points from the team average on the same conversation, it is automatically routed to a senior evaluator. Evaluators submit scores before seeing anyone else's. |
| Weekly review | Short session reviewing the most disagreed-upon conversations from that week. Builds shared judgment on edge cases. |

### System Quality Metrics

| Category | Metric | Target |
|---|---|---|
| Consistency | Inter-Rater Agreement per criterion | Above 0.7 |
| Consistency | % conversations flagged for high disagreement | Below 10% |
| Speed | Average time per evaluation | Track weekly |
| Speed | Running backlog | Near zero |
| Reliability | % evaluations where time spent < audio duration | Near zero |
| Reliability | Individual rating drift over time (without model changing) | Stable |

### Evaluating 1,000 Conversations at Scale (Bonus)

AI-assisted triaging pre-scores every conversation and routes them into three buckets. Only 250–350 conversations need full human review — saving evaluator attention for the difficult ones.

| Bucket | Trigger | Evaluator Action |
|---|---|---|
| ✅ Check only | AI confident — task clearly completed or clearly failed | 30 seconds confirming, not a full re-review |
| 🔍 Full review | Mixed scores or low AI confidence | Full workflow — all 4 criteria rated |
| ❌ Rejected | Every criterion at floor, task not completed, translation failed, no recovery | Logged and discarded from evaluator queue — not deleted |

---

## Running the Analysis

### Requirements

```bash
pip install pandas numpy openpyxl python-calamine
```

### Run

```bash
# Data_Check.xlsx must be in the same directory as the notebook
jupyter notebook Analysis.ipynb
```

> **Note:** The notebook uses `engine='calamine'` to read the Excel file, which requires `python-calamine`. If unavailable, substitute `engine='openpyxl'`.
