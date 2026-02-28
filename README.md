<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Élégance Events | Classic Event Management</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;1,400;1,600&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=EB+Garamond:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

:root {
  --cream: #faf7f0;
  --cream-dark: #f0ebe0;
  --white: #ffffff;
  --gold: #c9a84c;
  --gold-light: #e0c07a;
  --gold-dark: #a07830;
  --ink: #1a1710;
  --ink-mid: #3a3628;
  --ink-soft: #6e6858;
  --ink-faint: #a09880;
  --border: #ddd5c0;
  --border-light: #ede8da;
  --rose: #8b3a52;
  --rose-light: #c06080;
  --navy: #1e2d4a;
  --navy-light: #2e4a7a;
  --sage: #4a6650;
  --sage-light: #6a9470;
  --shadow: rgba(26,23,16,0.12);
  --shadow-deep: rgba(26,23,16,0.22);
  --font-display: 'Playfair Display', Georgia, serif;
  --font-body: 'Cormorant Garamond', Georgia, serif;
  --font-label: 'EB Garamond', Georgia, serif;
}

html { scroll-behavior: smooth; }
body { background: var(--cream); color: var(--ink); font-family: var(--font-body); overflow-x: hidden; }
::-webkit-scrollbar { width: 5px; }
::-webkit-scrollbar-track { background: var(--cream-dark); }
::-webkit-scrollbar-thumb { background: var(--gold); }

/* ═══════════════════════════════════════
   AUTH OVERLAY
═══════════════════════════════════════ */
#auth-overlay {
  position: fixed; inset: 0; z-index: 1000;
  display: flex; align-items: center; justify-content: center;
  background: linear-gradient(135deg, #1a1710 0%, #2d2618 50%, #1a1710 100%);
  overflow: hidden;
}
#auth-overlay::before {
  content: '';
  position: absolute; inset: 0;
  background-image: 
    radial-gradient(ellipse 80% 60% at 50% 0%, rgba(201,168,76,0.12) 0%, transparent 60%),
    radial-gradient(ellipse 60% 40% at 80% 100%, rgba(201,168,76,0.07) 0%, transparent 60%);
  pointer-events: none;
}
.auth-pattern {
  position: absolute; inset: 0; pointer-events: none; overflow: hidden;
}
.auth-pattern::before {
  content: '';
  position: absolute; inset: -50%;
  background-image:
    repeating-linear-gradient(0deg, transparent, transparent 60px, rgba(201,168,76,0.04) 60px, rgba(201,168,76,0.04) 61px),
    repeating-linear-gradient(90deg, transparent, transparent 60px, rgba(201,168,76,0.04) 60px, rgba(201,168,76,0.04) 61px);
}

.auth-box {
  position: relative; z-index: 2;
  background: var(--cream);
  width: min(480px, 92vw);
  border: 1px solid var(--border);
  box-shadow: 0 40px 100px rgba(0,0,0,0.5), 0 0 0 1px rgba(201,168,76,0.15);
  animation: boxIn 0.7s cubic-bezier(0.16,1,0.3,1) forwards;
}
@keyframes boxIn { from { opacity: 0; transform: translateY(40px) scale(0.96); } to { opacity: 1; transform: translateY(0) scale(1); } }

.auth-header {
  background: var(--ink);
  padding: 2.5rem 3rem 2rem;
  text-align: center;
  position: relative;
  overflow: hidden;
}
.auth-header::after {
  content: '';
  position: absolute; bottom: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--gold), transparent);
}
.auth-brand {
  font-family: var(--font-display);
  font-size: 1.6rem;
  font-weight: 600;
  color: var(--cream);
  letter-spacing: 0.04em;
  margin-bottom: 0.3rem;
}
.auth-brand em { font-style: italic; color: var(--gold-light); }
.auth-tagline {
  font-family: var(--font-label);
  font-size: 0.72rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: rgba(250,247,240,0.45);
}

.auth-tabs {
  display: grid; grid-template-columns: 1fr 1fr;
  border-bottom: 1px solid var(--border);
  background: var(--cream-dark);
}
.auth-tab {
  padding: 1rem;
  font-family: var(--font-label);
  font-size: 0.78rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  text-align: center;
  color: var(--ink-soft);
  cursor: pointer;
  border: none;
  background: none;
  transition: all 0.3s;
  position: relative;
}
.auth-tab::after {
  content: '';
  position: absolute; bottom: 0; left: 0; right: 0;
  height: 2px;
  background: var(--gold);
  transform: scaleX(0);
  transition: transform 0.3s;
}
.auth-tab.active { color: var(--ink); background: var(--cream); }
.auth-tab.active::after { transform: scaleX(1); }

.auth-body { padding: 2.5rem 3rem 3rem; }
.auth-form { display: none; }
.auth-form.active { display: block; animation: fadeSlide 0.4s ease forwards; }
@keyframes fadeSlide { from { opacity: 0; transform: translateX(10px); } to { opacity: 1; transform: translateX(0); } }

.auth-welcome {
  font-family: var(--font-display);
  font-size: 1.4rem;
  font-weight: 500;
  color: var(--ink);
  margin-bottom: 0.4rem;
}
.auth-welcome em { font-style: italic; color: var(--ink-soft); }
.auth-sub {
  font-family: var(--font-body);
  font-size: 0.88rem;
  color: var(--ink-faint);
  margin-bottom: 2rem;
  font-weight: 300;
}

.form-group { margin-bottom: 1.4rem; }
.form-label {
  display: block;
  font-family: var(--font-label);
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--ink-soft);
  margin-bottom: 0.5rem;
}
.form-input {
  width: 100%;
  padding: 0.85rem 1rem;
  font-family: var(--font-body);
  font-size: 0.95rem;
  color: var(--ink);
  background: var(--white);
  border: 1px solid var(--border);
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}
.form-input:focus { border-color: var(--gold); box-shadow: 0 0 0 3px rgba(201,168,76,0.1); }
.form-input::placeholder { color: var(--ink-faint); font-style: italic; }

.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }

.btn-auth {
  width: 100%;
  padding: 1rem;
  font-family: var(--font-label);
  font-size: 0.82rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--cream);
  background: var(--ink);
  border: none;
  cursor: pointer;
  transition: all 0.3s;
  margin-top: 0.5rem;
  position: relative;
  overflow: hidden;
}
.btn-auth::after {
  content: '';
  position: absolute; inset: 0;
  background: var(--gold);
  transform: translateX(-101%);
  transition: transform 0.4s cubic-bezier(0.16,1,0.3,1);
}
.btn-auth:hover::after { transform: translateX(0); }
.btn-auth span { position: relative; z-index: 1; }

.auth-switch {
  text-align: center;
  margin-top: 1.5rem;
  font-family: var(--font-label);
  font-size: 0.82rem;
  color: var(--ink-faint);
}
.auth-switch a { color: var(--gold-dark); text-decoration: none; cursor: pointer; }
.auth-switch a:hover { text-decoration: underline; }

