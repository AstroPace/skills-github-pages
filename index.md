---
Main: Welcome to my blog!
---

<style>
  :root {
    color-scheme: dark;
    --pond-ink: #e8f0e9;
    --pond-muted: #9bada8;
    --pond-water: #9bd5c5;
  }

  body {
    background: #101a19;
    color: var(--pond-ink);
  }

  .site-header {
    border-top-color: #b8a47a;
    border-bottom-color: #293a36;
  }

  .site-title,
  .site-title:visited,
  .site-nav .page-link {
    color: var(--pond-ink);
  }

  .page-content {
    padding-top: 42px;
    padding-bottom: 56px;
  }

  .pond-page {
    max-width: 860px;
    margin: 0 auto;
  }

  .pond-intro {
    margin-bottom: 26px;
  }

  .pond-eyebrow {
    margin: 0 0 10px;
    color: #b8a47a;
    font: 600 0.76rem/1.4 ui-monospace, SFMono-Regular, Menlo, monospace;
    letter-spacing: 0.18em;
    text-transform: uppercase;
  }

  .pond-intro h1 {
    margin: 0 0 10px;
    color: #f0eee3;
    font-family: Georgia, "Times New Roman", serif;
    font-size: clamp(2.4rem, 8vw, 4.1rem);
    font-weight: 400;
    letter-spacing: -0.045em;
    line-height: 1;
  }

  .pond-intro p:last-child {
    max-width: 520px;
    margin-bottom: 0;
    color: var(--pond-muted);
    font-size: 1rem;
  }

  .pond-card {
    overflow: hidden;
    border: 1px solid #40554c;
    border-radius: 12px;
    background: #162421;
    box-shadow: 0 24px 70px #080f0e80;
  }

  .pond-toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 14px 18px;
    border-bottom: 1px solid #31453e;
    color: #b9c9bf;
    font: 0.75rem/1.4 ui-monospace, SFMono-Regular, Menlo, monospace;
  }

  .pond-lights {
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }

  .pond-light {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #94d6ac;
    box-shadow: 0 0 10px #94d6ac80;
  }

  .pond-screen {
    display: flex;
    justify-content: center;
    overflow-x: auto;
    padding: 20px 12px 10px;
    background:
      radial-gradient(ellipse at 48% 45%, #25453d 0, #19342f 43%, #142925 100%);
    scrollbar-color: #57756a #19342f;
  }

  .pond-ascii {
    width: max-content;
    min-width: 0;
    flex: 0 0 auto;
    margin: 0;
    color: var(--pond-water);
    font: 400 clamp(7px, 1.65vw, 12px)/1.34 ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    text-align: center;
    text-shadow: 0 0 12px #9bd5c566;
    white-space: pre;
  }

  .pond-bottom {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    padding: 15px 18px;
    border-top: 1px solid #31453e;
  }

  .pond-hint {
    margin: 0;
    color: var(--pond-muted);
    font-size: 0.8rem;
  }

  .pond-actions {
    display: flex;
    flex-shrink: 0;
    gap: 8px;
  }

  .pond-button {
    padding: 8px 12px;
    border: 1px solid #526c60;
    border-radius: 6px;
    background: #20352e;
    color: #e8f0e9;
    cursor: pointer;
    font: 500 0.8rem/1.3 ui-monospace, SFMono-Regular, Menlo, monospace;
  }

  .pond-button:hover {
    border-color: #a3cdb3;
    background: #29443a;
  }

  .pond-button:focus-visible {
    outline: 2px solid #e6c994;
    outline-offset: 3px;
  }

  .pond-caption {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    margin-top: 12px;
    color: #829790;
    font: 0.7rem/1.5 ui-monospace, SFMono-Regular, Menlo, monospace;
  }

  .pond-footer {
    margin-top: 42px;
    padding-top: 18px;
    border-top: 1px solid #293a36;
    color: #829790;
    font-size: 0.82rem;
  }

  @media (max-width: 520px) {
    .page-content {
      padding-top: 28px;
    }

    .pond-bottom {
      align-items: flex-start;
      flex-direction: column;
    }

    .pond-actions {
      width: 100%;
    }

    .pond-button {
      flex: 1;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
      scroll-behavior: auto !important;
    }
  }
</style>

<main class="pond-page">
  <header class="pond-intro">
    <p class="pond-eyebrow">A little corner of calm</p>
    <h1>The koi pond</h1>
    <p>Take a breath, watch the water, and say hello to the fish.</p>
  </header>

  <section class="pond-card" aria-label="Interactive ASCII koi pond">
    <div class="pond-toolbar">
      <span class="pond-lights"><span class="pond-light" aria-hidden="true"></span> POND CAM <span id="pond-state">LIVE</span></span>
      <span>EST. 04:17 AM &nbsp;·&nbsp; CLEAR WATER</span>
    </div>
    <div class="pond-screen" id="pond-screen">
      <pre class="pond-ascii" id="pond-art" role="img" aria-label="Three koi swimming in a quiet ASCII pond"></pre>
    </div>
    <div class="pond-bottom">
      <p class="pond-hint" id="pond-message" aria-live="polite">Move your pointer over the water to guide the koi.</p>
      <div class="pond-actions">
        <button class="pond-button" id="feed-fish" type="button">+ Drop a treat</button>
        <button class="pond-button" id="toggle-pond" type="button" aria-pressed="false">Pause pond</button>
      </div>
    </div>
  </section>

  <div class="pond-caption">
    <span>03 koi &nbsp;·&nbsp; 01 quiet moment</span>
    <span>CLICK THE WATER TO FEED</span>
  </div>

  <footer class="pond-footer">Notes from the slow lane. Stay as long as you like.</footer>
</main>

<script>
  (() => {
    const art = document.getElementById("pond-art");
    const screen = document.getElementById("pond-screen");
    const message = document.getElementById("pond-message");
    const state = document.getElementById("pond-state");
    const feedButton = document.getElementById("feed-fish");
    const toggleButton = document.getElementById("toggle-pond");
    const width = 64;
    const height = 22;
    const fish = [
      { x: 16, y: 7, speed: 0.72, phase: 0.1, shape: "><(((*>" },
      { x: 41, y: 13, speed: 0.55, phase: 2.2, shape: "><((('>" },
      { x: 51, y: 5, speed: 0.4, phase: 4.1, shape: "><(((>" }
    ];
    const ripples = [];
    let pointer = null;
    let food = null;
    let frame = 0;
    let paused = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    let lastMessage = 0;

    toggleButton.textContent = paused ? "Resume pond" : "Pause pond";
    toggleButton.setAttribute("aria-pressed", String(paused));
    state.textContent = paused ? "PAUSED" : "LIVE";

    function feed(x, y) {
      food = { x, y, age: 0 };
      ripples.push({ x, y, age: 0 });
      message.textContent = "A little treat for the koi. Watch them gather.";
      lastMessage = Date.now();
    }

    function screenPoint(event) {
      const bounds = screen.getBoundingClientRect();
      const artBounds = art.getBoundingClientRect();
      const cellWidth = artBounds.width / width;
      const cellHeight = parseFloat(getComputedStyle(art).lineHeight);
      return {
        x: Math.max(2, Math.min(width - 3, Math.round((event.clientX - artBounds.left) / cellWidth))),
        y: Math.max(2, Math.min(height - 3, Math.round((event.clientY - bounds.top + screen.scrollTop - 20) / cellHeight)))
      };
    }

    function draw() {
      const grid = Array.from({ length: height }, (_, y) =>
        Array.from({ length: width }, (_, x) => {
          if (y === 0 || y === height - 1) return x % 2 ? "-" : "~";
          if (x === 0 || x === width - 1) return y % 2 ? "|" : ":";
          const shimmer = Math.sin(x * 0.48 + y * 0.31 + frame * 0.035);
          if ((x * 17 + y * 31) % 97 === 0) return "'";
          if (shimmer > 0.97) return ".";
          if (shimmer < -0.985) return ",";
          return " ";
        })
      );

      ripples.forEach((ripple) => {
        const radius = Math.floor(ripple.age / 3) + 1;
        if (radius > 7) return;
        for (let angle = 0; angle < 24; angle += 2) {
          const theta = angle * Math.PI / 12;
          const x = Math.round(ripple.x + Math.cos(theta) * radius * 1.8);
          const y = Math.round(ripple.y + Math.sin(theta) * radius * 0.7);
          if (grid[y] && grid[y][x] === " ") grid[y][x] = ripple.age % 6 < 3 ? "~" : ".";
        }
        ripple.age += paused ? 0 : 1;
      });

      fish.forEach((koi, index) => {
        const drift = paused ? 0 : frame * 0.018 * koi.speed + koi.phase;
        let x = koi.x + Math.sin(drift) * 8;
        let y = koi.y + Math.sin(drift * 0.7 + index) * 2;
        if (pointer && !paused) {
          x += (pointer.x - x) * 0.035;
          y += (pointer.y - y) * 0.025;
        }
        if (food && !paused && food.age < 120) {
          x += (food.x - x) * 0.055;
          y += (food.y - y) * 0.045;
        }
        const facingLeft = Math.cos(drift + 0.3) < 0;
        const sprite = facingLeft
          ? koi.shape.split("").reverse().map((character) => ({ ">": "<", "<": ">", ")": "(", "(": ")" })[character] || character).join("")
          : koi.shape;
        const startX = Math.max(1, Math.min(width - sprite.length - 1, Math.round(x)));
        const row = Math.max(1, Math.min(height - 2, Math.round(y)));
        for (let i = 0; i < sprite.length; i += 1) {
          grid[row][startX + i] = sprite[i];
        }
        grid[row][Math.max(1, startX - 2)] = index === 1 ? "*" : ".";
      });

      if (food && food.age < 120) {
        const foodX = Math.round(food.x);
        const foodY = Math.round(food.y);
        if (grid[foodY]) grid[foodY][foodX] = food.age % 12 < 6 ? "*" : "+";
        food.age += paused ? 0 : 1;
      } else {
        food = null;
      }

      art.textContent = grid.map((row) => row.join("")).join("\n");
      ripples.splice(0, ripples.length, ...ripples.filter((ripple) => ripple.age < 24));
      frame += paused ? 0 : 1;
      window.setTimeout(draw, paused ? 500 : 140);
    }

    screen.addEventListener("pointermove", (event) => {
      pointer = screenPoint(event);
    });
    screen.addEventListener("pointerleave", () => {
      pointer = null;
    });
    screen.addEventListener("click", (event) => {
      const point = screenPoint(event);
      feed(point.x, point.y);
    });
    feedButton.addEventListener("click", () => {
      feed(Math.round(width * 0.52), Math.round(height * 0.53));
    });
    toggleButton.addEventListener("click", () => {
      paused = !paused;
      toggleButton.textContent = paused ? "Resume pond" : "Pause pond";
      toggleButton.setAttribute("aria-pressed", String(paused));
      state.textContent = paused ? "PAUSED" : "LIVE";
      message.textContent = paused ? "The pond is resting. Resume whenever you're ready." : "The water is moving again. Take your time.";
      lastMessage = Date.now();
    });
    window.setInterval(() => {
      if (!paused && !food && Date.now() - lastMessage > 9000) {
        message.textContent = "Move your pointer over the water to guide the koi.";
      }
    }, 3000);

    draw();
  })();
</script>
