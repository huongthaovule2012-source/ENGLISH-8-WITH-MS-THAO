# ENGLISH-8-WITH-MS-THAO
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="artifact-type" content="tool">
  <meta name="design-style" content="sticker">
  <title>Học tiếng Anh cùng MS Thảo — Unit 6: Lifestyles (Tiếng Anh 8)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,400;0,500;0,600;0,700;0,800;0,900;1,400&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@1.43.0/dist/umd/lucide.min.js"></script>
  <style>
    :root {
      color-scheme: light;

      /* Sticker Style adapted for Joyful Traditional Tet */
      --background: #fff9f0;
      --surface-container-low: #ffffff;
      --surface-container: #fff0db;
      --surface-container-high: #ffe2bd;

      /* Ink */
      --on-surface: #2d120e;
      --on-surface-variant: #6b3b30;

      /* Rules */
      --outline: #a66a58;
      --outline-variant: #edd4be;

      /* Accents */
      --primary: #c91d24;
      --on-primary: #ffffff;
      --primary-container: #ffd166;
      --on-primary-container: #2d120e;
      --secondary: #157347;
      --on-secondary: #ffffff;
      --secondary-container: #d8f3dc;
      --tertiary: #e69500;
      --error: #b91c1c;
      --on-error: #ffffff;
      --error-container: #fee2e2;

      /* Goat & Tet illustration tokens */
      --goat-cream: #fff6e5;
      --goat-shade: #f1dec0;
      --goat-horn: #b4691e;
      --goat-hoof: #4a2518;
      --goat-cheek: #f48c8c;
      --gold-bright: #ffca3a;
      --gold-deep: #d97706;
      --blossom-pink: #ff8fa3;

      /* Data series */
      --data-1: #c91d24;
      --data-2: #157347;
      --data-3: #e69500;
      --data-4: #9a3412;
      --data-context: #d6c2b0;

      /* Semantic */
      --positive: #157347;
      --warning: #b45309;
      --focus: #c91d24;

      /* Fonts */
      --font-headline: 'Be Vietnam Pro', sans-serif;
      --font-body: 'Be Vietnam Pro', sans-serif;
      --font-label: 'Be Vietnam Pro', sans-serif;

      /* Type scale (Focused Tool) */
      --display-size: clamp(1.85rem, 1.35rem + 1.8vw, 2.75rem);
      --headline-size: clamp(1.3rem, 1.1rem + 0.7vw, 1.65rem);
      --subhead-size: clamp(1.0625rem, 1rem + 0.25vw, 1.2rem);
      --body-size: clamp(0.95rem, 0.92rem + 0.15vw, 1.03rem);
      --label-size: 0.75rem;

      /* Shape */
      --rounded: 1.25rem;
      --rounded-lg: 2rem;
      --rounded-full: 9999px;

      /* Spacing scale */
      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.5rem;
      --space-xl: 2.5rem;
      --space-2xl: 4rem;

      /* Tinted colorful Sticker shadows */
      --shadow-red: 0 6px 20px rgb(201 29 36 / 0.16);
      --shadow-red-deep: 0 10px 28px rgb(201 29 36 / 0.28);
      --shadow-jade: 0 6px 20px rgb(21 115 71 / 0.16);
      --shadow-jade-deep: 0 10px 26px rgb(21 115 71 / 0.26);
      --shadow-gold: 0 6px 20px rgb(230 149 0 / 0.18);
      --focus-ring-glow: 0 0 0 4px rgb(201 29 36 / 0.15);
      --bg-aura:
        radial-gradient(circle at 8% 6%, rgb(255 209 102 / 0.22) 0, transparent 28%),
        radial-gradient(circle at 92% 10%, rgb(201 29 36 / 0.08) 0, transparent 26%),
        radial-gradient(circle at 88% 85%, rgb(21 115 71 / 0.08) 0, transparent 30%);

      /* Motion */
      --pop-scale: scale(1.03);
      --lift: translateY(-4px);
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
      --ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1);
      --dur-micro: 120ms;
      --dur-short: 240ms;
      --dur-long: 420ms;
    }

    /* Base reset */
    *, *::before, *::after { box-sizing: border-box; }
    html, body { overflow-x: clip; margin: 0; padding: 0; }
    header { position: static !important; }

    body {
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.65;
      color: var(--on-surface);
      background-color: var(--background);
      background-image: var(--bg-aura);
      min-height: 100vh;
    }

    button, input, select, textarea {
      font-family: inherit;
      font-size: inherit;
    }

    :focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }

    .page-grid {
      display: grid;
      gap: var(--space-lg);
      padding: var(--space-lg);
      max-width: 1200px;
      margin: 0 auto;
      overflow: hidden;
      position: relative;
      z-index: 2;
    }
    .page-grid * { min-width: 0; }

    /* Falling Tet blossoms layer */
    .tet-blossoms {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 1;
    }
    .blossom {
      position: absolute;
      top: -40px;
      opacity: 0.72;
      animation: fallBlossom linear infinite;
      will-change: transform, opacity;
    }
    @keyframes fallBlossom {
      0% { transform: translate3d(0, -30px, 0) rotate(0deg); opacity: 0; }
      10% { opacity: 0.75; }
      90% { opacity: 0.65; }
      100% { transform: translate3d(40px, 105vh, 0) rotate(320deg); opacity: 0; }
    }

    /* Typography */
    .display {
      font-family: var(--font-headline);
      font-weight: 900;
      font-size: var(--display-size);
      letter-spacing: -0.02em;
      line-height: 1.12;
      color: var(--on-surface);
      margin: 0;
    }
    .display em {
      font-style: normal;
      color: var(--primary);
      display: inline-block;
    }

    h2 {
      font-family: var(--font-headline);
      font-weight: 800;
      font-size: var(--headline-size);
      letter-spacing: -0.015em;
      line-height: 1.25;
      margin: 0;
      color: var(--on-surface);
    }
    h2 em {
      font-style: normal;
      color: var(--primary);
    }

    h3 {
      font-family: var(--font-headline);
      font-weight: 700;
      font-size: var(--subhead-size);
      margin: 0;
      color: var(--on-surface);
    }

    .label-kicker {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: var(--on-surface-variant);
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
    }

    /* Hero Masthead */
    .hero-panel {
      background: var(--surface-container-low);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-red);
      padding: var(--space-xl);
      position: relative;
      overflow: hidden;
      display: grid;
      grid-template-columns: minmax(0, 1.35fr) minmax(0, 0.95fr);
      gap: var(--space-xl);
      align-items: center;
    }

    .lantern-row {
      position: absolute;
      top: 0;
      right: var(--space-xl);
      display: flex;
      gap: var(--space-md);
      pointer-events: none;
    }
    .lantern-swing {
      transform-origin: top center;
      animation: lanternSway 3.4s var(--ease-in-out) infinite;
    }
    .lantern-swing:nth-child(2) {
      animation-delay: -1.4s;
    }
    @keyframes lanternSway {
      0%, 100% { transform: rotate(-4deg); }
      50% { transform: rotate(4deg); }
    }

    .hero-brand-pill {
      display: inline-flex;
      align-items: center;
      gap: var(--space-sm);
      background: var(--primary-container);
      color: var(--on-primary-container);
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded-full);
      font-weight: 800;
      font-size: 0.85rem;
      margin-bottom: var(--space-md);
      box-shadow: var(--shadow-gold);
    }

    .hero-subtitle {
      margin: var(--space-md) 0 var(--space-lg);
      color: var(--on-surface-variant);
      max-width: 60ch;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: center;
    }

    /* Animated Goat Stage */
    .goat-stage {
      background: var(--surface-container);
      border-radius: var(--rounded-lg);
      padding: var(--space-lg);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: var(--space-sm);
      position: relative;
      box-shadow: var(--shadow-gold);
      min-height: 250px;
    }

    .goat-speech {
      background: var(--surface-container-low);
      color: var(--on-surface);
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded);
      box-shadow: var(--shadow-red);
      font-size: 0.9rem;
      font-weight: 600;
      text-align: center;
      max-width: 30ch;
      position: relative;
      transition: transform var(--dur-short) var(--ease-bounce);
    }

    .goat-button {
      background: transparent;
      border: none;
      padding: var(--space-xs);
      cursor: pointer;
      border-radius: var(--rounded-lg);
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      transition: transform var(--dur-short) var(--ease-bounce);
    }
    .goat-button:hover { transform: var(--pop-scale); }
    .goat-button:active { transform: scale(0.96); }

    .goat-svg {
      width: 170px;
      height: 155px;
      overflow: visible;
    }

    .goat-body-group {
      transform-origin: 50% 85%;
      animation: goatIdleBob 2.2s var(--ease-in-out) infinite;
    }
    .goat-ear-left {
      transform-origin: 68px 54px;
      animation: earWiggle 3.1s var(--ease-in-out) infinite;
    }
    .goat-ear-right {
      transform-origin: 112px 54px;
      animation: earWiggleRight 3.1s var(--ease-in-out) infinite;
    }
    .goat-tail {
      transform-origin: 36px 96px;
      animation: tailWag 1.3s var(--ease-in-out) infinite;
    }
    .goat-bell {
      transform-origin: 90px 95px;
      animation: bellSwing 1.8s var(--ease-in-out) infinite;
    }
    .goat-eye-blink {
      transform-origin: center;
      animation: goatBlink 4.2s ease-in-out infinite;
    }

    .goat-stage.is-happy .goat-body-group {
      animation: goatJump 0.55s var(--ease-bounce) 2;
    }
    .goat-stage.is-encourage .goat-body-group {
      animation: goatTilt 0.5s var(--ease-bounce) 1;
    }
    .goat-stage.is-trotting .goat-body-group {
      animation: goatTrot 0.35s var(--ease-in-out) 4;
    }

    @keyframes goatIdleBob {
      0%, 100% { transform: translateY(0) scaleY(1); }
      50% { transform: translateY(-5px) scaleY(1.02); }
    }
    @keyframes earWiggle {
      0%, 82%, 100% { transform: rotate(0deg); }
      88% { transform: rotate(-12deg); }
      94% { transform: rotate(6deg); }
    }
    @keyframes earWiggleRight {
      0%, 82%, 100% { transform: rotate(0deg); }
      88% { transform: rotate(12deg); }
      94% { transform: rotate(-6deg); }
    }
    @keyframes tailWag {
      0%, 100% { transform: rotate(-10deg); }
      50% { transform: rotate(18deg); }
    }
    @keyframes bellSwing {
      0%, 100% { transform: rotate(-8deg); }
      50% { transform: rotate(8deg); }
    }
    @keyframes goatBlink {
      0%, 92%, 100% { transform: scaleY(1); }
      96% { transform: scaleY(0.1); }
    }
    @keyframes goatJump {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      45% { transform: translateY(-20px) rotate(-4deg) scale(1.06); }
    }
    @keyframes goatTilt {
      0%, 100% { transform: rotate(0deg); }
      40% { transform: rotate(-7deg); }
      75% { transform: rotate(5deg); }
    }
    @keyframes goatTrot {
      0%, 100% { transform: translateX(0) translateY(0); }
      25% { transform: translateX(6px) translateY(-7px) rotate(3deg); }
      75% { transform: translateX(-6px) translateY(-7px) rotate(-3deg); }
    }

    /* Goat SVG palette classes */
    .goat-fill-cream { fill: var(--goat-cream); }
    .goat-fill-shade { fill: var(--goat-shade); }
    .goat-fill-horn { fill: var(--goat-horn); }
    .goat-fill-hoof { fill: var(--goat-hoof); }
    .goat-fill-cheek { fill: var(--goat-cheek); }
    .goat-fill-red { fill: var(--primary); }
    .goat-fill-gold { fill: var(--gold-bright); }
    .goat-stroke-ink { stroke: var(--on-surface); stroke-width: 2.5; stroke-linecap: round; stroke-linejoin: round; }

    /* Cards & Pills */
    .card {
      background: var(--surface-container-low);
      border-radius: var(--rounded);
      box-shadow: var(--shadow-red);
      padding: var(--space-lg);
      transition: transform var(--dur-short) var(--ease-bounce), box-shadow var(--dur-short) var(--ease-out);
    }
    .card-jade { box-shadow: var(--shadow-jade); }
    .card-gold { box-shadow: var(--shadow-gold); }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--space-sm);
      min-height: 44px;
      padding: var(--space-sm) var(--space-lg);
      border-radius: var(--rounded-full);
      border: none;
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
      transition: transform var(--dur-short) var(--ease-bounce), box-shadow var(--dur-short) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .btn:hover:not(:disabled) { transform: var(--pop-scale); }
    .btn:active:not(:disabled) { transform: scale(0.97); }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; }

    .btn-primary {
      background: var(--primary);
      color: var(--on-primary);
      box-shadow: var(--shadow-red);
    }
    .btn-primary:hover:not(:disabled) { box-shadow: var(--shadow-red-deep); }

    .btn-secondary {
      background: var(--secondary);
      color: var(--on-secondary);
      box-shadow: var(--shadow-jade);
    }
    .btn-secondary:hover:not(:disabled) { box-shadow: var(--shadow-jade-deep); }

    .btn-gold {
      background: var(--primary-container);
      color: var(--on-primary-container);
      box-shadow: var(--shadow-gold);
    }

    .btn-ghost {
      background: var(--surface-container);
      color: var(--on-surface);
    }
    .btn-ghost:hover:not(:disabled) { background: var(--surface-container-high); }

    .btn-sm {
      min-height: 44px;
      padding: var(--space-xs) var(--space-md);
      font-size: 0.9rem;
    }

    /* Badges & Tags */
    .badge {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded-full);
      background: var(--primary-container);
      color: var(--on-primary-container);
      font-weight: 700;
      font-size: 0.82rem;
    }
    .tag {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      padding: 0.2rem 0.7rem;
      border-radius: var(--rounded-full);
      border: 1.5px solid var(--secondary);
      color: var(--secondary);
      font-weight: 700;
      font-size: 0.78rem;
    }
    .tag-red {
      border-color: var(--primary);
      color: var(--primary);
    }

    /* Student Name Gate & Progress Bar */
    .student-panel {
      display: grid;
      grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr);
      gap: var(--space-lg);
      align-items: end;
    }

    .input-group {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .input-label {
      font-weight: 700;
      font-size: 0.9rem;
      color: var(--on-surface);
    }
    .pill-input, .pill-select {
      width: 100%;
      min-height: 46px;
      padding: var(--space-sm) var(--space-lg);
      border-radius: var(--rounded-full);
      border: 2px solid var(--outline);
      background: var(--surface-container);
      color: var(--on-surface);
      font-weight: 600;
      transition: border-color var(--dur-micro) var(--ease-out), box-shadow var(--dur-micro) var(--ease-out);
    }
    .pill-select {
      padding-right: 2.5rem;
    }
    .pill-input:focus, .pill-select:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: var(--focus-ring-glow);
    }

    .form-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: end;
    }
    .form-row .input-group {
      flex: 1 1 220px;
    }

    .inline-msg {
      margin-top: var(--space-sm);
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--error);
      min-height: 1.3em;
    }
    .inline-msg.is-ok { color: var(--positive); }

    /* Stats Strip */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: var(--space-md);
    }
    .stat-card {
      background: var(--surface-container-low);
      border-radius: var(--rounded);
      padding: var(--space-md) var(--space-lg);
      box-shadow: var(--shadow-red);
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .stat-card:nth-child(2) { box-shadow: var(--shadow-gold); }
    .stat-card:nth-child(3) { box-shadow: var(--shadow-jade); }
    .stat-card:nth-child(4) { box-shadow: var(--shadow-red); }

    .stat-val {
      font-weight: 900;
      font-size: clamp(1.35rem, 1.1rem + 0.8vw, 1.85rem);
      font-variant-numeric: tabular-nums;
      color: var(--primary);
      line-height: 1.1;
    }
    .stat-card:nth-child(3) .stat-val { color: var(--secondary); }
    .stat-caption {
      font-size: 0.84rem;
      color: var(--on-surface-variant);
    }

    /* Progress Lollipop Track */
    .progress-track {
      width: 100%;
      height: 14px;
      background: var(--surface-container-high);
      border-radius: var(--rounded-full);
      overflow: hidden;
      position: relative;
    }
    .progress-fill {
      height: 100%;
      width: 0%;
      background: var(--primary);
      border-radius: var(--rounded-full);
      transition: width var(--dur-long) var(--ease-bounce);
    }
    .progress-fill.is-gold {
      background: var(--tertiary);
    }

    /* Quick Jump Nav */
    .section-nav {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: center;
      background: var(--surface-container-low);
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded-full);
      box-shadow: var(--shadow-gold);
    }
    .nav-pill {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      min-height: 44px;
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded-full);
      border: none;
      background: transparent;
      color: var(--on-surface);
      font-weight: 700;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out), transform var(--dur-short) var(--ease-bounce);
    }
    .nav-pill:hover {
      background: var(--surface-container);
      transform: var(--pop-scale);
    }
    .nav-pill.is-active {
      background: var(--primary);
      color: var(--on-primary);
      box-shadow: var(--shadow-red);
    }

    /* Section Header */
    .section-head {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-end;
      gap: var(--space-md);
      margin-bottom: var(--space-md);
    }
    .section-desc {
      margin: var(--space-xs) 0 0;
      color: var(--on-surface-variant);
      max-width: 65ch;
    }

    /* Vocabulary Section */
    .vocab-layout {
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(0, 1.35fr);
      gap: var(--space-lg);
      align-items: start;
    }

    /* Flip Flashcard */
    .flashcard-wrap {
      container-type: inline-size;
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    @container (max-width: 360px) {
      .flashcard {
        padding: var(--space-lg) var(--space-md);
        min-height: 220px;
      }
    }
    .flashcard {
      background: var(--surface-container-low);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-red);
      padding: var(--space-xl) var(--space-lg);
      min-height: 255px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: center;
      text-align: center;
      cursor: pointer;
      border: 3px solid var(--primary-container);
      transition: transform var(--dur-short) var(--ease-bounce), box-shadow var(--dur-short) var(--ease-out);
      user-select: none;
    }
    .flashcard:hover {
      transform: var(--lift);
      box-shadow: var(--shadow-red-deep);
    }
    .flashcard.is-flipped {
      background: var(--surface-container);
      border-color: var(--secondary);
      box-shadow: var(--shadow-jade);
    }
    .fc-word {
      font-weight: 900;
      font-size: clamp(1.6rem, 1.3rem + 1vw, 2.2rem);
      color: var(--primary);
      line-height: 1.15;
    }
    .flashcard.is-flipped .fc-word {
      color: var(--secondary);
    }
    .fc-ipa {
      font-weight: 600;
      color: var(--on-surface-variant);
      font-size: 1rem;
    }
    .fc-meaning {
      font-weight: 800;
      font-size: 1.35rem;
      color: var(--on-surface);
    }
    .fc-example {
      font-size: 0.92rem;
      color: var(--on-surface-variant);
      max-width: 42ch;
    }

    /* Vocab Filter & List */
    .vocab-controls {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: end;
      margin-bottom: var(--space-md);
    }
    .vocab-controls .input-group { flex: 1 1 200px; }

    .vocab-table-wrap {
      max-height: 410px;
      overflow-y: auto;
      border-radius: var(--rounded);
      background: var(--surface-container-low);
    }
    table.vocab-table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 0.92rem;
    }
    table.vocab-table thead th {
      position: sticky;
      top: 0;
      background: var(--surface-container);
      color: var(--on-surface-variant);
      font-size: var(--label-size);
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      padding: var(--space-sm) var(--space-md);
      z-index: 1;
    }
    table.vocab-table tbody tr:nth-child(even) {
      background: var(--surface-container);
    }
    table.vocab-table td {
      padding: var(--space-sm) var(--space-md);
      vertical-align: middle;
    }
    .word-cell {
      font-weight: 800;
      color: var(--primary);
    }
    .speak-mini {
      min-width: 38px;
      min-height: 38px;
      border-radius: var(--rounded-full);
      border: none;
      background: var(--surface-container-high);
      color: var(--on-surface);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      transition: transform var(--dur-short) var(--ease-bounce), background-color var(--dur-micro) var(--ease-out);
    }
    .speak-mini:hover {
      background: var(--primary-container);
      transform: var(--pop-scale);
    }

    /* Word Form & Notes grid */
    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(280px, 100%), 1fr));
      gap: var(--space-lg);
    }
    .note-example {
      background: var(--surface-container);
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded);
      margin-top: var(--space-sm);
      font-size: 0.92rem;
    }

    /* Grammar Interactive Studio */
    .grammar-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-lg);
    }
    .formula-box {
      background: var(--surface-container);
      border-radius: var(--rounded);
      padding: var(--space-md);
      display: grid;
      gap: var(--space-xs);
      margin: var(--space-md) 0;
    }
    .formula-line {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: baseline;
    }
    .formula-code {
      font-weight: 800;
      color: var(--primary);
    }

    .builder-card {
      background: var(--surface-container-low);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-jade);
      padding: var(--space-lg);
      margin-top: var(--space-lg);
    }
    .builder-controls {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-md);
      align-items: end;
      margin: var(--space-md) 0;
    }
    .builder-preview {
      background: var(--surface-container);
      border-radius: var(--rounded);
      padding: var(--space-lg);
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--on-surface);
    }
    .builder-preview .hl-if { color: var(--primary); font-weight: 900; }
    .builder-preview .hl-main { color: var(--secondary); font-weight: 900; }

    /* Pronunciation /br/ & /pr/ Sorter */
    .phonetic-grid {
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(0, 1.25fr);
      gap: var(--space-lg);
    }
    .word-bank {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      margin-top: var(--space-md);
    }
    .sort-chip {
      min-height: 44px;
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded-full);
      border: 2px solid var(--outline-variant);
      background: var(--surface-container-low);
      color: var(--on-surface);
      font-weight: 700;
      cursor: pointer;
      transition: transform var(--dur-short) var(--ease-bounce), background-color var(--dur-micro) var(--ease-out);
    }
    .sort-chip:hover { transform: var(--pop-scale); background: var(--surface-container); }
    .sort-chip.is-selected {
      background: var(--primary-container);
      border-color: var(--primary);
    }
    .sort-chip.is-done-br {
      background: var(--secondary-container);
      border-color: var(--secondary);
      color: var(--secondary);
    }
    .sort-chip.is-done-pr {
      background: var(--surface-container-high);
      border-color: var(--primary);
      color: var(--primary);
    }

    .bucket-row {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-md);
      margin-top: var(--space-md);
    }
    .bucket-btn {
      min-height: 88px;
      border-radius: var(--rounded);
      border: 2px dashed var(--outline);
      background: var(--surface-container);
      padding: var(--space-md);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: var(--space-xs);
      font-weight: 800;
      color: var(--on-surface);
      transition: transform var(--dur-short) var(--ease-bounce), background-color var(--dur-micro) var(--ease-out);
    }
    .bucket-btn:hover {
      background: var(--surface-container-high);
      transform: var(--pop-scale);
    }

    /* Quiz Arena */
    .arena-card {
      background: var(--surface-container-low);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-red);
      padding: var(--space-xl);
      position: relative;
    }
    .quiz-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      margin-bottom: var(--space-lg);
    }
    .quiz-tab {
      min-height: 44px;
      padding: var(--space-xs) var(--space-lg);
      border-radius: var(--rounded-full);
      border: 2px solid var(--outline-variant);
      background: var(--surface-container);
      color: var(--on-surface);
      font-weight: 700;
      cursor: pointer;
      transition: transform var(--dur-short) var(--ease-bounce), background-color var(--dur-micro) var(--ease-out);
    }
    .quiz-tab:hover { transform: var(--pop-scale); }
    .quiz-tab.is-active {
      background: var(--primary);
      border-color: var(--primary);
      color: var(--on-primary);
      box-shadow: var(--shadow-red);
    }

    .quiz-question-box {
      background: var(--surface-container);
      border-radius: var(--rounded);
      padding: var(--space-lg);
      margin: var(--space-md) 0;
    }
    .quiz-q-text {
      font-size: 1.15rem;
      font-weight: 700;
      margin: var(--space-sm) 0 0;
      color: var(--on-surface);
    }

    .options-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-md);
      margin-top: var(--space-md);
    }
    .option-btn {
      min-height: 52px;
      padding: var(--space-sm) var(--space-lg);
      border-radius: var(--rounded-full);
      border: 2px solid var(--outline-variant);
      background: var(--surface-container-low);
      color: var(--on-surface);
      font-weight: 700;
      text-align: left;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: var(--space-sm);
      transition: transform var(--dur-short) var(--ease-bounce), background-color var(--dur-micro) var(--ease-out), box-shadow var(--dur-short) var(--ease-out);
    }
    .option-btn:hover:not(:disabled) {
      transform: var(--pop-scale);
      box-shadow: var(--shadow-gold);
      border-color: var(--primary-container);
    }
    .option-btn.is-correct {
      background: var(--secondary-container);
      border-color: var(--secondary);
      color: var(--secondary);
      box-shadow: var(--shadow-jade);
    }
    .option-btn.is-wrong {
      background: var(--error-container);
      border-color: var(--error);
      color: var(--error);
    }
    .opt-letter {
      width: 30px;
      height: 30px;
      border-radius: var(--rounded-full);
      background: var(--surface-container);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      flex-shrink: 0;
    }

    .quiz-feedback {
      margin-top: var(--space-md);
      padding: var(--space-md) var(--space-lg);
      border-radius: var(--rounded);
      font-weight: 600;
      display: none;
    }
    .quiz-feedback.is-show { display: block; }
    .quiz-feedback.is-right {
      background: var(--secondary-container);
      color: var(--secondary);
    }
    .quiz-feedback.is-wrong {
      background: var(--error-container);
      color: var(--error);
    }

    /* Lucky Li Xi Envelope Reward */
    .lixi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(220px, 100%), 1fr));
      gap: var(--space-md);
      margin-top: var(--space-md);
    }
    .lixi-card {
      background: var(--primary);
      color: var(--on-primary);
      border-radius: var(--rounded);
      padding: var(--space-lg);
      box-shadow: var(--shadow-red);
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      gap: var(--space-sm);
      cursor: pointer;
      border: 3px solid var(--primary-container);
      transition: transform var(--dur-short) var(--ease-bounce);
    }
    .lixi-card:hover:not(:disabled) { transform: var(--lift); }
    .lixi-card.is-opened {
      background: var(--surface-container);
      color: var(--on-surface);
      border-color: var(--secondary);
      box-shadow: var(--shadow-jade);
    }
    .lixi-card.is-locked {
      opacity: 0.68;
      cursor: not-allowed;
    }

    /* Gate notice when student hasn't entered name */
    .name-gate-banner {
      background: var(--primary-container);
      color: var(--on-primary-container);
      border-radius: var(--rounded);
      padding: var(--space-md) var(--space-lg);
      font-weight: 700;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-md);
      margin-bottom: var(--space-md);
    }

    .footer-note {
      text-align: center;
      padding: var(--space-lg);
      color: var(--on-surface-variant);
      font-size: 0.88rem;
    }

    .hidden { display: none !important; }

    /* Responsive adjustments */
    @media (max-width: 900px) {
      .hero-panel,
      .student-panel,
      .vocab-layout,
      .grammar-grid,
      .phonetic-grid {
        grid-template-columns: 1fr;
      }
      .stats-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 640px) {
      .page-grid {
        padding: var(--space-md);
        gap: var(--space-md);
      }
      .hero-panel, .arena-card {
        padding: var(--space-lg);
      }
      .options-grid,
      .bucket-row,
      .stats-grid {
        grid-template-columns: 1fr;
      }
      .lantern-row { display: none; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
      .tet-blossoms { display: none; }
    }
  </style>
</head>
<body>
  <!-- Decorative falling Tet blossoms -->
  <div class="tet-blossoms" aria-hidden="true" id="blossoms-layer"></div>

  <main class="page-grid">
    <!-- 1. HERO MASTHEAD -->
    <header class="hero-panel">
      <div class="lantern-row" aria-hidden="true">
        <svg class="lantern-swing" width="44" height="78" viewBox="0 0 44 78">
          <line x1="22" y1="0" x2="22" y2="14" stroke="var(--gold-deep)" stroke-width="2.5"/>
          <rect x="14" y="14" width="16" height="5" rx="2" fill="var(--gold-bright)"/>
          <ellipse cx="22" cy="36" rx="18" ry="18" fill="var(--primary)"/>
          <ellipse cx="22" cy="36" rx="10" ry="18" fill="none" stroke="var(--gold-bright)" stroke-width="1.5"/>
          <rect x="14" y="53" width="16" height="5" rx="2" fill="var(--gold-bright)"/>
          <line x1="18" y1="58" x2="16" y2="74" stroke="var(--primary)" stroke-width="2.5" stroke-linecap="round"/>
          <line x1="22" y1="58" x2="22" y2="76" stroke="var(--gold-deep)" stroke-width="2.5" stroke-linecap="round"/>
          <line x1="26" y1="58" x2="28" y2="74" stroke="var(--primary)" stroke-width="2.5" stroke-linecap="round"/>
        </svg>
        <svg class="lantern-swing" width="38" height="68" viewBox="0 0 44 78">
          <line x1="22" y1="0" x2="22" y2="14" stroke="var(--gold-deep)" stroke-width="2.5"/>
          <rect x="14" y="14" width="16" height="5" rx="2" fill="var(--gold-bright)"/>
          <ellipse cx="22" cy="36" rx="18" ry="18" fill="var(--primary)"/>
          <ellipse cx="22" cy="36" rx="10" ry="18" fill="none" stroke="var(--gold-bright)" stroke-width="1.5"/>
          <rect x="14" y="53" width="16" height="5" rx="2" fill="var(--gold-bright)"/>
          <line x1="22" y1="58" x2="22" y2="75" stroke="var(--gold-deep)" stroke-width="2.5" stroke-linecap="round"/>
        </svg>
      </div>

      <div>
        <div class="hero-brand-pill">
          <i data-lucide="sparkles" aria-hidden="true"></i>
          <span>Chủ đề Tết Sum Vầy • Tiếng Anh 8</span>
        </div>
        <h1 class="display">Học tiếng Anh cùng <em>MS Thảo</em></h1>
        <p class="hero-subtitle">
          Góc ôn tập <strong>Unit 6: Lifestyles</strong> thật vui tươi đầu xuân — tổng hợp đầy đủ Từ vựng, Word Form, Ngữ pháp <em>Thì tương lai đơn</em> &amp; <em>Câu điều kiện loại 1</em>, cụm âm <code>/br/</code> &amp; <code>/pr/</code> cùng đấu trường nhận Lì Xì may mắn!
        </p>
        <div class="hero-actions">
          <button type="button" class="btn btn-primary" id="btn-music-toggle" onclick="toggleBackgroundMusic()">
            <i data-lucide="music" aria-hidden="true"></i>
            <span id="music-btn-label">Bật nhạc Tết</span>
          </button>
          <button type="button" class="btn btn-secondary" id="btn-sfx-toggle" onclick="toggleSfx()">
            <i data-lucide="volume-2" aria-hidden="true"></i>
            <span id="sfx-btn-label">Âm thanh: Bật</span>
          </button>
          <button type="button" class="btn btn-gold" onclick="jumpToSection('sec-quiz')">
            <i data-lucide="gift" aria-hidden="true"></i>
            <span>Thi nhận Lì Xì ngay</span>
          </button>
        </div>
      </div>

      <!-- Animated Goat Mascot Stage -->
      <div class="goat-stage" id="goat-stage">
        <div class="goat-speech" id="goat-speech">
          Be-he! Em hãy nhập tên ở dưới để cùng Bé Dê và MS Thảo hái lộc Unit 6 nhé!
        </div>
        <button type="button" class="goat-button" onclick="pokeGoat()" aria-label="Chạm vào Bé Dê để nghe lời chúc Tết">
          <svg class="goat-svg" viewBox="0 0 180 160" aria-hidden="true">
            <!-- Ground shadow -->
            <ellipse cx="90" cy="146" rx="46" ry="8" fill="var(--outline-variant)"/>
            <g class="goat-body-group">
              <!-- Tail -->
              <path class="goat-tail goat-fill-cream goat-stroke-ink" d="M38 98 Q22 86 28 74 Q38 80 44 92 Z"/>
              <!-- Back legs -->
              <rect x="48" y="112" width="12" height="28" rx="6" class="goat-fill-shade goat-stroke-ink"/>
              <rect x="48" y="132" width="12" height="9" rx="4" class="goat-fill-hoof goat-stroke-ink"/>
              <rect x="104" y="112" width="12" height="28" rx="6" class="goat-fill-shade goat-stroke-ink"/>
              <rect x="104" y="132" width="12" height="9" rx="4" class="goat-fill-hoof goat-stroke-ink"/>
              <!-- Body -->
              <ellipse cx="82" cy="96" rx="44" ry="29" class="goat-fill-cream goat-stroke-ink"/>
              <!-- Front legs -->
              <rect x="58" y="116" width="13" height="28" rx="6" class="goat-fill-cream goat-stroke-ink"/>
              <rect x="58" y="136" width="13" height="9" rx="4" class="goat-fill-hoof goat-stroke-ink"/>
              <rect x="94" y="116" width="13" height="28" rx="6" class="goat-fill-cream goat-stroke-ink"/>
              <rect x="94" y="136" width="13" height="9" rx="4" class="goat-fill-hoof goat-stroke-ink"/>
              <!-- Festive Tet Ao Dai / Scarf -->
              <path d="M62 78 Q92 98 118 82 L114 96 Q90 108 62 92 Z" class="goat-fill-red goat-stroke-ink"/>
              <!-- Lucky Golden Bell -->
              <g class="goat-bell">
                <circle cx="92" cy="100" r="8" class="goat-fill-gold goat-stroke-ink"/>
                <circle cx="92" cy="102" r="2" fill="var(--on-surface)"/>
              </g>
              <!-- Ears -->
              <g class="goat-ear-left">
                <ellipse cx="62" cy="54" rx="16" ry="7" transform="rotate(-22 62 54)" class="goat-fill-cream goat-stroke-ink"/>
                <ellipse cx="62" cy="55" rx="9" ry="3.5" transform="rotate(-22 62 55)" class="goat-fill-cheek"/>
              </g>
              <g class="goat-ear-right">
                <ellipse cx="122" cy="54" rx="16" ry="7" transform="rotate(22 122 54)" class="goat-fill-cream goat-stroke-ink"/>
                <ellipse cx="122" cy="55" rx="9" ry="3.5" transform="rotate(22 122 55)" class="goat-fill-cheek"/>
              </g>
              <!-- Horns -->
              <path d="M78 36 Q68 14 56 20 Q66 28 74 40 Z" class="goat-fill-horn goat-stroke-ink"/>
              <path d="M106 36 Q116 14 128 20 Q118 28 110 40 Z" class="goat-fill-horn goat-stroke-ink"/>
              <!-- Head -->
              <ellipse cx="92" cy="58" rx="28" ry="26" class="goat-fill-cream goat-stroke-ink"/>
              <!-- Tet Khan Dong Hat -->
              <path d="M72 37 Q92 26 112 37 L108 45 Q92 38 76 45 Z" class="goat-fill-red goat-stroke-ink"/>
              <circle cx="92" cy="36" r="4.5" class="goat-fill-gold goat-stroke-ink"/>
              <!-- Cute Goat Beard -->
              <path d="M87 82 Q92 94 97 82 Z" class="goat-fill-shade goat-stroke-ink"/>
              <!-- Eyes -->
              <g class="goat-eye-blink">
                <circle cx="81" cy="56" r="4" fill="var(--on-surface)"/>
                <circle cx="82.5" cy="54.5" r="1.4" fill="var(--on-primary)"/>
                <circle cx="103" cy="56" r="4" fill="var(--on-surface)"/>
                <circle cx="104.5" cy="54.5" r="1.4" fill="var(--on-primary)"/>
              </g>
              <!-- Rosy Cheeks -->
              <ellipse cx="73" cy="64" rx="5" ry="3" class="goat-fill-cheek"/>
              <ellipse cx="111" cy="64" rx="5" ry="3" class="goat-fill-cheek"/>
              <!-- Nose & Smile -->
              <ellipse cx="92" cy="66" rx="5" ry="3.5" class="goat-fill-cheek goat-stroke-ink"/>
              <path d="M85 73 Q92 79 99 73" fill="none" class="goat-stroke-ink"/>
            </g>
          </svg>
          <span class="label-kicker">Chạm vào Bé Dê để nghe tiếng chuông &amp; lời chúc</span>
        </button>
      </div>
    </header>

    <!-- 2. STUDENT NAME ENTRY & LIVE DASHBOARD -->
    <section class="card card-gold" aria-labelledby="student-heading">
      <div class="student-panel">
        <div>
          <span class="label-kicker">
            <i data-lucide="user" aria-hidden="true"></i>
            <span>Điểm danh đầu năm</span>
          </span>
          <h2 id="student-heading">Hồ sơ học sinh &amp; Bảng <em>Lì Xì</em></h2>

          <!-- Name Input Form -->
          <div id="name-entry-box" style="margin-top: var(--space-md);">
            <div class="form-row">
              <div class="input-group">
                <label class="input-label" for="student-name-input">Tên của em (bắt buộc trước khi làm bài)</label>
                <input
                  type="text"
                  id="student-name-input"
                  class="pill-input"
                  maxlength="40"
                  placeholder="Ví dụ: Minh Anh 8A1"
                  onkeydown="handleNameKeydown(event)"
                >
              </div>
              <button type="button" class="btn btn-primary" onclick="saveStudentName()">
                <i data-lucide="check-circle-2" aria-hidden="true"></i>
                <span>Bắt đầu học &amp; làm bài</span>
              </button>
            </div>
            <div class="inline-msg" id="name-msg" aria-live="polite"></div>
          </div>

          <!-- Active Student Greeting -->
          <div id="active-student-box" class="hidden" style="margin-top: var(--space-md);">
            <div style="display: flex; flex-wrap: wrap; align-items: center; gap: var(--space-sm);">
              <span class="badge" style="font-size: 1rem; padding: var(--space-sm) var(--space-lg);">
                <i data-lucide="award" aria-hidden="true"></i>
                <span>Học sinh: <strong id="display-student-name"></strong></span>
              </span>
              <button type="button" class="btn btn-ghost btn-sm" onclick="editStudentName()">
                <span>Đổi tên</span>
              </button>
              <button type="button" class="btn btn-ghost btn-sm" id="btn-reset-progress" onclick="resetProgress(this)">
                <i data-lucide="rotate-ccw" aria-hidden="true"></i>
                <span>Làm mới điểm</span>
              </button>
            </div>
            <p class="section-desc" id="student-greeting-sub" style="margin-top: var(--space-sm);"></p>
          </div>
        </div>

        <!-- Progress bar + Rank -->
        <div>
          <div style="display: flex; justify-content: space-between; align-items: baseline; margin-bottom: var(--space-xs);">
            <span class="label-kicker">Tiến độ hái lộc Unit 6</span>
            <strong id="progress-pct-text" style="color: var(--primary);">0%</strong>
          </div>
          <div class="progress-track" role="progressbar" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0" id="overall-progress-bar">
            <div class="progress-fill" id="overall-progress-fill"></div>
          </div>
          <div style="display: flex; justify-content: space-between; align-items: center; margin-top: var(--space-sm); gap: var(--space-sm); flex-wrap: wrap;">
            <span class="tag" id="student-rank-tag">Cấp độ: Mầm Mai Xuân</span>
            <span style="font-size: 0.85rem; color: var(--on-surface-variant);" id="next-lixi-hint">Đạt 50 điểm để mở Bao Lì Xì 1!</span>
          </div>
        </div>
      </div>

      <!-- 4 Key Figures -->
      <div class="stats-grid" style="margin-top: var(--space-lg);">
        <div class="stat-card">
          <span class="label-kicker">Điểm Lộc Xuân</span>
          <span class="stat-val" id="stat-score">0</span>
          <span class="stat-caption">Mỗi câu đúng +10 điểm</span>
        </div>
        <div class="stat-card">
          <span class="label-kicker">Chuỗi Đúng (Streak)</span>
          <span class="stat-val" id="stat-streak">0</span>
          <span class="stat-caption">Kỷ lục: <strong id="stat-best-streak">0</strong> câu</span>
        </div>
        <div class="stat-card">
          <span class="label-kicker">Số câu đã chinh phục</span>
          <span class="stat-val" id="stat-answered">0 / 42</span>
          <span class="stat-caption">Tổng kho câu hỏi Unit 6</span>
        </div>
        <div class="stat-card">
          <span class="label-kicker">Bao Lì Xì đã mở</span>
          <span class="stat-val" id="stat-lixi">0 / 3</span>
          <span class="stat-caption">Quà động viên từ MS Thảo</span>
        </div>
      </div>
    </section>

    <!-- Navigation Pills -->
    <nav class="section-nav" aria-label="Điều hướng các phần ôn tập">
      <button type="button" class="nav-pill is-active" onclick="jumpToSection('sec-vocab', this)">
        <i data-lucide="book-open" aria-hidden="true"></i>
        <span>1. Từ vựng &amp; Word Form</span>
      </button>
      <button type="button" class="nav-pill" onclick="jumpToSection('sec-grammar', this)">
        <i data-lucide="layers" aria-hidden="true"></i>
        <span>2. Ngữ pháp Unit 6</span>
      </button>
      <button type="button" class="nav-pill" onclick="jumpToSection('sec-phonetic', this)">
        <i data-lucide="mic" aria-hidden="true"></i>
        <span>3. Phát âm /br/ &amp; /pr/</span>
      </button>
      <button type="button" class="nav-pill" onclick="jumpToSection('sec-quiz', this)">
        <i data-lucide="gift" aria-hidden="true"></i>
        <span>4. Phòng Thi Lì Xì</span>
      </button>
    </nav>

    <!-- 3. SECTION 1: VOCABULARY & WORD FORM -->
    <section id="sec-vocab" aria-labelledby="vocab-heading">
      <div class="section-head">
        <div>
          <span class="label-kicker">Phần A • Vocabulary &amp; Word Form</span>
          <h2 id="vocab-heading">Kho Từ Vựng Unit 6: <em>Lifestyles</em></h2>
          <p class="section-desc">Chạm vào thẻ để lật xem nghĩa tiếng Việt, bấm biểu tượng loa để nghe phát âm chuẩn và tra cứu nhanh toàn bộ 38 từ vựng trọng tâm.</p>
        </div>
        <span class="badge" id="vocab-count-badge">38 từ vựng chuẩn SGK</span>
      </div>

      <div class="vocab-layout">
        <!-- Interactive Flashcard -->
        <div class="flashcard-wrap">
          <div
            class="flashcard"
            id="flashcard-box"
            role="button"
            tabindex="0"
            onclick="flipFlashcard()"
            onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();flipFlashcard();}"
            aria-label="Thẻ ghi nhớ từ vựng, nhấn để lật thẻ"
          >
            <div style="width: 100%; display: flex; justify-content: space-between; align-items: center;">
              <span class="tag" id="fc-pos">(n)</span>
              <span class="label-kicker" id="fc-counter">Thẻ 1 / 38</span>
            </div>

            <div style="margin: var(--space-md) 0;">
              <div class="fc-word" id="fc-word">lifestyle</div>
              <div class="fc-ipa" id="fc-ipa">/ˈlaɪfstaɪl/</div>
              <div class="fc-meaning hidden" id="fc-meaning" style="margin-top: var(--space-sm);">lối sống</div>
              <div class="fc-example hidden" id="fc-example" style="margin-top: var(--space-xs);"></div>
            </div>

            <span class="label-kicker" id="fc-hint">Chạm thẻ để xem nghĩa tiếng Việt</span>
          </div>

          <div style="display: flex; flex-wrap: wrap; gap: var(--space-sm); justify-content: space-between; align-items: center;">
            <button type="button" class="btn btn-ghost btn-sm" onclick="prevFlashcard()">
              <span>← Thẻ trước</span>
            </button>
            <button type="button" class="btn btn-secondary btn-sm" onclick="speakCurrentFlashcard()">
              <i data-lucide="volume-2" aria-hidden="true"></i>
              <span>Nghe đọc</span>
            </button>
            <button type="button" class="btn btn-primary btn-sm" onclick="nextFlashcard()">
              <span>Thẻ tiếp →</span>
            </button>
          </div>
        </div>

        <!-- Searchable & Filterable Vocabulary Table -->
        <div class="card card-jade">
          <div class="vocab-controls">
            <div class="input-group">
              <label class="input-label" for="vocab-search">Tìm từ tiếng Anh hoặc nghĩa</label>
              <input
                type="search"
                id="vocab-search"
                class="pill-input"
                placeholder="Gõ: dogsled, thói quen, greet..."
                oninput="filterVocabTable()"
              >
            </div>
            <div class="input-group" style="max-width: 190px;">
              <label class="input-label" for="vocab-filter-pos">Loại từ</label>
              <select id="vocab-filter-pos" class="pill-select" onchange="filterVocabTable()">
                <option value="all">Tất cả loại từ</option>
                <option value="n">Danh từ (n)</option>
                <option value="v">Động từ (v)</option>
                <option value="adj">Tính từ (adj)</option>
                <option value="phrase">Cụm từ</option>
              </select>
            </div>
          </div>

          <div class="vocab-table-wrap">
            <table class="vocab-table">
              <thead>
                <tr>
                  <th>Từ / Cụm từ</th>
                  <th>Loại</th>
                  <th>Phiên âm</th>
                  <th>Nghĩa tiếng Việt</th>
                  <th>Nghe</th>
                </tr>
              </thead>
              <tbody id="vocab-table-body"></tbody>
            </table>
          </div>
        </div>
      </div>

      <!-- Important Notes & Word Form -->
      <div class="card-grid" style="margin-top: var(--space-lg);">
        <article class="card">
          <span class="tag tag-red">Lưu ý cấu trúc 1</span>
          <h3 style="margin-top: var(--space-sm);">in the habit of + V-ing</h3>
          <p style="margin: var(--space-xs) 0;">Theo sau cụm từ <strong>in the habit of</strong> (có thói quen làm gì) là dạng động từ thêm <strong>-ing</strong> (V-ing).</p>
          <div class="note-example">
            <div><strong>Example 1:</strong> Some people are <em>in the habit of having</em> breakfast on the street.</div>
            <div style="margin-top: var(--space-xs);"><strong>Example 2:</strong> My father is <em>in the habit of turning</em> on the TV as soon as he gets home.</div>
          </div>
        </article>

        <article class="card card-gold">
          <span class="tag tag-red">Lưu ý cấu trúc 2</span>
          <h3 style="margin-top: var(--space-sm);">be + in a hurry</h3>
          <p style="margin: var(--space-xs) 0;">Cụm từ <strong>in a hurry</strong> (đang vội) thường đứng sau động từ <strong>be</strong> (am / is / are).</p>
          <div class="note-example">
            <div><strong>Example 1:</strong> She can't talk to her daughter because she <em>is in a hurry</em>.</div>
            <div style="margin-top: var(--space-xs);"><strong>Example 2:</strong> If you <em>aren't in a hurry</em>, can you drink a cup of coffee with me?</div>
          </div>
        </article>

        <article class="card card-jade">
          <span class="tag">Bảng Word Form trọng tâm</span>
          <h3 style="margin-top: var(--space-sm);">Gia đình từ (Word Family)</h3>
          <div class="vocab-table-wrap" style="max-height: 220px; margin-top: var(--space-sm);">
            <table class="vocab-table">
              <thead>
                <tr>
                  <th>Verb</th>
                  <th>Noun</th>
                  <th>Adj / Adv</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td class="word-cell">experience</td>
                  <td>experience</td>
                  <td>experienced, experiential</td>
                </tr>
                <tr>
                  <td class="word-cell">depend</td>
                  <td>independence, dependence, dependant</td>
                  <td>independent, dependent</td>
                </tr>
                <tr>
                  <td class="word-cell">maintain</td>
                  <td>maintenance</td>
                  <td>—</td>
                </tr>
                <tr>
                  <td class="word-cell">interact</td>
                  <td>interaction</td>
                  <td>interactive / interactively</td>
                </tr>
                <tr>
                  <td class="word-cell">—</td>
                  <td>nomad</td>
                  <td>nomadic</td>
                </tr>
                <tr>
                  <td class="word-cell">revive</td>
                  <td>revival, revivalism</td>
                  <td>revivalist</td>
                </tr>
              </tbody>
            </table>
          </div>
        </article>
      </div>
    </section>

    <!-- 4. SECTION 2: GRAMMAR -->
    <section id="sec-grammar" aria-labelledby="grammar-heading">
      <div class="section-head">
        <div>
          <span class="label-kicker">Phần B • Grammar Focus</span>
          <h2 id="grammar-heading">Ngữ Pháp: Tương Lai Đơn &amp; <em>Điều Kiện Loại 1</em></h2>
          <p class="section-desc">Nắm vững công thức, dấu hiệu nhận biết và thử ngay công cụ ghép câu điều kiện tương tác bên dưới.</p>
        </div>
      </div>

      <div class="grammar-grid">
        <!-- Future Simple -->
        <article class="card">
          <span class="badge">Ngữ pháp 1</span>
          <h3 style="margin-top: var(--space-sm); font-size: 1.3rem;">Future Simple Tense (Thì tương lai đơn)</h3>
          <div class="formula-box">
            <div class="formula-line">
              <span class="tag">Khẳng định (+)</span>
              <span class="formula-code">S + will + Vo</span>
            </div>
            <div class="formula-line">
              <span class="tag tag-red">Phủ định (−)</span>
              <span class="formula-code">S + will not (won't) + Vo</span>
            </div>
            <div class="formula-line">
              <span class="tag">Nghi vấn (?)</span>
              <span class="formula-code">Will + S + Vo?</span>
            </div>
          </div>
          <p><strong>Ví dụ chuẩn:</strong> We <em>will go</em> to the Ethnology Museum. / She <em>won't attend</em> the festival tomorrow.</p>
          <p><strong>6 cách dùng chính:</strong></p>
          <ul style="margin: var(--space-xs) 0; padding-left: 1.2rem;">
            <li>Sự việc sẽ xảy ra trong tương lai: <em>The Ban Flower Festival will take place next week.</em></li>
            <li>Quyết định ngay lúc nói: <em>Calm down! I'll help you to fix this machine.</em></li>
            <li>Dự đoán tương lai: <em>I think human beings will live in the sea in fifty years.</em></li>
            <li>Lời yêu cầu / đề nghị: <em>Will you go swimming with me?</em></li>
            <li>Lời hứa: <em>I will never tell anyone about your secrets.</em></li>
            <li>Dùng trong câu điều kiện loại 1.</li>
          </ul>
          <p style="margin-bottom: 0;"><strong>Dấu hiệu:</strong> <code>soon</code>, <code>tomorrow</code>, <code>in the future</code>, <code>next week/month/year</code>…</p>
        </article>

        <!-- First Conditional -->
        <article class="card card-jade">
          <span class="badge">Ngữ pháp 2</span>
          <h3 style="margin-top: var(--space-sm); font-size: 1.3rem;">First Conditional (Câu điều kiện loại 1)</h3>
          <p style="margin-top: var(--space-xs);">Diễn tả sự việc có thể xảy ra ở hiện tại hoặc tương lai khi có một điều kiện nhất định xảy ra trước.</p>
          <div class="formula-box">
            <div class="formula-line">
              <span class="tag tag-red">Mệnh đề If (Hiện tại đơn)</span>
              <span class="formula-code">If + S + V(s/es)</span>
            </div>
            <div class="formula-line">
              <span class="tag">Mệnh đề chính (Tương lai đơn)</span>
              <span class="formula-code">, S + will / won't + Vo</span>
            </div>
          </div>
          <p><strong>Ví dụ:</strong> <em>If the baby is hungry, he will cry.</em></p>
          <p><strong>3 Lưu ý vàng của MS Thảo:</strong></p>
          <ul style="margin: var(--space-xs) 0; padding-left: 1.2rem;">
            <li><strong>Đảo mệnh đề:</strong> Mệnh đề chính đứng trước thì <strong>KHÔNG</strong> dùng dấu phẩy.<br><em>You will finish the report if you keep working.</em></li>
            <li><strong>Động từ khuyết thiếu:</strong> Mệnh đề chính có thể dùng <code>can</code>, <code>may</code>, <code>must</code> thay cho <code>will</code>.<br><em>You may have diabetes if you eat much sweetened food.</em></li>
            <li><strong>Cấu trúc Unless (= If ... not):</strong><br><em>You will fail the test unless you study harder.</em></li>
          </ul>
        </article>
      </div>

      <!-- Interactive Conditional Sentence Lab -->
      <div class="builder-card">
        <span class="label-kicker">Phòng thí nghiệm câu điều kiện</span>
        <h3 style="margin-top: var(--space-xs);">Thử đổi vị trí mệnh đề &amp; cấu trúc <em>If / Unless</em></h3>
        <div class="builder-controls">
          <div class="input-group" style="flex: 1 1 200px;">
            <label class="input-label" for="builder-scenario">Chọn tình huống mẫu</label>
            <select id="builder-scenario" class="pill-select" onchange="updateConditionalBuilder()">
              <option value="study">Học chăm / Trượt bài kiểm tra</option>
              <option value="rain">Trời mưa / Ở nhà đọc sách</option>
              <option value="early">Dậy sớm / Đi làm đúng giờ</option>
              <option value="sweet">Ăn nhiều đồ ngọt / Có thể mắc bệnh</option>
            </select>
          </div>
          <div class="input-group" style="flex: 1 1 180px;">
            <label class="input-label" for="builder-conj">Liên từ điều kiện</label>
            <select id="builder-conj" class="pill-select" onchange="updateConditionalBuilder()">
              <option value="if">Dùng If (Nếu)</option>
              <option value="unless">Dùng Unless (Trừ khi / Nếu không)</option>
            </select>
          </div>
          <div class="input-group" style="flex: 1 1 180px;">
            <label class="input-label" for="builder-order">Thứ tự mệnh đề</label>
            <select id="builder-order" class="pill-select" onchange="updateConditionalBuilder()">
              <option value="if-first">Mệnh đề điều kiện trước (có dấu phẩy)</option>
              <option value="main-first">Mệnh đề chính trước (không dấu phẩy)</option>
            </select>
          </div>
        </div>
        <div class="builder-preview" id="builder-output" aria-live="polite"></div>
        <p id="builder-explain" style="margin: var(--space-sm) 0 0; color: var(--on-surface-variant); font-size: 0.92rem;"></p>
      </div>
    </section>

    <!-- 5. SECTION 3: PRONUNCIATION /br/ & /pr/ -->
    <section id="sec-phonetic" aria-labelledby="phonetic-heading">
      <div class="section-head">
        <div>
          <span class="label-kicker">Phần C • Pronunciation</span>
          <h2 id="phonetic-heading">Phân Biệt Cụm Phụ Âm <em>/br/</em> &amp; <em>/pr/</em></h2>
          <p class="section-desc">Phân biệt bằng độ rung dây thanh quản, sau đó luyện phân loại nhanh 20 từ vựng chuẩn trong đề cương Unit 6.</p>
        </div>
      </div>

      <div class="phonetic-grid">
        <div class="card">
          <h3>Quy tắc phát âm nhanh</h3>
          <div class="formula-box">
            <div class="formula-line">
              <span class="tag">/br/ = /b/ + /r/</span>
              <span><strong>Dây thanh RUNG</strong> ở cổ họng (âm hữu thanh)</span>
            </div>
            <p style="margin: var(--space-xs) 0 0; font-size: 0.92rem;">
              Ví dụ: <em>bride, brilliant, library, bracelet, brother, breakfast</em>
            </p>
          </div>
          <div class="formula-box">
            <div class="formula-line">
              <span class="tag tag-red">/pr/ = /p/ + /r/</span>
              <span><strong>KHÔNG rung</strong> dây thanh, bật hơi nhẹ (âm vô thanh)</span>
            </div>
            <p style="margin: var(--space-xs) 0 0; font-size: 0.92rem;">
              Ví dụ: <em>prize, problem, apricot, pretty, princess, present</em>
            </p>
          </div>
          <button type="button" class="btn btn-gold btn-sm" onclick="speakWord('breakfast, brother, bracelet, prize, apricot, pretty')">
            <i data-lucide="volume-2" aria-hidden="true"></i>
            <span>Nghe đọc mẫu cặp /br/ &amp; /pr/</span>
          </button>
        </div>

        <!-- Interactive Word Sorter -->
        <div class="card card-jade">
          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: var(--space-sm);">
            <h3>Trò chơi xếp giỏ từ vựng (/br/ hay /pr/)</h3>
            <span class="badge" id="sort-score-badge">Đã xếp: 0 / 20</span>
          </div>
          <p style="margin: var(--space-xs) 0 0; font-size: 0.9rem; color: var(--on-surface-variant);">
            Bước 1: Chạm chọn một từ bên dưới • Bước 2: Bấm vào giỏ <strong>/br/</strong> hoặc <strong>/pr/</strong> tương ứng.
          </p>

          <div class="word-bank" id="sort-word-bank"></div>

          <div class="bucket-row">
            <button type="button" class="bucket-btn" onclick="assignSortBucket('br')">
              <span class="tag">/br/ — Rung họng</span>
              <span id="bucket-br-count">0 từ</span>
            </button>
            <button type="button" class="bucket-btn" onclick="assignSortBucket('pr')">
              <span class="tag tag-red">/pr/ — Bật hơi</span>
              <span id="bucket-pr-count">0 từ</span>
            </button>
          </div>
          <div class="inline-msg" id="sort-feedback" aria-live="polite"></div>
        </div>
      </div>
    </section>

    <!-- 6. SECTION 4: INTERACTIVE PRACTICE & QUIZ ARENA -->
    <section id="sec-quiz" aria-labelledby="quiz-heading">
      <div class="section-head">
        <div>
          <span class="label-kicker">Phần D • Đấu trường thực hành</span>
          <h2 id="quiz-heading">Phòng Thi <em>Lì Xì</em> Unit 6</h2>
          <p class="section-desc">Hệ thống câu hỏi được biên soạn sát từ bài tập Từ vựng, Word Form, Ngữ pháp và Phát âm Unit 6. Đạt các mốc điểm để mở 3 Bao Lì Xì may mắn!</p>
        </div>
      </div>

      <!-- Reminder banner if student hasn't entered name -->
      <div class="name-gate-banner" id="quiz-name-gate">
        <span>Bé Dê nhắc nhỏ: Em hãy nhập tên ở phần "Hồ sơ học sinh" phía trên trước khi làm bài để lưu điểm nhé!</span>
        <button type="button" class="btn btn-primary btn-sm" onclick="focusNameInput()">
          <span>Nhập tên ngay ↑</span>
        </button>
      </div>

      <div class="arena-card">
        <!-- Category Tabs inside Quiz Arena -->
        <div class="quiz-tabs" role="tablist" aria-label="Chọn chuyên đề luyện tập">
          <button type="button" class="quiz-tab is-active" onclick="switchQuizMode('vocab', this)">
            Từ vựng &amp; Word Form (14 câu)
          </button>
          <button type="button" class="quiz-tab" onclick="switchQuizMode('grammar', this)">
            Ngữ pháp Will / If / Unless (14 câu)
          </button>
          <button type="button" class="quiz-tab" onclick="switchQuizMode('phonetic', this)">
            Phát âm &amp; Trọng âm (8 câu)
          </button>
          <button type="button" class="quiz-tab" onclick="switchQuizMode('mixed', this)">
            Tổng hợp Lì Xì (6 câu nâng cao)
          </button>
        </div>

        <!-- Quiz Question Area -->
        <div id="quiz-active-pane">
          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: var(--space-sm);">
            <span class="badge" id="quiz-q-counter">Câu 1 / 14</span>
            <span class="tag" id="quiz-q-topic">Vocabulary</span>
          </div>

          <div class="quiz-question-box">
            <span class="label-kicker" id="quiz-q-instruction">Chọn đáp án đúng nhất:</span>
            <p class="quiz-q-text" id="quiz-q-text"></p>
          </div>

          <div class="options-grid" id="quiz-options-grid"></div>

          <div class="quiz-feedback" id="quiz-feedback" aria-live="polite"></div>

          <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: var(--space-sm); margin-top: var(--space-lg);">
            <button type="button" class="btn btn-ghost btn-sm" onclick="prevQuizQuestion()">
              <span>← Câu trước</span>
            </button>
            <div style="display: flex; gap: var(--space-sm); flex-wrap: wrap;">
              <button type="button" class="btn btn-gold btn-sm" onclick="showQuizHint()">
                <i data-lucide="sparkles" aria-hidden="true"></i>
                <span>Gợi ý của Bé Dê</span>
              </button>
              <button type="button" class="btn btn-primary btn-sm" id="btn-next-question" onclick="nextQuizQuestion()">
                <span>Câu tiếp theo →</span>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Lucky Tet Envelopes (Bao Li Xi) -->
      <div class="card card-gold" style="margin-top: var(--space-lg);">
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: var(--space-sm);">
          <div>
            <span class="label-kicker">Phần thưởng động viên</span>
            <h3>Mở Bao Lì Xì Chúc Xuân từ MS Thảo</h3>
          </div>
          <span class="badge" id="lixi-status-badge">Đang tích lũy điểm…</span>
        </div>

        <div class="lixi-grid" id="lixi-grid">
          <button type="button" class="lixi-card is-locked" id="lixi-0" onclick="openLixi(0)">
            <i data-lucide="gift" aria-hidden="true"></i>
            <strong>Bao Lì Xì 1 • Khai Bút</strong>
            <span id="lixi-desc-0">Mở khóa khi đạt 50 điểm</span>
          </button>
          <button type="button" class="lixi-card is-locked" id="lixi-1" onclick="openLixi(1)">
            <i data-lucide="gift" aria-hidden="true"></i>
            <strong>Bao Lì Xì 2 • Tấn Tài</strong>
            <span id="lixi-desc-1">Mở khóa khi đạt 120 điểm</span>
          </button>
          <button type="button" class="lixi-card is-locked" id="lixi-2" onclick="openLixi(2)">
            <i data-lucide="gift" aria-hidden="true"></i>
            <strong>Bao Lì Xì 3 • Trạng Nguyên</strong>
            <span id="lixi-desc-2">Mở khóa khi đạt 220 điểm</span>
          </button>
        </div>
      </div>
    </section>

    <footer class="footer-note">
      <strong>Học tiếng Anh cùng MS Thảo</strong> — Chuyên đề Unit 6: Lifestyles (Tiếng Anh 8). Nguồn nội dung ôn tập từ tài liệu bài giảng Unit 6. Chúc các em một năm mới mạnh khỏe, chăm ngoan và đạt điểm 10 rực rỡ!
    </footer>
  </main>

  <api-shim></api-shim>

  <script>
    /* ================= DATA (BACKTICK LITERALS FOR SAFE QUOTES) ================= */
    const VOCAB_LIST = [
      { word: `style`, pos: `n`, ipa: `/staɪl/`, meaning: `lối, phong cách`, ex: `Everyone has their own style of learning.` },
      { word: `lifestyle`, pos: `n`, ipa: `/ˈlaɪfstaɪl/`, meaning: `lối sống`, ex: `The city lifestyle seems to suit her.` },
      { word: `greet`, pos: `v`, ipa: `/ɡriːt/`, meaning: `chào, chào hỏi`, ex: `The teacher greeted each child with a friendly hello.` },
      { word: `greeting`, pos: `n`, ipa: `/ˈɡriːtɪŋ/`, meaning: `lời chào`, ex: `Shaking hands is a common way of greeting.` },
      { word: `title`, pos: `n`, ipa: `/ˈtaɪtl/`, meaning: `tước vị, danh hiệu`, ex: `Ms is a title that says nothing about marital status.` },
      { word: `different`, pos: `adj`, ipa: `/ˈdɪfrənt/`, meaning: `khác nhau`, ex: `Different cultures have different greeting customs.` },
      { word: `difference`, pos: `n`, ipa: `/ˈdɪfrəns/`, meaning: `sự khác nhau`, ex: `There is a big difference in the lifestyle of the two countries.` },
      { word: `street`, pos: `n`, ipa: `/striːt/`, meaning: `đường phố`, ex: `Some people have breakfast on the street.` },
      { word: `street food`, pos: `phrase`, ipa: `/ˈstriːt fuːd/`, meaning: `thức ăn đường phố`, ex: `Buying street food is a common practice in our country.` },
      { word: `practice`, pos: `n`, ipa: `/ˈpræktɪs/`, meaning: `thói quen, thông lệ`, ex: `People should avoid the practice of dumping waste.` },
      { word: `common`, pos: `adj`, ipa: `/ˈkɒmən/`, meaning: `thông thường, phổ biến`, ex: `They share a common interest in photography.` },
      { word: `notice`, pos: `v`, ipa: `/ˈnəʊtɪs/`, meaning: `chú ý, nhận thấy`, ex: `She did not notice anything unusual.` },
      { word: `habit`, pos: `n`, ipa: `/ˈhæbɪt/`, meaning: `thói quen`, ex: `Reading every morning is a good habit.` },
      { word: `in the habit of`, pos: `phrase`, ipa: `/ɪn ðə ˈhæbɪt əv/`, meaning: `có thói quen làm gì (+ V-ing)`, ex: `My father is in the habit of turning on the TV.` },
      { word: `hurry`, pos: `v`, ipa: `/ˈhʌri/`, meaning: `vội vàng, sự vội vàng`, ex: `If you don't hurry up, you'll be late.` },
      { word: `in a hurry`, pos: `phrase`, ipa: `/ɪn ə ˈhʌri/`, meaning: `đang vội`, ex: `She can't talk because she is in a hurry.` },
      { word: `serve`, pos: `v`, ipa: `/sɜːv/`, meaning: `phục vụ`, ex: `They serve delicious food in the cafeteria.` },
      { word: `waiter`, pos: `n`, ipa: `/ˈweɪtə(r)/`, meaning: `người phục vụ`, ex: `The waiter brought our dishes quickly.` },
      { word: `diet`, pos: `n`, ipa: `/ˈdaɪət/`, meaning: `chế độ ăn, sự ăn kiêng`, ex: `A healthy diet is important for students.` },
      { word: `balanced diet`, pos: `phrase`, ipa: `/ˈbælənst ˈdaɪət/`, meaning: `chế độ ăn cân bằng`, ex: `A balanced diet is essential for healthy growth.` },
      { word: `dogsled`, pos: `n`, ipa: `/ˈdɒɡsled/`, meaning: `xe trượt tuyết chó kéo`, ex: `The dogsled is still used in Alaska today.` },
      { word: `musher`, pos: `n`, ipa: `/ˈmʌʃər/`, meaning: `người điều khiển xe trượt tuyết chó kéo`, ex: `The race allows mushers to rest tired dogs.` },
      { word: `craft`, pos: `n`, ipa: `/krɑːft/`, meaning: `thủ công, nghề thủ công`, ex: `They learned the craft of weaving bamboo baskets.` },
      { word: `making crafts`, pos: `phrase`, ipa: `/ˈmeɪkɪŋ krɑːfts/`, meaning: `làm đồ thủ công`, ex: `The children had fun making crafts at art class.` },
      { word: `native`, pos: `adj`, ipa: `/ˈneɪtɪv/`, meaning: `thuộc địa phương, bản địa`, ex: `The Aborigines are the native inhabitants of Australia.` },
      { word: `native art`, pos: `phrase`, ipa: `/ˈneɪtɪv ɑːrt/`, meaning: `nghệ thuật bản địa`, ex: `Tourists love exploring native art at the museum.` },
      { word: `tribe`, pos: `n`, ipa: `/traɪb/`, meaning: `bộ lạc, bộ tộc`, ex: `The Tuareg are the largest tribe of nomads.` },
      { word: `tribal`, pos: `adj`, ipa: `/ˈtraɪbl/`, meaning: `thuộc bộ lạc`, ex: `Will he join the tribal dance in the evening?` },
      { word: `tribal dance`, pos: `phrase`, ipa: `/ˈtraɪbl dɑːns/`, meaning: `vũ điệu dân tộc`, ex: `They moved around the fire in a tribal dance.` },
      { word: `igloo`, pos: `n`, ipa: `/ˈɪɡluː/`, meaning: `lều tuyết`, ex: `An igloo keeps people warm in snowy regions.` },
      { word: `nomadic`, pos: `adj`, ipa: `/nəʊˈmædɪk/`, meaning: `du mục`, ex: `Some cultures lead a nomadic lifestyle.` },
      { word: `nomad`, pos: `n`, ipa: `/ˈnəʊmæd/`, meaning: `dân du mục`, ex: `Nomads move from place to place for cattle.` },
      { word: `interact`, pos: `v`, ipa: `/ˌɪntərˈækt/`, meaning: `tương tác`, ex: `Students interact with teachers during online classes.` },
      { word: `interaction`, pos: `n`, ipa: `/ˌɪntərˈækʃn/`, meaning: `sự tương tác`, ex: `Language games encourage student interaction.` },
      { word: `independent`, pos: `adj`, ipa: `/ˌɪndɪˈpendənt/`, meaning: `độc lập`, ex: `I moved to a new city and learned to be independent.` },
      { word: `online`, pos: `adj`, ipa: `/ˌɒnˈlaɪn/`, meaning: `trực tuyến`, ex: `Do you prefer online or offline lessons?` },
      { word: `online learning`, pos: `phrase`, ipa: `/ˌɒnˈlaɪn ˈlɜːrnɪŋ/`, meaning: `việc học trực tuyến`, ex: `Online learning has become increasingly popular.` },
      { word: `experience`, pos: `v`, ipa: `/ɪkˈspɪəriəns/`, meaning: `trải nghiệm, kinh nghiệm`, ex: `I had a great experience skydiving last weekend.` }
    ];

    const PHONETIC_SORT_WORDS = [
      { word: `April`, type: `pr` },
      { word: `prize`, type: `pr` },
      { word: `professor`, type: `pr` },
      { word: `precious`, type: `pr` },
      { word: `broom`, type: `br` },
      { word: `present`, type: `pr` },
      { word: `print`, type: `pr` },
      { word: `break`, type: `br` },
      { word: `branch`, type: `br` },
      { word: `prince`, type: `pr` },
      { word: `bridge`, type: `br` },
      { word: `problem`, type: `pr` },
      { word: `footprints`, type: `pr` },
      { word: `toothbrush`, type: `br` },
      { word: `pretty`, type: `pr` },
      { word: `pray`, type: `pr` },
      { word: `bread`, type: `br` },
      { word: `brick`, type: `br` },
      { word: `bride`, type: `br` },
      { word: `bright`, type: `br` }
    ];

    const QUIZ_BANK = {
      vocab: [
        {
          id: `v1`,
          topic: `Vocabulary`,
          q: `Another programme takes families for a _______ adventure in the surrounding woods.`,
          opts: [`dogsled`, `diet`, `habit`, `street`],
          ans: 0,
          hint: `Phương tiện trượt tuyết do chó kéo ở vùng lạnh.`,
          explain: `Đáp án đúng là "dogsled" (xe trượt tuyết chó kéo).`
        },
        {
          id: `v2`,
          topic: `Vocabulary`,
          q: `The 1,100-mile race from Anchorage to Nome allows _______ to drop injured, sick or tired dogs.`,
          opts: [`tribes`, `mushers`, `waiters`, `cuisines`],
          ans: 1,
          hint: `Người điều khiển xe trượt tuyết chó kéo gọi là gì?`,
          explain: `"musher" là người điều khiển xe trượt tuyết chó kéo.`
        },
        {
          id: `v3`,
          topic: `Vocabulary`,
          q: `The Aborigines are the _______ inhabitants of Australia.`,
          opts: [`unusual`, `unique`, `traditional`, `native`],
          ans: 3,
          hint: `Tính từ mang nghĩa "bản địa, thuộc địa phương".`,
          explain: `"native inhabitants" = cư dân bản địa.`
        },
        {
          id: `v4`,
          topic: `Vocabulary`,
          q: `“Ms” was meant to be a _______ that says nothing about a woman's marital status, unlike “Mrs” and “Miss”.`,
          opts: [`title`, `diet`, `waiter`, `leisure`],
          ans: 0,
          hint: `Danh từ chỉ danh xưng, tước vị.`,
          explain: `"title" = tước vị, danh xưng (như Mr, Mrs, Ms).`
        },
        {
          id: `v5`,
          topic: `Vocabulary`,
          q: `A(n) _______ diet is essential for healthy growth.`,
          opts: [`common`, `balanced`, `light`, `different`],
          ans: 1,
          hint: `Cụm từ cố định chỉ chế độ ăn cân bằng.`,
          explain: `"balanced diet" = chế độ ăn cân bằng.`
        },
        {
          id: `v6`,
          topic: `Vocabulary`,
          q: `The traditional craft of the villagers is _______ bamboo baskets.`,
          opts: [`weaving`, `knitting`, `carving`, `moulding`],
          ans: 0,
          hint: `Đan lát rổ tre dùng động từ nào?`,
          explain: `"weaving bamboo baskets" = đan rổ tre.`
        },
        {
          id: `v7`,
          topic: `Vocabulary`,
          q: `Buying street food is a common _______ in our country.`,
          opts: [`kind`, `practice`, `mode`, `type`],
          ans: 1,
          hint: `Danh từ mang nghĩa "thông lệ, thói quen phổ biến".`,
          explain: `"common practice" = thói quen / thông lệ phổ biến.`
        },
        {
          id: `v8`,
          topic: `Vocabulary`,
          q: `Sticking out one's _______ was a way of greeting in traditional Tibetan culture.`,
          opts: [`lips`, `throat`, `mouth`, `tongue`],
          ans: 3,
          hint: `Phong tục chào hỏi truyền thống của người Tây Tạng là lè...?`,
          explain: `Người Tây Tạng truyền thống có cách chào bằng cách lè lưỡi ("sticking out one's tongue").`
        },
        {
          id: `v9`,
          topic: `Closest Meaning`,
          q: `Chọn từ ĐỒNG NGHĨA với từ in đậm: "Online" learning has become increasingly popular due to the pandemic.`,
          opts: [`Offline`, `Face-to-face`, `Virtual`, `Good`],
          ans: 2,
          hint: `Trực tuyến đồng nghĩa với "ảo / qua mạng".`,
          explain: `"Online" (trực tuyến) đồng nghĩa với "Virtual".`
        },
        {
          id: `v10`,
          topic: `Opposite Meaning`,
          q: `Chọn từ TRÁI NGHĨA với từ in đậm: Walking is a "common" form of exercise that many people enjoy.`,
          opts: [`unhealthy`, `unpopular`, `unable`, `unusual`],
          ans: 3,
          hint: `Common = phổ biến, bình thường. Trái nghĩa là khác thường.`,
          explain: `Trái nghĩa với "common" (phổ biến, thông thường) là "unusual" (khác thường).`
        },
        {
          id: `v11`,
          topic: `Word Form`,
          q: `After finishing college, I moved to a new city and learned to be more _______. (depend)`,
          opts: [`depend`, `independent`, `independence`, `dependable`],
          ans: 1,
          hint: `Sau động từ "be" cần một tính từ mang nghĩa "độc lập".`,
          explain: `Sau "to be" dùng tính từ "independent" (độc lập).`
        },
        {
          id: `v12`,
          topic: `Word Form`,
          q: `There is a big _______ in the lifestyle of the two countries. (different)`,
          opts: [`different`, `differently`, `difference`, `differ`],
          ans: 2,
          hint: `Sau "a big" cần một danh từ.`,
          explain: `"difference" (n) = sự khác nhau.`
        },
        {
          id: `v13`,
          topic: `Word Form`,
          q: `Some cultures have a tradition of leading a _______ lifestyle, moving from place to place. (nomad)`,
          opts: [`nomad`, `nomadic`, `nomads`, `nomadically`],
          ans: 1,
          hint: `Trước danh từ "lifestyle" cần một tính từ.`,
          explain: `"nomadic lifestyle" = lối sống du mục.`
        },
        {
          id: `v14`,
          topic: `Word Form`,
          q: `Language games are usually intended to encourage student _______. (interact)`,
          opts: [`interact`, `interactive`, `interaction`, `interactively`],
          ans: 2,
          hint: `Cụm danh từ "sự tương tác của học sinh".`,
          explain: `"student interaction" = sự tương tác của học sinh.`
        }
      ],
      grammar: [
        {
          id: `g1`,
          topic: `First Conditional`,
          q: `"Here's my phone number." — "Thanks. I'll give you a call if I _______ some help tomorrow."`,
          opts: [`will need`, `need`, `would need`, `needed`],
          ans: 1,
          hint: `Mệnh đề If trong câu điều kiện loại 1 chia thì hiện tại đơn.`,
          explain: `Mệnh đề If dùng hiện tại đơn: "if I need".`
        },
        {
          id: `g2`,
          topic: `First Conditional + Unless`,
          q: `The patient will not recover unless he _______ an operation.`,
          opts: [`had undergone`, `would undergo`, `undergoes`, `was undergoing`],
          ans: 2,
          hint: `Sau "unless" chia thì hiện tại đơn giống mệnh đề If (chủ ngữ "he").`,
          explain: `Chủ ngữ số ít "he" ở hiện tại đơn thêm -s/-es → "undergoes".`
        },
        {
          id: `g3`,
          topic: `First Conditional`,
          q: `If we meet at 9:00, we _______ plenty of time to talk.`,
          opts: [`have`, `is having`, `will have`, `had`],
          ans: 2,
          hint: `Mệnh đề chính câu điều kiện loại 1 dùng "will + Vo".`,
          explain: `Mệnh đề chính dùng thì tương lai đơn: "will have".`
        },
        {
          id: `g4`,
          topic: `Future Simple`,
          q: `Will online learning _______ our IT skills? — Yes, it will.`,
          opts: [`improve`, `improves`, `improving`, `improved`],
          ans: 0,
          hint: `Trong câu hỏi "Will + S + Vo?", động từ ở dạng nguyên mẫu.`,
          explain: `Sau "Will + S" là động từ nguyên mẫu không "to": "improve".`
        },
        {
          id: `g5`,
          topic: `Future Simple`,
          q: `They _______ hiking next weekend.`,
          opts: [`goes`, `going`, `went`, `won't go`],
          ans: 3,
          hint: `"next weekend" là dấu hiệu thì tương lai đơn.`,
          explain: `Dấu hiệu "next weekend" dùng tương lai đơn → "won't go".`
        },
        {
          id: `g6`,
          topic: `First Conditional`,
          q: `If it _______ heavily, we will stay at home.`,
          opts: [`will rain`, `rains`, `rained`, `rain`],
          ans: 1,
          hint: `Chủ ngữ "it" trong mệnh đề If chia hiện tại đơn.`,
          explain: `"it" là ngôi thứ 3 số ít → "rains".`
        },
        {
          id: `g7`,
          topic: `First Conditional`,
          q: `If she doesn't work hard, she _______ high salary.`,
          opts: [`doesn't get`, `won't get`, `didn't get`, `isn't get`],
          ans: 1,
          hint: `Mệnh đề chính câu điều kiện loại 1 dạng phủ định.`,
          explain: `Mệnh đề chính dùng "will not (won't) + Vo" → "won't get".`
        },
        {
          id: `g8`,
          topic: `First Conditional (Modal)`,
          q: `Your car may be stolen if you _______ it unlocked.`,
          opts: [`leave`, `will leave`, `left`, `leaving`],
          ans: 0,
          hint: `Mệnh đề If luôn chia hiện tại đơn dù mệnh đề chính dùng "may".`,
          explain: `Mệnh đề If chia hiện tại đơn → "if you leave".`
        },
        {
          id: `g9`,
          topic: `If / Unless`,
          q: `It is impossible to save the Earth _______ we take action now.`,
          opts: [`if`, `unless`, `when`, `so`],
          ans: 1,
          hint: `"Không thể cứu Trái Đất TRỪ KHI chúng ta hành động ngay."`,
          explain: `"unless" = trừ khi / nếu không.`
        },
        {
          id: `g10`,
          topic: `If / Unless`,
          q: `We will save thousands of trees _______ we don't waste paper.`,
          opts: [`unless`, `if`, `or`, `without`],
          ans: 1,
          hint: `Đã có phủ định "don't waste", nên dùng "if".`,
          explain: `Dùng "if" (nếu chúng ta không lãng phí giấy).`
        },
        {
          id: `g11`,
          topic: `Sentence Rewrite`,
          q: `Viết lại câu với Unless: "If they don't practise a lot, they will lose the game."`,
          opts: [
            `Unless they practise a lot, they will lose the game.`,
            `Unless they don't practise a lot, they will lose the game.`,
            `Unless they practise a lot, they won't lose the game.`,
            `Unless they practised a lot, they will lose the game.`
          ],
          ans: 0,
          hint: `Unless = If ... not, nên bỏ "don't" và giữ nguyên mệnh đề chính.`,
          explain: `Unless thay cho "If ... don't", động từ "practise" giữ nguyên.`
        },
        {
          id: `g12`,
          topic: `Sentence Rewrite`,
          q: `Viết lại câu điều kiện loại 1: "Turn off all the lights and you will not pay more money."`,
          opts: [
            `If you turn off all the lights, you will not pay more money.`,
            `If you don't turn off all the lights, you will not pay more money.`,
            `If you turned off all the lights, you will not pay more money.`,
            `Unless you turn off all the lights, you will not pay more money.`
          ],
          ans: 0,
          hint: `Cấu trúc "Mệnh lệnh + and + kết quả" chuyển thành "If you + V...".`,
          explain: `Đúng là: "If you turn off all the lights, you will not pay more money."`
        },
        {
          id: `g13`,
          topic: `Sentence Rewrite`,
          q: `Viết lại câu với Unless: "If she doesn't promise to come back home early, her father won't let her go."`,
          opts: [
            `Unless she promises to come back home early, her father won't let her go.`,
            `Unless she promise to come back home early, her father won't let her go.`,
            `Unless she doesn't promise to come back home early, her father won't let her go.`,
            `Unless she promised to come back home early, her father won't let her go.`
          ],
          ans: 0,
          hint: `Khi bỏ "doesn't", động từ "promise" đi với "she" phải thêm "-s" nhé!`,
          explain: `"she" ở hiện tại đơn phải chia là "promises".`
        },
        {
          id: `g14`,
          topic: `Error Identification`,
          q: `Tìm lỗi sai cần sửa: "If anyone (A) will phone (B), tell (C) them I'll be (D) back at 11:00."`,
          opts: [`A (anyone)`, `B (will phone → phones)`, `C (tell)`, `D (I'll be)`],
          ans: 1,
          hint: `Mệnh đề If có được dùng "will" không nhỉ?`,
          explain: `Mệnh đề If dùng hiện tại đơn, không dùng "will" → sửa "will phone" thành "phones".`
        }
      ],
      phonetic: [
        {
          id: `p1`,
          topic: `Pronunciation /br/ & /pr/`,
          q: `Chọn từ có phần gạch chân phát âm khác với các từ còn lại: A. breakfast  B. brief  C. bright  D. climb`,
          opts: [`breakfast`, `brief`, `bright`, `climb`],
          ans: 3,
          hint: `Chú ý âm "b" câm ở cuối từ!`,
          explain: `Trong "climb", chữ "b" là âm câm (/klaɪm/), còn lại đọc /br/.`
        },
        {
          id: `p2`,
          topic: `Pronunciation`,
          q: `Chọn từ có phần gạch chân phát âm khác: A. practice  B. cupboard  C. pray  D. plan`,
          opts: [`practice`, `cupboard`, `pray`, `plan`],
          ans: 1,
          hint: `Trong "cupboard", chữ "p" có được đọc ra không?`,
          explain: `"cupboard" đọc là /ˈkʌbəd/ (âm p câm), các từ kia đọc âm /p/.`
        },
        {
          id: `p3`,
          topic: `Pronunciation`,
          q: `Chọn từ có phần gạch chân nguyên âm phát âm khác: A. greet  B. weave  C. each  D. head`,
          opts: [`greet`, `weave`, `each`, `head`],
          ans: 3,
          hint: `Âm /iː/ dài hay âm /e/ ngắn?`,
          explain: `"head" đọc /hed/ (âm /e/), còn greet, weave, each đọc âm /iː/.`
        },
        {
          id: `p4`,
          topic: `Pronunciation`,
          q: `Chọn từ có phần gạch chân phát âm khác: A. simple  B. practice  C. tribal  D. bridge`,
          opts: [`simple`, `practice`, `tribal`, `bridge`],
          ans: 2,
          hint: `Chữ "i" đọc là /ɪ/ hay /aɪ/?`,
          explain: `"tribal" đọc /ˈtraɪbl/ (âm /aɪ/), còn simple, practice, bridge đọc /ɪ/.`
        },
        {
          id: `p5`,
          topic: `Word Stress`,
          q: `Chọn từ có trọng âm chính KHÁC với các từ còn lại: A. famous  B. common  C. staple  D. avoid`,
          opts: [`famous`, `common`, `staple`, `avoid`],
          ans: 3,
          hint: `Động từ 2 âm tiết thường nhấn âm mấy?`,
          explain: `"avoid" nhấn âm 2 (/əˈvɔɪd/), còn famous, common, staple nhấn âm 1.`
        },
        {
          id: `p6`,
          topic: `Word Stress`,
          q: `Chọn từ có trọng âm chính KHÁC: A. balance  B. common  C. cuisine  D. diet`,
          opts: [`balance`, `common`, `cuisine`, `diet`],
          ans: 2,
          hint: `Từ gốc Pháp "cuisine" nhấn âm 2.`,
          explain: `"cuisine" nhấn âm 2 (/kwɪˈziːn/), các từ còn lại nhấn âm 1.`
        },
        {
          id: `p7`,
          topic: `Word Stress`,
          q: `Chọn từ có trọng âm chính KHÁC: A. experience  B. enhance  C. maintain  D. general`,
          opts: [`experience`, `enhance`, `maintain`, `general`],
          ans: 3,
          hint: `Tìm từ nhấn âm 1 trong 4 từ sau.`,
          explain: `"general" nhấn âm 1 (/ˈdʒenrəl/), còn experience, enhance, maintain nhấn âm 2.`
        },
        {
          id: `p8`,
          topic: `Word Stress`,
          q: `Chọn từ có trọng âm chính KHÁC: A. independent  B. interaction  C. technology  D. dedication`,
          opts: [`independent`, `interaction`, `technology`, `dedication`],
          ans: 2,
          hint: `Đếm âm tiết nhấn của từ có đuôi "-tion" và "-logy".`,
          explain: `"technology" nhấn âm 2 (/tekˈnɒlədʒi/), còn independent, interaction, dedication nhấn âm 3.`
        }
      ],
      mixed: [
        {
          id: `m1`,
          topic: `Usage & Habit`,
          q: `My father is in the habit of _______ on the TV as soon as he gets home.`,
          opts: [`turn`, `to turn`, `turning`, `turned`],
          ans: 2,
          hint: `Nhớ cấu trúc: in the habit of + ...?`,
          explain: `Theo sau "in the habit of" là động từ thêm -ing → "turning".`
        },
        {
          id: `m2`,
          topic: `Culture & Reading`,
          q: `Thais greet other people by _______ “sawadee”.`,
          opts: [`bowing`, `saying`, `practicing`, `telling`],
          ans: 1,
          hint: `Nói lời chào "sawadee" dùng động từ nào?`,
          explain: `"by saying sawadee" = bằng cách nói "sawadee".`
        },
        {
          id: `m3`,
          topic: `Mongolian Nomads`,
          q: `Today, Mongolian nomads use solar energy to power _______ inside their ger.`,
          opts: [`ox carts`, `TV sets and mobile phones`, `dogsleds`, `bamboo baskets`],
          ans: 1,
          hint: `Nhớ lại bài đọc về người du mục Mông Cổ (ger = lều tròn).`,
          explain: `Họ dùng năng lượng mặt trời để chạy TV và điện thoại di động.`
        },
        {
          id: `m4`,
          topic: `Sentence Reorder`,
          q: `Sắp xếp câu đúng: "is / famous / Which / spaghetti? / for / country"`,
          opts: [
            `Which country is famous for spaghetti?`,
            `Which is country famous for spaghetti?`,
            `Is which country famous for spaghetti?`,
            `Country which is famous for spaghetti?`
          ],
          ans: 0,
          hint: `Từ để hỏi "Which country" đứng đầu câu.`,
          explain: `Câu đúng: "Which country is famous for spaghetti?" (Italy!).`
        },
        {
          id: `m5`,
          topic: `First Conditional`,
          q: `Viết lại câu: "Pay the electricity bill today or your electricity will be cut off."`,
          opts: [
            `If you don't pay the electricity bill today, your electricity will be cut off.`,
            `If you pay the electricity bill today, your electricity will be cut off.`,
            `Unless you don't pay the electricity bill today, your electricity will be cut off.`,
            `If you didn't pay the electricity bill today, your electricity will be cut off.`
          ],
          ans: 0,
          hint: `"Làm A hoặc B xảy ra" = "Nếu không làm A, B sẽ xảy ra".`,
          explain: `Dạng "V + or + S + will..." chuyển thành "If you don't + V, ...".`
        },
        {
          id: `m6`,
          topic: `Culture & Lifestyle`,
          q: `What is the _______ food in your area? — It's rice.`,
          opts: [`core`, `basic`, `staple`, `key`],
          ans: 2,
          hint: `Tính từ chỉ lương thực chính của một vùng là gì?`,
          explain: `"staple food" = lương thực chính (như gạo ở Việt Nam).`
        }
      ]
    };

    const TOTAL_QUESTIONS =
      QUIZ_BANK.vocab.length +
      QUIZ_BANK.grammar.length +
      QUIZ_BANK.phonetic.length +
      QUIZ_BANK.mixed.length;

    const LIXI_THRESHOLDS = [50, 120, 220];
    const LIXI_MESSAGES = [
      `Lộc Khai Bút: MS Thảo chúc em luôn chăm chỉ, thuộc làu 38 từ vựng Unit 6 và phát âm thật chuẩn! (+20 điểm thưởng)`,
      `Lộc Tấn Tài: Bé Dê khen em nắm chắc Thì tương lai đơn & Câu điều kiện loại 1 rồi đấy! (+30 điểm thưởng)`,
      `Lộc Trạng Nguyên Xuân: Xuất sắc! Chúc em năm mới bứt phá điểm 10 tiếng Anh 8! (+50 điểm thưởng)`
    ];
    const LIXI_BONUS = [20, 30, 50];

    const GOAT_QUOTES = [
      `Be-he! Nhớ nhé: "in the habit of + V-ing" nha em!`,
      `Chúc em năm mới An Khang, học tiếng Anh cùng MS Thảo thật vui!`,
      `Mẹo nhỏ: Nếu mệnh đề chính đứng trước mệnh đề If thì KHÔNG có dấu phẩy đâu nhé!`,
      `Phát âm /br/ thì cổ họng rung, còn /pr/ thì bật hơi nhẹ nhàng thôi nào!`,
      `Tích lũy điểm Lộc Xuân để mở cả 3 Bao Lì Xì từ MS Thảo nha!`
    ];

    /* ================= STATE ================= */
    let appState = {
      studentName: ``,
      score: 0,
      streak: 0,
      bestStreak: 0,
      answeredIds: {},
      openedLixi: [false, false, false],
      sortedWords: {}
    };

    let currentFlashIdx = 0;
    let isCardFlipped = false;
    let currentQuizMode = `vocab`;
    let currentQuizIdx = 0;
    let selectedSortWord = null;
    let musicEnabled = false;
    let sfxEnabled = true;

    /* ================= WEB AUDIO ENGINE (TET PENTATONIC MUSIC & SFX) ================= */
    let audioCtx = null;
    let musicTimer = null;
    let melodyStep = 0;

    // Joyful Vietnamese Pentatonic Spring Melody (C5, D5, E5, G5, A5, C6)
    const TET_MELODY = [
      523.25, 659.25, 783.99, 659.25,
      880.00, 783.99, 659.25, 587.33,
      523.25, 587.33, 659.25, 783.99,
      659.25, 587.33, 523.25, 392.00,
      523.25, 659.25, 880.00, 1046.50,
      880.00, 783.99, 659.25, 783.99,
      659.25, 587.33, 523.25, 587.33,
      523.25, 0, 523.25, 0
    ];

    function ensureAudioContext() {
      const Ctx = window.AudioContext || window.webkitAudioContext;
      if (!Ctx) return null;
      if (!audioCtx) {
        audioCtx = new Ctx();
      }
      if (audioCtx.state === `suspended`) {
        audioCtx.resume();
      }
      return audioCtx;
    }

    function playPluckNote(freq, duration, vol) {
      if (!freq || freq <= 0) return;
      const ctx = ensureAudioContext();
      if (!ctx) return;
      const now = ctx.currentTime;
      const osc = ctx.createOscillator();
      const osc2 = ctx.createOscillator();
      const gain = ctx.createGain();

      osc.type = `triangle`;
      osc.frequency.setValueAtTime(freq, now);
      osc2.type = `sine`;
      osc2.frequency.setValueAtTime(freq * 2, now);

      gain.gain.setValueAtTime(0.001, now);
      gain.gain.exponentialRampToValueAtTime(vol, now + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

      osc.connect(gain);
      osc2.connect(gain);
      gain.connect(ctx.destination);

      osc.start(now);
      osc2.start(now);
      osc.stop(now + duration + 0.02);
      osc2.stop(now + duration + 0.02);
    }

    function toggleBackgroundMusic() {
      musicEnabled = !musicEnabled;
      const btnLabel = document.getElementById(`music-btn-label`);
      if (musicEnabled) {
        ensureAudioContext();
        if (btnLabel) btnLabel.textContent = `Nhạc Tết: Đang phát`;
        startMusicLoop();
      } else {
        if (btnLabel) btnLabel.textContent = `Bật nhạc Tết`;
        stopMusicLoop();
      }
    }

    function startMusicLoop() {
      stopMusicLoop();
      if (!musicEnabled) return;
      musicTimer = setInterval(function () {
        if (!musicEnabled) return;
        const note = TET_MELODY[melodyStep % TET_MELODY.length];
        if (note > 0) {
          playPluckNote(note, 0.38, 0.055);
        }
        if (melodyStep % 4 === 0) {
          playPluckNote(130.81, 0.45, 0.03);
        }
        melodyStep++;
      }, 340);
    }

    function stopMusicLoop() {
      if (musicTimer) {
        clearInterval(musicTimer);
        musicTimer = null;
      }
    }

    function toggleSfx() {
      sfxEnabled = !sfxEnabled;
      const label = document.getElementById(`sfx-btn-label`);
      if (label) {
        label.textContent = sfxEnabled ? `Âm thanh: Bật` : `Âm thanh: Tắt`;
      }
      if (sfxEnabled) playSfx(`click`);
    }

    function playSfx(type) {
      if (!sfxEnabled) return;
      const ctx = ensureAudioContext();
      if (!ctx) return;

      if (type === `correct`) {
        playPluckNote(523.25, 0.18, 0.12);
        setTimeout(function () { playPluckNote(659.25, 0.18, 0.12); }, 90);
        setTimeout(function () { playPluckNote(783.99, 0.25, 0.14); }, 180);
        setTimeout(function () { playPluckNote(1046.50, 0.35, 0.14); }, 270);
      } else if (type === `wrong`) {
        playPluckNote(260, 0.18, 0.1);
        setTimeout(function () { playPluckNote(210, 0.24, 0.1); }, 110);
      } else if (type === `lixi`) {
        [523.25, 659.25, 783.99, 880, 1046.5, 1318.5].forEach(function (f, i) {
          setTimeout(function () { playPluckNote(f, 0.3, 0.12); }, i * 80);
        });
      } else if (type === `goat`) {
        // Cute goat bell jingle + gentle vibrato bleat
        playPluckNote(1174.66, 0.22, 0.08);
        setTimeout(function () { playPluckNote(1318.51, 0.26, 0.08); }, 90);
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const lfo = ctx.createOscillator();
        const lfoGain = ctx.createGain();
        const gain = ctx.createGain();
        osc.type = `sawtooth`;
        osc.frequency.setValueAtTime(310, now);
        lfo.frequency.setValueAtTime(16, now);
        lfoGain.gain.setValueAtTime(18, now);
        lfo.connect(lfoGain);
        lfoGain.connect(osc.frequency);
        gain.gain.setValueAtTime(0.001, now);
        gain.gain.exponentialRampToValueAtTime(0.045, now + 0.04);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.32);
        osc.connect(gain);
        gain.connect(ctx.destination);
        lfo.start(now);
        osc.start(now);
        lfo.stop(now + 0.34);
        osc.stop(now + 0.34);
      } else {
        playPluckNote(740, 0.09, 0.06);
      }
    }

    function speakWord(text) {
      playSfx(`click`);
      if (`speechSynthesis` in window) {
        window.speechSynthesis.cancel();
        const utter = new SpeechSynthesisUtterance(text);
        utter.lang = `en-US`;
        utter.rate = 0.88;
        window.speechSynthesis.speak(utter);
      }
    }

    /* ================= GOAT MASCOT INTERACTIONS ================= */
    let goatAnimTimer = null;
    function triggerGoatReaction(mood, customMsg) {
      const stage = document.getElementById(`goat-stage`);
      const speech = document.getElementById(`goat-speech`);
      if (!stage || !speech) return;

      stage.classList.remove(`is-happy`, `is-encourage`, `is-trotting`);
      void stage.offsetWidth;

      if (mood === `happy`) stage.classList.add(`is-happy`);
      else if (mood === `encourage`) stage.classList.add(`is-encourage`);
      else stage.classList.add(`is-trotting`);

      if (customMsg) {
        speech.textContent = customMsg;
      }

      if (goatAnimTimer) clearTimeout(goatAnimTimer);
      goatAnimTimer = setTimeout(function () {
        stage.classList.remove(`is-happy`, `is-encourage`, `is-trotting`);
      }, 1400);
    }

    function pokeGoat() {
      playSfx(`goat`);
      const namePrefix = appState.studentName ? appState.studentName + ` ơi! ` : ``;
      const quote = GOAT_QUOTES[Math.floor(Math.random() * GOAT_QUOTES.length)];
      triggerGoatReaction(`trotting`, namePrefix + quote);
    }

    /* ================= DECORATIVE BLOSSOMS ================= */
    function renderTetBlossoms() {
      const layer = document.getElementById(`blossoms-layer`);
      if (!layer) return;
      let html = ``;
      for (let i = 0; i < 12; i++) {
        const left = (i * 8.5 + 3) % 97;
        const delay = (i * 0.9).toFixed(1);
        const dur = (9 + (i % 5) * 1.8).toFixed(1);
        const isMai = i % 2 === 0;
        const fillColor = isMai ? `var(--gold-bright)` : `var(--blossom-pink)`;
        const centerColor = isMai ? `var(--primary)` : `var(--gold-bright)`;
        html += `<svg class="blossom" style="left:${left}%; animation-delay:-${delay}s; animation-duration:${dur}s;" width="22" height="22" viewBox="0 0 24 24">
          <circle cx="12" cy="5" r="4" fill="${fillColor}"/>
          <circle cx="18.5" cy="10" r="4" fill="${fillColor}"/>
          <circle cx="16" cy="17.5" r="4" fill="${fillColor}"/>
          <circle cx="8" cy="17.5" r="4" fill="${fillColor}"/>
          <circle cx="5.5" cy="10" r="4" fill="${fillColor}"/>
          <circle cx="12" cy="12" r="3" fill="${centerColor}"/>
        </svg>`;
      }
      layer.innerHTML = html;
    }

    /* ================= STUDENT NAME & PERSISTENCE ================= */
    async function persistState() {
      if (window.notebookAppApi && typeof window.notebookAppApi.setAppState === `function`) {
        try {
          await window.notebookAppApi.setAppState(appState);
        } catch (err) {
          // Graceful fallback if host rejects
        }
      }
    }

    function handleNameKeydown(e) {
      if (e.key === `Enter`) {
        e.preventDefault();
        saveStudentName();
      }
    }

    function saveStudentName() {
      const input = document.getElementById(`student-name-input`);
      const msg = document.getElementById(`name-msg`);
      if (!input || !msg) return;
      const val = input.value.trim();
      if (val.length < 2) {
        msg.textContent = `Vui lòng nhập tên có ít nhất 2 ký tự để MS Thảo ghi nhận nhé!`;
        msg.classList.remove(`is-ok`);
        input.focus();
        return;
      }

      appState.studentName = val;
      msg.textContent = ``;
      playSfx(`correct`);
      triggerGoatReaction(`happy`, `Chào mừng ` + val + `! Chúc em hái thật nhiều Lộc Xuân Unit 6 cùng MS Thảo!`);
      updateStudentUI();
      persistState();
    }

    function editStudentName() {
      const entryBox = document.getElementById(`name-entry-box`);
      const activeBox = document.getElementById(`active-student-box`);
      const input = document.getElementById(`student-name-input`);
      if (entryBox) entryBox.classList.remove(`hidden`);
      if (activeBox) activeBox.classList.add(`hidden`);
      if (input) {
        input.value = appState.studentName || ``;
        input.focus();
      }
    }

    function focusNameInput() {
      editStudentName();
      const input = document.getElementById(`student-name-input`);
      if (input) {
        input.scrollIntoView({ behavior: `smooth`, block: `center` });
        input.focus();
      }
    }

    function resetProgress(btn) {
      if (btn.dataset.armed !== `true`) {
        btn.dataset.armed = `true`;
        btn.innerHTML = `<span>Bấm lần nữa để xác nhận xóa</span>`;
        setTimeout(function () {
          if (btn.dataset.armed === `true`) {
            btn.dataset.armed = `false`;
            btn.innerHTML = `<span>Làm mới điểm</span>`;
          }
        }, 3500);
        return;
      }
      btn.dataset.armed = `false`;
      btn.innerHTML = `<span>Làm mới điểm</span>`;
      appState.score = 0;
      appState.streak = 0;
      appState.bestStreak = 0;
      appState.answeredIds = {};
      appState.openedLixi = [false, false, false];
      appState.sortedWords = {};
      selectedSortWord = null;

      playSfx(`click`);
      updateStudentUI();
      renderSortGame();
      renderQuizQuestion();
      persistState();
      triggerGoatReaction(`trotting`, `Đã làm mới bảng điểm! Bắt đầu hành trình mới nào ` + (appState.studentName || `em`) + ` ơi!`);
    }

    function updateStudentUI() {
      const entryBox = document.getElementById(`name-entry-box`);
      const activeBox = document.getElementById(`active-student-box`);
      const displayName = document.getElementById(`display-student-name`);
      const greetSub = document.getElementById(`student-greeting-sub`);
      const nameGate = document.getElementById(`quiz-name-gate`);

      const hasName = Boolean(appState.studentName && appState.studentName.trim().length >= 2);
      if (hasName) {
        if (entryBox) entryBox.classList.add(`hidden`);
        if (activeBox) activeBox.classList.remove(`hidden`);
        if (displayName) displayName.textContent = appState.studentName;
        if (greetSub) greetSub.textContent = `Chào ${appState.studentName}! MS Thảo chúc em ôn tập thật vui và mở hết 3 Bao Lì Xì may mắn.`;
        if (nameGate) nameGate.classList.add(`hidden`);
      } else {
        if (entryBox) entryBox.classList.remove(`hidden`);
        if (activeBox) activeBox.classList.add(`hidden`);
        if (nameGate) nameGate.classList.remove(`hidden`);
      }

      // Stats
      const answeredCount = Object.keys(appState.answeredIds).length;
      const pct = Math.min(100, Math.round((answeredCount / TOTAL_QUESTIONS) * 100));
      const openedCount = appState.openedLixi.filter(Boolean).length;

      const statScore = document.getElementById(`stat-score`);
      const statStreak = document.getElementById(`stat-streak`);
      const statBest = document.getElementById(`stat-best-streak`);
      const statAns = document.getElementById(`stat-answered`);
      const statLixi = document.getElementById(`stat-lixi`);
      const pctText = document.getElementById(`progress-pct-text`);
      const bar = document.getElementById(`overall-progress-bar`);
      const fill = document.getElementById(`overall-progress-fill`);
      const rankTag = document.getElementById(`student-rank-tag`);
      const hintText = document.getElementById(`next-lixi-hint`);

      if (statScore) statScore.textContent = String(appState.score);
      if (statStreak) statStreak.textContent = String(appState.streak);
      if (statBest) statBest.textContent = String(appState.bestStreak);
      if (statAns) statAns.textContent = `${answeredCount} / ${TOTAL_QUESTIONS}`;
      if (statLixi) statLixi.textContent = `${openedCount} / 3`;
      if (pctText) pctText.textContent = `${pct}%`;
      if (bar) bar.setAttribute(`aria-valuenow`, String(pct));
      if (fill) fill.style.width = `${pct}%`;

      let rank = `Cấp độ: Mầm Mai Xuân`;
      if (appState.score >= 220) rank = `Cấp độ: Trạng Nguyên Xuân`;
      else if (appState.score >= 120) rank = `Cấp độ: Búp Sen Tài Lộc`;
      else if (appState.score >= 50) rank = `Cấp độ: Nụ Đào Chăm Chỉ`;
      if (rankTag) rankTag.textContent = rank;

      if (hintText) {
        if (appState.score < 50) hintText.textContent = `Cần thêm ${50 - appState.score} điểm để mở Bao Lì Xì 1`;
        else if (appState.score < 120) hintText.textContent = `Cần thêm ${120 - appState.score} điểm để mở Bao Lì Xì 2`;
        else if (appState.score < 220) hintText.textContent = `Cần thêm ${220 - appState.score} điểm để mở Bao Lì Xì 3`;
        else hintText.textContent = `Tuyệt vời! Em đã mở khóa toàn bộ Bao Lì Xì!`;
      }

      // Lixi cards
      LIXI_THRESHOLDS.forEach(function (thresh, idx) {
        const card = document.getElementById(`lixi-${idx}`);
        const desc = document.getElementById(`lixi-desc-${idx}`);
        if (!card || !desc) return;
        card.classList.remove(`is-locked`, `is-opened`);
        if (appState.openedLixi[idx]) {
          card.classList.add(`is-opened`);
          desc.textContent = LIXI_MESSAGES[idx];
        } else if (appState.score >= thresh) {
          desc.textContent = `Đã đủ ${thresh} điểm — Bấm để mở ngay!`;
        } else {
          card.classList.add(`is-locked`);
          desc.textContent = `Mở khóa khi đạt ${thresh} điểm`;
        }
      });

      const lixiBadge = document.getElementById(`lixi-status-badge`);
      if (lixiBadge) {
        lixiBadge.textContent = `Đã mở ${openedCount}/3 Bao Lì Xì`;
      }
    }

    function openLixi(idx) {
      if (appState.openedLixi[idx]) {
        playSfx(`click`);
        triggerGoatReaction(`happy`, LIXI_MESSAGES[idx]);
        return;
      }
      const need = LIXI_THRESHOLDS[idx];
      if (appState.score < need) {
        playSfx(`wrong`);
        triggerGoatReaction(`encourage`, `Em cần đạt ${need} điểm để mở Bao Lì Xì số ${idx + 1} nhé!`);
        return;
      }
      appState.openedLixi[idx] = true;
      appState.score += LIXI_BONUS[idx];
      playSfx(`lixi`);
      triggerGoatReaction(`happy`, LIXI_MESSAGES[idx]);
      updateStudentUI();
      persistState();
    }

    /* ================= NAVIGATION ================= */
    function jumpToSection(secId, btnEl) {
      playSfx(`click`);
      if (btnEl) {
        document.querySelectorAll(`.nav-pill`).forEach(function (p) {
          p.classList.remove(`is-active`);
        });
        btnEl.classList.add(`is-active`);
      }
      const target = document.getElementById(secId);
      if (target) {
        target.scrollIntoView({ behavior: `smooth`, block: `start` });
      }
    }

    /* ================= VOCABULARY FLASHCARDS & TABLE ================= */
    function renderFlashcard() {
      const item = VOCAB_LIST[currentFlashIdx];
      if (!item) return;
      const box = document.getElementById(`flashcard-box`);
      const posEl = document.getElementById(`fc-pos`);
      const cntEl = document.getElementById(`fc-counter`);
      const wordEl = document.getElementById(`fc-word`);
      const ipaEl = document.getElementById(`fc-ipa`);
      const meanEl = document.getElementById(`fc-meaning`);
      const exEl = document.getElementById(`fc-example`);
      const hintEl = document.getElementById(`fc-hint`);

      if (posEl) posEl.textContent = item.pos === `phrase` ? `cụm từ` : `(${item.pos})`;
      if (cntEl) cntEl.textContent = `Thẻ ${currentFlashIdx + 1} / ${VOCAB_LIST.length}`;
      if (wordEl) wordEl.textContent = item.word;
      if (ipaEl) ipaEl.textContent = item.ipa;
      if (meanEl) meanEl.textContent = item.meaning;
      if (exEl) exEl.textContent = `Ví dụ: ${item.ex}`;

      if (box) box.classList.toggle(`is-flipped`, isCardFlipped);
      if (meanEl) meanEl.classList.toggle(`hidden`, !isCardFlipped);
      if (exEl) exEl.classList.toggle(`hidden`, !isCardFlipped);
      if (hintEl) hintEl.textContent = isCardFlipped ? `Chạm lần nữa để quay lại mặt tiếng Anh` : `Chạm thẻ để xem nghĩa tiếng Việt`;
    }

    function flipFlashcard() {
      playSfx(`click`);
      isCardFlipped = !isCardFlipped;
      renderFlashcard();
    }

    function nextFlashcard() {
      playSfx(`click`);
      currentFlashIdx = (currentFlashIdx + 1) % VOCAB_LIST.length;
      isCardFlipped = false;
      renderFlashcard();
    }

    function prevFlashcard() {
      playSfx(`click`);
      currentFlashIdx = (currentFlashIdx - 1 + VOCAB_LIST.length) % VOCAB_LIST.length;
      isCardFlipped = false;
      renderFlashcard();
    }

    function speakCurrentFlashcard() {
      const item = VOCAB_LIST[currentFlashIdx];
      if (item) speakWord(item.word);
    }

    function filterVocabTable() {
      const searchEl = document.getElementById(`vocab-search`);
      const posEl = document.getElementById(`vocab-filter-pos`);
      const tbody = document.getElementById(`vocab-table-body`);
      if (!tbody) return;

      const query = searchEl ? searchEl.value.trim().toLowerCase() : ``;
      const posFilter = posEl ? posEl.value : `all`;

      const filtered = VOCAB_LIST.filter(function (v) {
        const matchText =
          v.word.toLowerCase().includes(query) ||
          v.meaning.toLowerCase().includes(query);
        const matchPos = posFilter === `all` || v.pos === posFilter;
        return matchText && matchPos;
      });

      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding: 1.5rem; color: var(--on-surface-variant);">Không tìm thấy từ nào khớp với "${query}". Hãy thử từ khóa khác nhé!</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.map(function (v, idx) {
        const posLabel = v.pos === `phrase` ? `cụm từ` : `(${v.pos})`;
        return `<tr>
          <td class="word-cell">${v.word}</td>
          <td>${posLabel}</td>
          <td style="color: var(--on-surface-variant);">${v.ipa}</td>
          <td>${v.meaning}</td>
          <td>
            <button type="button" class="speak-mini" onclick="speakVocabIndex(${VOCAB_LIST.indexOf(v)})" aria-label="Nghe phát âm từ ${v.word}">
              🔊
            </button>
          </td>
        </tr>`;
      }).join(``);
    }

    function speakVocabIndex(idx) {
      const item = VOCAB_LIST[idx];
      if (item) {
        currentFlashIdx = idx;
        isCardFlipped = false;
        renderFlashcard();
        speakWord(item.word);
      }
    }

    /* ================= GRAMMAR INTERACTIVE BUILDER ================= */
    const BUILDER_DATA = {
      study: {
        ifClause: `If you don't study harder`,
        unlessClause: `Unless you study harder`,
        mainClause: `you will fail the test`,
        note: `Lưu ý: "Unless you study harder" = "If you don't study harder" (Nếu bạn không học chăm hơn).`
      },
      rain: {
        ifClause: `If it rains tomorrow`,
        unlessClause: `Unless it stops raining tomorrow`,
        mainClause: `I will stay indoors and read a book`,
        note: `Mệnh đề điều kiện chia hiện tại đơn (rains / stops), mệnh đề chính dùng will + Vo.`
      },
      early: {
        ifClause: `If I get up early`,
        unlessClause: `Unless I get up early`,
        mainClauseIf: `I will go to work on time`,
        mainClauseUnless: `I won't go to work on time`,
        note: `Nếu dùng Unless ở tình huống này, nghĩa mệnh đề chính đảo ngược để hợp logic!`
      },
      sweet: {
        ifClause: `If you eat much sweetened food`,
        unlessClause: `Unless you cut down on sweetened food`,
        mainClause: `you may have diabetes`,
        note: `Mệnh đề chính có thể dùng động từ khuyết thiếu "may / can / must" thay cho "will".`
      }
    };

    function updateConditionalBuilder() {
      const scenEl = document.getElementById(`builder-scenario`);
      const conjEl = document.getElementById(`builder-conj`);
      const orderEl = document.getElementById(`builder-order`);
      const outEl = document.getElementById(`builder-output`);
      const expEl = document.getElementById(`builder-explain`);
      if (!scenEl || !conjEl || !orderEl || !outEl || !expEl) return;

      const data = BUILDER_DATA[scenEl.value] || BUILDER_DATA.study;
      const isUnless = conjEl.value === `unless`;
      const isIfFirst = orderEl.value === `if-first`;

      const condText = isUnless ? data.unlessClause : data.ifClause;
      let mainText = data.mainClause;
      if (scenEl.value === `early`) {
        mainText = isUnless ? data.mainClauseUnless : data.mainClauseIf;
      }

      if (isIfFirst) {
        outEl.innerHTML = `<span class="hl-if">${condText}</span><strong>,</strong> <span class="hl-main">${mainText}</span>.`;
        expEl.textContent = data.note + ` (Mệnh đề điều kiện đứng trước nên CÓ dấu phẩy ngăn cách.)`;
      } else {
        const capMain = mainText.charAt(0).toUpperCase() + mainText.slice(1);
        const lowCond = condText.charAt(0).toLowerCase() + condText.slice(1);
        outEl.innerHTML = `<span class="hl-main">${capMain}</span> <span class="hl-if">${lowCond}</span>.`;
        expEl.textContent = data.note + ` (Mệnh đề chính đứng trước nên KHÔNG dùng dấu phẩy.)`;
      }
    }

    /* ================= PHONETIC SORTER GAME ================= */
    function renderSortGame() {
      const bank = document.getElementById(`sort-word-bank`);
      const scoreBadge = document.getElementById(`sort-score-badge`);
      const brCountEl = document.getElementById(`bucket-br-count`);
      const prCountEl = document.getElementById(`bucket-pr-count`);
      if (!bank) return;

      let doneCount = 0;
      let brCount = 0;
      let prCount = 0;

      bank.innerHTML = PHONETIC_SORT_WORDS.map(function (item) {
        const doneType = appState.sortedWords[item.word];
        let cls = `sort-chip`;
        if (doneType === `br`) {
          cls += ` is-done-br`;
          doneCount++;
          brCount++;
        } else if (doneType === `pr`) {
          cls += ` is-done-pr`;
          doneCount++;
          prCount++;
        } else if (selectedSortWord === item.word) {
          cls += ` is-selected`;
        }
        const suffix = doneType ? ` (${doneType})` : ``;
        return `<button type="button" class="${cls}" onclick="selectSortWord('${item.word}')">${item.word}${suffix}</button>`;
      }).join(``);

      if (scoreBadge) scoreBadge.textContent = `Đã xếp: ${doneCount} / ${PHONETIC_SORT_WORDS.length}`;
      if (brCountEl) brCountEl.textContent = `${brCount} từ`;
      if (prCountEl) prCountEl.textContent = `${prCount} từ`;
    }

    function selectSortWord(word) {
      playSfx(`click`);
      speakWord(word);
      if (appState.sortedWords[word]) return;
      selectedSortWord = word;
      const fb = document.getElementById(`sort-feedback`);
      if (fb) {
        fb.textContent = `Đang chọn từ "${word}". Bấm vào giỏ /br/ hoặc /pr/ ở bên dưới!`;
        fb.className = `inline-msg is-ok`;
      }
      renderSortGame();
    }

    function assignSortBucket(bucketType) {
      const fb = document.getElementById(`sort-feedback`);
      if (!selectedSortWord) {
        if (fb) {
          fb.textContent = `Em hãy chạm chọn một từ phía trên trước rồi mới bấm giỏ nhé!`;
          fb.className = `inline-msg`;
        }
        playSfx(`wrong`);
        return;
      }

      const item = PHONETIC_SORT_WORDS.find(function (w) { return w.word === selectedSortWord; });
      if (!item) return;

      if (item.type === bucketType) {
        appState.sortedWords[item.word] = bucketType;
        appState.score += 5;
        playSfx(`correct`);
        triggerGoatReaction(`happy`, `Chuẩn quá! "${item.word}" chứa cụm âm /${bucketType}/ (+5 điểm Lộc Xuân)!`);
        if (fb) {
          fb.textContent = `Chính xác! "${item.word}" thuộc nhóm /${bucketType}/ (+5 điểm).`;
          fb.className = `inline-msg is-ok`;
        }
        selectedSortWord = null;
        updateStudentUI();
        renderSortGame();
        persistState();
      } else {
        playSfx(`wrong`);
        triggerGoatReaction(`encourage`, `Chưa đúng rồi! Từ "${item.word}" đọc là /${item.type}/ đấy, thử lại nhé!`);
        if (fb) {
          fb.textContent = `Chưa đúng! Hãy nghe kỹ lại âm đầu của "${item.word}" nhé.`;
          fb.className = `inline-msg`;
        }
      }
    }

    /* ================= QUIZ ARENA ================= */
    function switchQuizMode(mode, tabBtn) {
      playSfx(`click`);
      currentQuizMode = mode;
      currentQuizIdx = 0;
      document.querySelectorAll(`.quiz-tab`).forEach(function (t) {
        t.classList.remove(`is-active`);
      });
      if (tabBtn) tabBtn.classList.add(`is-active`);
      renderQuizQuestion();
    }

    function renderQuizQuestion() {
      const list = QUIZ_BANK[currentQuizMode] || [];
      const item = list[currentQuizIdx];
      if (!item) return;

      const counterEl = document.getElementById(`quiz-q-counter`);
      const topicEl = document.getElementById(`quiz-q-topic`);
      const qTextEl = document.getElementById(`quiz-q-text`);
      const optsGrid = document.getElementById(`quiz-options-grid`);
      const fb = document.getElementById(`quiz-feedback`);

      if (counterEl) counterEl.textContent = `Câu ${currentQuizIdx + 1} / ${list.length}`;
      if (topicEl) topicEl.textContent = item.topic;
      if (qTextEl) qTextEl.textContent = item.q;

      const prevRecord = appState.answeredIds[item.id];
      const letters = [`A`, `B`, `C`, `D`];

      if (optsGrid) {
        optsGrid.innerHTML = item.opts.map(function (optText, idx) {
          let cls = `option-btn`;
          if (prevRecord !== undefined) {
            if (idx === item.ans) cls += ` is-correct`;
            else if (idx === prevRecord.chosen && prevRecord.chosen !== item.ans) cls += ` is-wrong`;
          }
          const disabledAttr = prevRecord !== undefined ? `disabled` : ``;
          return `<button type="button" class="${cls}" ${disabledAttr} onclick="submitQuizOption(${idx})">
            <span class="opt-letter">${letters[idx]}</span>
            <span>${optText}</span>
          </button>`;
        }).join(``);
      }

      if (fb) {
        if (prevRecord !== undefined) {
          fb.className = `quiz-feedback is-show ` + (prevRecord.isCorrect ? `is-right` : `is-wrong`);
          fb.textContent = (prevRecord.isCorrect ? `Tuyệt vời! ` : `Tiếc quá! `) + item.explain;
        } else {
          fb.className = `quiz-feedback`;
          fb.textContent = ``;
        }
      }
    }

    function submitQuizOption(chosenIdx) {
      if (!appState.studentName || appState.studentName.trim().length < 2) {
        playSfx(`wrong`);
        triggerGoatReaction(`encourage`, `Em hãy nhập tên ở mục "Hồ sơ học sinh" trước khi chọn đáp án nhé!`);
        focusNameInput();
        return;
      }

      const list = QUIZ_BANK[currentQuizMode] || [];
      const item = list[currentQuizIdx];
      if (!item) return;

      if (appState.answeredIds[item.id] !== undefined) return;

      const isCorrect = chosenIdx === item.ans;
      appState.answeredIds[item.id] = { chosen: chosenIdx, isCorrect: isCorrect };

      if (isCorrect) {
        appState.score += 10;
        appState.streak += 1;
        if (appState.streak > appState.bestStreak) appState.bestStreak = appState.streak;
        playSfx(`correct`);
        triggerGoatReaction(`happy`, `Hoan hô ${appState.studentName}! Đúng rồi (+10 điểm Lộc Xuân)!`);
      } else {
        appState.streak = 0;
        playSfx(`wrong`);
        triggerGoatReaction(`encourage`, `Không sao đâu ${appState.studentName}, xem giải thích của MS Thảo bên dưới nhé!`);
      }

      updateStudentUI();
      renderQuizQuestion();
      persistState();
    }

    function showQuizHint() {
      playSfx(`goat`);
      const list = QUIZ_BANK[currentQuizMode] || [];
      const item = list[currentQuizIdx];
      if (item) {
        triggerGoatReaction(`trotting`, `Gợi ý từ Bé Dê: ` + item.hint);
      }
    }

    function nextQuizQuestion() {
      playSfx(`click`);
      const list = QUIZ_BANK[currentQuizMode] || [];
      currentQuizIdx = (currentQuizIdx + 1) % list.length;
      renderQuizQuestion();
    }

    function prevQuizQuestion() {
      playSfx(`click`);
      const list = QUIZ_BANK[currentQuizMode] || [];
      currentQuizIdx = (currentQuizIdx - 1 + list.length) % list.length;
      renderQuizQuestion();
    }

    /* ================= INIT & SHIM API ================= */
    async function initApp() {
      renderTetBlossoms();
      renderFlashcard();
      filterVocabTable();
      updateConditionalBuilder();

      if (window.notebookAppApi && typeof window.notebookAppApi.getAppState === `function`) {
        try {
          const saved = await window.notebookAppApi.getAppState();
          if (saved && typeof saved === `object`) {
            appState = {
              studentName: saved.studentName || ``,
              score: Number(saved.score) || 0,
              streak: Number(saved.streak) || 0,
              bestStreak: Number(saved.bestStreak) || 0,
              answeredIds: saved.answeredIds || {},
              openedLixi: Array.isArray(saved.openedLixi) ? saved.openedLixi : [false, false, false],
              sortedWords: saved.sortedWords || {}
            };
          }
        } catch (err) {
          // Start clean
        }
      }

      updateStudentUI();
      renderSortGame();
      renderQuizQuestion();

      if (window.lucide && typeof window.lucide.createIcons === `function`) {
        window.lucide.createIcons();
      }

      if (window.notebookAppApi && typeof window.notebookAppApi.notifyAppReady === `function`) {
        window.notebookAppApi.notifyAppReady();
      }
    }

    window.addEventListener(`DOMContentLoaded`, initApp);
  </script>
</body>
</html>
