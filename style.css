:root {
  --bg: #070b0f;
  --bg2: #0c1219;
  --bg3: #111820;
  --accent: #00e5ff;
  --accent2: #7b2fff;
  --accent3: #ff2d6b;
  --text: #c8d8e8;
  --text-dim: #56697a;
  --border: rgba(0, 229, 255, 0.12);
  --glow: 0 0 24px rgba(0, 229, 255, 0.18);
  --mono: 'Share Tech Mono', monospace;
  --display: 'Syne', sans-serif;
  --body-font: 'DM Sans', sans-serif;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--body-font);
  font-weight: 300;
  line-height: 1.7;
  overflow-x: hidden;
}

#bg-canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none;
  opacity: 0.45;
}

body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 1;
  opacity: 0.6;
}

nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.2rem 3rem;
  background: rgba(7, 11, 15, 0.85);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}
.nav-logo { font-family: var(--mono); font-size: 0.9rem; color: var(--accent); letter-spacing: 0.05em; }
.nav-logo span { color: var(--text-dim); }
nav ul { display: flex; gap: 2.5rem; list-style: none; }
nav a {
  font-family: var(--mono);
  font-size: 0.78rem;
  color: var(--text-dim);
  text-decoration: none;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  transition: color 0.2s;
  position: relative;
}
nav a::after {
  content: '';
  position: absolute;
  bottom: -3px;
  left: 0;
  width: 0;
  height: 1px;
  background: var(--accent);
  transition: width 0.3s;
}
nav a:hover { color: var(--accent); }
nav a:hover::after { width: 100%; }

.wrapper { position: relative; z-index: 2; max-width: 1100px; margin: 0 auto; padding: 0 2rem; }

/* HERO: el selector coincide con el id del HTML (#sobre-mi). */
#sobre-mi {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding-top: 100px;
  position: relative;
}
.hero-inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  width: 100%;
}
.hero-tag {
  font-family: var(--mono);
  font-size: 0.75rem;
  color: var(--accent);
  letter-spacing: 0.2em;
  text-transform: uppercase;
  margin-bottom: 1.2rem;
  display: flex;
  align-items: center;
  gap: 0.6rem;
}
.hero-tag::before { content: ''; display: inline-block; width: 32px; height: 1px; background: var(--accent); }
h1 {
  font-family: var(--display);
  font-size: clamp(2.8rem, 5vw, 4.2rem);
  font-weight: 800;
  line-height: 1.05;
  color: #fff;
  margin-bottom: 0.3rem;
}
.surname-heading { margin-bottom: 0.2rem; }
.h1-sub {
  font-family: var(--display);
  font-size: clamp(1.4rem, 2.5vw, 2rem);
  font-weight: 600;
  color: var(--accent);
  margin-bottom: 1.5rem;
  display: block;
}
.hero-desc { font-size: 1rem; color: var(--text-dim); max-width: 420px; margin-bottom: 2.5rem; line-height: 1.8; }
.btn-group { display: flex; gap: 1rem; flex-wrap: wrap; }
.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-family: var(--mono);
  font-size: 0.78rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  padding: 0.75rem 1.8rem;
  border-radius: 2px;
  text-decoration: none;
  transition: all 0.25s;
  cursor: pointer;
}
.btn-primary { background: var(--accent); color: var(--bg); border: 1px solid var(--accent); }
.btn-primary:hover { background: transparent; color: var(--accent); box-shadow: var(--glow); }

.terminal-card { background: var(--bg2); border: 1px solid var(--border); border-radius: 6px; overflow: hidden; box-shadow: var(--glow), inset 0 1px 0 rgba(255,255,255,0.04); }
.terminal-header { display: flex; align-items: center; gap: 0.5rem; padding: 0.8rem 1.2rem; background: var(--bg3); border-bottom: 1px solid var(--border); }
.dot { width: 10px; height: 10px; border-radius: 50%; }
.dot-r { background: #ff5f57; } .dot-y { background: #febc2e; } .dot-g { background: #28c840; }
.terminal-title { font-family: var(--mono); font-size: 0.72rem; color: var(--text-dim); margin-left: auto; margin-right: auto; }
.terminal-body { padding: 1.5rem; font-family: var(--mono); font-size: 0.82rem; line-height: 1.9; }
.t-line { display: flex; gap: 0.5rem; }
.terminal-command { margin-top: 0.6rem; }
.t-prompt { color: var(--accent2); } .t-cmd { color: var(--accent); }
.t-out { color: var(--text); margin-left: 1.2rem; }
.t-cursor { display: inline-block; width: 8px; height: 14px; background: var(--accent); vertical-align: middle; animation: blink 1.1s step-end infinite; }
@keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }

