<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#090806">
  <meta name="description" content="A personal reminder from Pascalina that you are wonderfully made.">
  <title>A Message from Pascalina</title>
  <style>
    :root {
      color-scheme: dark;
      --gold: #f3d48b;
      --gold-bright: #fff0c7;
      --gold-muted: #b9965a;
      --ink: #090806;
      --serif: "Iowan Old Style", "Palatino Linotype", "Book Antiqua", Georgia, serif;
      --sans: "Avenir Next", Avenir, "Segoe UI", sans-serif;
    }

    * { box-sizing: border-box; }

    html, body { min-width: 320px; min-height: 100%; }

    body {
      margin: 0;
      min-height: 100svh;
      display: grid;
      place-items: center;
      overflow: hidden;
      background:
        radial-gradient(ellipse at 50% 46%, #261b11 0, #100d09 42%, #060605 78%),
        var(--ink);
      color: #fff8e9;
      font-family: var(--sans);
    }

    button { font: inherit; }

    .reel {
      position: relative;
      isolation: isolate;
      width: min(100vw, 56.25vh, 1080px);
      height: min(100svh, 177.7778vw, 1920px);
      aspect-ratio: 9 / 16;
      container-type: inline-size;
      overflow: hidden;
      background:
        radial-gradient(ellipse at 50% 42%, rgb(91 58 22 / 20%), transparent 48%),
        linear-gradient(180deg, #0d0a07, #100d09 55%, #080706);
      box-shadow: 0 0 110px rgb(0 0 0 / 75%), 0 0 70px rgb(203 153 72 / 9%);
    }

    .reel::before,
    .reel::after {
      position: absolute;
      z-index: -1;
      content: "";
      pointer-events: none;
    }

    .reel::before {
      inset: -35%;
      opacity: .43;
      background:
        conic-gradient(from 254deg at 50% 35%,
          transparent 0deg, rgb(255 218 144 / 7%) 7deg, transparent 13deg,
          transparent 22deg, rgb(255 223 165 / 11%) 26deg, transparent 32deg,
          transparent 43deg, rgb(255 214 133 / 6%) 48deg, transparent 55deg,
          transparent 360deg);
      filter: blur(9px);
      transform: scale(1.3);
      animation: rays-breathe 12s ease-in-out infinite alternate;
    }

    .reel::after {
      inset: 0;
      z-index: 4;
      opacity: .48;
      background:
        linear-gradient(90deg, rgb(0 0 0 / 31%), transparent 18%, transparent 82%, rgb(0 0 0 / 31%)),
        linear-gradient(180deg, rgb(0 0 0 / 19%), transparent 18%, transparent 77%, rgb(0 0 0 / 38%));
      box-shadow: inset 0 0 110px 25px rgb(0 0 0 / 44%);
    }

    .halo {
      position: absolute;
      z-index: -1;
      width: 75%;
      aspect-ratio: 1;
      top: 26%;
      left: 12.5%;
      border-radius: 50%;
      background: radial-gradient(circle, rgb(220 170 89 / 12%), rgb(160 109 40 / 5%) 35%, transparent 69%);
      filter: blur(22px);
      animation: halo-drift 16s ease-in-out infinite alternate;
    }

    .stars, .particles {
      position: absolute;
      inset: 0;
      overflow: hidden;
      pointer-events: none;
    }

    .stars { z-index: 0; }
    .particles { z-index: 1; }

    .star {
      position: absolute;
      width: var(--size);
      height: var(--size);
      left: var(--x);
      top: var(--y);
      border-radius: 50%;
      background: #ffe5ae;
      opacity: var(--opacity);
      box-shadow: 0 0 8px 2px rgb(255 220 157 / 55%);
      animation: twinkle var(--duration) ease-in-out var(--delay) infinite alternate;
    }

    .particle {
      position: absolute;
      left: var(--x);
      bottom: -8%;
      width: var(--size);
      height: var(--size);
      border-radius: 50%;
      background: #f3d18f;
      opacity: 0;
      box-shadow: 0 0 11px 2px rgb(245 201 120 / 48%);
      animation: rise var(--duration) linear var(--delay) infinite;
    }

    .frame {
      position: absolute;
      z-index: 2;
      inset: 5.1% 7% 4.2%;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }

    .eyebrow {
      margin: 0;
      color: rgb(243 212 139 / 74%);
      font-size: clamp(8px, 1.05vw, 12px);
      font-weight: 500;
      letter-spacing: .34em;
      line-height: 1.5;
      text-transform: uppercase;
    }

    .ornament {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-top: 16px;
      color: var(--gold-muted);
      opacity: .8;
    }

    .ornament::before, .ornament::after {
      width: clamp(24px, 6vw, 64px);
      height: 1px;
      content: "";
      background: linear-gradient(90deg, transparent, var(--gold-muted));
    }

    .ornament::after { transform: rotate(180deg); }

    .ornament span {
      width: 5px;
      height: 5px;
      border: 1px solid var(--gold);
      transform: rotate(45deg);
    }

    .story {
      position: absolute;
      top: 44%;
      left: 50%;
      width: 100%;
      transform: translate(-50%, -50%);
    }

    .story-title {
      margin: 0 auto;
      max-width: 100%;
      color: var(--gold-bright);
      font-family: var(--serif);
      font-size: clamp(37px, 8.4cqw, 94px);
      font-weight: 400;
      letter-spacing: .035em;
      line-height: 1.15;
      text-wrap: balance;
      text-shadow: 0 0 22px rgb(255 218 150 / 24%), 0 4px 35px rgb(0 0 0 / 75%);
    }

    .story-title .line {
      display: block;
      opacity: 0;
      transform: translateY(22px);
      animation: reveal .95s cubic-bezier(.2, .75, .2, 1) forwards;
      animation-delay: calc(var(--line-index, 0) * 360ms + 140ms);
    }

    .story-title .line + .line { margin-top: .11em; }

    .story-title .emphasis {
      color: #fff0cb;
      text-shadow:
        0 0 10px rgb(255 215 145 / 76%),
        0 0 35px rgb(242 188 93 / 58%),
        0 0 90px rgb(231 169 68 / 36%);
    }

    .story-title .small-line {
      font-size: clamp(18px, 5.1cqw, 56px);
      line-height: 1.45;
      letter-spacing: .015em;
    }

    .story-title .reference {
      margin-top: .52em;
      color: var(--gold);
      font-family: var(--sans);
      font-size: .26em;
      font-weight: 400;
      letter-spacing: .33em;
      text-transform: uppercase;
    }

    .story-title .final-line {
      font-size: .72em;
      font-weight: 500;
      letter-spacing: .1em;
      line-height: 1.55;
      text-transform: uppercase;
    }

    .story-title .final-line:first-child { font-size: .5em; }

    .story-note {
      margin: 28px 0 0;
      color: rgb(250 236 210 / 70%);
      font-family: var(--serif);
      font-size: clamp(13px, 2.45vw, 23px);
      font-style: italic;
      letter-spacing: .045em;
      line-height: 1.8;
      opacity: 0;
      animation: reveal .9s ease forwards;
      animation-delay: 1.15s;
    }

    .story-note:empty { display: none; }

    .reel[data-scene="2"] .halo,
    .reel[data-scene="6"] .halo {
      background: radial-gradient(circle, rgb(246 195 104 / 22%), rgb(199 139 54 / 9%) 38%, transparent 70%);
      transition: background 1.5s ease;
    }

    .actions {
      position: absolute;
      right: 0;
      top: 70%;
      left: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
    }

    .actions [hidden] { display: none; }

    .action-button {
      min-width: 118px;
      min-height: 48px;
      padding: 12px 25px;
      border: 1px solid rgb(243 212 139 / 72%);
      border-radius: 999px;
      background: rgb(16 12 8 / 76%);
      color: var(--gold-bright);
      font-size: 13px;
      font-weight: 600;
      letter-spacing: .16em;
      text-transform: uppercase;
      cursor: pointer;
      box-shadow: 0 0 22px rgb(232 181 94 / 8%);
      transition: background .2s ease, box-shadow .2s ease, transform .2s ease;
    }

    .action-button:hover {
      background: rgb(243 212 139 / 13%);
      box-shadow: 0 0 30px rgb(232 181 94 / 22%);
      transform: translateY(-2px);
    }

    .action-button:focus-visible {
      outline: 2px solid var(--gold-bright);
      outline-offset: 4px;
    }

    .step-indicator {
      position: absolute;
      right: 0;
      bottom: 2%;
      left: 0;
      color: rgb(246 230 199 / 64%);
      font-size: 9px;
      letter-spacing: .24em;
      text-align: center;
      text-transform: uppercase;
    }

    @keyframes reveal {
      0% { opacity: 0; filter: blur(8px); transform: translateY(22px) scale(.98); }
      100% { opacity: 1; filter: blur(0); transform: translateY(0) scale(1); }
    }

    @keyframes rays-breathe {
      from { opacity: .26; transform: scale(1.18) rotate(-5deg); }
      to { opacity: .52; transform: scale(1.34) rotate(5deg); }
    }

    @keyframes halo-drift {
      from { transform: translate3d(-2%, 1%, 0) scale(.92); opacity: .75; }
      to { transform: translate3d(2%, -1%, 0) scale(1.08); opacity: 1; }
    }

    @keyframes twinkle {
      from { opacity: calc(var(--opacity) * .35); transform: scale(.7); }
      to { opacity: var(--opacity); transform: scale(1.25); }
    }

    @keyframes rise {
      0% { opacity: 0; transform: translate3d(0, 0, 0) scale(.6); }
      12% { opacity: var(--opacity); }
      78% { opacity: calc(var(--opacity) * .7); }
      100% { opacity: 0; transform: translate3d(var(--drift), -115vh, 0) scale(1.15); }
    }

    @media (max-aspect-ratio: 9/16) {
      .reel { width: 100vw; height: 100svh; }
    }

    @media (min-aspect-ratio: 9/16) {
      .reel { width: min(56.25vh, 100vw); height: min(100svh, 177.7778vw); }
    }

    @media (max-height: 620px) {
      .frame { inset: 4% 7% 4.2%; }
      .story { top: 42%; }
      .actions { top: 73%; }
      .step-indicator { bottom: 0; }
      .ornament { margin-top: 8px; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        scroll-behavior: auto !important;
      }
    }
  </style>
</head>
<body>
  <main class="reel" id="reel" data-scene="0" aria-label="An interactive message from Pascalina">
    <div class="halo" aria-hidden="true"></div>
    <div class="stars" id="stars" aria-hidden="true"></div>
    <div class="particles" id="particles" aria-hidden="true"></div>

    <div class="frame">
      <p class="eyebrow">A personal message</p>
      <div class="ornament" aria-hidden="true"><span></span></div>
      <section class="story" aria-live="polite" aria-atomic="true">
        <h1 class="story-title" id="story-title"></h1>
        <p class="story-note" id="story-note"></p>
      </section>
      <div class="actions" id="actions">
        <button class="action-button" id="yes-button" type="button">Yes</button>
        <button class="action-button" id="no-button" type="button">No</button>
        <button class="action-button" id="next-button" type="button" hidden>Next</button>
      </div>
      <p class="step-indicator" id="step-indicator" aria-live="polite">Choose yes or no</p>
    </div>
  </main>

  <script>
    (() => {
      const story = [
        { lines: ["DANIEL,", "YOU ARE A", "WONDERFUL", "CREATURE..."] },
        { lines: ["THAT GOD", "CREATED."], emphasis: [0, 1] },
        {
          lines: ["You are not a mistake.", "You are not an accident.", "You were created with intention."],
          style: "small-line",
          note: "Every part of you, known and cherished."
        },
        { lines: ["Fearfully and", "wonderfully made."], style: "small-line" },
        { lines: ["PSALM", "139:14"], reference: true },
        { lines: ["YOU ARE", "GOD'S", "MASTERPIECE."], style: "final-line" }
      ];

      const reel = document.getElementById("reel");
      const title = document.getElementById("story-title");
      const note = document.getElementById("story-note");
      const yesButton = document.getElementById("yes-button");
      const noButton = document.getElementById("no-button");
      const nextButton = document.getElementById("next-button");
      const stepIndicator = document.getElementById("step-indicator");
      let step = "question";
      let storyIndex = 0;

      function populateAtmosphere() {
        const starRoot = document.getElementById("stars");
        const particleRoot = document.getElementById("particles");
        const starCount = 46;
        const particleCount = 30;

        for (let i = 0; i < starCount; i += 1) {
          const star = document.createElement("i");
          star.className = "star";
          star.style.setProperty("--x", `${(i * 47 + 13) % 100}%`);
          star.style.setProperty("--y", `${(i * 67 + 19) % 100}%`);
          star.style.setProperty("--size", `${i % 9 === 0 ? 2 : 1}px`);
          star.style.setProperty("--opacity", `${0.2 + ((i * 13) % 60) / 100}`);
          star.style.setProperty("--duration", `${2.5 + (i % 7) * 0.7}s`);
          star.style.setProperty("--delay", `${-((i * 11) % 50) / 10}s`);
          starRoot.appendChild(star);
        }

        for (let i = 0; i < particleCount; i += 1) {
          const particle = document.createElement("i");
          particle.className = "particle";
          particle.style.setProperty("--x", `${(i * 37 + 8) % 100}%`);
          particle.style.setProperty("--size", `${1 + (i % 3)}px`);
          particle.style.setProperty("--opacity", `${0.28 + ((i * 17) % 50) / 100}`);
          particle.style.setProperty("--duration", `${9 + (i % 8) * 1.6}s`);
          particle.style.setProperty("--delay", `${-((i * 19) % 150) / 10}s`);
          particle.style.setProperty("--drift", `${((i * 31) % 90) - 45}px`);
          particleRoot.appendChild(particle);
        }
      }

      function renderMessage(lines, options = {}) {
        title.replaceChildren();
        title.className = "story-title";
        note.textContent = options.note || "";
        note.className = "story-note";
        note.lang = options.lang || "en";

        lines.forEach((text, lineIndex) => {
          const line = document.createElement("span");
          line.className = "line";
          line.style.setProperty("--line-index", lineIndex);
          if (options.style) line.classList.add(options.style);
          if (options.emphasis && options.emphasis.includes(lineIndex)) line.classList.add("emphasis");
          if (options.reference) {
            line.classList.add("reference");
            if (lineIndex === 0) line.classList.add("small-line");
          }
          line.textContent = text;
          title.appendChild(line);
        });

      }

      function showAnswer(answer) {
        step = "answer";
        yesButton.hidden = true;
        noButton.hidden = true;
        nextButton.hidden = false;
        nextButton.textContent = "Next";

        if (answer === "yes") {
          renderMessage(["SHE WANTS", "TO REMIND YOU"], {
            style: "small-line",
            note: "You are one of God's most wonderful creations."
          });
          stepIndicator.textContent = "A message from Pascalina";
        } else {
          renderMessage(["AH, NOW", "YOU KNOW!"], {
            style: "small-line",
            note: "Sawa, sasa umemjua! Pascalina ana ujumbe mzuri kwako.",
            lang: "sw"
          });
          stepIndicator.textContent = "A little surprise from Pascalina";
        }

        nextButton.focus();
      }

      function showStoryStep() {
        const scene = story[storyIndex];
        step = "story";
        reel.dataset.scene = String(storyIndex);
        renderMessage(scene.lines, scene);
        nextButton.textContent = storyIndex === story.length - 1 ? "Start again" : "Next";
        stepIndicator.textContent = `Daniel's reminder · ${storyIndex + 1} of ${story.length}`;
      }

      function restart() {
        step = "question";
        storyIndex = 0;
        reel.dataset.scene = "0";
        renderMessage(["DO YOU KNOW", "A GIRL CALLED", "PASCALINA?"]);
        yesButton.hidden = false;
        noButton.hidden = false;
        nextButton.hidden = true;
        stepIndicator.textContent = "Choose yes or no";
        yesButton.focus();
      }

      yesButton.addEventListener("click", () => showAnswer("yes"));
      noButton.addEventListener("click", () => showAnswer("no"));
      nextButton.addEventListener("click", () => {
        if (step === "answer") {
          storyIndex = 0;
          showStoryStep();
          return;
        }

        if (storyIndex === story.length - 1) {
          restart();
          return;
        }

        storyIndex += 1;
        showStoryStep();
      });

      populateAtmosphere();
      restart();
    })();
  </script>
</body>
</html>