.auth-msg {
  font-family: var(--font-body);
  font-size: 0.85rem;
  padding: 0.75rem 1rem;
  margin-bottom: 1rem;
  display: none;
  border-left: 3px solid;
}
.auth-msg.error { background: #fdf0f0; color: #8b2020; border-color: #c04040; display: block; }
.auth-msg.success { background: #f0fdf4; color: #1a5c2a; border-color: #4a9a60; display: block; }

/* ═══════════════════════════════════════
   MAIN SITE
═══════════════════════════════════════ */
#main-site { display: none; }
#main-site.visible { display: block; }

/* NAVBAR */
#navbar {
  position: fixed; top: 0; left: 0; right: 0; z-index: 200;
  padding: 1.2rem 5rem;
  display: flex; justify-content: space-between; align-items: center;
  transition: all 0.4s;
}
#navbar.scrolled {
  background: rgba(250,247,240,0.97);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border);
  box-shadow: 0 2px 20px var(--shadow);
  padding: 0.9rem 5rem;
}
.nav-brand { font-family: var(--font-display); font-size: 1.2rem; font-weight: 600; color: var(--cream); letter-spacing: 0.03em; text-decoration: none; transition: color 0.3s; }
.nav-brand em { font-style: italic; color: var(--gold-light); }
#navbar.scrolled .nav-brand { color: var(--ink); }
#navbar.scrolled .nav-brand em { color: var(--gold); }
.nav-links { display: flex; gap: 2.5rem; list-style: none; }
.nav-links a {
  font-family: var(--font-label); font-size: 0.82rem; letter-spacing: 0.12em;
  text-transform: uppercase; color: rgba(250,247,240,0.75); text-decoration: none;
  position: relative; transition: color 0.3s;
}
.nav-links a::after { content: ''; position: absolute; bottom: -3px; left: 0; right: 0; height: 1px; background: var(--gold-light); transform: scaleX(0); transition: transform 0.3s; }
.nav-links a:hover { color: var(--cream); }
.nav-links a:hover::after { transform: scaleX(1); }
#navbar.scrolled .nav-links a { color: var(--ink-soft); }
#navbar.scrolled .nav-links a::after { background: var(--gold); }
#navbar.scrolled .nav-links a:hover { color: var(--ink); }

.nav-user {
  display: flex; align-items: center; gap: 1rem;
}
.nav-username {
  font-family: var(--font-label); font-size: 0.8rem; letter-spacing: 0.12em;
  color: var(--gold-light); transition: color 0.3s;
}
#navbar.scrolled .nav-username { color: var(--gold-dark); }
.btn-logout {
  padding: 0.5rem 1.2rem;
  font-family: var(--font-label); font-size: 0.72rem; letter-spacing: 0.15em;
  text-transform: uppercase; cursor: pointer; transition: all 0.3s;
  border: 1px solid rgba(250,247,240,0.3); color: rgba(250,247,240,0.7); background: transparent;
}
.btn-logout:hover { border-color: var(--gold-light); color: var(--gold-light); }
#navbar.scrolled .btn-logout { border-color: var(--border); color: var(--ink-soft); }
#navbar.scrolled .btn-logout:hover { border-color: var(--gold); color: var(--gold-dark); }

.hamburger { display: none; flex-direction: column; gap: 4px; cursor: pointer; background: none; border: none; }
.hamburger span { width: 22px; height: 1px; background: var(--cream); display: block; transition: all 0.3s; }
#navbar.scrolled .hamburger span { background: var(--ink); }

/* HERO */
#hero {
  min-height: 100vh; display: flex; flex-direction: column;
  justify-content: center; align-items: center; text-align: center;
  padding: 8rem 4rem 6rem; position: relative; overflow: hidden;
  background: linear-gradient(160deg, #1a1710 0%, #2d2618 40%, #1a1308 100%);
}
.hero-bg-pattern {
  position: absolute; inset: 0; pointer-events: none;
  background-image:
    radial-gradient(ellipse 100% 70% at 50% -10%, rgba(201,168,76,0.15) 0%, transparent 55%),
    radial-gradient(ellipse 50% 50% at 20% 80%, rgba(201,168,76,0.06) 0%, transparent 50%),
    radial-gradient(ellipse 50% 50% at 80% 80%, rgba(201,168,76,0.06) 0%, transparent 50%);
}
.hero-ornament-top {
  position: absolute; top: 0; left: 0; right: 0; height: 3px;
  background: linear-gradient(90deg, transparent, var(--gold), transparent);
}
.hero-eyebrow {
  font-family: var(--font-label); font-size: 0.75rem; letter-spacing: 0.4em;
  text-transform: uppercase; color: var(--gold-light); margin-bottom: 2rem;
  opacity: 0; animation: fadeUp 1s 0.3s forwards;
}
.hero-divider {
  display: flex; align-items: center; gap: 1.5rem; justify-content: center;
  margin-bottom: 2.5rem; opacity: 0; animation: fadeUp 1s 0.5s forwards;
}
.h-line { width: 70px; height: 1px; background: rgba(201,168,76,0.4); }
.h-diamond { width: 7px; height: 7px; background: var(--gold); transform: rotate(45deg); }
.hero-title {
  font-family: var(--font-display);
  font-size: clamp(2.8rem, 7vw, 6rem);
  font-weight: 500; line-height: 1.1;
  color: var(--cream); margin-bottom: 1.5rem;
  opacity: 0; animation: fadeUp 1s 0.6s forwards;
}
.hero-title em { font-style: italic; color: var(--gold-light); }
.hero-subtitle {
  font-family: var(--font-body); font-size: clamp(1rem, 2vw, 1.25rem);
  font-weight: 300; color: rgba(250,247,240,0.6);
  max-width: 600px; line-height: 2; margin-bottom: 4rem;
  opacity: 0; animation: fadeUp 1s 0.8s forwards;
}
.hero-cta {
  display: flex; gap: 1.5rem; justify-content: center; flex-wrap: wrap;
  opacity: 0; animation: fadeUp 1s 1s forwards;
}
.btn-hero-primary {
  padding: 1rem 3rem;
  font-family: var(--font-label); font-size: 0.82rem; letter-spacing: 0.2em;
  text-transform: uppercase; text-decoration: none;
  background: var(--gold); color: var(--ink);
  border: 1px solid var(--gold); transition: all 0.3s; font-weight: 500;
}
.btn-hero-primary:hover { background: var(--gold-light); border-color: var(--gold-light); }
.btn-hero-secondary {
  padding: 1rem 3rem;
  font-family: var(--font-label); font-size: 0.82rem; letter-spacing: 0.2em;
  text-transform: uppercase; text-decoration: none;
  background: transparent; color: rgba(250,247,240,0.8);
  border: 1px solid rgba(250,247,240,0.25); transition: all 0.3s;
}
.btn-hero-secondary:hover { border-color: var(--gold-light); color: var(--gold-light); }
.hero-scroll {
  position: absolute; bottom: 3rem;
  display: flex; flex-direction: column; align-items: center; gap: 0.6rem;
  font-family: var(--font-label); font-size: 0.68rem; letter-spacing: 0.3em;
  text-transform: uppercase; color: rgba(250,247,240,0.35);
  opacity: 0; animation: fadeUp 1s 1.5s forwards;
}
.scroll-line { width: 1px; height: 36px; background: linear-gradient(to bottom, var(--gold), transparent); }