section { padding: 6rem 0; }
.section-label {
  font-family: var(--mono);
  font-size: 0.72rem;
  color: var(--accent);
  letter-spacing: 0.2em;
  text-transform: uppercase;
  margin-bottom: 0.8rem;
  display: flex;
  align-items: center;
  gap: 0.8rem;
}
.section-label::after { content: ''; flex: 1; height: 1px; background: var(--border); max-width: 80px; }
h2 { font-family: var(--display); font-size: clamp(1.8rem, 3vw, 2.6rem); font-weight: 800; color: #fff; margin-bottom: 3rem; }

#skills, #projects, #contact { background: var(--bg2); }
.skills-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.5rem; }
.skill-card {
  background: var(--bg3);
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 1.8rem;
  position: relative;
  overflow: hidden;
  transition: border-color 0.3s, transform 0.3s;
}
.skill-card::before { content: ''; position: absolute; top: 0; left: 0; width: 3px; height: 100%; background: var(--accent); opacity: 0; transition: opacity 0.3s; }
.skill-card:hover { border-color: rgba(0,229,255,0.35); transform: translateY(-3px); }
.skill-card:hover::before { opacity: 1; }
.skill-icon { font-size: 1.5rem; margin-bottom: 1rem; }
.skill-card h3, .timeline-item h3, .project-card h3, .edu-card h3, .lang-card h3 {
  font-family: var(--display);
  font-weight: 700;
  color: #fff;
}
.skill-card h3 { font-size: 1rem; margin-bottom: 0.8rem; }
.skill-tags, .project-stack { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.tag {
  font-family: var(--mono);
  font-size: 0.68rem;
  padding: 0.25rem 0.7rem;
  border-radius: 2px;
  background: rgba(0,229,255,0.07);
  color: var(--accent);
  border: 1px solid rgba(0,229,255,0.15);
  letter-spacing: 0.05em;
}
.tag.purple { background: rgba(123,47,255,0.1); color: #a97aff; border-color: rgba(123,47,255,0.2); }
.tag.red { background: rgba(255,45,107,0.08); color: #ff7aa0; border-color: rgba(255,45,107,0.18); }

.timeline { position: relative; padding-left: 2rem; }
.timeline::before { content: ''; position: absolute; left: 0; top: 0; bottom: 0; width: 1px; background: linear-gradient(to bottom, var(--accent), transparent); }
.timeline-item { position: relative; margin-bottom: 3rem; padding-left: 2rem; }
.timeline-item::before { content: ''; position: absolute; left: -2.38rem; top: 0.4rem; width: 8px; height: 8px; border-radius: 50%; background: var(--accent); box-shadow: 0 0 10px var(--accent); }
.timeline-date { font-family: var(--mono); font-size: 0.72rem; color: var(--accent); letter-spacing: 0.1em; margin-bottom: 0.4rem; }
.timeline-item h3 { font-size: 1.15rem; margin-bottom: 0.2rem; }
.timeline-company { font-size: 0.88rem; color: var(--text-dim); margin-bottom: 1rem; }
.timeline-item ul { list-style: none; display: flex; flex-direction: column; gap: 0.4rem; }
.timeline-item li { font-size: 0.9rem; color: var(--text-dim); padding-left: 1.2rem; position: relative; }
.timeline-item li::before { content: '›'; position: absolute; left: 0; color: var(--accent); }

.projects-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.5rem; }
.project-card { background: var(--bg3); border: 1px solid var(--border); border-radius: 4px; padding: 2rem; position: relative; overflow: hidden; transition: transform 0.3s, border-color 0.3s; }
.project-card::after { content: ''; position: absolute; top: -60px; right: -60px; width: 150px; height: 150px; border-radius: 50%; background: radial-gradient(circle, rgba(0,229,255,0.05) 0%, transparent 70%); pointer-events: none; }
.project-card:hover { transform: translateY(-4px); border-color: rgba(0,229,255,0.3); }
.project-num { font-family: var(--mono); font-size: 0.7rem; color: var(--text-dim); margin-bottom: 1.2rem; letter-spacing: 0.1em; }
.project-card h3 { font-size: 1.25rem; margin-bottom: 0.3rem; }
.project-type { font-family: var(--mono); font-size: 0.72rem; color: var(--accent2); letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 1rem; }
.project-card p { font-size: 0.9rem; color: var(--text-dim); margin-bottom: 1.5rem; line-height: 1.7; }
.project-stack { margin-bottom: 0; }

.edu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
.edu-card { background: var(--bg2); border: 1px solid var(--border); border-radius: 4px; padding: 1.5rem; transition: border-color 0.3s; }
.edu-card:hover { border-color: rgba(0,229,255,0.3); }
.edu-date { font-family: var(--mono); font-size: 0.68rem; color: var(--text-dim); letter-spacing: 0.08em; margin-bottom: 0.5rem; }
.edu-card h3 { font-size: 0.95rem; margin-bottom: 0.3rem; line-height: 1.3; }
.edu-where { font-size: 0.82rem; color: var(--text-dim); }
.languages-heading { margin-top: 4rem; }
.langs-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1rem; }
.lang-card { background: var(--bg2); border: 1px solid var(--border); border-radius: 4px; padding: 1.5rem 1.2rem; text-align: center; }
.lang-card h3 { font-size: 1rem; margin-bottom: 0.3rem; }
.lang-level { font-family: var(--mono); font-size: 0.72rem; color: var(--accent); }

#contact { text-align: center; }
.contact-inner { max-width: 600px; margin: 0 auto; }
.contact-label { justify-content: center; }
.contact-inner h2 { margin-bottom: 1rem; }
.contact-inner p { color: var(--text-dim); margin-bottom: 2.5rem; font-size: 1rem; }
.contact-links { display: flex; justify-content: center; gap: 1.5rem; flex-wrap: wrap; margin-bottom: 3rem; }
.contact-link { display: flex; align-items: center; gap: 0.6rem; font-family: var(--mono); font-size: 0.8rem; color: var(--text); text-decoration: none; padding: 0.9rem 1.6rem; border: 1px solid var(--border); border-radius: 3px; transition: all 0.25s; letter-spacing: 0.05em; }
.contact-link:hover { border-color: var(--accent); color: var(--accent); box-shadow: var(--glow); }

footer { padding: 2rem; text-align: center; font-family: var(--mono); font-size: 0.72rem; color: var(--text-dim); border-top: 1px solid var(--border); position: relative; z-index: 2; }
footer span { color: var(--accent); }

.reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.7s ease, transform 0.7s ease; }
.reveal.visible { opacity: 1; transform: none; }

