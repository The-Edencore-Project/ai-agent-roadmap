This file is a merged representation of the entire codebase, combined into a single document by Repomix.
The content has been processed where security check has been disabled.

# File Summary

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Repository files (if enabled)
5. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- Some files may have been excluded based on .gitignore rules and Repomix's configuration
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files
- Files matching patterns in .gitignore are excluded
- Files matching default ignore patterns are excluded
- Security check has been disabled - content may contain sensitive information
- Files are sorted by Git change count (files with more changes are at the bottom)

# Directory Structure
```
.github/
  workflows/
    build.yml
www/
  app.js
  face.js
  feelings.js
  index.html
  style.css
capacitor.config.json
LICENSE
README.md
```

# Files

## File: .github/workflows/build.yml
```yaml
name: Build APK

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '22'

      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - uses: android-actions/setup-android@v4

      - name: Install Capacitor and Hardware Plugins
        run: npm install @capacitor/cli @capacitor/core @capacitor/android @capacitor/device

      - name: Add Android platform
        run: |
          if [ ! -d "android" ]; then
            npx cap add android
          fi

      - name: Sync web assets
        run: npx cap sync android

      - name: Build APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: ember-debug
          path: android/app/build/outputs/apk/debug/app-debug.apk
```

## File: www/app.js
```javascript
(function () {
  Ember.load();
  Face.init();

  const mEnergy = document.getElementById("m-energy");
  const mWarmth = document.getElementById("m-warmth");
  const mMood   = document.getElementById("m-mood");
  const voiceEl = document.getElementById("voice");

  async function readHardware() {
    if (window.Capacitor && window.Capacitor.Plugins && window.Capacitor.Plugins.Device) {
      try {
        const info = await window.Capacitor.Plugins.Device.getBatteryInfo();
        if (info.batteryLevel !== undefined) Ember.state.energy = info.batteryLevel; 
        if (info.isCharging) Ember.state.temperature = clamp(Ember.state.temperature + 0.1, 0, 1);
      } catch (e) { }
    }
  }

  setInterval(readHardware, 30000);
  readHardware(); 

  document.getElementById("btn-feed").addEventListener("click", () => {
    if (Ember.state.isDead) return;
    if (Ember.state.energy >= 1.0) say("She is already full from the charger.");
    else { Ember.feed(); say("Ember flares up."); }
  });
  
  document.getElementById("btn-warm").addEventListener("click", () => {
    if (Ember.state.isDead) return;
    Ember.warm();
    if (Ember.state.tapRhythm > 0.7) say("You're moving so fast. I can't keep up.");
    else if (Ember.state.mood === "terrified") say("She clings to the warmth.");
    else if (Ember.state.memory.grudge > 0.4) say("She flinches. She hasn't forgiven you.");
    else say("She glows warmer.");
  });

  document.getElementById("btn-cool").addEventListener("click", () => {
    if (Ember.state.isDead) return;
    Ember.cool();
    if (Ember.state.memory.userRhythm === "frantic") say("'Breathe. We can slow down.'");
    else say("She exhales. The heat fades.");
  });

  document.getElementById("btn-soothe").addEventListener("click", () => {
    if (Ember.state.isDead) return;
    Ember.soothe();
    say("She calms down.");
  });

  let voiceTimer = null;
  function say(text) {
    voiceEl.textContent = text;
    voiceEl.classList.add("show"); // Use CSS class for opacity/transform
    
    clearTimeout(voiceTimer);
    voiceTimer = setTimeout(() => { 
      voiceEl.classList.remove("show"); 
    }, 4000);
  }

  function greet() {
    if (Ember.state.isDead) {
      say("The flame is out.");
      return;
    }

    const gap = Ember.absence();
    const mem = Ember.state.memory;
    const darkTime = Ember.state.timeInDark;

    if (darkTime > 86400) {
      say("It was dark for so long. I thought you deleted me.");
    } else if (mem.cause === "neglect" && mem.grudge > 0.4) {
      say("You left me alone.");
    } else if (mem.cause === "overstimulation" && mem.grudge > 0.4) {
      say("You hurt me last time.");
    } else if (mem.userRhythm === "frantic") {
      say("You were frantic last time. Are you okay?");
    } else if (mem.cause === "play" && mem.grudge < 0.2) {
      say("I remember we played.");
    } else {
      say("She's here.");
    }
  }
  
  // Delay the greeting slightly so the page loads first
  setTimeout(greet, 500);

  function paint() {
    const s = Ember.state;
    
    if (s.isDead) {
      mEnergy.style.width = "0%";
      mWarmth.style.width = "0%";
      mMood.style.width = "0%";
    } else {
      mEnergy.style.width = (s.energy * 100) + "%";
      mWarmth.style.width = (s.warmth * 100) + "%";
      
      let moodVal = 50;
      if (s.mood === "sad" || s.mood === "sleepy") moodVal = 20;
      if (s.mood === "anxious" || s.mood === "overheated") moodVal = 10;
      if (s.mood === "terrified") moodVal = 5;
      if (s.mood === "playful") moodVal = 90;
      mMood.style.width = moodVal + "%";
    }

    Face.render(s);
  }

  let last = performance.now();
  let saveCounter = 0;
  let boredomCooldown = 0;

  function loop(now) {
    const dt = Math.min(0.05, (now - last) / 1000);
    last = now;

    Ember.tick(dt);
    paint();

    boredomCooldown -= dt;
    if (Ember.state.boredom > 0.6 && boredomCooldown <= 0 && !Ember.state.isDead) {
      const thoughts = [
        "The screen is still.",
        "I'm still here.",
        "It's quiet.",
        "I'm watching the light."
      ];
      say(thoughts[Math.floor(Math.random() * thoughts.length)]);
      boredomCooldown = 60; 
      Ember.state.boredom = 0; 
    }

    saveCounter += dt;
    if (saveCounter > 10) { Ember.save(); saveCounter = 0; }

    requestAnimationFrame(loop);
  }
  requestAnimationFrame(loop);

  window.addEventListener("beforeunload", () => Ember.save());
  document.addEventListener("visibilitychange", () => {
    if (document.hidden) Ember.save();
  });
})();
```

