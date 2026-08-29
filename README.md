# 🏍️ Dune Runner

**Dune Runner** is a browser-based 3D motorcycle driving game set on an endless desert highway. Race through traffic, avoid crashes, chain near misses, and push your score as high as possible.

The game features multiple road modes, adjustable traffic density, customizable speed settings, a dynamic day/night cycle, sound controls, and persistent high scores.

---

## 🎮 How to Play

1. Click **Play** to start a run.
2. Accelerate and steer using the keyboard.
3. Stay on the road and avoid traffic.
4. Pass vehicles closely to build **Near Miss Combos**.
5. Keep driving to increase your score and distance.
6. Avoid collisions — crashing ends the run.
7. Try to beat your **Best Score**.

Your **Score**, **Distance**, and **Best Score** are displayed throughout the game.

---

## 🛣️ Game Modes

Choose your road layout before starting a run.

### One Way

- 3 lanes
- All traffic travels in the same direction
- No oncoming traffic

### Two Way

- 4 lanes total
- 2 lanes for your direction
- 2 lanes for oncoming traffic
- Opposing traffic is separated by a double yellow line

Your selected game mode is saved locally for your next session.

---

## ⚙️ Speed Limit

The speed setting can be customized from the start screen.

- Default: **80 km/h**
- Adjustable before starting a run
- Values outside the allowed range are automatically clamped

The speedometer displays the game's scaled speed while the underlying game systems use the actual physics speed.

---

## 🚗 Traffic Density

Use the **Traffic Density** slider to control how much traffic appears on the highway.

| Setting | Traffic |
|---|---|
| `0.2×` | Sparse |
| `0.5×` | Sparse |
| `< 1.0×` | Light |
| `1.0×` | Normal |
| `> 1.0×` | Heavy |
| `> 2.0×` | Extreme |

Higher traffic density means less room to maneuver and makes dodging vehicles more difficult.

Your selected traffic density is saved between sessions.

---

## 🏆 Scoring

Your score increases as you survive and travel down the highway.

The game tracks:

- **Score**
- **Distance**
- **Best Score**
- **Near Miss Combo**

Getting extremely close to another vehicle without colliding can trigger a **Near Miss Combo**.

The longer you survive and the more dangerous maneuvers you make, the higher you can push your score.

---

## 🌅 Day & Night Cycle

Dune Runner features a dynamic day/night cycle.

As your score increases, the environment smoothly transitions between daytime and nighttime.

The cycle changes:

- Sky
- Fog
- Lighting
- Ambient lighting
- Visibility

The environment transitions every **10,000 points**, creating alternating day and night sections during longer runs.

---

## 🚧 Traffic & Hazards

The highway is populated with randomly generated low-poly vehicles.

Depending on your game mode, traffic can include vehicles traveling in your direction as well as oncoming vehicles.

You may encounter warnings such as:

- **Danger — Traffic Ahead**
- **Crash Ahead — Change Lanes**
- **Hydroplaning — No Steering / Braking**

React quickly and avoid collisions to keep your run alive.

---

## 🎮 Controls

Dune Runner uses keyboard controls for driving.

| Key | Action |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake |
| `A` / `←` | Steer Left |
| `D` / `→` | Steer Right |
| Pause Button | Pause / Resume |
| 🔊 / 🔇 | Toggle Sound |

> Mouse and touch controls are not used for driving.

---

## ⏸️ Pause Menu

The game can be paused during a run.

Available options:

- **Resume** — Continue the current run
- **Restart** — Start a new run
- **Main Menu** — Return to the start screen

Pausing also suspends game audio.

---

## 💥 Game Over

Your run ends when you crash.

The Game Over screen displays:

- **Final Score**
- **Distance**
- **Best Score**
- **New Best Score** notification

You can then:

- **Restart** the game
- Return to the **Main Menu**

---

## 🥇 Best Score

Your highest score is stored using the browser's `localStorage`.

This allows your best score to remain available when you return to the game using the same browser.

Try to beat your record every run.

---

## 🎯 Goal

There are no traditional levels or stages.

The goal is simple:

> **Drive as far as possible.**  
> **Build the highest score you can.**  
> **Master the traffic.**  
> **Chain near misses.**  
> **Survive the highway.**  
> **Beat your Best Score.**

---

## 🛠️ Built With

- **HTML**
- **CSS**
- **JavaScript**
- **Three.js**
- **WebGL**
- Browser `localStorage`

Dune Runner uses a low-poly 3D environment rendered through an HTML canvas.

---

## 🌐 Platform

Dune Runner is a lightweight browser game designed to run directly in a modern web browser.

Three.js is loaded from a CDN with multiple fallback sources to improve reliability.

No installation or external game client is required.

---

## 📦 Running the Game

Download or clone the repository and open the HTML game in a modern browser.

```bash
git clone <repository-url>
cd dune-runner
