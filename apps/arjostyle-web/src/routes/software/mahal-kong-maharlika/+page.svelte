<script lang="ts">
  import { ArrowLeft, Play, Smartphone, Monitor } from 'lucide-svelte';

  const PLAY_URL = 'https://maharlika.arjostyle.com';

  const howTo = [
    ['Swipe', 'Swipe a card left or right, or tap a button, to decide.'],
    ['Trust', 'Keep it high to win elections. Keep the Treasury alive too.'],
    ['Heat', 'Watch the corruption line. When it meets Trust, that is a scandal.']
  ];

  const inside = [
    'Climb from barangay youth council all the way to the Palace.',
    'Pocket kickbacks or govern honestly. Each path has its own leaderboard.',
    'Mini-games: slip bribes past cameras, dodge reporters, hand out ayuda.',
    'Audits, recall votes, and your face on the evening news.'
  ];

  const shots = [
    { src: '/software/mkm/title.webp', alt: 'Title screen' },
    { src: '/software/mkm/audit.webp', alt: 'An audit query card' },
    { src: '/software/mkm/minigame.webp', alt: 'Recall vote mini-game' },
    { src: '/software/mkm/palace.webp', alt: 'The Palace, final term' }
  ];

  const stack = ['HTML5', 'JavaScript', 'Pixel art', 'Python', 'Cloudflare Workers', 'D1'];
</script>

<svelte:head>
  <title>Mahal Kong Maharlika: Corruption Simulator — Arjo Magno</title>
  <meta name="description" content="A pixel-art corruption simulator. Swipe your way from SK Chairperson to President of the fictional Republika ng Maharlika. Free on phone and desktop." />
  <meta property="og:title" content="Mahal Kong Maharlika: Corruption Simulator" />
  <meta property="og:description" content="Swipe your way from SK Chairperson to President. Play it before they impeach you." />
  <meta property="og:image" content="https://arjostyle.com/software/mkm/desktop.webp" />
  <meta property="og:type" content="website" />
</svelte:head>