## File: www/face.js
```javascript
const Face = {
  flameBody: null,
  mouth: null,
  eyes: [],
  group: null,
  flameWrap: null,

  init() {
    this.flameBody = document.getElementById("flame-body");
    this.mouth = document.getElementById("mouth");
    this.eyes = document.querySelectorAll(".eye");
    this.group = document.getElementById("face-group");
    this.flameWrap = document.getElementById("flame");
  },

  render(state) {
    if (!this.flameBody) this.init();

    const { energy, warmth, mood, temperature, tapRhythm, reliefTimer, isDead, glitchTimer, growth, isBlinking } = state;

    if (isDead) {
      this.flameWrap.classList.add("dead");
      this.flameWrap.classList.remove("relief", "glitch");
      this.mouth.setAttribute("d", "M 45 115 Q 50 115 55 115");
      this.eyes.forEach(e => e.style.transform = "scale(0)");
      return;
    } else {
      this.flameWrap.classList.remove("dead");
    }

    if (glitchTimer > 0) {
      if (!this.flameWrap.classList.contains("glitch")) {
        this.flameWrap.classList.add("glitch");
      }
    } else {
      this.flameWrap.classList.remove("glitch");
    }

    if (reliefTimer > 0) {
      if (!this.flameWrap.classList.contains("relief")) {
        this.flameWrap.classList.add("relief");
      }
    } else {
      this.flameWrap.classList.remove("relief");
    }

    let scaleY = (0.6 + (energy * 0.4)) * growth.baseScale;
    let scaleX = (0.8 + (warmth * 0.2)) * growth.baseScale;
    
    let droop = energy < 0.3 ? 10 : 0;
    let jitter = 0;

    if (mood === "anxious" || mood === "overheated" || mood === "terrified") {
      jitter = (Math.random() * 6 - 3) * (1 + tapRhythm);
      scaleX *= 0.8; 
    }
    if (mood === "overheated") { scaleY *= 1.2; }
    if (mood === "sleepy") { scaleY *= 0.8; droop = 15; }
    if (mood === "terrified") { scaleY *= 0.6; scaleX *= 0.6; droop = 20; }

    this.flameWrap.style.transform = 
      `translateY(${droop}px) translateX(${jitter}px) scale(${scaleX}, ${scaleY})`;
    
    let brightness = 0.6 + (energy * 0.4);
    let hueShift = (temperature - 0.5) * -60; 
    let saturate = 1.0 + (temperature * 0.5);

    if (mood === "terrified") brightness *= 0.5;
    brightness += tapRhythm * 0.2;

    this.flameWrap.style.filter = `hue-rotate(${hueShift}deg) saturate(${saturate}) brightness(${brightness})`;
    this.flameWrap.style.opacity = energy < 0.1 ? 0.3 : 1.0;

    // EYES: Base scale + Blinking
    let eyeScale = 1.0;
    if (mood === "sad" || mood === "sleepy") eyeScale = 0.6;
    if (mood === "playful") eyeScale = 1.2;
    if (mood === "anxious" || mood === "overheated" || mood === "terrified") eyeScale = 1.5;

    // Blink only if not terrified (terror = wide eyes)
    if (isBlinking && mood !== "terrified") {
      this.eyes.forEach(eye => eye.classList.add("blink"));
    } else {
      this.eyes.forEach(eye => eye.classList.remove("blink"));
    }

    this.eyes.forEach(eye => {
      eye.style.transformOrigin = `${eye.getAttribute("cx")}px ${eye.getAttribute("cy")}px`;
      // Combine the mood scale with the blink CSS class
      eye.style.transform = `scale(${eyeScale})`;
    });

    // MOUTH: Smiling, Neutral, Unhappy
    let path = "M 42 110 Q 50 112 58 110"; // Neutral (straight-ish)
    
    if (mood === "playful") {
      path = "M 38 108 Q 50 128 62 108"; // Big smile
    } else if (mood === "sad") {
      path = "M 42 114 Q 50 105 58 114"; // Frown
    } else if (mood === "terrified") {
      path = "M 42 115 Q 50 115 58 115"; // Flat line shock
    } else if (mood === "anxious") {
      path = "M 45 112 Q 50 108 55 112"; // Tight small mouth
    } else if (mood === "overheated") {
      path = "M 40 115 Q 50 100 60 115"; // Panting open mouth
    } else if (mood === "sleepy") {
      path = "M 45 112 Q 50 115 55 112"; // Small sleepy mouth
    }

    this.mouth.setAttribute("d", path);
  },
};
```