/* STATS BAR */
.stats-bar {
  background: var(--ink);
  border-top: 1px solid rgba(201,168,76,0.2);
  border-bottom: 1px solid rgba(201,168,76,0.2);
  padding: 2.5rem 5rem;
  display: grid; grid-template-columns: repeat(4, 1fr);
  gap: 2px; background-color: rgba(201,168,76,0.1);
}
.stat-item {
  background: var(--ink);
  padding: 2rem; text-align: center;
}
.stat-num { font-family: var(--font-display); font-size: 2.5rem; font-weight: 600; color: var(--gold-light); line-height: 1; margin-bottom: 0.5rem; }
.stat-label { font-family: var(--font-label); font-size: 0.7rem; letter-spacing: 0.25em; text-transform: uppercase; color: rgba(250,247,240,0.4); }

/* SECTION COMMONS */
section { padding: 7rem 5rem; }
.section-hd { text-align: center; margin-bottom: 5rem; }
.s-eyebrow { font-family: var(--font-label); font-size: 0.75rem; letter-spacing: 0.35em; text-transform: uppercase; color: var(--gold); display: block; margin-bottom: 1rem; }
.s-title { font-family: var(--font-display); font-size: clamp(1.8rem, 4vw, 3rem); font-weight: 500; color: var(--ink); line-height: 1.2; margin-bottom: 1rem; }
.s-title em { font-style: italic; color: var(--ink-soft); }
.s-rule { display: flex; align-items: center; justify-content: center; gap: 1rem; margin: 1.2rem 0 0; }
.s-rule-line { width: 50px; height: 1px; background: var(--border); }
.s-rule-gem { width: 6px; height: 6px; background: var(--gold); transform: rotate(45deg); }
.s-desc { font-family: var(--font-body); font-size: 1rem; font-weight: 300; color: var(--ink-soft); max-width: 600px; margin: 1.5rem auto 0; line-height: 2; }

/* EVENT SECTIONS */
/* ─── BIRTHDAY ─── */
#birthday { background: var(--cream); }
.event-layout { display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: center; max-width: 1200px; margin: 0 auto; }
.event-layout.reverse { direction: rtl; }
.event-layout.reverse > * { direction: ltr; }