<div class="mkm">
  <!-- HERO -->
  <section class="px-5 pt-28 pb-12 md:pt-32 md:pb-16 border-b border-[#2e3a78]">
    <div class="max-w-6xl mx-auto">
      <a href="/software" class="inline-flex items-center gap-2 text-[#8e93b8] hover:text-[#f2b632] text-xs font-mono transition-colors mb-8">
        <ArrowLeft class="w-4 h-4" /> BACK TO PROJECTS
      </a>

      <div class="grid lg:grid-cols-[minmax(0,5fr)_minmax(0,7fr)] gap-10 lg:gap-12 items-center">
        <div>
          <p class="text-[#f2b632] text-[10px] font-mono tracking-[0.4em] uppercase mb-3">Corruption Simulator · Free</p>
          <h1 class="font-display text-5xl sm:text-6xl md:text-7xl text-white leading-[0.95] tracking-wide mb-5">
            MAHAL KONG<br /><span class="text-[#f2b632]">MAHARLIKA</span>
          </h1>
          <p class="text-[#d8d4c4] text-lg md:text-xl leading-relaxed mb-2">
            Swipe your way from SK Chairperson to President of the fictional Republika ng Maharlika.
          </p>
          <p class="text-[#8e93b8] italic mb-8">Play it before they impeach you.</p>

          <a href={PLAY_URL} target="_blank" rel="noopener" class="play-btn">
            <Play class="w-5 h-5" /> PLAY NOW
          </a>
          <p class="mt-4 flex flex-wrap gap-x-5 gap-y-1 text-sm text-[#8e93b8]">
            <span class="inline-flex items-center gap-1.5"><Smartphone class="w-4 h-4" /> Phone</span>
            <span class="inline-flex items-center gap-1.5"><Monitor class="w-4 h-4" /> Desktop browser</span>
            <span>No install, no sign-up</span>
          </p>
        </div>

        <a href={PLAY_URL} target="_blank" rel="noopener" class="block frame" aria-label="Play Mahal Kong Maharlika">
          <img src="/software/mkm/desktop.webp" alt="Mahal Kong Maharlika on a desktop browser" width="1280" height="800" class="w-full h-auto pixel" />
        </a>
      </div>
    </div>
  </section>

  <!-- HOW TO PLAY + WHAT'S INSIDE -->
  <section class="px-5 py-12 md:py-16">
    <div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-4">
      <div class="panel">
        <h2 class="label">How to play</h2>
        <ul class="space-y-4">
          {#each howTo as [k, v]}
            <li class="flex gap-3">
              <span class="chip">{k}</span>
              <span class="text-[#d8d4c4] leading-relaxed">{v}</span>
            </li>
          {/each}
        </ul>
      </div>
      <div class="panel">
        <h2 class="label">What's inside</h2>
        <ul class="space-y-3">
          {#each inside as line}
            <li class="flex gap-3 text-[#d8d4c4] leading-relaxed"><span class="text-[#f2b632]">▸</span>{line}</li>
          {/each}
        </ul>
      </div>
    </div>
  </section>

  <!-- SCREENSHOTS -->
  <section class="pb-12 md:pb-16">
    <div class="max-w-6xl mx-auto px-5">
      <h2 class="label">On your phone</h2>
    </div>
    <div class="shots max-w-6xl mx-auto px-5">
      {#each shots as s}
        <img src={s.src} alt={s.alt} width="390" height="844" loading="lazy" class="pixel" />
      {/each}
    </div>
  </section>

  <!-- DESKTOP KEYS + CTA -->
  <section class="px-5 pb-16">
    <div class="max-w-6xl mx-auto panel flex flex-col md:flex-row md:items-center gap-6 justify-between">
      <div>
        <h2 class="label mb-2">On desktop</h2>
        <p class="text-[#d8d4c4] leading-relaxed">
          A wide layout with everything on one screen.
          <kbd>A</kbd><kbd>D</kbd> choose, <kbd>1</kbd>–<kbd>4</kbd> tabs, <kbd>Esc</kbd> close.
        </p>
      </div>
      <a href={PLAY_URL} target="_blank" rel="noopener" class="play-btn shrink-0">
        <Play class="w-5 h-5" /> PLAY NOW
      </a>
    </div>

    <div class="max-w-6xl mx-auto mt-8 flex flex-wrap items-center gap-2">
      <span class="text-[#8e93b8] text-[10px] font-mono uppercase tracking-widest mr-2">Built with</span>
      {#each stack as t}
        <span class="px-2.5 py-1 border border-[#2e3a78] text-[#d8d4c4] text-xs font-mono uppercase">{t}</span>
      {/each}
    </div>

    <p class="max-w-6xl mx-auto mt-8 text-xs text-[#8e93b8] leading-relaxed">
      Satire. Every person, place, agency and event in the game is invented. Any resemblance to real persons, living or dead, is coincidental. © Arjo Magno
    </p>
  </section>
</div>

<style>
  .mkm {
    background:
      radial-gradient(1200px 500px at 70% -10%, rgba(242, 182, 50, 0.08), transparent 60%),
      #141a3a;
    color: #e9e4d4;
  }
  .pixel { image-rendering: pixelated; }
  .frame {
    border: 3px solid #2e3a78;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 6px 6px 0 #0c1029;
    transition: transform 0.15s, border-color 0.15s;
  }
  .frame:hover { transform: translateY(-2px); border-color: #f2b632; }
  .play-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: #f2b632;
    color: #1c2350;
    font-weight: 800;
    letter-spacing: 0.05em;
    padding: 0.9rem 1.8rem;
    border-radius: 6px;
    box-shadow: 0 4px 0 #a8761a;
    transition: transform 0.1s, box-shadow 0.1s;
  }
  .play-btn:hover { transform: translateY(-1px); }
  .play-btn:active { transform: translateY(3px); box-shadow: 0 1px 0 #a8761a; }
  .panel {
    background: #1e2654;
    border: 1px solid #2e3a78;
    border-radius: 8px;
    padding: 1.5rem;
  }
  .label {
    color: #f2b632;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    margin-bottom: 1rem;
  }
  .chip {
    flex-shrink: 0;
    width: 4.5rem;
    text-align: center;
    align-self: flex-start;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.7rem;
    text-transform: uppercase;
    padding: 0.2rem 0;
    border: 1px solid #f2b632;
    color: #f2b632;
    border-radius: 4px;
  }
  kbd {
    display: inline-block;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.75rem;
    border: 1px solid #f2b632;
    color: #f2b632;
    border-radius: 3px;
    padding: 0 0.35rem;
    margin: 0 0.1rem;
  }
  /* Phone: swipeable strip. Desktop: 4-up row. */
  .shots {
    display: grid;
    grid-auto-flow: column;
    grid-auto-columns: 62%;
    gap: 0.75rem;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    padding-bottom: 0.5rem;
  }
  .shots img {
    width: 100%;
    height: auto;
    scroll-snap-align: start;
    border: 2px solid #2e3a78;
    border-radius: 8px;
  }
  @media (min-width: 640px) {
    .shots { grid-auto-columns: 30%; }
  }
  @media (min-width: 1024px) {
    .shots { grid-auto-flow: row; grid-template-columns: repeat(4, 1fr); overflow: visible; }
  }
</style>
