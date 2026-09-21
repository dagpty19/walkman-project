# Worksheet — build the gait analysis yourself

**Deliberately contains no solution code.** For each step you get the goal, why it matters, what you
have to work out, and a self-check so you know when you're right. If you're stuck, ask me in chat
and I'll narrow the gap without handing you the line.

Work in a notebook in VS Code. One step per section, and **run every cell before moving on**.

Before you start: `pip install numpy pandas matplotlib scipy ipykernel`

---

## Ground rules — non-negotiable, and you must be able to justify each one

| Rule | Why |
|---|---|
| Never use `scipy.signal.filtfilt` | It filters forwards then backwards, so output at time *t* depends on samples after *t*. Zero phase distortion, and physically impossible in real time. Anything you prove with it is not a claim about your device. |
| All smoothing is a causal one-pole IIR | One line: the new output is the old output plus α times the difference between the new input and the old output. One multiply, two adds, one state variable. Runs on any microcontroller. |
| Phase errors are circular | Phase wraps 1 → 0. Plain subtraction reports an error near 1.0 at every wrap. |
| Validate strides before averaging them | A recording contains pauses, turns and gait initiation. Averaging those describes nothing. |

---

# PROGRESS LOG

*Read this first if you are picking this up in a new conversation.*

## Context for a fresh session

| | |
|---|---|
| **Working file** | `gait_analysis.ipynb` in this folder |
| **Data in use** | `archive_run1/Acc_DAG_1.csv`, `archive_run1/Gyro_DAG_1.csv` (Run 1) |
| **Plan** | Steps 1–7 on Run 1 as a known-good test case, then switch to Run 2 (`archive_run2/`) for steps 8–9 |
| **Environment** | VS Code + Jupyter, Python 3.12, pandas / numpy / matplotlib / scipy |
| **Reference values** | `REFERENCE_run1_expected_values.md` |
| **How I want to be taught** | Explain what needs to be done, why, and how — **do not write the implementation.** I write the code, you review it. Give code only for small mechanical pieces when I ask directly. |

## CSIC — Práctica Profesional / TFG placement (meeting arranged ✅)

Cold outreach to **Dra. Clara Sanz-Morère** (CSIC, Centro de Automática y Robótica) succeeded (first attempt in March went unanswered; re-sent Sep 2026 after speaking with Alba). She replied positively — "perfil muy interesante" — and is open to hosting **both the Práctica Profesional and the TFG** with her group. **Video call arranged for Mon 21 Sep 2026, morning** (exact time being confirmed by email). Her group works on adaptive oscillators for exoskeleton gait control — i.e. the **E2** estimator this plan builds toward — so the project is well aligned.

For the call: bring a short project summary — a couple of figures plus a few clear sentences on what's done (steps 1–3b) and where it's going (causal filter → event detection → stride validation → estimator ladder → adaptive frequency oscillator).

## Variable names established so far — keep using these

```
STEP 1
accel_raw, gyro_raw     pandas DataFrames straight from read_csv
accel_t,   gyro_t       1-D time arrays, seconds
accel_xyz, gyro_xyz     (n, 3) float arrays, m/s^2 and rad/s
dt                      np.diff(accel_t), length n-1, seconds
dt_median, fs           median interval, and sample rate in Hz
p95, dt_max             95th percentile and max interval, seconds
threshold, gaps, n_gaps dropout detection
acc_absmax, gyro_absmax per-axis maxima
acc_g, gyro_dps         the same, in g and deg/s

STEP 2
acc_mean                mean accelerometer vector over whole recording, m/s^2
acc_norm                np.linalg.norm(acc_mean)
tibia_axis, tibia_sign  index of the gravity-dominant axis, and its sign
tibia_tilt              angle between tibia axis and mean gravity vector, degrees
gyro_std                per-axis gyro standard deviation, rad/s
ml_axis, ap_axis        medio-lateral and antero-posterior axis indices
roll_ang                mount roll about the tibia axis, degrees (upper bound)
yaw_std                 dispersion of tibia-axis (yaw) gyro, rad/s (SI in the variable;
                        printed in deg/s — confirmed correct in the step 2 decisions)

STEP 3
axis_names, labels      per-axis anatomical names and legend labels ("X (ML)", ...)
plot_raw(t0, t1)        reusable two-panel raw viewer; returns (fig, ax_acc, ax_gyro)
```