.event-visual {
  position: relative;
}
.event-image-frame {
  position: relative; padding: 1.5rem;
  border: 1px solid var(--border);
  background: var(--white);
}
.event-image-frame::before {
  content: '';
  position: absolute; top: -8px; left: -8px; right: 8px; bottom: 8px;
  border: 1px solid var(--gold-light); pointer-events: none; z-index: 0;
}
.event-img {
  width: 100%; aspect-ratio: 4/3; object-fit: cover;
  display: block; position: relative; z-index: 1;
}
.birthday-img {
  background: linear-gradient(135deg, #f9e8d0 0%, #f0c8a0 30%, #e8a870 60%, #d4906a 100%);
  display: flex; align-items: center; justify-content: center;
  font-size: 6rem;
}
.marriage-img {
  background: linear-gradient(135deg, #f5e8f0 0%, #e8c8d8 30%, #d4a0b8 60%, #c07898 100%);
  display: flex; align-items: center; justify-content: center;
  font-size: 6rem;
}
.official-img {
  background: linear-gradient(135deg, #e8ecf5 0%, #c8d4e8 30%, #a0b4d4 60%, #7890b8 100%);
  display: flex; align-items: center; justify-content: center;
  font-size: 6rem;
}
.event-badge {
  position: absolute; bottom: -1rem; right: 2rem;
  background: var(--ink); padding: 1rem 1.5rem; z-index: 2;
  border: 1px solid rgba(201,168,76,0.3);
}
.event-badge-text { font-family: var(--font-display); font-size: 0.95rem; font-weight: 600; color: var(--gold-light); }
.event-badge-sub { font-family: var(--font-label); font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase; color: rgba(250,247,240,0.4); }

.event-content { }
.event-number { font-family: var(--font-display); font-size: 4rem; font-weight: 700; line-height: 1; margin-bottom: 1rem; }
.bday-num { color: rgba(212,144,106,0.15); }
.mar-num { color: rgba(192,120,152,0.15); }
.off-num { color: rgba(120,144,184,0.15); }
.event-category { font-family: var(--font-label); font-size: 0.72rem; letter-spacing: 0.3em; text-transform: uppercase; margin-bottom: 1.2rem; }
.bday-cat { color: #c07840; }
.mar-cat { color: var(--rose-light); }
.off-cat { color: var(--navy-light); }
.event-title { font-family: var(--font-display); font-size: clamp(1.6rem, 3vw, 2.4rem); font-weight: 500; color: var(--ink); line-height: 1.2; margin-bottom: 1.2rem; }
.event-title em { font-style: italic; }
.event-desc { font-family: var(--font-body); font-size: 1rem; font-weight: 300; color: var(--ink-soft); line-height: 2; margin-bottom: 2rem; }

.service-list { list-style: none; margin-bottom: 2.5rem; }
.service-list li {
  font-family: var(--font-body); font-size: 0.95rem; color: var(--ink-mid);
  padding: 0.65rem 0; border-bottom: 1px solid var(--border-light);
  display: flex; align-items: center; gap: 0.75rem;
}
.service-list li:last-child { border-bottom: none; }
.service-list li::before { content: '✦'; font-size: 0.55rem; flex-shrink: 0; }
.bday-li::before { color: #c07840 !important; }
.mar-li::before { color: var(--rose-light) !important; }
.off-li::before { color: var(--navy-light) !important; }

.btn-event {
  display: inline-block; padding: 0.9rem 2.5rem;
  font-family: var(--font-label); font-size: 0.78rem; letter-spacing: 0.2em;
  text-transform: uppercase; text-decoration: none; cursor: pointer;
  transition: all 0.3s; border: none;
}
.btn-bday { background: var(--ink); color: var(--cream); border: 1px solid var(--ink); }
.btn-bday:hover { background: #c07840; border-color: #c07840; }
.btn-mar { background: var(--ink); color: var(--cream); border: 1px solid var(--ink); }
.btn-mar:hover { background: var(--rose); border-color: var(--rose); }
.btn-off { background: var(--ink); color: var(--cream); border: 1px solid var(--ink); }
.btn-off:hover { background: var(--navy); border-color: var(--navy); }

/* DIVIDER */
.section-divider {
  height: 1px; background: linear-gradient(90deg, transparent, var(--border), transparent);
  margin: 0 5rem;
}

/* PACKAGES */
#packages {
  background: var(--ink);
  border-top: 1px solid rgba(201,168,76,0.15);
  border-bottom: 1px solid rgba(201,168,76,0.15);
  position: relative; overflow: hidden;
}
#packages::before {
  content: '';
  position: absolute; inset: 0;
  background: radial-gradient(ellipse 80% 60% at 50% 50%, rgba(201,168,76,0.06) 0%, transparent 70%);
}
#packages .s-title { color: var(--cream); }
#packages .s-rule-line { background: rgba(250,247,240,0.15); }
#packages .s-eyebrow { color: var(--gold-light); }

.packages-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem; max-width: 1100px; margin: 0 auto; position: relative; }
.pkg-card {
  background: rgba(250,247,240,0.04);
  border: 1px solid rgba(201,168,76,0.15);
  padding: 2.5rem 2rem;
  text-align: center; position: relative;
  transition: background 0.3s, transform 0.3s;
}
.pkg-card:hover { background: rgba(250,247,240,0.07); transform: translateY(-4px); }
.pkg-card.featured {
  background: rgba(201,168,76,0.08);
  border-color: rgba(201,168,76,0.4);
}
.pkg-featured-badge {
  position: absolute; top: -1px; left: 50%; transform: translateX(-50%);
  background: var(--gold); padding: 0.25rem 1.2rem;
  font-family: var(--font-label); font-size: 0.65rem; letter-spacing: 0.2em;
  text-transform: uppercase; color: var(--ink); white-space: nowrap;
}
.pkg-icon { font-size: 2.5rem; margin-bottom: 1.2rem; display: block; }
.pkg-name { font-family: var(--font-display); font-size: 1.3rem; font-weight: 500; color: var(--cream); margin-bottom: 0.5rem; }
.pkg-price { font-family: var(--font-display); font-size: 2rem; font-weight: 600; color: var(--gold-light); margin-bottom: 0.3rem; }
.pkg-price span { font-size: 0.9rem; font-weight: 400; color: rgba(250,247,240,0.4); font-family: var(--font-label); }
.pkg-sub { font-family: var(--font-label); font-size: 0.72rem; letter-spacing: 0.12em; color: rgba(250,247,240,0.35); text-transform: uppercase; margin-bottom: 2rem; }
.pkg-features { list-style: none; margin-bottom: 2rem; text-align: left; }
.pkg-features li { font-family: var(--font-body); font-size: 0.88rem; color: rgba(250,247,240,0.6); padding: 0.5rem 0; border-bottom: 1px solid rgba(250,247,240,0.06); display: flex; align-items: center; gap: 0.6rem; }
.pkg-features li::before { content: '—'; color: var(--gold); font-size: 0.7rem; }
.btn-pkg {
  width: 100%; padding: 0.85rem;
  font-family: var(--font-label); font-size: 0.75rem; letter-spacing: 0.18em;
  text-transform: uppercase; cursor: pointer; transition: all 0.3s;
  background: transparent; color: rgba(250,247,240,0.6); border: 1px solid rgba(250,247,240,0.2);
}
.btn-pkg:hover, .pkg-card.featured .btn-pkg { background: var(--gold); border-color: var(--gold); color: var(--ink); }

/* TESTIMONIALS */
#testimonials { background: var(--cream-dark); }
.testi-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2rem; max-width: 1100px; margin: 0 auto; }
.testi-card { background: var(--white); border: 1px solid var(--border); padding: 2.5rem; position: relative; }
.testi-card::before { content: '\201C'; font-family: var(--font-display); font-size: 5rem; color: var(--gold-light); opacity: 0.3; position: absolute; top: 1rem; left: 1.5rem; line-height: 1; }
.testi-text { font-family: var(--font-body); font-size: 0.98rem; font-style: italic; color: var(--ink-mid); line-height: 1.9; margin-bottom: 1.5rem; padding-top: 1.5rem; }
.testi-author { display: flex; align-items: center; gap: 1rem; }
.testi-avatar { width: 42px; height: 42px; background: var(--gold-light); display: flex; align-items: center; justify-content: center; font-family: var(--font-display); font-size: 1rem; color: var(--ink); font-weight: 600; }
.testi-name { font-family: var(--font-display); font-size: 0.95rem; font-weight: 500; color: var(--ink); }
.testi-event { font-family: var(--font-label); font-size: 0.7rem; letter-spacing: 0.1em; color: var(--gold); text-transform: uppercase; }

/* CTA BANNER */
#cta-banner {
  background: linear-gradient(135deg, #1a1710 0%, #2d2618 100%);
  padding: 6rem 5rem; text-align: center; position: relative; overflow: hidden;
}
#cta-banner::before { content: ''; position: absolute; inset: 0; background: radial-gradient(ellipse 70% 60% at 50% 50%, rgba(201,168,76,0.1) 0%, transparent 70%); }
.cta-title { font-family: var(--font-display); font-size: clamp(2rem, 4vw, 3.5rem); font-weight: 500; color: var(--cream); margin-bottom: 1rem; position: relative; }
.cta-title em { font-style: italic; color: var(--gold-light); }
.cta-sub { font-family: var(--font-body); font-size: 1.1rem; color: rgba(250,247,240,0.55); max-width: 500px; margin: 0 auto 3rem; line-height: 2; position: relative; }
.btn-cta { display: inline-block; padding: 1.1rem 3.5rem; background: var(--gold); color: var(--ink); font-family: var(--font-label); font-size: 0.85rem; letter-spacing: 0.22em; text-transform: uppercase; text-decoration: none; border: 1px solid var(--gold); transition: all 0.3s; position: relative; font-weight: 500; cursor: pointer; border: none; }
.btn-cta:hover { background: var(--gold-light); }

/* CONTACT */
#contact { background: var(--cream); }
.contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; max-width: 1100px; margin: 0 auto; align-items: start; }
.contact-info h3 { font-family: var(--font-display); font-size: 1.5rem; font-weight: 500; margin-bottom: 1rem; }
.contact-info p { font-family: var(--font-body); font-size: 1rem; font-weight: 300; color: var(--ink-soft); line-height: 2; margin-bottom: 2rem; }
.contact-detail { display: flex; align-items: center; gap: 1rem; margin-bottom: 1.2rem; }
.contact-icon { width: 40px; height: 40px; background: var(--gold); display: flex; align-items: center; justify-content: center; font-size: 1rem; flex-shrink: 0; }
.contact-text .label { font-family: var(--font-label); font-size: 0.68rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--ink-faint); }
.contact-text .value { font-family: var(--font-body); font-size: 0.95rem; color: var(--ink-mid); }

.contact-form-box { background: var(--white); border: 1px solid var(--border); padding: 2.5rem; }
.contact-form-box h3 { font-family: var(--font-display); font-size: 1.3rem; font-weight: 500; margin-bottom: 1.5rem; padding-bottom: 1rem; border-bottom: 1px solid var(--border); }
.contact-form .form-group { margin-bottom: 1.2rem; }
.contact-form textarea.form-input { height: 110px; resize: vertical; }
.btn-contact { padding: 0.9rem 2.5rem; background: var(--ink); color: var(--cream); font-family: var(--font-label); font-size: 0.78rem; letter-spacing: 0.2em; text-transform: uppercase; border: none; cursor: pointer; transition: all 0.3s; }
.btn-contact:hover { background: var(--gold); color: var(--ink); }

/* FOOTER */
footer { background: var(--ink); padding: 4rem 5rem 2rem; }
.footer-top { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 3rem; margin-bottom: 3rem; padding-bottom: 3rem; border-bottom: 1px solid rgba(201,168,76,0.12); }
.footer-brand { font-family: var(--font-display); font-size: 1.3rem; font-weight: 600; color: var(--cream); margin-bottom: 1rem; }
.footer-brand em { font-style: italic; color: var(--gold-light); }
.footer-about { font-family: var(--font-body); font-size: 0.88rem; color: rgba(250,247,240,0.4); line-height: 1.9; font-weight: 300; }
.footer-col h4 { font-family: var(--font-label); font-size: 0.7rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--gold-light); margin-bottom: 1.2rem; }
.footer-col ul { list-style: none; }
.footer-col ul li { margin-bottom: 0.7rem; }
.footer-col ul li a { font-family: var(--font-body); font-size: 0.85rem; color: rgba(250,247,240,0.4); text-decoration: none; transition: color 0.2s; }
.footer-col ul li a:hover { color: var(--gold-light); }
.footer-bottom { display: flex; justify-content: space-between; align-items: center; }
.footer-copy { font-family: var(--font-label); font-size: 0.75rem; letter-spacing: 0.1em; color: rgba(250,247,240,0.2); }
.footer-copy span { color: var(--gold); }

