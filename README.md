<img width="864" height="1152" alt="image" src="https://github.com/user-attachments/assets/7b7949dd-541f-441e-9637-fce9b674be9e" />

# Morphs ReflexArcade
### *Ad-Free Commuter Brain & Millisecond Reaction Gym*

**Morphs ReflexArcade** is a distraction-free, zero-ad cognitive reaction suite engineered specifically for daily commuters, esports gamers, and focus enthusiasts. 

Most mobile reaction trainers are bogged down by 30-second unskippable video ads, predatory microtransactions, and cloud telemetry lag. **ReflexArcade** strips away the bloat: built purely on vanilla Web Standards (`performance.now()`, procedural Web Audio synths, and native haptics), it runs entirely client-side with instant tactile feedback, zero load times, and true offline privacy.

---

### 🕹️ The 5 Core Cognitive Arenas

1. **🚦 F1 Lights Out (Reaction Speed Benchmark)**
   * **The Challenge:** Emulates the official FIA Formula 1 starting gantry. Five red beacon towers illuminate sequentially at one-second intervals. After a randomized hold delay (1.0s to 3.4s), all lights extinguish simultaneously.
   * **The Mechanics:** Measures human visual latency down to 0.1 milliseconds. Tapping early triggers an immediate **False Start / Jump Start** penalty.
   * **Target:** Sub-200ms reaction times.

2. **🐵 Chimp Grid (Spatial Working Memory)**
   * **The Challenge:** Inspired by the famous cognitive research at Kyoto University testing Ayumu the chimpanzee. 
   * **The Mechanics:** Numbers $1\dots N$ scatter across a 5×5 matrix. The instant you tap "1", the remaining numbers vanish into blank tiles. You must tap the rest in ascending order entirely from short-term spatial memory. 
   * **Progression:** Scales across 9 difficulty tiers (from 4 tiles up to 12 simultaneous locations) with a 3-strike survival rule.

3. **🧠 Stroop Trap (Cognitive Interference & Inhibition)**
   * **The Challenge:** Based on the clinical Stroop effect discovered in neuroscience. A color word (e.g., "BLUE") flashes on screen, but its text is rendered in a conflicting ink color (e.g., RED).
   * **The Mechanics:** You must tap the button matching the **physical ink color**, actively suppressing your brain’s instinct to read the word. Includes a dynamic countdown bar that ramps up speed as your combo streak grows.

4. **⏱️ Blind 10.000s (Internal Biological Clock Calibration)**
   * **The Challenge:** Test your internal rhythm and temporal estimation.
   * **The Mechanics:** Press Start to launch the digital stopwatch. At exactly 3.000 seconds, the display blanks out into `??.???s`. Relying strictly on your mental metronome, tap Stop when you believe the clock has hit precisely 10.000 seconds.
   * **Grading:** Outputs exact positive/negative millisecond delta (e.g., `+0.042s` or `-0.118s`) and awards precision ranks from *Commuter Average* to *F1 Precision (Godlike)*.

5. **🔊 Sequence Simon (Audio-Visual Pattern Recall)**
   * **The Challenge:** Classic 4-quadrant tactile sequence trainer.
   * **The Mechanics:** Four vibrant quadrant pads flash and sound distinct musical pitch frequencies generated in real time. Memorize and repeat the procedural sequence as each round adds another step to the pattern.

---

### ⚡ Technical & Architectural Highlights

* **Pure Procedural Audio:** Zero external `.mp3` or `.wav` dependencies. All gantry beeps, success chimes, failure buzzes, and musical pitches are synthesized in mathematical real time using the native Web Audio API (sine, triangle, square, and sawtooth oscillators).
* **Hardware-Grade Timers:** Built entirely on `performance.now()` microsecond timestamps, bypassing standard JavaScript interval drifts for true millisecond-accurate reflex logging.
* **Tactile Haptic Feedback:** Embedded `navigator.vibrate()` calls provide subtle physical clicks on taps, success pulses, and distinct buzzer rumbles on penalties.
* **10-Theme WCAG AAA Palette + Mixer #11:** Includes custom OLED Stealth, Soft Slate, Matrix Green, Dracula Purple, Cyber Yellow, Blood Matrix, Nordic Frost, Solarized, and Amber, plus a **live Theme Mixer slider** with automatic contrast text flipping.
* **Safe Zone Top Buffer:** Integrated toggle for camera notches and punch-holes (`deadzone-active`) with hazard-stripe indicators.
* **Zero-Reload In-Memory Reset:** Complies strictly with the Morphs hot-reset standard—clears cached high scores, stops oscillators, and restores pristine states without ever refreshing the page.