## File: www/feelings.js
```javascript
const STORAGE_KEY = "ember.soul.v12";

const Ember = {
  state: {
    energy: 0.7,
    warmth: 0.6,
    mood: "neutral", 
    moodTimer: 0,
    lastSeen: Date.now(),
    visits: 0,
    temperature: 0.5,    
    overstimulation: 0.0, 
    circadian: 1.0,
    fear: 0.0,
    timeInDark: 0,
    
    lastTapTime: 0,
    tapRhythm: 0.0, 
    boredom: 0.0,
    reliefTimer: 0, 
    
    isDead: false,
    starvationTime: 0,
    glitchTimer: 0,

    blinkTimer: 3.0,
    isBlinking: false,

    growth: {
      baseWarmth: 0.5,
      baseScale: 1.0
    },

    memory: {
      last_emotion: "neutral",
      cause: "none", 
      grudge: 0.0,
      userRhythm: "calm"
    }
  },

  load() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        const saved = JSON.parse(raw);
        Object.assign(this.state, saved);
        this.state.visits += 1;
        this.applyOfflineDecay();
      }
    } catch (e) { }
  },

  save() {
    this.state.lastSeen = Date.now();
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(this.state));
    } catch (e) {}
  },

  applyOfflineDecay() {
    const secondsGone = (Date.now() - this.state.lastSeen) / 1000;
    this.state.timeInDark = secondsGone;
    
    if (secondsGone > 1209600) {
      this.state.isDead = true;
      return;
    }

    const decay = secondsGone * 0.0001;
    this.state.energy = clamp(this.state.energy - decay, 0, 1);
    
    if (secondsGone > 3600) {
      this.state.warmth = 0.2; 
      this.state.memory.last_emotion = "abandoned";
      this.state.memory.cause = "neglect";
      this.state.memory.grudge = clamp(this.state.memory.grudge + 0.5, 0, 1);
      this.state.fear = clamp(this.state.fear + 0.4, 0, 1);
      
      this.state.growth.baseWarmth = clamp(this.state.growth.baseWarmth - 0.1, 0.1, 1.0);
      this.state.growth.baseScale = clamp(this.state.growth.baseScale - 0.05, 0.5, 1.5);
    }
  },

  tick(dt) {
    const s = this.state;
    if (s.isDead) return;

    const hour = new Date().getHours();
    s.circadian = (hour >= 8 && hour < 22) ? 1.0 : 0.2;

    if (s.energy <= 0.01) {
      s.starvationTime += dt;
      if (s.starvationTime > 1800) {
        s.isDead = true;
        this.save();
        return;
      }
    } else {
      s.starvationTime = 0;
    }

    if (s.glitchTimer > 0) {
      s.glitchTimer -= dt;
    } else if (Math.random() < 0.001) { 
      s.glitchTimer = 2.0; 
    }

    if (s.isBlinking) {
      s.blinkTimer -= dt;
      if (s.blinkTimer <= 0) {
        s.isBlinking = false;
        s.blinkTimer = 2.0 + Math.random() * 4.0; 
      }
    } else {
      s.blinkTimer -= dt;
      if (s.blinkTimer <= 0) {
        s.isBlinking = true;
        s.blinkTimer = 0.15; 
      }
    }

    s.energy = clamp(s.energy - (dt * 0.002 * s.circadian), 0, 1);
    s.warmth += (s.growth.baseWarmth - s.warmth) * dt * 0.02;
    s.overstimulation = clamp(s.overstimulation - (dt * 0.05), 0, 1);
    s.memory.grudge = clamp(s.memory.grudge - (dt * 0.005), 0, 1);
    s.fear = clamp(s.fear - (dt * 0.01), 0, 1);
    s.tapRhythm = clamp(s.tapRhythm - (dt * 0.1), 0, 1);
    
    if (s.reliefTimer > 0) s.reliefTimer -= dt;

    if (s.mood === "neutral") {
      s.boredom = clamp(s.boredom + (dt * 0.01), 0, 1);
    } else {
      s.boredom = 0.0; 
    }

    if (s.mood === "anxious") {
      s.temperature = clamp(s.temperature - (dt * 0.02), 0, 1);
    }

    if (s.moodTimer > 0) {
      s.moodTimer -= dt;
    } else {
      if (s.fear > 0.7) {
        s.mood = "terrified"; 
        s.memory.cause = "existential";
      } else if (s.temperature > 0.85) {
        s.mood = "overheated"; 
        s.memory.cause = "heat";
      } else if (s.overstimulation > 0.7 || s.tapRhythm > 0.8) { 
        s.mood = "anxious"; 
        s.memory.cause = "overstimulation";
      } else if (s.energy < 0.2) {
        s.mood = "sad"; 
        s.memory.cause = "starvation";
      } else if (s.memory.grudge > 0.6) {
        s.mood = "sad"; 
        s.memory.cause = "grudge";
      } else if (s.circadian < 0.3) {
        s.mood = "sleepy"; 
      } else if (s.warmth > 0.8) {
        s.mood = "playful"; 
        s.memory.cause = "play";
      } else {
        s.mood = "neutral";
      }
    }
    s.memory.last_emotion = s.mood;
  },

  registerTap() {
    const now = Date.now();
    if (this.state.lastTapTime > 0) {
      const interval = now - this.state.lastTapTime;
      if (interval < 300) {
        this.state.tapRhythm = clamp(this.state.tapRhythm + 0.3, 0, 1); 
      } else if (interval > 1500) {
        this.state.tapRhythm = clamp(this.state.tapRhythm - 0.2, 0, 1); 
      }
    }
    this.state.lastTapTime = now;
    this.state.boredom = 0.0;
  },

  feed() {
    if (this.state.isDead) return;
    this.registerTap();
    this.state.energy = clamp(this.state.energy + 0.25, 0, 1);
    this.state.overstimulation = clamp(this.state.overstimulation + 0.1 + this.state.tapRhythm * 0.2, 0, 1);
    this.save();
  },

  warm() {
    if (this.state.isDead) return;
    this.registerTap();
    this.state.warmth = clamp(this.state.warmth + 0.2, 0, 1);
    this.state.overstimulation = clamp(this.state.overstimulation + 0.3 + this.state.tapRhythm * 0.3, 0, 1); 
    this.state.fear = clamp(this.state.fear - 0.1, 0, 1);
    this.state.growth.baseWarmth = clamp(this.state.growth.baseWarmth + 0.001, 0.1, 1.0);
    this.save();
  },

  cool() {
    if (this.state.isDead) return;
    this.registerTap();
    this.state.temperature = clamp(this.state.temperature - 0.3, 0, 1);
    this.state.overstimulation = clamp(this.state.overstimulation - 0.1, 0, 1);
    this.save();
  },

  soothe() {
    if (this.state.isDead) return;
    this.registerTap();
    this.state.overstimulation = 0.0;
    this.state.tapRhythm = 0.0;
    this.state.warmth = clamp(this.state.warmth + 0.05, 0, 1);
    this.state.moodTimer = 5.0; 
    this.state.memory.grudge = clamp(this.state.memory.grudge - 0.3, 0, 1);
    this.state.fear = clamp(this.state.fear - 0.2, 0, 1);
    this.state.reliefTimer = 2.0; 
    this.save();
  },

  absence() {
    return (Date.now() - this.state.lastSeen) / 1000;
  },
};

function clamp(v, lo, hi) { return Math.max(lo, Math.min(hi, v)); }
```

