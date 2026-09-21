# Recording protocol — Run 2

Read this on your phone in the corridor. Nothing here needs a laptop.
Run 1 gave 10 usable strides out of 18. This protocol is designed to give 50+.

---

## Before you leave the flat

- Phone charged above 50 %
- A **tight** strap: elastic bandage, velcro cable strap, or a running armband. Not a pocket, not a
  loose phone holder.
- Pick the longest straight corridor you can walk without dodging people. 20–30 m is ideal.
  Somewhere you can walk for 90 s without stopping.

---

## Mount — fix the two problems from Run 1

1. **Low on the shin, not high.** Bottom edge of the phone about three or four finger-widths above
   the medial malleolus (the bony bump on the inside of your ankle), running up the leg.

   A phone is ~160 mm long and ~77 mm wide; the flat medial surface of the tibia is only a couple of
   centimetres across, so the phone *will* overhang posteriorly. Mounting low means that overhang
   lands on the Achilles/soleus tendon region, which barely changes shape. Mounting high — a hand's
   width below the kneecap — puts it on the belly of the gastrocnemius, which bulges through every
   push-off and drags the sensor with it.

   Two useful facts behind this. The shank is a rigid segment, so **angular velocity is the same
   anywhere along it** — the gyro signal your detection depends on barely cares where the phone sits,
   only whether it moves relative to bone. **Linear acceleration is not placement-invariant**: it
   scales with distance from the joint centre, so a distal mount gives sharper, larger impact spikes
   and a better heel-strike signal. Lower is better on both counts.
2. **Long axis of the phone runs up the shin**, top of the phone pointing at your knee. Sit it on
   the flat medial surface rather than balancing on the tibial crest, where a rigid phone rocks.
3. **Screen facing straight out sideways**, perpendicular to your direction of travel. In Run 1 the
   phone was rolled ~27° off this, which split the sagittal rotation across two gyro axes. Aim for
   the screen to face directly away from your other leg.
4. **Strap it until it hurts slightly, then one notch looser.** Tap the phone with a finger — if it
   wobbles against your leg, it is too loose. Every millimetre of wobble becomes ringing in the
   accelerometer.
5. **Do not re-strap between trials.** All three trials must share one mounting geometry, otherwise
   you cannot compare them. This is an experimental design decision, not laziness.

---

## phyphox setup

- Sensors: **Accelerometer** and **Gyroscope**, both logged in the same experiment so they share a
  clock. If your build has no combined logger, build a two-sensor experiment at `phyphox.org/editor`.
- Acceleration: **with g**. Not "without g" — that runs the phone's fusion pipeline, which has
  undocumented delay, and you also need gravity to recover the mount geometry.
- Rate: **fastest available**. Run 1 gave 100.5 Hz, which is plenty. Do not worry if you cannot
  set an exact number.
- Turn on "keep screen on" if that setting exists, so nothing throttles mid-recording.

---

## The three trials

Same mount, same corridor, three walking speeds. **Do not stop the recording mid-trial** — the
still periods and turns are data, and the analysis rejects them automatically.

| Trial | Speed | Duration |
|---|---|---|
| 1 | normal, comfortable | 120 s |
| 2 | deliberately slow, like strolling | 90 s |
| 3 | fast, not running | 120 s |

**Durations assume a short (~10 m) hallway.** A 10 m pass at normal speed lasts about 8 s and yields
roughly 7 strides, of which the first (accelerating), the last (decelerating) and the turn itself get
rejected. So you keep about 4 of every 7. The longer durations compensate. The fast trial needs the
most time because each pass is over quickest — about 5 s, of which only ~3 strides are steady.

### Turning, now that you'll be doing it every few seconds

- **Never stop walking.** Turn while moving, in a smooth arc, and continue. A stop-and-restart adds a
  full acceleration transient that the analysis has to throw away.
- **Always turn the same direction** — say, always to your left. Consistency makes the turns show up
  as a single clean cluster in the yaw detector instead of a scatter.
- **Don't pivot sharply on the spot.** A wide, deliberate turn is easier to identify and reject.
- Keep the walking speed within a trial as constant as you can. Short passes make this harder, which
  will show up as a higher stride-time CV. That's expected — and being able to explain *why* your CV
  is higher than a treadmill study's is worth more than having a low one.

**Each trial, in order:**

1. Start recording. **Stand completely still for 5 s.** Count it out loud.
2. Walk the corridor continuously. At each end, turn deliberately and keep walking.
3. At the end, **stand still for another 5 s** before stopping the recording.

Why the still bookends: 5 s of stillness gives you a free gravity reference (which way is down) and
a free gyroscope zero-rate reference (how much the gyro drifts when nothing is moving). Both are
real calibration data and both cost you ten seconds.

**A third reason, found in step 2 of the worksheet.** The tilt of the tibia axis away from gravity
during walking is the sum of three things: mount offset, the subject's resting shank inclination,
and the mean shin excursion over the gait cycle. An IMU cannot decompose that. The still segment
collapses it: whatever tilt you measure while standing is *session offset* — mount plus resting
anatomy, both fixed for that session — so the difference between the standing tilt and the walking
tilt gives you the mean gait excursion as a real kinematic number.

Two things this does **not** buy you. It does not separate mount offset from resting anatomy;
quiet standing is not vertical-shank, since the centre of mass sits ahead of the ankle and the
shank rests a few degrees dorsiflexed. Closing that needs information from outside the IMU — a
photograph, a goniometer, motion capture, or a functional calibration. And it is not an
anatomical-frame calibration; do not describe it as one. It is a session-fixed offset of known
usefulness and unknown composition.

Make the still segments **longer and more clearly marked** than in Run 1 — 5 s counted out loud,
with a deliberate pause before the first step so the boundary is unambiguous in the trace.

Why three speeds: the gait cycle gets shorter as you walk faster, so the phase *rate* changes. Once
you see that in your own data, the adaptive frequency oscillator — E2, the estimator that tracks a
changing gait frequency — stops being an equation and becomes an obvious idea.

---

## Before you take the strap off

Check these while you are still standing there, because coming back is expensive:

- Each recording ran roughly the duration you intended.
- The phyphox live graph showed a clear, repeating once-per-step pattern while you walked.
- Three separate recordings exist.

---

## Export

- Export each as **CSV (comma, decimal point)**.
- Unzip on the laptop.
- Rename so you can never confuse them:
  `acc_run2_normal.csv`, `gyro_run2_normal.csv`, `acc_run2_slow.csv`, and so on.
- Keep them in this folder.

---

## One thing not to delete

Run 1's two CSV files are the only recording you have of stop-start walking with turns in it. That
makes them a useful contrast case later — "here is what the detector does when the walking is
messy" is a real result. I copied them to `archive_run1/`. Delete the scripts and figures if you
want a clean slate, but keep those two files.