#progress-bar { position: fixed; top: 0; left: 0; height: 2px; width: 0; background: linear-gradient(90deg, var(--accent), var(--accent2)); z-index: 200; transition: width 0.1s; box-shadow: 0 0 8px var(--accent); }

.glitch { position: relative; }
.glitch::before, .glitch::after { content: attr(data-text); position: absolute; top: 0; left: 0; width: 100%; color: #fff; font-family: inherit; font-size: inherit; font-weight: inherit; }
.glitch::before { clip-path: polygon(0 0, 100% 0, 100% 33%, 0 33%); transform: translateX(-2px); animation: glitch1 4s infinite linear; color: var(--accent3); opacity: 0.6; }
.glitch::after { clip-path: polygon(0 66%, 100% 66%, 100% 100%, 0 100%); transform: translateX(2px); animation: glitch2 4s infinite linear; color: var(--accent); opacity: 0.6; }
@keyframes glitch1 {
  0%, 90%, 100% { transform: translateX(0); opacity: 0; }
  92% { transform: translateX(-3px); opacity: 0.6; }
  94% { transform: translateX(2px); opacity: 0; }
  96% { transform: translateX(-1px); opacity: 0.6; }
}
@keyframes glitch2 {
  0%, 90%, 100% { transform: translateX(0); opacity: 0; }
  92% { transform: translateX(3px); opacity: 0.6; }
  94% { transform: translateX(-2px); opacity: 0; }
  96% { transform: translateX(1px); opacity: 0.6; }
}

@media (max-width: 768px) {
  nav { padding: 1rem 1.5rem; }
  nav ul { gap: 1.2rem; }
  .hero-inner { grid-template-columns: 1fr; gap: 2.5rem; }
  .edu-grid { grid-template-columns: 1fr; }
  .langs-grid { grid-template-columns: 1fr 1fr; }
  h2 { margin-bottom: 2rem; }
}
@media (max-width: 600px) {
  nav { align-items: flex-start; }
  nav ul { gap: 0.7rem; flex-wrap: wrap; justify-content: flex-end; }
  nav a { font-size: 0.65rem; }
}
@media (max-width: 480px) {
  .wrapper { padding: 0 1.2rem; }
  nav ul { display: none; }
  .langs-grid { grid-template-columns: 1fr 1fr; }
  .terminal-body { padding: 1rem; font-size: 0.72rem; }
  .hero-inner { gap: 2rem; }
  section { padding: 4.5rem 0; }
}