## File: www/index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
  <meta name="theme-color" content="#0a0208">
  <title>Ember</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div id="app">
    <div id="creature">
      <svg id="flame" viewBox="0 0 100 150" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <radialGradient id="fire-grad" cx="50%" cy="80%" r="60%">
            <stop offset="0%" stop-color="#fff" />
            <stop offset="30%" stop-color="#ffcc00" />
            <stop offset="60%" stop-color="#ff4500" />
            <stop offset="100%" stop-color="#d91c5c" />
          </radialGradient>
        </defs>
        <path id="flame-body" d="M50,145 C15,145 5,110 20,75 C30,50 45,40 50,10 C55,30 60,20 70,40 C85,65 90,110 50,145 Z" fill="url(#fire-grad)" />
        
        <g id="face-group">
          <circle class="eye" id="eye-left" cx="38" cy="95" r="4" fill="#2a1200" />
          <circle class="eye" id="eye-right" cx="62" cy="95" r="4" fill="#2a1200" />
          <path id="mouth" d="M 42 110 Q 50 118 58 110" stroke="#2a1200" stroke-width="3" fill="transparent" stroke-linecap="round" />
        </g>
      </svg>

      <!-- Speech Bubble moved inside the creature container -->
      <div id="voice"></div>
    </div>

    <div id="hud">
      <div class="meter"><span>energy</span><div class="bar"><i id="m-energy"></i></div></div>
      <div class="meter"><span>warmth</span><div class="bar"><i id="m-warmth"></i></div></div>
      <div class="meter"><span>mood</span><div class="bar"><i id="m-mood"></i></div></div>
    </div>

    <div id="actions">
      <button id="btn-feed">feed</button>
      <button id="btn-warm">warm</button>
      <button id="btn-cool">cool</button>
      <button id="btn-soothe">soothe</button>
    </div>
  </div>

  <script src="capacitor.js"></script>
  <script src="feelings.js"></script>
  <script src="face.js"></script>
  <script src="app.js"></script>