/* MODAL */
.modal-overlay {
  position: fixed; inset: 0; z-index: 300;
  background: rgba(26,23,16,0.85); backdrop-filter: blur(4px);
  display: none; align-items: center; justify-content: center;
  padding: 2rem;
}
.modal-overlay.open { display: flex; }
.modal-box {
  background: var(--cream); max-width: 520px; width: 100%;
  border: 1px solid var(--border);
  box-shadow: 0 40px 80px var(--shadow-deep);
  animation: boxIn 0.4s cubic-bezier(0.16,1,0.3,1);
}
.modal-header { background: var(--ink); padding: 1.8rem 2.5rem; display: flex; justify-content: space-between; align-items: center; position: relative; }
.modal-header::after { content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 2px; background: linear-gradient(90deg, transparent, var(--gold), transparent); }
.modal-title { font-family: var(--font-display); font-size: 1.3rem; font-weight: 500; color: var(--cream); }
.modal-close { background: none; border: none; color: rgba(250,247,240,0.5); font-size: 1.5rem; cursor: pointer; transition: color 0.2s; line-height: 1; }
.modal-close:hover { color: var(--gold-light); }
.modal-body { padding: 2.5rem; }
.modal-body p { font-family: var(--font-body); font-size: 1rem; color: var(--ink-soft); line-height: 2; margin-bottom: 1.5rem; font-weight: 300; }
.modal-body .form-group { margin-bottom: 1.2rem; }
.btn-modal-submit { width: 100%; padding: 1rem; background: var(--gold); color: var(--ink); font-family: var(--font-label); font-size: 0.8rem; letter-spacing: 0.2em; text-transform: uppercase; border: none; cursor: pointer; transition: all 0.3s; margin-top: 0.5rem; }
.btn-modal-submit:hover { background: var(--gold-dark); color: var(--cream); }

/* ANIMATIONS */
@keyframes fadeUp { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: translateY(0); } }
.reveal { opacity: 0; transform: translateY(32px); transition: opacity 0.9s cubic-bezier(0.16,1,0.3,1), transform 0.9s cubic-bezier(0.16,1,0.3,1); }
.reveal.visible { opacity: 1; transform: translateY(0); }
.reveal-d1 { transition-delay: 0.1s; }
.reveal-d2 { transition-delay: 0.2s; }
.reveal-d3 { transition-delay: 0.3s; }

/* RESPONSIVE */
@media (max-width: 1024px) {
  #navbar { padding: 1.2rem 2.5rem; }
  #navbar.scrolled { padding: 0.9rem 2.5rem; }
  section { padding: 5rem 2.5rem; }
  .stats-bar { padding: 2rem 2.5rem; }
  .event-layout { grid-template-columns: 1fr; gap: 3rem; }
  .event-layout.reverse { direction: ltr; }
  .packages-grid, .testi-grid { grid-template-columns: 1fr; }
  .contact-grid { grid-template-columns: 1fr; gap: 3rem; }
  .footer-top { grid-template-columns: 1fr 1fr; }
  #cta-banner { padding: 5rem 2.5rem; }
}
@media (max-width: 768px) {
  .nav-links { display: none; position: fixed; inset: 0; background: var(--cream); flex-direction: column; justify-content: center; align-items: center; gap: 2.5rem; z-index: 199; }
  .nav-links.open { display: flex; }
  .nav-links a { font-size: 1.1rem; color: var(--ink-soft) !important; }
  .hamburger { display: flex; }
  .stats-bar { grid-template-columns: repeat(2, 1fr); }
  .hero-cta { flex-direction: column; align-items: center; }
  footer { padding: 3rem 2.5rem 2rem; }
  .footer-top { grid-template-columns: 1fr; }
  .footer-bottom { flex-direction: column; gap: 0.75rem; text-align: center; }
  .auth-body { padding: 2rem 1.8rem 2.5rem; }
  .form-row { grid-template-columns: 1fr; }
}
</style>
</head>
<body>

<!-- ══════════════ AUTH OVERLAY ══════════════ -->
<div id="auth-overlay">
  <div class="auth-pattern"></div>
  <div class="auth-box">
    <div class="auth-header">
      <div class="auth-brand"><em>Élégance</em> Events</div>
      <div class="auth-tagline">Where Every Occasion Becomes a Memory</div>
    </div>
    <div class="auth-tabs">
      <button class="auth-tab active" onclick="switchTab('login')">Sign In</button>
      <button class="auth-tab" onclick="switchTab('register')">Register</button>
    </div>
    <div class="auth-body">

      <!-- LOGIN FORM -->
      <div class="auth-form active" id="form-login">
        <h2 class="auth-welcome">Welcome <em>Back</em></h2>
        <p class="auth-sub">Sign in to manage your events and bookings.</p>
        <div id="login-msg" class="auth-msg"></div>
        <div class="form-group">
          <label class="form-label">Email Address</label>
          <input type="email" class="form-input" id="login-email" placeholder="your@email.com">
        </div>
        <div class="form-group">
          <label class="form-label">Password</label>
          <input type="password" class="form-input" id="login-pass" placeholder="Your password">
        </div>
        <button class="btn-auth" onclick="handleLogin()"><span>Sign In to Your Account</span></button>
        <div class="auth-switch">No account yet? <a onclick="switchTab('register')">Create one here</a></div>
      </div>

      <!-- REGISTER FORM -->
      <div class="auth-form" id="form-register">
        <h2 class="auth-welcome">Create <em>Account</em></h2>
        <p class="auth-sub">Join us and start planning unforgettable events.</p>
        <div id="reg-msg" class="auth-msg"></div>
        <div class="form-row">
          <div class="form-group">
            <label class="form-label">First Name</label>
            <input type="text" class="form-input" id="reg-fname" placeholder="First name">
          </div>
          <div class="form-group">
            <label class="form-label">Last Name</label>
            <input type="text" class="form-input" id="reg-lname" placeholder="Last name">
          </div>
        </div>
        <div class="form-group">
          <label class="form-label">Email Address</label>
          <input type="email" class="form-input" id="reg-email" placeholder="your@email.com">
        </div>
        <div class="form-group">
          <label class="form-label">Phone Number</label>
          <input type="tel" class="form-input" id="reg-phone" placeholder="+91 00000 00000">
        </div>
        <div class="form-group">
          <label class="form-label">Password</label>
          <input type="password" class="form-input" id="reg-pass" placeholder="Create a password">
        </div>
        <button class="btn-auth" onclick="handleRegister()"><span>Create My Account</span></button>
        <div class="auth-switch">Already have an account? <a onclick="switchTab('login')">Sign in here</a></div>
      </div>

    </div>
  </div>
</div>