## Step 1 — COMPLETE ✅

All values verified against the reference table; every one matches.

| Result | Value |
|---|---|
| samples / duration | 3863 / 38.41 s |
| shared time base | True |
| sample rate | 100.543 Hz |
| interval median / p95 / max | 9.946 / 9.947 / 10.464 ms |
| dropouts (> 1.5 × median) | 0 |
| acc per-axis max | [11.812, 22.699, 14.464] m/s² → [1.204, 2.314, 1.474] g |
| gyro per-axis max | [6.098, 6.304, 3.650] rad/s → [349.4, 361.2, 209.1] °/s |
| clipping | none |

**Decisions taken, and their justification:**

- **Skipped the top-10 sorted saturation check.** Peak acceleration is 2.31 g against a floor of
  ±8 g for any plausible phone accelerometer — 3.5× margin, so the maximum alone is sufficient
  evidence. Revisit this for Run 2 (4.9 g, margin drops to ~1.6×) and treat it as mandatory on the
  LSM6DSV16X, where full-scale is a configuration choice trading resolution against headroom.
- **`dt` computed from `accel_t` only**, valid because `allclose` confirmed a shared time base.
  **This assumption fails in Run 2**, which has a constant 7.46 ms offset between the two time
  columns.

**Concepts established, don't re-explain:** numpy vs pandas boundary · `np.diff` and the fencepost
n−1 · median over mean for rate · p95 versus max as different questions · boolean masks, `.sum()`
to count, `np.flatnonzero` for positions, `&`/`|` with parentheses · the `if array:` ambiguity
error · `axis=` semantics (the named axis disappears) · relative rather than absolute thresholds,
and checking whether a threshold sits in an empty region · **regularity of sampling is independent
of end-to-end latency; a constant pipeline delay leaves intervals perfect while every sample is
stale.**

## Step 2 — COMPLETE ✅

Roll came out at 27.2°, against ~27° in the reference implementation.

| Result | Value |
|---|---|
| mean accel vector | [0.703, 9.353, −2.456] m/s² |
| norm of mean vector | 9.696 m/s² — 1.2 % under g |
| tibia axis | **Y**, sign **+** → phone points proximally, toward the knee |
| tibia tilt from mean gravity | 15.276° |
| gyro std per axis | [1.821, 1.367, 0.936] rad/s |
| ML axis / AP axis | **X** / **Z** |
| roll about tibia axis | 27.215°, upper bound, unsigned |
| yaw dispersion (tibia-axis gyro) | 1.367 rad/s = 78.3 °/s |

**Axis map for Run 1 — X = ML, Y = tibia (+proximal), Z = AP.** Run 2's ML axis is **Z**, so keep
deriving these from the data rather than hardcoding.

**Decisions taken, and their justification:**

- **`ml_axis` selected by `argmax` over all three gyro std values**, rather than over only the two
  non-tibia candidates as the worksheet specifies. It returns the correct axis here, but the margin
  is thin — ML 1.821 vs tibia 1.367 rad/s, only 1.33×, because the corridor turns load the yaw
  channel heavily. A recording with more turning, or a longer hallway with fewer of them, could flip
  it. Guarded with `assert tibia_axis != ml_axis` so the collision is loud rather than silent.
  **Deliberate deferral, flagged for refactor**, not an oversight.
- **Roll estimated from the std ratio**, `arctan2(std_ap, std_ml)`. Assumes a single-axis rotation,
  which is what makes the true amplitude cancel out of the ratio. Consequences: the result is an
  **upper bound** (genuine frontal-plane motion inflates the AP channel and is attributed to roll)
  and **unsigned** (std discards direction). Recovering the sign needs the covariance of the two
  channels, or the principal eigenvector of their 2×2 covariance matrix — which would also handle
  the bias. Noted as a possible improvement, not implemented.
- **`yaw_std` is in rad/s — checked, no bug.** Cell 28 binds the raw `gyro_std[tibia_axis]` and
  converts only inside the f-string, which is the correct pattern: SI in variables, display units at
  the print. Step 6 integrates this channel in rad/s and can use it directly. An earlier note in this
  log claimed the variable was stored in deg/s; that was wrong and has been removed.
- **Static reference trial added to the protocol** for future recordings: 5 s standing still, walk,
  5 s standing still. Run 1's existing still bookends can be used retrospectively in step 3.