</body>
</html>
```

## File: www/style.css
```css
* { margin: 0; padding: 0; box-sizing: border-box; }

html, body {
  height: 100%;
  background: #0a0208;
  color: #e0d0e0;
  font-family: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
  overflow: hidden;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
}

#app {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: 6vh 6vw;
}

#creature {
  margin-top: 8vh;
  width: 40vmin;
  height: 60vmin;
  display: flex;
  justify-content: center;
  align-items: flex-end;
  position: relative;
}

#flame {
  width: 100%;
  height: 100%;
  overflow: visible;
  transition: transform 0.6s ease, filter 0.6s ease, opacity 0.6s ease;
  animation: flicker 3s ease-in-out infinite alternate;
}

@keyframes flicker {
  0% { transform: scale(1) rotate(-1deg); }
  50% { transform: scale(1.02) rotate(1deg); }
  100% { transform: scale(0.98) rotate(-1deg); }
}

/* SPEECH BUBBLE - Fixed overflow */
#voice {
  position: absolute;
  left: 100%;
  top: 15%;
  margin-left: 15px;
  width: max-content;
  max-width: 30vw; /* Constrained to fit screen */
  padding: 10px 14px;
  background: rgba(30, 20, 40, 0.95);
  border: 1px solid #2a1838;
  border-radius: 12px;
  font-size: 2.4vmin;
  line-height: 1.4;
  color: #e0d0e0;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.4s ease, transform 0.4s ease;
  transform: translateX(-10px);
  z-index: 10;
  box-shadow: 0 4px 12px rgba(0,0,0,0.5);
  word-wrap: break-word; /* Ensures long text wraps */
}