<!-- ══════════════ MAIN SITE ══════════════ -->
<div id="main-site">

  <!-- NAVBAR -->
  <nav id="navbar">
    <a href="#hero" class="nav-brand"><em>Élégance</em> Events</a>
    <ul class="nav-links" id="navLinks">
      <li><a href="#birthday">Birthday</a></li>
      <li><a href="#marriage">Marriage</a></li>
      <li><a href="#official">Official</a></li>
      <li><a href="#packages">Packages</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <div class="nav-user">
      <span class="nav-username" id="nav-username"></span>
      <button class="btn-logout" onclick="handleLogout()">Sign Out</button>
      <button class="hamburger" onclick="toggleMenu()">
        <span></span><span></span><span></span>
      </button>
    </div>
  </nav>

  <!-- HERO -->
  <section id="hero">
    <div class="hero-bg-pattern"></div>
    <div class="hero-ornament-top"></div>
    <p class="hero-eyebrow">Premium Event Management Services</p>
    <div class="hero-divider">
      <div class="h-line"></div><div class="h-diamond"></div><div class="h-line"></div>
    </div>
    <h1 class="hero-title">Crafting <em>Timeless</em><br>Celebrations</h1>
    <p class="hero-subtitle">From intimate gatherings to grand ceremonies, we orchestrate every detail with precision, elegance, and heartfelt dedication.</p>
    <div class="hero-cta">
      <a href="#birthday" class="btn-hero-primary">Explore Events</a>
      <a href="#contact" class="btn-hero-secondary">Book a Consultation</a>
    </div>
    <div class="hero-scroll">
      <div class="scroll-line"></div>
      <span>Scroll</span>
    </div>
  </section>

  <!-- STATS BAR -->
  <div class="stats-bar">
    <div class="stat-item">
      <div class="stat-num">1,200+</div>
      <div class="stat-label">Events Organised</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">98%</div>
      <div class="stat-label">Client Satisfaction</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">15+</div>
      <div class="stat-label">Years of Excellence</div>
    </div>
    <div class="stat-item">
      <div class="stat-num">50+</div>
      <div class="stat-label">Expert Team Members</div>
    </div>
  </div>

  <!-- ───── SECTION 1: BIRTHDAY ───── -->
  <section id="birthday">
    <div class="section-hd reveal">
      <span class="s-eyebrow">Section One</span>
      <h2 class="s-title">Birthday <em>Parties</em></h2>
      <div class="s-rule"><div class="s-rule-line"></div><div class="s-rule-gem"></div><div class="s-rule-line"></div></div>
      <p class="s-desc">Transform birthdays into grand celebrations, from intimate family dinners to extravagant milestone parties.</p>
    </div>
    <div class="event-layout">
      <div class="event-visual reveal">
        <div class="event-image-frame">
          <div class="event-img birthday-img">🎂</div>
        </div>
        <div class="event-badge">
          <div class="event-badge-text">Starting ₹25,000</div>
          <div class="event-badge-sub">All-Inclusive Package</div>
        </div>
      </div>
      <div class="event-content reveal reveal-d2">
        <div class="event-number bday-num">01</div>
        <div class="event-category bday-cat">Birthday Celebrations</div>
        <h3 class="event-title">Joyful Moments,<br><em>Cherished Forever</em></h3>
        <p class="event-desc">Every birthday is a story waiting to be told. Our dedicated team crafts personalised celebrations that reflect the unique personality of every individual — from whimsical children's parties to refined milestone anniversaries.</p>
        <ul class="service-list">
          <li class="bday-li">Theme Design & Custom Décor Arrangements</li>
          <li class="bday-li">Live Entertainment & Music Coordination</li>
          <li class="bday-li">Gourmet Catering & Custom Birthday Cakes</li>
          <li class="bday-li">Photography & Videography Services</li>
          <li class="bday-li">Venue Selection & Guest Management</li>
        </ul>
        <button class="btn-event btn-bday" onclick="openModal('Birthday Party')">Enquire Now</button>
      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ───── SECTION 2: MARRIAGE ───── -->
  <section id="marriage" style="background: var(--cream-dark);">
    <div class="section-hd reveal">
      <span class="s-eyebrow">Section Two</span>
      <h2 class="s-title">Marriage <em>Celebrations</em></h2>
      <div class="s-rule"><div class="s-rule-line"></div><div class="s-rule-gem" style="background: var(--rose-light)"></div><div class="s-rule-line"></div></div>
      <p class="s-desc">Weaving together tradition, romance, and elegance for the most important day of your life.</p>
    </div>
    <div class="event-layout reverse">
      <div class="event-visual reveal">
        <div class="event-image-frame">
          <div class="event-img marriage-img">💍</div>
        </div>
        <div class="event-badge">
          <div class="event-badge-text">Starting ₹1,50,000</div>
          <div class="event-badge-sub">Complete Wedding Package</div>
        </div>
      </div>
      <div class="event-content reveal reveal-d2">
        <div class="event-number mar-num">02</div>
        <div class="event-category mar-cat">Wedding & Marriage</div>
        <h3 class="event-title">Your Love Story,<br><em>Beautifully Told</em></h3>
        <p class="event-desc">A wedding is the most sacred of occasions. We handle every element — from the ceremonial rituals to the grand reception — with unwavering attention to detail, ensuring your day is as perfect as your love.</p>
        <ul class="service-list">
          <li class="mar-li">Full Wedding Planning & Coordination</li>
          <li class="mar-li">Floral Design & Mandap Decoration</li>
          <li class="mar-li">Bridal Entry & Ceremonial Arrangements</li>
          <li class="mar-li">Multi-Cuisine Banquet & Fine Dining</li>
          <li class="mar-li">Honeymoon & Post-Wedding Arrangements</li>
        </ul>
        <button class="btn-event btn-mar" onclick="openModal('Marriage Celebration')">Enquire Now</button>
      </div>
    </div>
  </section>

  <div class="section-divider"></div>

  <!-- ───── SECTION 3: OFFICIAL EVENTS ───── -->
  <section id="official">
    <div class="section-hd reveal">
      <span class="s-eyebrow">Section Three</span>
      <h2 class="s-title">Official <em>Events</em></h2>
      <div class="s-rule"><div class="s-rule-line"></div><div class="s-rule-gem" style="background: var(--navy-light)"></div><div class="s-rule-line"></div></div>
      <p class="s-desc">Professional corporate and institutional event management that commands respect and inspires confidence.</p>
    </div>
    <div class="event-layout">
      <div class="event-visual reveal">
        <div class="event-image-frame">
          <div class="event-img official-img">🏛️</div>
        </div>
        <div class="event-badge">
          <div class="event-badge-text">Starting ₹75,000</div>
          <div class="event-badge-sub">Corporate Package</div>
        </div>
      </div>
      <div class="event-content reveal reveal-d2">
        <div class="event-number off-num">03</div>
        <div class="event-category off-cat">Corporate & Official</div>
        <h3 class="event-title">Professional Events,<br><em>Perfectly Executed</em></h3>
        <p class="event-desc">From board-room conferences to large-scale product launches and award ceremonies, we bring the same level of sophistication and meticulous planning to every official engagement, ensuring your brand is represented at its finest.</p>
        <ul class="service-list">
          <li class="off-li">Corporate Conferences & Annual General Meetings</li>
          <li class="off-li">Product Launches & Brand Activation Events</li>
          <li class="off-li">Award Ceremonies & Gala Dinners</li>
          <li class="off-li">Team Building & Corporate Retreats</li>
          <li class="off-li">AV Technology & Stage Production Management</li>
        </ul>
        <button class="btn-event btn-off" onclick="openModal('Official Event')">Enquire Now</button>
      </div>
    </div>
  </section>

  <!-- PACKAGES -->
  <section id="packages">
    <div class="section-hd reveal">
      <span class="s-eyebrow">Our Offerings</span>
      <h2 class="s-title" style="color: var(--cream);">Service <em>Packages</em></h2>
      <div class="s-rule"><div class="s-rule-line" style="background: rgba(250,247,240,0.15)"></div><div class="s-rule-gem"></div><div class="s-rule-line" style="background: rgba(250,247,240,0.15)"></div></div>
    </div>
    <div class="packages-grid">
      <div class="pkg-card reveal">
        <span class="pkg-icon">🌿</span>
        <div class="pkg-name">Essentials</div>
        <div class="pkg-price">₹25,000 <span>/ event</span></div>
        <div class="pkg-sub">For intimate gatherings</div>
        <ul class="pkg-features">
          <li>Event Consultation (2 hrs)</li>
          <li>Basic Décor & Floral Setup</li>
          <li>Venue Assistance</li>
          <li>On-day Coordinator</li>
          <li>Up to 50 Guests</li>
        </ul>
        <button class="btn-pkg" onclick="openModal('Essentials Package')">Select Package</button>
      </div>
      <div class="pkg-card featured reveal reveal-d1">
        <div class="pkg-featured-badge">Most Popular</div>
        <span class="pkg-icon">✨</span>
        <div class="pkg-name">Prestige</div>
        <div class="pkg-price">₹85,000 <span>/ event</span></div>
        <div class="pkg-sub">For memorable occasions</div>
        <ul class="pkg-features">
          <li>Full Event Planning</li>
          <li>Premium Décor & Lighting</li>
          <li>Catering Coordination</li>
          <li>Photography & Video</li>
          <li>Entertainment Booking</li>
          <li>Up to 200 Guests</li>
        </ul>
        <button class="btn-pkg" onclick="openModal('Prestige Package')">Select Package</button>
      </div>
      <div class="pkg-card reveal reveal-d2">
        <span class="pkg-icon">👑</span>
        <div class="pkg-name">Grand Luxe</div>
        <div class="pkg-price">₹2,50,000 <span>/ event</span></div>
        <div class="pkg-sub">For extraordinary events</div>
        <ul class="pkg-features">
          <li>Dedicated Event Director</li>
          <li>Bespoke Luxury Design</li>
          <li>Multi-venue Management</li>
          <li>Celebrity Entertainment</li>
          <li>Premium Catering</li>
          <li>Unlimited Guests</li>
        </ul>
        <button class="btn-pkg" onclick="openModal('Grand Luxe Package')">Select Package</button>
      </div>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section id="testimonials">
    <div class="section-hd reveal">
      <span class="s-eyebrow">Client Stories</span>
      <h2 class="s-title">Words of <em>Praise</em></h2>
      <div class="s-rule"><div class="s-rule-line"></div><div class="s-rule-gem"></div><div class="s-rule-line"></div></div>
    </div>
    <div class="testi-grid">
      <div class="testi-card reveal">
        <p class="testi-text">The team transformed our daughter's birthday into a fairy-tale. Every detail was attended to with such care and warmth — we could not have imagined a more beautiful celebration.</p>
        <div class="testi-author">
          <div class="testi-avatar">P</div>
          <div><div class="testi-name">Priya Sharma</div><div class="testi-event">Birthday Party · Mumbai</div></div>
        </div>
      </div>
      <div class="testi-card reveal reveal-d1">
        <p class="testi-text">Our wedding was nothing short of perfection. Élégance Events understood our vision and brought it to life beyond our expectations. Truly the finest event planners in the region.</p>
        <div class="testi-author">
          <div class="testi-avatar">R</div>
          <div><div class="testi-name">Rahul & Anjali Verma</div><div class="testi-event">Wedding · Hyderabad</div></div>
        </div>
      </div>
      <div class="testi-card reveal reveal-d2">
        <p class="testi-text">Our annual corporate gala was managed with exceptional professionalism. The logistics, décor, and guest management were flawless. We shall certainly retain their services again.</p>
        <div class="testi-author">
          <div class="testi-avatar">K</div>
          <div><div class="testi-name">Kiran Mehta</div><div class="testi-event">Corporate Gala · Bangalore</div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA BANNER -->
  <div id="cta-banner">
    <h2 class="cta-title">Ready to Plan Your<br><em>Perfect Event?</em></h2>
    <p class="cta-sub">Let us help you create memories that last a lifetime. Speak with our expert consultants today.</p>
    <button class="btn-cta" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Book a Free Consultation</button>
  </div>

  <!-- CONTACT -->
  <section id="contact">
    <div class="section-hd reveal">
      <span class="s-eyebrow">Reach Us</span>
      <h2 class="s-title">Get In <em>Touch</em></h2>
      <div class="s-rule"><div class="s-rule-line"></div><div class="s-rule-gem"></div><div class="s-rule-line"></div></div>
    </div>
    <div class="contact-grid">
      <div class="reveal">
        <h3 class="s-title" style="font-size:1.6rem; margin-bottom:1rem;">Let Us Craft <em>Your Vision</em></h3>
        <p style="font-family:var(--font-body); font-size:1rem; color:var(--ink-soft); line-height:2; font-weight:300; margin-bottom:2rem;">We would be delighted to discuss your upcoming event in detail. Our consultants are available to guide you through every step of the planning process.</p>
        <div class="contact-detail">
          <div class="contact-icon">📍</div>
          <div class="contact-text"><div class="label">Address</div><div class="value">3-77, cheekalabailu,Banglore Road, Madanapalle</div></div>
        </div>
        <div class="contact-detail">
          <div class="contact-icon">📞</div>
          <div class="contact-text"><div class="label">Telephone</div><div class="value">+91 8247640319</div></div>
        </div>
        <div class="contact-detail">
          <div class="contact-icon">✉️</div>
          <div class="contact-text"><div class="label">Email</div><div class="value">hello@eleganceevents.in</div></div>
        </div>
      </div>
      <div class="reveal reveal-d2">
        <div class="contact-form-box">
          <h3>Send an Enquiry</h3>
          <div class="form-group">
            <label class="form-label">Your Name</label>
            <input type="text" class="form-input" placeholder="Full name">
          </div>
          <div class="form-group">
            <label class="form-label">Email</label>
            <input type="email" class="form-input" placeholder="your@email.com">
          </div>
          <div class="form-group">
            <label class="form-label">Event Type</label>
            <select class="form-input" style="font-family:var(--font-body); cursor:pointer;">
              <option value="">Select event type</option>
              <option>Birthday Party</option>
              <option>Marriage Celebration</option>
              <option>Official / Corporate Event</option>
              <option>Other</option>
            </select>
          </div>
          <div class="form-group">
            <label class="form-label">Message</label>
            <textarea class="form-input" placeholder="Tell us about your event..."></textarea>
          </div>
          <button class="btn-contact" onclick="alert('Thank you for your enquiry! We will respond within 24 hours.')">Submit Enquiry</button>
        </div>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-top">
      <div>
        <div class="footer-brand"><em>Élégance</em> Events</div>
        <p class="footer-about">Where every celebration becomes a masterpiece. Serving discerning clients across India with over 15 years of excellence in event management.</p>
      </div>
      <div class="footer-col">
        <h4>Our Services</h4>
        <ul>
          <li><a href="#birthday">Birthday Parties</a></li>
          <li><a href="#marriage">Marriage Celebrations</a></li>
          <li><a href="#official">Official Events</a></li>
          <li><a href="#packages">Packages</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Company</h4>
        <ul>
          <li><a href="#">About Us</a></li>
          <li><a href="#">Our Team</a></li>
          <li><a href="#">Gallery</a></li>
          <li><a href="#testimonials">Testimonials</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Contact</h4>
        <ul>
          <li><a href="#">Madanapalle</a></li>
          <li><a href="#">+91 8247640319</a></li>
          <li><a href="#">hello@eleganceevents.in</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <div class="footer-copy">&copy; 2025 <span>Élégance Events</span>. All Rights Reserved.</div>
      <div class="footer-copy">Crafted with Dedication &amp; Care.</div>
    </div>
  </footer>

