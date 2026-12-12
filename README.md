# Maryam Sharifova — Portfolio

This is my personal portfolio. I built it as an individual project for SITE 1101 (Principles of Information Systems) at ADA University. It is a static site in plain HTML, CSS and JavaScript, with no frameworks and no build step, and it is published with GitHub Pages.

Live site: [https://maryamsharifova.github.io](https://maryamsharifova.github.io)

## How it was built

- I wrote the code with AI coding agents. I started with GitHub Copilot in VS Code, then moved to Cursor, and then to Claude Code after I ran out of requests on the first two. The chat exports from all three are submitted with the project.
- I planned the design ideas and prompts with Claude.
- The balcony photo on the Home page was generated with Gemini.
- The fonts come from Google Fonts: **Allura** for the handwritten signature in the Home intro, **Cormorant Garamond** (italic) for the intro subtitle that types out under it, **Fraunces** for headings, **Source Serif 4** for body text, **Inter** for small interface text (navigation, buttons, tags and counters) and **JetBrains Mono** for labels and code. The warm Memories section on Home has its own: **Playfair Display** for its heading, **Cormorant Garamond** for its note and captions, and **DM Sans** for its labels.

## Pages

- **Home** (`index.html`): one long page that opens on a "living photo" of a balcony at night in Baku, with a closed laptop on the table. My name, "Maryam Sharifova", is drawn as a handwritten signature: its outline draws itself from left to right, a white-to-pale-blue "Moonlight" gradient fills it in with a soft blue glow, and then a line in an elegant italic types out a few short phrases ("I find security flaws before attackers do", "I test products like an attacker", "I build local AI tools"). Two small captions sit in the bottom corners (on wider screens), and a soft vignette frames the scene. The photo has twinkling stars, city lights, glints on the bay, glowing lamps and candles, a faint warm glow on the table, the Flame Towers' gentle LED flames and steam from a coffee cup. As you scroll, the laptop lid opens, the keys type "MARYAM", the camera moves in, and the view dives into the screen until the portfolio hero fills the window: my name, a short intro and a photo of me at the Bir ecosystem office in Baku, shown as a large card with rounded corners (on phones it is smaller and sits above the text). Below the hero come the same sections as the separate pages: About, Projects, Resume and Security lab, then **Memories** (only on Home) and Contact. Memories is a warm, cream-and-terracotta strip of six photos of different sizes: drag it sideways with the mouse or swipe it on a phone, and a big soft glow in the colour of the photo you hover, focus or (on a phone) swipe to the centre glides behind it while that photo lifts and the others dim. Once real photos are added, each glow takes its colour from the photo itself. Until the photos are added, each one is a soft colour placeholder; how to swap in a photo is explained in a comment above the section in `index.html`.
- **About** (`about.html`): a short biography and my skills.
- **Projects** (`projects.html`): six projects, each on its own card with a photo or screenshot (or a small live visual when there is no photo). On a wide screen the cards pin in place and slide sideways as you scroll. Clicking a card opens a macOS-style window with more details. The logic gates window also has a small demo: a "Press the button" control switches between two Tinkercad pictures of our NOT gate. You can link to a single project with `#p1` to `#p6`. The projects are in this order:
  1. Plant-health computer vision research, for an agritech app (`#p1`)
  2. Speech-to-text API for Azerbaijani (`#p2`)
  3. Running an LLM locally: a local model (Qwen 2.5 3B) on my own computer with LM Studio, connected to Telegram, WhatsApp and MCP (`#p3`)
  4. Logic gates (`#p4`)
  5. Hour of AI (`#p5`)
  6. Line-following robot with LEGO EV3 (`#p6`)
- **Resume** (`resume.html`): a game-style player card (with my signature, which writes itself in copper as the card comes into view), my toolkits and skill levels, a **Timeline** of my current job at Bir ecosystem, my studies, my earlier internship at RAM Holding and my projects, my certifications (IELTS and SAT), my languages and a button that opens my PDF resume. The **Security lab** is at the end of this page (`resume.html#lab`). It is a "Phishing or legit?" game with six made-up emails where you check where each link really goes, and you get a score at the end. The Security lab has no page of its own. It appears on Home and on the Resume page.
- **Contact** (`contact.html`): a "Let's talk." heading and four contact cards for LinkedIn, GitHub, my location and my resume. At the bottom, a small laptop closes its lid as you reach the end of the page.

## Features

- **Light and dark mode.** Every visitor starts in dark mode, whatever their system setting. The sun/moon button switches to light mode for the rest of the visit: the choice stays the same on every page while the tab is open, and the next visit starts dark again.
- **Section colours.** Each section has its own pair of colours (steel blue for Home, dusty rose for About, navy for Projects, copper for Resume, oxblood for the Security lab, graphite for Contact) that tint its label, its gradient heading word and two soft glows behind it, over one warm base with a fine paper grain. Light mode is a bright "ambient glow" look and dark mode a near-black "dark luxe" look. All of it is in the last part of `style.css`, driven by a `data-tone` attribute on each section.
- **Floating navigation** with links to every page, the Security lab, Memories and the theme button, plus small page dots on the right edge. Home has its own section links, and the other pages get the same navigation from `main.js`.
- **Footer** on every page with the copyright line, my GitHub profile and a link to this site's code.
- **Responsive layouts** for phones, tablets and desktops, in portrait and landscape. On small or short screens the project cards stack instead of sliding sideways.
- **Reduced motion.** If the visitor's system asks for less motion, the animations stop or jump straight to their end, and the project cards simply stack.
- **Keyboard and screen-reader support.** Everything can be reached with the keyboard and has a visible focus outline. Project cards open with Enter, and the project window closes with Escape. The navigation marks the current page or section, and screen readers announce the Security lab results.
- On desktop with a mouse, there is a custom cursor and some buttons that pull slightly toward the pointer.

## Folder structure

```text
.
├── .nojekyll              # Tells GitHub Pages to publish the files as they are
├── .gitignore             # Keeps editor settings (.vscode/) out of the repository
├── README.md              # This file
├── index.html             # Home: laptop intro, hero and every section on one page
├── about.html             # About: biography and skills
├── projects.html          # Projects: six project cards and the project window
├── resume.html            # Resume: player card, timeline, certifications and the Security lab
├── contact.html           # Contact: contact cards and the closing laptop
├── css/
│   └── style.css          # All styles: layout, light and dark themes, responsive rules
├── js/
│   └── main.js            # All behaviour: theme, navigation, intro, projects, timeline, lab
├── assets/
│   └── Maryam_Sharifova_CV.pdf  # My PDF resume
└── images/
    ├── balcony-empty.jpg  # Home intro background: a balcony at night in Baku
    ├── hero-photo.jpg     # Hero photo: me at the Bir ecosystem office in Baku
    ├── monogram-navy.png  # Closing laptop's screen at the end of Contact: my own MS monogram logo (navy)
    ├── favicon.ico        # Favicon (16 and 32 px): my own MS monogram logo
    ├── favicon-32.png     # 32 px PNG favicon (MS monogram)
    ├── favicon-512.png    # 512 px PNG favicon for large displays (MS monogram)
    ├── apple-touch-icon.png  # 180 px icon for iPhone and iPad home screens (MS monogram)
    ├── memories/          # Photos for the Memories strip on Home (empty for now)
    └── projects/          # Project photos and screenshots (see below)
        ├── plant-health-code.png      # 01 Vision: the Python code that called the Kindwise API (in the window)
        ├── plant-health-response.jpg  # 01 Vision: the plant-health API's JSON response
        ├── speech-api.jpg     # 02 Speech: terminal screenshot of my speech-to-text API (redacted)
        ├── local-llm.png      # 03 Local AI: my local LLM's commands and status in Telegram
        ├── logic-gates.jpg    # 04 Logic gates: our team's real breadboard
        ├── not-gate-off.png   # 04 Logic gates demo: Tinkercad NOT gate, button pressed, LED off
        ├── not-gate-on.png    # 04 Logic gates demo: Tinkercad NOT gate, button released, LED on
        ├── hour-of-ai.jpg     # 05 Hour of AI: our team with the children and their certificates
        └── ev3-robot.jpg      # 06 EV3 robot: the robot with its colour sensor on the line
```

## Project photos

`main.js` checks `images/projects/` for these file names. If a file exists, its photo appears on that project's card and in its window automatically. If it does not, the card keeps its drawn visual. The file names and alt texts are listed in `main.js` in the same order as the cards, and `style.css` frames each one.

On the cards, the three screenshots (plant health, speech-to-text, local LLM) are shown whole, at full width and centred, in the same tall dark window in both themes: a faint dot grid and a soft teal glow behind them, and a thin top bar with a file name (`windowTitle` in `main.js`). Below 900px that window sits under the text at full width and is shorter. The three photos (logic gates, Hour of AI, EV3 robot) fill their frame with rounded corners, aimed at the part that matters. The table says how each one is shown in the project window.

| Project | File name | In the project window |
| --- | --- | --- |
| 1. Plant-health computer vision research | `plant-health-response.jpg` | All of it, uncropped, under the code screenshot |
| 2. Speech-to-text API for Azerbaijani | `speech-api.jpg` | The whole screenshot on a black background |
| 3. Running an LLM locally | `local-llm.png` | The whole screenshot on a black background |
| 4. Logic gates | `logic-gates.jpg` | Photo filling the frame, aimed at the circuit and its LED |
| 5. Hour of AI | `hour-of-ai.jpg` | Photo filling the frame, aimed at our team and the children |
| 6. Line-following robot with LEGO EV3 | `ev3-robot.jpg` | Photo filling the frame, aimed at the robot and its colour sensor |

The plant-health window also shows `plant-health-code.png`, a screenshot of the Python code that called the Kindwise API, above the response screenshot. The logic gates window also uses `not-gate-on.png` and `not-gate-off.png` for its NOT gate demo.

## Run it locally

1. Open the project folder in VS Code.
2. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension if you do not have it.
3. Right-click `index.html` and choose **Open with Live Server**.

You can also open `index.html` directly in a browser, but from a `file://` address the browser blocks some features:

- The **project photo check** does not work, so the photos in `images/projects/` do not appear.
- The site cannot **read the balcony photo's pixels**, so the stars are placed at random spots in the sky instead of on dark areas, and the city lights are left out.

Live Server (or the live GitHub Pages site) shows everything as intended.