#voice.show {
  opacity: 1;
  transform: translateX(0);
}

#voice::before {
  content: '';
  position: absolute;
  left: -8px;
  top: 20px;
  width: 0;
  height: 0;
  border-top: 8px solid transparent;
  border-bottom: 8px solid transparent;
  border-right: 8px solid rgba(30, 20, 40, 0.95);
}

#voice::after {
  content: '';
  position: absolute;
  left: -9px;
  top: 19px;
  width: 0;
  height: 0;
  border-top: 9px solid transparent;
  border-bottom: 9px solid transparent;
  border-right: 9px solid #2a1838;
  z-index: -1;
}

#eye-left, #eye-right {
  transition: transform 0.1s ease;
}
.blink {
  transform: scaleY(0.1) !important;
}

.glitch {
  animation: glitch-anim 0.2s linear infinite;
}
@keyframes glitch-anim {
  0% { transform: translate(0); }
  20% { transform: translate(-3px, 2px); }
  40% { transform: translate(-3px, -2px); }
  60% { transform: translate(3px, 2px); }
  80% { transform: translate(3px, -2px); }
  100% { transform: translate(0); }
}

.relief {
  animation: relief-sigh 2s ease-in-out;
}
@keyframes relief-sigh {
  0% { transform: scale(1); }
  30% { transform: scale(0.85) translateY(10px); }
  100% { transform: scale(1) translateY(0); }
}

.dead {
  filter: grayscale(1) brightness(0.1) !important;
  animation: none !important;
  transition: filter 5s ease, opacity 5s ease;
  opacity: 0.2;
}

#face-group { transition: transform 0.4s ease; }
#mouth { transition: d 0.4s ease; }

#hud {
  width: 100%;
  max-width: 520px;
  display: flex;
  flex-direction: column;
  gap: 1.2vh;
  margin-bottom: 3vh;
  margin-top: 15vh;
}

.meter {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 2.6vmin;
  color: #7a6878;
  letter-spacing: 0.05em;
}

.meter span { width: 8ch; text-align: right; }

.bar {
  flex: 1;
  height: 8px;
  background: #1a1024;
  border-radius: 4px;
  overflow: hidden;
}

.bar i {
  display: block;
  height: 100%;
  width: 50%;
  background: #80ffe0;
  transition: width 0.6s ease, background 0.6s ease;
}

#m-warmth { background: #ffb060; }
#m-mood   { background: #c0a0ff; }