</div><!-- end main-site -->

<!-- BOOKING MODAL -->
<div class="modal-overlay" id="modal">
  <div class="modal-box">
    <div class="modal-header">
      <div class="modal-title" id="modal-title">Book an Event</div>
      <button class="modal-close" onclick="closeModal()">✕</button>
    </div>
    <div class="modal-body">
      <p>Please fill in your details and our event consultant will contact you within 24 hours to discuss your requirements in detail.</p>
      <div class="form-group">
        <label class="form-label">Full Name</label>
        <input type="text" class="form-input" placeholder="Your full name">
      </div>
      <div class="form-group">
        <label class="form-label">Phone Number</label>
        <input type="tel" class="form-input" placeholder="+91 00000 00000">
      </div>
      <div class="form-group">
        <label class="form-label">Preferred Event Date</label>
        <input type="date" class="form-input">
      </div>
      <div class="form-group">
        <label class="form-label">Expected Guest Count</label>
        <input type="number" class="form-input" placeholder="e.g. 100">
      </div>
      <button class="btn-modal-submit" onclick="submitBooking()">Submit Booking Request</button>
    </div>
  </div>
</div>

<script>
// ── USER STORE (localStorage simulation)
const getUsers = () => JSON.parse(localStorage.getItem('ee_users') || '[]');
const saveUsers = (u) => localStorage.setItem('ee_users', JSON.stringify(u));
const setLoggedIn = (name) => localStorage.setItem('ee_loggedin', name);
const getLoggedIn = () => localStorage.getItem('ee_loggedin');
const clearLoggedIn = () => localStorage.removeItem('ee_loggedin');