**Concepts established, don't re-explain:** vector averaging vs averaging magnitudes, `|mean| ≤
mean|·|`, and reading the 1.2 % deficit as *information about rotation* rather than error · the tilt
angle is the sum of mount offset + resting anatomical inclination + mean gait excursion, an IMU
cannot decompose it, a static trial only collapses it to session-offset + excursion, and **phase
estimation is insensitive to a fixed frame offset in a way joint-angle estimation is not** ·
anatomical naming — ML axis carries flexion/extension in the sagittal plane, AP carries
ab/adduction in the frontal plane, longitudinal carries internal/external rotation in the
transverse plane; "sagittal axis" is a misnomer and the worksheet has been corrected throughout ·
why gyro std and not gyro mean (walking is cyclic and closed, so every channel means to ≈0
regardless of mounting) · why std and not max (Y peaks highest at 361 °/s because of the turns, so
an extremum picks the wrong axis; dispersion over 3863 samples does not) · `std(c·x) = |c|·std(x)`,
which is what makes the std ratio equal `tan θ` · `arctan2(minor, major)` argument order, and why
not `arctan` of a quotient · `argmax` over a fancy-indexed sub-array returns a position *within the
sub-array* and must be mapped back through the candidate list · a gyro std is dispersion of a
**rate**, not an angle — integration is what produces an angle, and that is step 6's job · naming
the dominant rotation axis "ML" imports knowledge from biomechanics rather than from the data, the
same epistemic move as step 9's textbook comparison.

**Notebook tidy-ups — RESOLVED ✅ (verified against the current notebook):**

- Cell 19 markdown now states the final axis map (**X = ML, Z = AP**); no "undecided" language, no
  "anterio-posterior" typo.
- Cell 27 now gives both figures — ML carries cos 27° = 89 %, AP carries sin 27° = 45 %, adding **in
  quadrature** (0.89² + 0.45² = 1): the 27° misalignment costs only 11 % of amplitude while parking
  45 % of the signal in an otherwise-unused channel. Small loss, large waste.
- Cell 29 markdown is now a complete sentence.
- Cell 28 now uses `np.degrees`, consistent with every other cell.
- Outputs are internally consistent as saved (cell 24 → AP axis = 2). Still run **Restart & Run All**
  before submitting a step, as a habit.

## Step 3 — plot the raw data — 3a COMPLETE ✅, 3b PENDING

**Done (cells 30–34):** a reusable `plot_raw(t0, t1)` two-panel viewer (acc above, gyro below, shared
x-axis, magnitudes overlaid); the whole-recording figure with six read-off observations (still
bookends; gravity present on the baseline; two turns identified by the *pair* tibia-gyro-rises /
ML-gyro-falls; stop–turn–resume intervals; once-per-stride ML periodicity; impact spikes + strap
ringing); and a zoomed 5–10 s steady-walking window with the rotation-invariant |a|, |ω| discussion.

**NEXT — 3b, the two measurements 3a deferred (cell 31 says "measured in 3b"):**

- **Stride period**, measured off the zoomed window rather than eyeballed: peak-to-peak spacing of the
  ML-gyro maxima, or a count of peaks over a known span. Sanity: it should land near the ~1.28 s that
  step 6's cadence (94 steps/min) implies.
- **Ringing frequency** of the post-impact oscillation: it is an upper bound on the bandwidth in which
  the recording represents leg motion, and therefore constrains the α you choose in step 4.

Notes carried forward (still true):

- The gait signal is the **ML channel (X)**. At 27° roll, 45 % of the sagittal-plane amplitude sits in
  Z, unused — a candidate improvement later (rotate the two channels back into the sagittal plane).
- The **still bookends** give an uncontaminated gravity vector (norm ≈ 9.81) — a sensor sanity check
  and the session-offset measurement from step 2. Worth actually computing in 3b.
- The **turns** live in the Y (tibia) gyro channel — yaw std 78 °/s against peaks of 361 °/s, so
  turning is brief and isolated, not spread through the recording. Step 6 thresholds on this.

---

## Step 1 — Load, and interrogate the clock

**Goal:** get `t`, a 3-column accelerometer array, and a 3-column gyroscope array into memory, then
answer three questions before you plot anything.

**Why this is first:** two of these three failures are invisible later and unrecoverable.

**Work out:**

1. Do the accelerometer and gyroscope files share a time base? Compare the two time columns
   elementwise, with a tolerance — floats are never exactly equal. If they don't match you have an
   alignment problem to solve before anything else.
2. **What is the actual sample rate?** Not what you set in the app — what the timestamps say.
   Compute the differences between consecutive timestamps and take the **median**, not the mean.
   Then think about why median rather than mean. (One dropped sample destroys a mean.)
3. **Was anything clipped?** Find the largest absolute value on any accelerometer axis and any gyro
   axis. Convert to g and to degrees per second. Compare against what a phone IMU can represent.

**Self-check:** sample rate should land near 100 Hz. Peak acceleration during walking should be
roughly 1.5–3 g and peak angular velocity roughly 300–500 °/s. If you see acceleration pinned at a
flat ceiling, the sensor saturated and that recording is dead.

**Also report:** median, 95th percentile and maximum of the sample interval in milliseconds. Look at
the spread. Ask yourself what this does and does not tell you about *when the physical sample was
taken* — that distinction is the entire latency chapter of your TFG, and you should be able to state
it in one sentence.

---

## Step 2 — Recover the mounting geometry from the data

**Goal:** work out, from the numbers alone, which axis ran up your shin and which axis is the
medio-lateral one. No protractor, no assumptions.

**Why:** you need to know which of six channels carries the signal, and this is also your check on
whether the strap did what the protocol asked. It's the first moment the recording tells you
something you didn't put into it.

**Work out:**

1. Average each accelerometer axis over the whole recording. Over tens of seconds, motion largely
   averages out and what's left is **gravity**. Which axis dominates? That axis is along your tibia.
2. The mean vector's magnitude should be a bit under 9.81. Why under, not over?
3. Take the angle between that axis and true vertical, using the dot product of the mean vector with
   the axis. Physically, what is that angle?
4. Compute the **standard deviation** of each gyro axis. Of the two **non-tibia** axes, the one with
   the larger std is the **medio-lateral (ML)** axis — the axis pointing sideways out of the leg,
   which sagittal-plane flexion/extension rotates *about*. Take the max over the non-tibia pair, not
   a blind `argmax` over all three: on a short corridor the turns load the tibia (yaw) axis heavily,
   so on a turn-heavy or long-hallway recording the yaw std can rival the ML std and `argmax` over all
   three would pick the wrong axis. (Run 1's margin is only 1.33×, so guard it with an assertion.) Why
   is standard deviation the right statistic here and the mean useless?
5. The third axis — the antero-posterior (AP) one, neither tibia nor ML — should be small. If it
   isn't, the phone was rolled about your shin and the sagittal-plane rotation is split across two
   channels. Estimate
   that roll angle from the ratio of the two standard deviations, with `arctan2`.
6. Look at the standard deviation of the **tibia-axis** gyro. That axis is yaw — turning. Keep the
   number in mind for step 5.

**Self-check:** one accelerometer axis near ±9.5, the other two small. One gyro axis clearly
dominant. Tibia tilt somewhere around 10–20°. Roll ideally under 10° now that you've fixed the strap.

---

## Step 3 — Plot the raw data, before touching it

**Goal:** two stacked subplots, shared x-axis, three accelerometer channels above, three gyro
channels below. Time in seconds on the x-axis.

**Why:** every processing decision you make afterwards has to be defensible by pointing at this
figure. Also, most data problems are visible here in five seconds and take an hour to find any other
way.

**Find in your own figure and be able to point at:**

- the still bookends at the start and end
- the once-per-stride repeating pattern in the dominant gyro channel
- the sharp impact spikes in the accelerometer, and the **fast ringing right after each one** — that
  is your phone and soft tissue resonating on the strap. Be ready to say why that's information
  about mount quality rather than noise to be filtered away
- the turns at the corridor ends, in the tibia-axis gyro channel

**Self-check:** you should be able to count strides by eye in a 5-second window and get a plausible
number.

---

## Step 4 — Write the only filter you're allowed

**Goal:** a function taking a signal and a coefficient α, returning a smoothed signal, where each
output depends only on the current input and the previous output.

**Why:** so that every smoothed trace you show can be reproduced by four lines of C on the target.

**Work out:**

1. Write the recurrence. It's one line inside a loop over samples. What do you initialise the first
   output to, and why does the choice barely matter after a few samples?
2. Run it on one gyro channel with α = 0.1, 0.3 and 0.8, and plot all three against the raw signal.
   Describe in words what α does. Then answer: **what does the smoothing cost you?** Look carefully
   at where the peaks sit in time, not just how smooth the trace is. That effect has a name, and it
   is a latency you have to account for.
3. Pick an α and justify the choice.

**Also write:** the circular error function. Given an estimated phase and a true phase, both in
[0, 1), return an error in [−0.5, 0.5). It is one line using the modulo operator. Test it on a case
that wraps — estimate 0.02 against truth 0.98 — and confirm you get +0.04 and not −0.96.

---

## Step 5 — Two-stage event detection

This is the intellectual core of the evening. Get the *order* right and it's easy; get it wrong and
it fails in a way that looks like it worked.

### 5a — Anchor on mid-swing

**Goal:** find the mid-swing instant of every stride.

**Why this event and not heel strike:** in the ML-axis gyro trace, mid-swing is a huge, isolated,
unmistakable maximum. Nothing else in the cycle comes close. It is the easiest event in the entire
signal, so you find it first and use it to constrain everything harder.

**Work out:**

1. Smooth the ML-axis gyro channel with your causal filter.
2. **Sign.** Depending on which way the phone faced, the swing excursion may be negative. Detect
   this from the data — compare the magnitudes of the maximum and minimum — and flip the signal so
   swing is positive. Do not hard-code a sign; it will change next time you strap the phone on.
3. Use `scipy.signal.find_peaks`. Two arguments matter: a **height** threshold and a **minimum
   distance** between peaks. Set height relative to a high percentile of the signal rather than an
   absolute number, so it transfers between recordings and speeds. Set distance from the shortest
   stride you consider physically possible — and remember `distance` is in *samples*, not seconds.

**Self-check:** number of peaks ≈ recording duration ÷ your stride time. Plot the peaks on the trace
and look at every one.

### 5b — Heel strike, anchored

**Goal:** for each mid-swing peak, find the heel strike that follows it.

**Why anchored:** here is the thing you have to be able to explain, because it's the interesting
finding from Run 1. **The largest acceleration in the gait cycle is not heel strike — it's
push-off**, at roughly 50–57 % of the cycle. If you peak-pick acceleration magnitude on its own,
you lock onto push-off about half the time, and your phase variable ends up offset by an
unpredictable fraction of a stride. Anchoring on an unambiguous kinematic event and then searching
only a physiologically plausible window afterwards removes that failure mode completely.

**Work out:**

1. Compute acceleration magnitude — the Euclidean norm across the three axes. Why the magnitude
   rather than one axis? (Two reasons. One is about the mount, one is about gravity.)
2. Smooth it causally.
3. For each mid-swing peak, search a fixed window *after* it for the largest value. Initial contact
   follows mid-swing by roughly 100–300 ms, so any window bracketing that is defensible; the
   reference values were produced with **[+80 ms, +450 ms]**, so use that if you want your Run 1
   numbers to match the reference table exactly. Convert those to samples using your measured rate,
   and handle the last peak, where the window runs off the end of the array.

**Self-check — and this one is important:** repeat the same window search for the **minimum of the
gyro signal** instead. That's a second heel-strike marker that shares no signal path with the
accelerometer impact. Compute the median and 95th percentile of the disagreement between the two
markers, in milliseconds.

**That disagreement is your event-timing uncertainty.** In Run 1 it was 30 ms median, 110 ms p95.
You must quote it beside any error figure you derive from these events, because an RMSE quoted
against a ground truth that is itself uncertain at the same magnitude is meaningless. Being the
person who volunteers this number is a large part of what separates a good TFG from an average one.

### 5d — Which marker is actually right? (Run 2 specific)

In **Run 2** the two markers do not agree at all: the impact marker fires *earlier* than the gyro
marker in 97 % of strides, median 50 ms, mean 100 ms. Expect that, and don't assume it's a bug.

The cause is centripetal acceleration, ω²r, which always points proximally along the segment and
therefore never averages out. Your gyro peaks near 7.4 rad/s in swing; at a distal mount r from the
knee is ~0.4 m, so that term reaches ~22 m/s² — comparable to the heel-strike shock itself. Taking
`argmax` of acceleration magnitude in the window finds the smooth swing-phase inertial hump rather
than the sharp contact transient. At a proximal mount r is ~0.15 m and the term is a quarter the
size, which is why Run 1 did not have this problem.

The same physics produces the DC offset you found in step 2, where mean acceleration along the tibia
axis exceeded gravity. One cause, two symptoms.

**What to do:**

1. Build the phase variable both ways and compare landmarks in step 9. Reference values for Run 2:

   | marker | pre-swing | toe-off | mid-swing | consistency |
   |---|---|---|---|---|
   | acceleration magnitude peak | 56 % | 67 % | 86 % | 0.173 |
   | gyro minimum | 50 % | 59 % | 75 % | 0.054 |

2. Then build a better impact detector rather than abandoning the accelerometer. The contact
   transient is a **sharp, broadband shock**; swing-phase inertial acceleration is smooth and
   low-frequency. Differentiate the acceleration magnitude to get jerk, or high-pass it causally,
   and the swing hump vanishes while the impact survives. Causal, cheap, implementable, and a better
   detector than either raw marker. Compare its landmarks against the table above.
3. Document *which* you chose and *why*, citing the landmark evidence. That reasoning matters more
   than the choice.

**The wider lesson:** moving the sensor distally improved your roll alignment and sharpened the true
impact, and simultaneously broke a detector that worked proximally. Detection method and sensor
placement are not independent choices. Very little of the literature says this out loud.

### 5c — Look at it

Plot a 6-second window: gyro with mid-swing peaks marked, acceleration magnitude with heel strikes
marked, vertical lines at each heel strike across both panels. Then actually look at it. Every
automated detection in this project gets eyeballed before its output is believed.

---

## Step 6 — Validate every stride

**Goal:** a list of strides — consecutive heel-strike pairs — that survive two physical rejection
tests, plus a count of what each test threw out.

**Why:** you deliberately recorded turns and still periods. If you average them in, your stride time
and every downstream number is fiction.

**Work out:**

1. **Duration.** Reject anything outside a plausible adult walking stride, roughly 0.8–1.8 s. Look
   at your rejects: pauses show up as absurd "strides" of several seconds.
2. **Turning.** For each stride, integrate the **tibia-axis** gyro over the stride — `np.trapezoid`.
   That gives you total yaw in radians. A straight-line stride nets near zero; a corridor-end turn
   nets a lot. Pick a threshold, defend it, and report how many strides it removed.
3. **Neighbours of a turn.** With a short hallway you turn every few seconds, and the stride *after*
   a turn is spent accelerating back to speed while the stride *before* one is spent decelerating.
   Neither is steady walking. Add a third rule: reject any stride adjacent to a rejected stride.
   Report how many this costs you — and note that you are trading sample count for homogeneity,
   which is a defensible choice you should be able to argue either side of.
4. Plot both: stride duration against stride index, and yaw per stride against stride index, with
   your thresholds drawn on. This figure is how you show an examiner that your dataset is clean
   rather than merely asserting it.
5. Report accepted stride count, mean, standard deviation, **coefficient of variation** (sd/mean as
   a percent), and cadence in steps per minute. Note that a stride is two steps.

**Self-check:** target 40+ accepted strides from the 120-second trial in a 10 m hallway. CV should be well under Run 1's
8.5 % now that you walked continuously — a few percent is normal for healthy steady walking. Cadence
should land somewhere around 90–120 steps/min. If it comes out near 45–60 you've counted strides as
steps or vice versa.

---

## Step 7 — Build the sawtooth

**Goal:** an array the same length as your time vector, holding phase from 0 to 1 across each
accepted stride and undefined elsewhere.

**Why:** this is the output variable of your entire TFG. Every estimator in your ladder exists to
predict this curve from the sensor stream alone.

**Work out:**

1. Initialise with NaN, not zero. Why does that distinction matter for both plotting and averaging?
2. For each accepted stride, fill the samples inside it with elapsed time divided by stride duration.
3. Plot the ML-axis gyro above and the phase below, sharing an x-axis.

**Then answer, in writing, in a markdown cell:** constructing this required knowing the time of the
*next* heel strike. A controller running on a leg does not have that. So what exactly is this curve,
and what is it not? Get this straight now — the distinction between ground truth and estimator is
the thing a viva will probe hardest, and it's where most students fall apart.

---

## Step 8 — E0, the honest control

**Goal:** implement the cheapest possible causal phase estimator and measure how wrong it is.

**The estimator:** time since the last heel strike, divided by the **previous** stride's duration,
clipped at 1. About ten floating-point operations per sample. No training, no model, no future
information.

**Work out:**

1. Implement it. The only subtlety is bookkeeping: for stride *i* you need the duration of stride
   *i−1*, so skip the first stride and skip any stride whose predecessor was rejected. Getting this
   wrong is the most common bug in the whole worksheet.
2. Why clip at 1? What does it mean physically when the clip activates?
3. Evaluate with your **circular** error function on samples where both truth and estimate exist.
   Report RMSE, MAE and max absolute error as percentages.
4. Plot truth and estimate together and find, by eye, where the error is worst. Then explain *why*
   it's worst there in terms of what E0 assumes.

**Self-check:** on steady continuous walking, expect meaningfully better than Run 1's 6.33 %, because
E0's single assumption — that this stride will last as long as the last one — is far more true when
you don't stop and turn. If you get a number wildly worse, suspect the stride-indexing bug in (1).

**Then write down why this estimator matters.** It's the bar. Every clever thing you build for the
next year has to beat ten FLOPs and no training on the same data with the same error function.
Plenty of published methods, honestly evaluated, barely do.

---

## Step 9 — Verify against textbook gait

**Goal:** prove your heel strikes are in the right place, using knowledge that came from outside your
own data.

**Why this is the real verification step:** everything up to here is internally consistent. It could
be internally consistent and wrong by half a cycle. Only external knowledge catches that.

**Work out:**

1. Build a stride-normalised overlay: resample each accepted stride onto a common 0–100 % grid — 101
   points, `np.interp` — and stack them into a 2D array. Plot every stride faintly, the mean
   heavily, and ±1 standard deviation as a band.
2. Quantify consistency: mean across-stride standard deviation divided by the amplitude of the mean
   waveform. Under 0.10 is clean.
3. From the **mean** waveform, locate three landmarks: the pre-swing minimum, the upward zero
   crossing after it (toe-off proxy), and the mid-swing maximum. Express each as a percentage of the
   cycle.

**Compare against Perry & Burnfield:**

| landmark | expected |
|---|---|
| pre-swing minimum | ~50–55 % |
| toe-off | ~60 % |
| mid-swing peak | ~75–80 % |
| stance / swing split | 60 / 40 |

**Understand why this test is powerful:** if your heel strikes were offset by half a cycle — the
classic failure — mid-swing would appear around 25 % instead of 76 %. Landing on the textbook values
is independent confirmation that your phase variable is aligned to the real gait cycle rather than to
some arbitrary repeating feature.

4. Repeat steps 1–3 for the **slow** and **fast** trials. Overlay the three mean waveforms on the
   same 0–100 % axis. Then look at the stride *durations* across the three trials, and at what
   happens to the shape when it's normalised. Something specific should click here about why an
   estimator that assumes a fixed gait frequency will fail, and why E2 is called an *adaptive*
   frequency oscillator.

---

## When you're done

`archive_run1/` holds Run 1's CSVs. Move my `gait_analysis.py`, `gait_cycle_worked.ipynb` and
`PROCEDURE_phyphox_gait.md` in there too, and **don't open them until you've finished your own
version.** Then read mine and list every place we differ. Differences are where the learning is —
some will be my arbitrary choices, and at least a few will be your code being better.

---

## Questions to be able to answer without notes

If you can answer these out loud, you own this work. These are close to what an examiner or Dr.
Sanz-Morère will actually ask.

1. Why acceleration *with* gravity and not without?
2. What's wrong with `filtfilt`, and what does your one-pole filter cost you instead?
3. Why is the largest acceleration peak in the cycle *not* heel strike?
4. Why anchor detection on mid-swing rather than on the impact?
5. What is your event-timing uncertainty, how did you measure it, and why does quoting it matter?
6. Why does phase error have to be computed circularly?
7. What does E0 assume, and under what conditions does that assumption break?
8. Your sawtooth used the next heel strike. Why is that legitimate for ground truth and illegitimate
   for an estimator?
9. Why is a stride-normalised overlay landing on textbook landmarks stronger evidence than a low RMSE?
10. Why can't this phone recording support a latency claim, no matter how clean it is?
11. Why must gait phase be monotonically increasing, and what happens on a real exoskeleton if it
    isn't?
12. What would you have to add to turn this into evidence rather than a demonstration?