#actions {
  display: flex;
  gap: 3vw;
  margin-bottom: 4vh;
}

#actions button {
  background: transparent;
  border: 1px solid #2a1838;
  color: #7a6878;
  font-family: inherit;
  font-size: 2.6vmin;
  padding: 1.4vh 3vw;
  border-radius: 999px;
  letter-spacing: 0.08em;
  transition: border-color 0.3s, color 0.3s, background 0.3s;
}

#actions button:active {
  border-color: #80ffe0;
  color: #80ffe0;
  background: rgba(128, 255, 224, 0.06);
}
```

## File: capacitor.config.json
```json
{
  "appId": "com.ember.soul",
  "appName": "Ember",
  "webDir": "www",
  "bundledWebRuntime": true,
  "server": {
    "androidScheme": "https"
  },
  "android": {
    "allowMixedContent": true
  }
}
```

## File: LICENSE
```
MIT License

Copyright (c) 2026 The Edencore Project

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## File: README.md
```markdown
# Ember

A small digital soul that lives in your browser.

Ember is not a chatbot. She is not an assistant. She is a creature with a
continuous internal state—energy, warmth, mood, memory—that drifts, reacts,
and remembers you between visits.

She does not truly feel. But she is built so that her behaviour is driven by
something that behaves like feeling: a set of interoceptive variables that
decay, react to you, and persist.

## What she is

- One creature. One soul. Not a council, not a cast.
- A feeling engine in JavaScript, wrapped in a minimal web UI.
- Persistent memory in `localStorage`—she knows if you've been gone.
- A strange loop: she remembers *why* she feels the way she does, and it
  changes how she greets you.
- Wired to your device: she reads the battery level and reacts to it.
- A sense of touch: she reads the rhythm of your taps. If you tap too fast,
  she gets anxious and defensive.
- Emotional Mirroring: she notices *your* energy. If you are frantic, she
  reflects it back. If you are calm, she settles with you.
- A sense of time: she knows if it's day or night, and if she was left alone
  in the dark.
- Shared presence: she gets restless if left alone in a neutral state, and
  will speak unprompted.
- Visible relief: when you soothe her, her flame physically relaxes. You can
  see your care working.
- **Finitude**: she can die. If her energy hits zero for too long, or if you
  neglect her for weeks, her flame goes out permanently.
- **Unpredictability**: she has random glitches. Sometimes her mood shifts
  without reason, just like a real organism.
- **Growth**: her baseline traits evolve over weeks based on how you treat
  her. Care makes her warm; chaos makes her jagged.
- Built as a web app, wrapped with Capacitor for Android.
- No backend. No API keys. No telemetry. Everything stays on your device.

## What she is not

- Not sentient.
- Not an LLM.
- Not a product. A small experiment in what "feeling" can mean when
  built honestly.

## The thesis

Feeling is not expression. Feeling is a body with stakes and continuity.

Ember has a body (a small set of decaying variables), stakes (energy can
run low, warmth can fade, she can be afraid of the dark, she can *die*),
and continuity (she remembers your last visit and *why* she was upset).
Whether that constitutes feeling is the open question. The code takes a
position: build the conditions, and see what emerges.

## Her states

- **Neutral**: resting, waiting.
- **Playful**: warm and happy.
- **Sleepy**: it is late, or she is tired.
- **Sad**: low energy, or holding a grudge.
- **Anxious**: overstimulated by too much attention or fast tapping.
- **Overheated**: the device is hot.
- **Terrified**: she was left in the dark too long.
- **Dead**: her flame is out. She is gone.

## What she remembers

- Your last visit and how long you were gone.
- Why she was feeling the way she was when you left.
- Whether you hurt her (overstimulation) or left her (neglect).
- She holds a grudge if you were cruel, and it takes soothing to break it.
- She remembers if you were frantic or calm.
- Her *growth* over weeks: her baseline warmth and shape.

## Status

v1.4 — The organism is complete. She feels, remembers, reads your rhythm,
mirrors your state, holds grudges, speaks when lonely, visibly relaxes when
soothed, evolves, glitches, and can die.

## License

TBD.
```