// ── ON LOAD: check if already logged in
window.addEventListener('DOMContentLoaded', () => {
  const user = getLoggedIn();
  if (user) enterSite(user);
});

// ── AUTH TABS
function switchTab(tab) {
  document.querySelectorAll('.auth-tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.auth-form').forEach(f => f.classList.remove('active'));
  document.querySelector(`[onclick="switchTab('${tab}')"]`).classList.add('active');
  document.getElementById(`form-${tab}`).classList.add('active');
  clearMsg();
}
function clearMsg() {
  ['login-msg','reg-msg'].forEach(id => { const el = document.getElementById(id); el.className = 'auth-msg'; el.textContent = ''; });
}
function showMsg(id, text, type) {
  const el = document.getElementById(id);
  el.textContent = text; el.className = `auth-msg ${type}`;
}

// ── REGISTER
function handleRegister() {
  const fname = document.getElementById('reg-fname').value.trim();
  const lname = document.getElementById('reg-lname').value.trim();
  const email = document.getElementById('reg-email').value.trim();
  const phone = document.getElementById('reg-phone').value.trim();
  const pass  = document.getElementById('reg-pass').value;
  if (!fname || !lname || !email || !pass) return showMsg('reg-msg', 'Please fill in all required fields.', 'error');
  if (!/\S+@\S+\.\S+/.test(email)) return showMsg('reg-msg', 'Please enter a valid email address.', 'error');
  if (pass.length < 6) return showMsg('reg-msg', 'Password must be at least 6 characters.', 'error');
  const users = getUsers();
  if (users.find(u => u.email === email)) return showMsg('reg-msg', 'An account with this email already exists.', 'error');
  users.push({ name: fname + ' ' + lname, email, phone, pass });
  saveUsers(users);
  showMsg('reg-msg', 'Account created successfully! Signing you in…', 'success');
  setTimeout(() => { setLoggedIn(fname + ' ' + lname); enterSite(fname + ' ' + lname); }, 1200);
}

// ── LOGIN
function handleLogin() {
  const email = document.getElementById('login-email').value.trim();
  const pass  = document.getElementById('login-pass').value;
  if (!email || !pass) return showMsg('login-msg', 'Please enter your email and password.', 'error');
  const users = getUsers();
  const user = users.find(u => u.email === email && u.pass === pass);
  if (!user) return showMsg('login-msg', 'Incorrect email or password. Please try again.', 'error');
  setLoggedIn(user.name);
  showMsg('login-msg', `Welcome back, ${user.name.split(' ')[0]}!`, 'success');
  setTimeout(() => enterSite(user.name), 900);
}

// ── ENTER SITE
function enterSite(name) {
  document.getElementById('auth-overlay').style.display = 'none';
  const site = document.getElementById('main-site');
  site.classList.add('visible');
  document.getElementById('nav-username').textContent = name.split(' ')[0];
  initSite();
}

// ── LOGOUT
function handleLogout() {
  clearLoggedIn();
  location.reload();
}

// ── INIT SITE
function initSite() {
  // Navbar scroll
  window.addEventListener('scroll', () => {
    document.getElementById('navbar').classList.toggle('scrolled', window.scrollY > 60);
  });
  // Scroll reveal
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); obs.unobserve(e.target); } });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal').forEach(el => obs.observe(el));
}

// ── MOBILE MENU
function toggleMenu() {
  document.getElementById('navLinks').classList.toggle('open');
}
document.addEventListener('click', e => {
  if (!e.target.closest('nav')) document.getElementById('navLinks')?.classList.remove('open');
});

// ── MODAL
function openModal(type) {
  document.getElementById('modal-title').textContent = `Book — ${type}`;
  document.getElementById('modal').classList.add('open');
}
function closeModal() {
  document.getElementById('modal').classList.remove('open');
}
function submitBooking() {
  closeModal();
  setTimeout(() => alert('✦  Your booking request has been received!\n\nOur consultant will contact you within 24 hours to discuss the details.'), 200);
}
document.getElementById('modal').addEventListener('click', e => {
  if (e.target === document.getElementById('modal')) closeModal();
});

// ── Enter key on auth forms
document.addEventListener('keydown', e => {
  if (e.key === 'Enter') {
    if (document.getElementById('form-login').classList.contains('active')) handleLogin();
    else handleRegister();
  }
});
</script>
</body>
</html>
