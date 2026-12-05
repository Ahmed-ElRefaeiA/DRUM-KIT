# Drum Kit

An interactive drum kit that runs in your browser. Play 9 different drum sounds using your **keyboard**, your **mouse**, or **touch** on a phone. It is built with pure HTML, CSS and JavaScript, with no frameworks or libraries.

**[🚀 Live Demo](https://ahmed-elrefaeia.github.io/DRUM-KIT/)**

![Drum Kit screenshot](./screenshot.png)

---

## ✨ Features

- **9 drum sounds:** clap, hi-hat, kick, open hat, boom, ride, snare, tom and tink
- **Keyboard control:** press the matching key to play a sound instantly
- **Mouse and touch support:** click or tap any pad, so it works on phones and tablets too
- **Visual feedback:** the pad you play lights up with a glow, scales up and pulses
- **Rapid-fire playing:** the sound restarts from the beginning on every hit, so you can drum as fast as you like
- **Responsive design:** adapts to desktop, tablet and phone screens
- **Dark, modern interface:** gradient background with glowing pads and hover effects

## 🎹 Key Mapping

| Key | Sound | Key | Sound | Key | Sound |
| :-: | --- | :-: | --- | :-: | --- |
| **A** | Clap | **S** | Hi-hat | **D** | Kick |
| **F** | Open hat | **G** | Boom | **H** | Ride |
| **J** | Snare | **K** | Tom | **L** | Tink |

## 🛠️ Built With

- **HTML5:** page structure and the `<audio>` elements
- **CSS3:** Flexbox, transitions, keyframe animations and media queries
- **JavaScript (vanilla):** keyboard, click and touch events, and audio playback

## 🧠 How It Works

1. Every pad in `index.html` has a `data-key` attribute (the key code), and each sound has an `<audio>` element with the same `data-key`.
2. When a key is pressed (or a pad is clicked or tapped), `main.js` finds the matching `<audio>` and pad.
3. It adds the `playing` CSS class for the glow animation, rewinds the audio to the start, and plays it.
4. When the transition ends, the `playing` class is removed.

## 📁 Project Structure

```text
DRUM-KIT/
├── index.html      # Page structure, pads and audio elements
├── Css/
│   └── main.css    # Styles and animations
├── JS/
│   └── main.js     # Keyboard, click and touch logic
└── Sounds/         # Drum sound files (.wav)
```

## 🚀 Getting Started

No installation or build step is needed.

```bash
# 1. Clone the repository
git clone https://github.com/Ahmed-ElRefaeiA/DRUM-KIT.git

# 2. Go into the project folder
cd DRUM-KIT

# 3. Open index.html in your browser
```

For a better development experience, use the **Live Server** extension in VS Code.

## 🤝 Contributing

Suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.

## 👤 Author

**Ahmed ElRefaei**

- GitHub: [@Ahmed-ElRefaeiA](https://github.com/Ahmed-ElRefaeiA)

---

⭐ If you like this project, consider giving it a star!
