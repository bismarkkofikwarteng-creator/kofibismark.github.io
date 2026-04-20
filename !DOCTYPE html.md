<!DOCTYPE html>  
  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>Kofi Bismark — Ghanaian Author</title>  
  <meta name="description" content="Kofi Bismark is a Ghanaian author of urban fantasy, historical fiction, and self-help. Author of Accra Between, The Last Harmattan, and Wind Them Up.">  
  <meta property="og:title" content="Kofi Bismark — Ghanaian Author">  
  <meta property="og:description" content="Ghanaian stories for the world.">  
  <meta property="og:type" content="website">  
  <link rel="preconnect" href="https://fonts.googleapis.com">  
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;0,900;1,400;1,700&family=Lato:wght@300;400;700&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400;1,600&display=swap" rel="stylesheet">  
  
<style>  
/* ─── Reset & Root ─── */  
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }  
  
:root {  
  --gold:    #C9A84C;  
  --gold-lt: #E8C97A;  
  --gold-dk: #8B6B2A;  
  --ink:     #0D0B07;  
  --ink2:    #1A1610;  
  --ink3:    #241E15;  
  --cream:   #F5ECD7;  
  --cream2:  #EDE0C4;  
  --rust:    #8B3A1A;  
  --rust-lt: #C87050;  
  --mist:    #B8C4CC;  
  --page:    #FAF6EE;  
  --dust:    #B5956A;  
}  
  
html { scroll-behavior: smooth; }  
  
body {  
  background: var(--ink);  
  color: var(--cream);  
  font-family: 'Lato', sans-serif;  
  font-weight: 300;  
  overflow-x: hidden;  
}  
  
/* ─── Grain overlay ─── */  
body::before {  
  content: '';  
  position: fixed;  
  inset: 0;  
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='300'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='300' height='300' filter='url(%23n)' opacity='1'/%3E%3C/svg%3E");  
  opacity: 0.035;  
  pointer-events: none;  
  z-index: 1000;  
}  
  
/* ─── Utility ─── */  
.container { max-width: 1100px; margin: 0 auto; padding: 0 28px; }  
a { text-decoration: none; color: inherit; }  
  
/* ─── NAV ─── */  
nav {  
  position: fixed;  
  top: 0; left: 0; right: 0;  
  z-index: 900;  
  padding: 20px 0;  
  transition: background 0.4s, padding 0.4s, border-color 0.4s;  
  border-bottom: 1px solid transparent;  
}  
nav.scrolled {  
  background: rgba(13, 11, 7, 0.96);  
  backdrop-filter: blur(12px);  
  padding: 14px 0;  
  border-bottom-color: rgba(201, 168, 76, 0.15);  
}  
.nav-inner {  
  max-width: 1100px;  
  margin: 0 auto;  
  padding: 0 28px;  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
}  
.nav-logo {  
  font-family: 'Playfair Display', serif;  
  font-size: 22px;  
  font-weight: 700;  
  color: var(--gold);  
  letter-spacing: 2px;  
  display: flex;  
  align-items: center;  
  gap: 10px;  
}  
.nav-logo-ring {  
  width: 36px; height: 36px;  
  border-radius: 50%;  
  background: linear-gradient(135deg, var(--gold), var(--rust));  
  display: flex; align-items: center; justify-content: center;  
  font-size: 14px; font-weight: 900;  
  color: var(--ink);  
}  
.nav-links {  
  display: flex;  
  gap: 32px;  
  list-style: none;  
}  
.nav-links a {  
  font-size: 11px;  
  letter-spacing: 2.5px;  
  text-transform: uppercase;  
  color: var(--cream2);  
  opacity: 0.7;  
  transition: opacity 0.2s, color 0.2s;  
}  
.nav-links a:hover { opacity: 1; color: var(--gold); }  
  
.nav-cta {  
  font-size: 11px;  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  font-weight: 700;  
  color: var(--ink);  
  background: var(--gold);  
  padding: 9px 18px;  
  border-radius: 4px;  
  transition: background 0.2s, transform 0.2s;  
}  
.nav-cta:hover { background: var(--gold-lt); transform: translateY(-1px); }  
  
/* Hamburger for mobile */  
.nav-hamburger {  
  display: none;  
  flex-direction: column;  
  gap: 5px;  
  cursor: pointer;  
  padding: 4px;  
}  
.nav-hamburger span {  
  display: block;  
  width: 22px; height: 2px;  
  background: var(--cream);  
  transition: 0.3s;  
}  
  
/* ─── HERO ─── */  
.hero {  
  min-height: 100vh;  
  display: flex;  
  flex-direction: column;  
  justify-content: center;  
  align-items: center;  
  text-align: center;  
  position: relative;  
  padding: 120px 28px 80px;  
  overflow: hidden;  
}  
  
/* Background radial glow */  
.hero::after {  
  content: '';  
  position: absolute;  
  top: 50%; left: 50%;  
  transform: translate(-50%, -50%);  
  width: 700px; height: 700px;  
  background: radial-gradient(ellipse, rgba(201,168,76,0.07) 0%, transparent 70%);  
  pointer-events: none;  
}  
  
/* Decorative large KB behind */  
.hero-monogram {  
  position: absolute;  
  top: 50%; left: 50%;  
  transform: translate(-50%, -52%);  
  font-family: 'Playfair Display', serif;  
  font-size: clamp(240px, 35vw, 440px);  
  font-weight: 900;  
  color: var(--gold);  
  opacity: 0.04;  
  line-height: 1;  
  pointer-events: none;  
  user-select: none;  
  letter-spacing: -10px;  
}  
  
.hero-eyebrow {  
  font-size: 11px;  
  letter-spacing: 4px;  
  text-transform: uppercase;  
  color: var(--gold);  
  margin-bottom: 20px;  
  opacity: 0;  
  animation: fadeUp 0.7s 0.3s ease forwards;  
}  
  
.hero-name {  
  font-family: 'Playfair Display', serif;  
  font-size: clamp(48px, 9vw, 100px);  
  font-weight: 900;  
  color: var(--cream);  
  line-height: 1;  
  letter-spacing: -1px;  
  margin-bottom: 10px;  
  opacity: 0;  
  animation: fadeUp 0.8s 0.5s ease forwards;  
}  
.hero-name span { color: var(--gold); }  
  
.hero-tagline {  
  font-family: 'Cormorant Garamond', serif;  
  font-size: clamp(20px, 3.5vw, 32px);  
  font-style: italic;  
  color: var(--cream2);  
  opacity: 0;  
  animation: fadeUp 0.8s 0.7s ease forwards;  
  margin-bottom: 48px;  
  font-weight: 300;  
}  
  
.hero-btns {  
  display: flex;  
  gap: 16px;  
  flex-wrap: wrap;  
  justify-content: center;  
  opacity: 0;  
  animation: fadeUp 0.8s 0.9s ease forwards;  
}  
  
.btn-gold {  
  font-size: 12px;  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  font-weight: 700;  
  color: var(--ink);  
  background: var(--gold);  
  padding: 14px 28px;  
  border-radius: 4px;  
  transition: background 0.2s, transform 0.2s;  
}  
.btn-gold:hover { background: var(--gold-lt); transform: translateY(-2px); }  
  
.btn-outline {  
  font-size: 12px;  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  font-weight: 700;  
  color: var(--cream);  
  border: 1px solid rgba(245, 236, 215, 0.3);  
  padding: 14px 28px;  
  border-radius: 4px;  
  transition: border-color 0.2s, color 0.2s, transform 0.2s;  
}  
.btn-outline:hover {  
  border-color: var(--gold);  
  color: var(--gold);  
  transform: translateY(-2px);  
}  
  
.hero-scroll {  
  position: absolute;  
  bottom: 36px; left: 50%;  
  transform: translateX(-50%);  
  opacity: 0;  
  animation: fadeUp 0.8s 1.2s ease forwards;  
  display: flex;  
  flex-direction: column;  
  align-items: center;  
  gap: 8px;  
}  
.hero-scroll span {  
  font-size: 9px;  
  letter-spacing: 3px;  
  text-transform: uppercase;  
  color: #555;  
}  
.scroll-line {  
  width: 1px; height: 40px;  
  background: linear-gradient(to bottom, var(--gold), transparent);  
  animation: scrollPulse 2s ease-in-out infinite;  
}  
  
/* ─── SECTION SHARED ─── */  
.section-label {  
  font-size: 10px;  
  letter-spacing: 4px;  
  text-transform: uppercase;  
  color: var(--gold);  
  margin-bottom: 12px;  
  opacity: 0.8;  
}  
.section-title {  
  font-family: 'Playfair Display', serif;  
  font-size: clamp(28px, 4vw, 46px);  
  font-weight: 700;  
  color: var(--cream);  
  line-height: 1.15;  
}  
.section-rule {  
  width: 50px; height: 2px;  
  background: var(--gold);  
  margin: 20px auto 0;  
  opacity: 0.6;  
}  
  
/* ─── BOOKS ─── */  
#books {  
  padding: 100px 0 120px;  
  background: var(--ink2);  
  position: relative;  
}  
#books::before {  
  content: '';  
  position: absolute;  
  top: 0; left: 0; right: 0;  
  height: 1px;  
  background: linear-gradient(90deg, transparent, rgba(201,168,76,0.3), transparent);  
}  
  
.books-header {  
  text-align: center;  
  margin-bottom: 64px;  
}  
  
.books-grid {  
  display: grid;  
  grid-template-columns: repeat(3, 1fr);  
  gap: 28px;  
}  
  
/* ── Book Card ── */  
.book-card {  
  background: var(--ink3);  
  border: 1px solid rgba(201,168,76,0.12);  
  border-radius: 12px;  
  overflow: hidden;  
  transition: transform 0.35s ease, border-color 0.35s ease, box-shadow 0.35s ease;  
  cursor: pointer;  
}  
.book-card:hover {  
  transform: translateY(-8px);  
  border-color: rgba(201,168,76,0.4);  
  box-shadow: 0 24px 60px rgba(0,0,0,0.6), 0 0 0 1px rgba(201,168,76,0.1);  
}  
  
/* Book cover — stylised tile */  
.book-cover {  
  width: 100%;  
  aspect-ratio: 3/4;  
  position: relative;  
  overflow: hidden;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  flex-direction: column;  
}  
  
/* The Last Harmattan — warm dust */  
.cover-harmattan {  
  background: linear-gradient(160deg, #5C3D1E 0%, #2E1A08 50%, #1A0E04 100%);  
}  
.cover-harmattan::before {  
  content: '';  
  position: absolute;  
  inset: 0;  
  background: repeating-linear-gradient(  
    0deg,  
    transparent,  
    transparent 18px,  
    rgba(181,149,106,0.06) 18px,  
    rgba(181,149,106,0.06) 19px  
  );  
}  
.cover-harmattan::after {  
  content: '';  
  position: absolute;  
  bottom: 0; left: 0; right: 0;  
  height: 60%;  
  background: linear-gradient(transparent, rgba(10,5,0,0.7));  
}  
  
/* Accra Between — night ink */  
.cover-accra {  
  background: linear-gradient(160deg, #0A0A14 0%, #0E0C08 50%, #1A0E04 100%);  
}  
.cover-accra::before {  
  content: '';  
  position: absolute;  
  inset: 0;  
  background:  
    radial-gradient(ellipse at 50% 40%, rgba(201,168,76,0.12) 0%, transparent 60%),  
    radial-gradient(ellipse at 20% 80%, rgba(139,58,26,0.15) 0%, transparent 50%);  
}  
.cover-accra-gate {  
  position: absolute;  
  width: 55px; height: 70px;  
  border: 1.5px solid rgba(201,168,76,0.35);  
  border-bottom: none;  
  border-radius: 28px 28px 0 0;  
  top: 28%;  
  z-index: 2;  
}  
.cover-accra-gate::after {  
  content: '';  
  position: absolute;  
  left: 50%; top: 50%;  
  transform: translate(-50%, -50%);  
  width: 6px; height: 6px;  
  border-radius: 50%;  
  background: var(--gold);  
  opacity: 0.7;  
}  
  
/* Wind Them Up — warm rust */  
.cover-wind {  
  background: linear-gradient(160deg, #8B3A1A 0%, #5A2010 40%, #2A0E06 100%);  
}  
.cover-wind::before {  
  content: '';  
  position: absolute;  
  inset: 0;  
  background: radial-gradient(ellipse at 50% 30%, rgba(245,236,215,0.08) 0%, transparent 60%);  
}  
.cover-wind-spiral {  
  position: absolute;  
  width: 80px; height: 80px;  
  border: 1.5px solid rgba(245,236,215,0.15);  
  border-radius: 50%;  
  top: 22%;  
  z-index: 2;  
}  
.cover-wind-spiral::before {  
  content: '';  
  position: absolute;  
  top: 12px; left: 12px; right: 12px; bottom: 12px;  
  border: 1px solid rgba(245,236,215,0.1);  
  border-radius: 50%;  
}  
  
.cover-text {  
  position: relative;  
  z-index: 3;  
  text-align: center;  
  padding: 0 16px;  
  margin-top: auto;  
  padding-bottom: 20px;  
}  
.cover-genre {  
  font-size: 7.5px;  
  letter-spacing: 3px;  
  text-transform: uppercase;  
  color: var(--gold);  
  opacity: 0.8;  
  margin-bottom: 8px;  
}  
.cover-title {  
  font-family: 'Playfair Display', serif;  
  font-size: 16px;  
  font-weight: 700;  
  color: var(--cream);  
  line-height: 1.25;  
  letter-spacing: 0.5px;  
}  
.cover-author {  
  font-family: 'Cormorant Garamond', serif;  
  font-size: 10px;  
  color: var(--dust);  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  margin-top: 6px;  
}  
  
/* Card body */  
.book-body {  
  padding: 22px 20px 24px;  
}  
.book-genre-badge {  
  display: inline-block;  
  font-size: 9px;  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  color: var(--gold);  
  border: 1px solid rgba(201,168,76,0.3);  
  border-radius: 20px;  
  padding: 3px 10px;  
  margin-bottom: 12px;  
}  
.book-title {  
  font-family: 'Playfair Display', serif;  
  font-size: 17px;  
  font-weight: 700;  
  color: var(--cream);  
  line-height: 1.3;  
  margin-bottom: 10px;  
}  
.book-desc {  
  font-size: 12.5px;  
  color: #999;  
  line-height: 1.7;  
  margin-bottom: 20px;  
}  
.book-btn {  
  display: block;  
  width: 100%;  
  text-align: center;  
  font-size: 11px;  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  font-weight: 700;  
  color: var(--ink);  
  background: var(--gold);  
  padding: 11px;  
  border-radius: 6px;  
  transition: background 0.2s, transform 0.15s;  
}  
.book-btn:hover { background: var(--gold-lt); transform: translateY(-1px); }  
  
/* ─── DIVIDER ─── */  
.ornament {  
  text-align: center;  
  color: rgba(201,168,76,0.3);  
  font-size: 20px;  
  letter-spacing: 12px;  
  margin: 0;  
  padding: 0;  
  line-height: 1;  
}  
  
/* ─── ABOUT ─── */  
#about {  
  padding: 100px 0 110px;  
  background: var(--ink);  
  position: relative;  
}  
#about::before {  
  content: '';  
  position: absolute;  
  top: 0; left: 0; right: 0;  
  height: 1px;  
  background: linear-gradient(90deg, transparent, rgba(201,168,76,0.2), transparent);  
}  
  
.about-inner {  
  display: grid;  
  grid-template-columns: 1fr 2fr;  
  gap: 64px;  
  align-items: start;  
}  
  
.about-left { position: sticky; top: 100px; }  
  
.about-monogram {  
  width: 110px; height: 110px;  
  border-radius: 50%;  
  background: linear-gradient(135deg, var(--gold), var(--rust), var(--ink3));  
  display: flex; align-items: center; justify-content: center;  
  margin-bottom: 28px;  
}  
.about-monogram-inner {  
  width: 96px; height: 96px;  
  border-radius: 50%;  
  background: var(--ink2);  
  display: flex; align-items: center; justify-content: center;  
  border: 2px solid rgba(201,168,76,0.2);  
}  
.about-monogram span {  
  font-family: 'Playfair Display', serif;  
  font-size: 38px;  
  font-weight: 700;  
  color: var(--gold);  
}  
  
.about-right {}  
  
.about-text {  
  font-family: 'Cormorant Garamond', serif;  
  font-size: 22px;  
  font-style: italic;  
  color: var(--cream2);  
  line-height: 1.7;  
  margin-bottom: 28px;  
  font-weight: 300;  
}  
  
.about-body {  
  font-size: 15px;  
  color: #AAA;  
  line-height: 1.85;  
}  
.about-body p { margin-bottom: 16px; }  
.about-body p:last-child { margin-bottom: 0; }  
  
.about-amazon {  
  display: inline-flex;  
  align-items: center;  
  gap: 8px;  
  margin-top: 28px;  
  font-size: 12px;  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  font-weight: 700;  
  color: var(--gold);  
  border-bottom: 1px solid rgba(201,168,76,0.3);  
  padding-bottom: 2px;  
  transition: border-color 0.2s;  
}  
.about-amazon:hover { border-color: var(--gold); }  
.about-amazon svg { width: 14px; height: 14px; }  
  
/* ─── CONNECT ─── */  
#connect {  
  padding: 100px 0 110px;  
  background: var(--ink2);  
  position: relative;  
}  
#connect::before {  
  content: '';  
  position: absolute;  
  top: 0; left: 0; right: 0;  
  height: 1px;  
  background: linear-gradient(90deg, transparent, rgba(201,168,76,0.2), transparent);  
}  
  
.connect-header { text-align: center; margin-bottom: 60px; }  
  
.social-grid {  
  display: grid;  
  grid-template-columns: repeat(5, 1fr);  
  gap: 16px;  
  max-width: 700px;  
  margin: 0 auto;  
}  
  
.social-card {  
  display: flex;  
  flex-direction: column;  
  align-items: center;  
  gap: 12px;  
  padding: 24px 12px;  
  background: var(--ink3);  
  border: 1px solid rgba(201,168,76,0.1);  
  border-radius: 12px;  
  cursor: pointer;  
  transition: border-color 0.3s, transform 0.3s, background 0.3s;  
  text-align: center;  
}  
.social-card:hover {  
  border-color: rgba(201,168,76,0.4);  
  transform: translateY(-4px);  
  background: rgba(201,168,76,0.04);  
}  
.social-icon {  
  width: 40px; height: 40px;  
  border-radius: 10px;  
  display: flex; align-items: center; justify-content: center;  
  background: rgba(201,168,76,0.1);  
}  
.social-icon svg { width: 20px; height: 20px; fill: var(--gold); }  
.social-name {  
  font-size: 9px;  
  letter-spacing: 2px;  
  text-transform: uppercase;  
  color: #888;  
}  
  
/* ─── CONTACT ─── */  
#contact {  
  padding: 90px 0 100px;  
  background: var(--ink);  
  position: relative;  
  text-align: center;  
}  
#contact::before {  
  content: '';  
  position: absolute;  
  top: 0; left: 0; right: 0;  
  height: 1px;  
  background: linear-gradient(90deg, transparent, rgba(201,168,76,0.2), transparent);  
}  
  
.contact-pull {  
  font-family: 'Cormorant Garamond', serif;  
  font-size: clamp(24px, 4vw, 40px);  
  font-style: italic;  
  color: var(--cream2);  
  font-weight: 300;  
  max-width: 600px;  
  margin: 0 auto 36px;  
  line-height: 1.5;  
}  
.contact-pull strong {  
  color: var(--gold);  
  font-weight: 600;  
  font-style: normal;  
}  
  
.contact-email {  
  display: inline-flex;  
  align-items: center;  
  gap: 10px;  
  font-size: 13px;  
  letter-spacing: 1.5px;  
  color: var(--cream);  
  border: 1px solid rgba(201,168,76,0.25);  
  padding: 14px 28px;  
  border-radius: 6px;  
  transition: border-color 0.2s, color 0.2s;  
  font-family: 'Lato', sans-serif;  
}  
.contact-email:hover { border-color: var(--gold); color: var(--gold); }  
.contact-email svg { width: 16px; height: 16px; stroke: currentColor; fill: none; }  
  
/* ─── FOOTER ─── */  
footer {  
  background: var(--ink);  
  border-top: 1px solid rgba(201,168,76,0.1);  
  padding: 36px 28px;  
  display: flex;  
  justify-content: space-between;  
  align-items: center;  
  flex-wrap: wrap;  
  gap: 16px;  
}  
.footer-brand {  
  font-family: 'Playfair Display', serif;  
  font-size: 16px;  
  color: var(--gold);  
  font-weight: 700;  
  letter-spacing: 1px;  
}  
.footer-copy {  
  font-size: 11px;  
  color: #444;  
  letter-spacing: 0.5px;  
}  
.footer-links {  
  display: flex;  
  gap: 20px;  
}  
.footer-links a {  
  font-size: 10px;  
  letter-spacing: 1.5px;  
  text-transform: uppercase;  
  color: #555;  
  transition: color 0.2s;  
}  
.footer-links a:hover { color: var(--gold); }  
  
/* ─── ANIMATIONS ─── */  
@keyframes fadeUp {  
  from { opacity: 0; transform: translateY(24px); }  
  to   { opacity: 1; transform: translateY(0); }  
}  
@keyframes scrollPulse {  
  0%, 100% { opacity: 0.4; transform: scaleY(1); }  
  50%       { opacity: 1;   transform: scaleY(1.1); }  
}  
  
/* Scroll reveal */  
.reveal {  
  opacity: 0;  
  transform: translateY(30px);  
  transition: opacity 0.7s ease, transform 0.7s ease;  
}  
.reveal.visible {  
  opacity: 1;  
  transform: none;  
}  
.reveal-delay-1 { transition-delay: 0.1s; }  
.reveal-delay-2 { transition-delay: 0.2s; }  
.reveal-delay-3 { transition-delay: 0.3s; }  
.reveal-delay-4 { transition-delay: 0.4s; }  
  
/* ─── RESPONSIVE ─── */  
@media (max-width: 900px) {  
  .books-grid { grid-template-columns: 1fr; max-width: 400px; margin: 0 auto; }  
  .about-inner { grid-template-columns: 1fr; gap: 36px; }  
  .about-left { position: static; display: flex; align-items: center; gap: 20px; }  
  .about-monogram { margin-bottom: 0; flex-shrink: 0; }  
  .social-grid { grid-template-columns: repeat(3, 1fr); max-width: 360px; }  
  .nav-links, .nav-cta { display: none; }  
  .nav-hamburger { display: flex; }  
}  
  
@media (max-width: 600px) {  
  .social-grid { grid-template-columns: repeat(3, 1fr); }  
  footer { flex-direction: column; text-align: center; }  
  .footer-links { justify-content: center; }  
  .hero-btns { flex-direction: column; align-items: center; }  
  .btn-gold, .btn-outline { width: 200px; text-align: center; }  
}  
  
/* Mobile nav open state */  
.mobile-nav {  
  display: none;  
  position: fixed;  
  inset: 0;  
  background: rgba(13,11,7,0.98);  
  backdrop-filter: blur(16px);  
  z-index: 890;  
  flex-direction: column;  
  align-items: center;  
  justify-content: center;  
  gap: 40px;  
}  
.mobile-nav.open { display: flex; }  
.mobile-nav a {  
  font-family: 'Playfair Display', serif;  
  font-size: 28px;  
  color: var(--cream);  
  transition: color 0.2s;  
}  
.mobile-nav a:hover { color: var(--gold); }  
.mobile-close {  
  position: absolute;  
  top: 24px; right: 28px;  
  font-size: 28px;  
  color: #555;  
  cursor: pointer;  
  background: none; border: none;  
  transition: color 0.2s;  
}  
.mobile-close:hover { color: var(--cream); }  
</style>  
  
</head>  
  
<body>  
  
<!-- ─── MOBILE NAV ─── -->  
  
<div class="mobile-nav" id="mobileNav">  
  <button class="mobile-close" onclick="closeMobileNav()">✕</button>  
  <a href="#books" onclick="closeMobileNav()">Books</a>  
  <a href="#about" onclick="closeMobileNav()">About</a>  
  <a href="#connect" onclick="closeMobileNav()">Connect</a>  
  <a href="#contact" onclick="closeMobileNav()">Contact</a>  
</div>  
  
<!-- ─── NAV ─── -->  
  
<nav id="mainNav">  
  <div class="nav-inner">  
    <a href="#" class="nav-logo">  
      <div class="nav-logo-ring">KB</div>  
      Kofi Bismark  
    </a>  
    <ul class="nav-links">  
      <li><a href="#books">Books</a></li>  
      <li><a href="#about">About</a></li>  
      <li><a href="#connect">Connect</a></li>  
      <li><a href="#contact">Contact</a></li>  
    </ul>  
    <a href="https://www.amazon.com/author/kofibismark" target="_blank" rel="noopener" class="nav-cta">Amazon</a>  
    <div class="nav-hamburger" onclick="openMobileNav()">  
      <span></span><span></span><span></span>  
    </div>  
  </div>  
</nav>  
  
<!-- ─── HERO ─── -->  
  
<header class="hero">  
  <div class="hero-monogram">KB</div>  
  <p class="hero-eyebrow">Ghanaian Author · Three Books · Worldwide</p>  
  <h1 class="hero-name">Kofi <span>Bismark</span></h1>  
  <p class="hero-tagline">Ghanaian stories for the world.</p>  
  <div class="hero-btns">  
    <a href="#books" class="btn-gold">Explore the Books</a>  
    <a href="https://www.amazon.com/author/kofibismark" target="_blank" rel="noopener" class="btn-outline">Amazon Author Page</a>  
  </div>  
  <div class="hero-scroll">  
    <span>Scroll</span>  
    <div class="scroll-line"></div>  
  </div>  
</header>  
  
<!-- ─── BOOKS ─── -->  
  
<section id="books">  
  <div class="container">  
    <div class="books-header reveal">  
      <p class="section-label">Published Works</p>  
      <h2 class="section-title">Three Books.<br>One Author's Voice.</h2>  
      <div class="section-rule"></div>  
    </div>  
  
```  
<div class="books-grid">  
  
  <!-- Book 1: The Last Harmattan -->  
  <div class="book-card reveal reveal-delay-1">  
    <div class="book-cover cover-harmattan">  
      <div class="cover-text">  
        <div class="cover-genre">Historical Fiction</div>  
        <div class="cover-title">The Last<br>Harmattan</div>  
        <div class="cover-author">Kofi Bismark</div>  
      </div>  
    </div>  
    <div class="book-body">  
      <div class="book-genre-badge">Historical Fiction · Novel</div>  
      <h3 class="book-title">The Last Harmattan</h3>  
      <p class="book-desc">Gold Coast, 1947–1957. As independence approaches and a nation holds its breath, one woman's journey becomes the story of an entire people finding their voice. A sweeping literary novel rooted in real Ghanaian history.</p>  
      <a href="https://www.amazon.com/dp/B0CYB47GCS" target="_blank" rel="noopener" class="book-btn">Read on Amazon →</a>  
    </div>  
  </div>  
  
  <!-- Book 2: Accra Between -->  
  <div class="book-card reveal reveal-delay-2">  
    <div class="book-cover cover-accra">  
      <div class="cover-accra-gate"></div>  
      <div class="cover-text">  
        <div class="cover-genre">Urban Fantasy · Trilogy</div>  
        <div class="cover-title">Accra<br>Between</div>  
        <div class="cover-author">Kofi Bismark</div>  
      </div>  
    </div>  
    <div class="book-body">  
      <div class="book-genre-badge">Urban Fantasy · Trilogy</div>  
      <h3 class="book-title">Accra Between:<br>The Complete Trilogy</h3>  
      <p class="book-desc">In Accra, the city has two faces — one for the living, one for what waits beneath. When one woman opens a file she was never meant to find, the threshold breaks open. Three books of mythology, romance, and reckoning.</p>  
      <a href="https://www.amazon.com/dp/B0GT4CY4SJ" target="_blank" rel="noopener" class="book-btn">Read on Amazon →</a>  
    </div>  
  </div>  
  
  <!-- Book 3: Wind Them Up -->  
  <div class="book-card reveal reveal-delay-3">  
    <div class="book-cover cover-wind">  
      <div class="cover-wind-spiral"></div>  
      <div class="cover-text">  
        <div class="cover-genre">Self-Help · Life Lessons</div>  
        <div class="cover-title">Wind<br>Them Up</div>  
        <div class="cover-author">Kofi Bismark</div>  
      </div>  
    </div>  
    <div class="book-body">  
      <div class="book-genre-badge">Self-Help · Life Lessons</div>  
      <h3 class="book-title">Wind Them Up:<br>Eight Life Lessons</h3>  
      <p class="book-desc">For the broken, the brave, and the beautiful. Eight deeply personal lessons for anyone who has been knocked down and is searching for what it truly means to rise. Honest, warm, and built from real experience.</p>  
      <a href="https://www.amazon.com/dp/B0GT24F84F" target="_blank" rel="noopener" class="book-btn">Read on Amazon →</a>  
    </div>  
  </div>  
  
</div><!-- /books-grid -->  
```  
  
  </div>  
</section>  
  
<!-- ─── ABOUT ─── -->  
  
<section id="about">  
  <div class="container">  
    <div class="about-inner">  
  
```  
  <div class="about-left reveal">  
    <div class="about-monogram">  
      <div class="about-monogram-inner">  
        <span>KB</span>  
      </div>  
    </div>  
    <div>  
      <p class="section-label">The Author</p>  
      <h2 class="section-title" style="font-size:clamp(22px,3vw,32px)">Kofi<br>Bismark</h2>  
      <a href="https://www.amazon.com/author/kofibismark" target="_blank" rel="noopener" class="about-amazon">  
        Author Page  
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M12 5l7 7-7 7"/></svg>  
      </a>  
    </div>  
  </div>  
  
  <div class="about-right">  
    <p class="about-text reveal">"I write the stories I needed to read — stories that feel like Ghana, that breathe Accra's air, that know what it is to stand between two worlds."</p>  
    <div class="about-body reveal reveal-delay-1">  
      <p>Kofi Bismark is a Ghanaian author whose work moves between urban fantasy, literary historical fiction, and self-help. Writing under the name Kofi Bismark, his stories are rooted in Accra — in the mythology, the history, and the daily texture of a city that contains multitudes.</p>  
      <p>His debut trilogy, <em>Accra Between</em>, draws on Ga threshold mythology to build an urban fantasy world unlike anything set on the African continent. His historical novel <em>The Last Harmattan</em> brings the Gold Coast independence era to life through intimate, close-range fiction. And <em>Wind Them Up</em> offers something more personal: eight life lessons shaped by lived experience and shared without pretence.</p>  
      <p>All three books are available worldwide on Amazon.</p>  
    </div>  
  </div>  
  
</div>  
```  
  
  </div>  
</section>  
  
<!-- ─── CONNECT ─── -->  
  
<section id="connect">  
  <div class="container">  
    <div class="connect-header reveal">  
      <p class="section-label">Find Me</p>  
      <h2 class="section-title">Stay Connected</h2>  
      <div class="section-rule"></div>  
    </div>  
  
```  
<div class="social-grid">  
  
  <!-- Instagram -->  
  <a href="https://www.instagram.com/author.bismark" target="_blank" rel="noopener" class="social-card reveal reveal-delay-1">  
    <div class="social-icon">  
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>  
    </div>  
    <span class="social-name">Instagram</span>  
  </a>  
  
  <!-- Facebook -->  
  <a href="https://www.facebook.com/share/18GTuMDVUH/" target="_blank" rel="noopener" class="social-card reveal reveal-delay-2">  
    <div class="social-icon">  
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>  
    </div>  
    <span class="social-name">Facebook</span>  
  </a>  
  
  <!-- X / Twitter -->  
  <a href="https://x.com/bismarkqk" target="_blank" rel="noopener" class="social-card reveal reveal-delay-3">  
    <div class="social-icon">  
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.747l7.73-8.835L1.254 2.25H8.08l4.259 5.63zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>  
    </div>  
    <span class="social-name">X / Twitter</span>  
  </a>  
  
  <!-- Goodreads -->  
  <a href="https://www.goodreads.com/user/show/199738974" target="_blank" rel="noopener" class="social-card reveal reveal-delay-4">  
    <div class="social-icon">  
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M11.43 23.995c-3.608-.208-6.274-2.077-6.448-5.488.34.012.68.026 1.021.026.289 0 .578-.006.865-.028.202 1.873 1.805 2.801 3.718 2.96 2.605.227 4.51-.854 5.126-3.19.212-.805.221-1.921.221-2.802v-.621h-.098c-.955 1.83-2.635 2.738-4.717 2.738-4.323 0-6.487-3.411-6.487-7.385 0-4.154 2.462-7.504 6.571-7.504 2.009 0 3.791.963 4.715 2.756h.098v-2.36h2.738v14.048c0 5.004-2.754 6.974-7.323 6.85zm.374-9.773c2.531 0 4.0-2.1 4.0-4.852 0-2.867-1.491-4.791-4.004-4.791-2.637 0-3.999 2.06-3.999 4.775 0 2.738 1.326 4.868 4.003 4.868z"/></svg>  
    </div>  
    <span class="social-name">Goodreads</span>  
  </a>  
  
  <!-- Amazon Author Page -->  
  <a href="https://www.amazon.com/author/kofibismark" target="_blank" rel="noopener" class="social-card reveal reveal-delay-1">  
    <div class="social-icon">  
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M.045 18.02c.072-.116.187-.124.348-.022 3.636 2.11 7.594 3.166 11.87 3.166 2.852 0 5.668-.533 8.447-1.595l.315-.14c.138-.06.234-.1.293-.13.226-.088.39-.046.525.13.12.174.09.336-.12.48-.256.19-.6.41-1.006.654-1.644.975-3.585 1.64-5.765 1.996l-.154.026c-.394.065-.79.11-1.186.138-.398.025-.795.05-1.193.05-3.58 0-6.867-.9-9.86-2.7-.31-.187-.392-.365-.25-.606zm18.1-2.35c-.178-.23-.478-.34-.9-.34h-4.064c-.127 0-.224.01-.29.04-.065.026-.146.086-.24.18l-1.06 1.06c-.122.12-.185.222-.185.308 0 .086.063.128.188.128.09 0 .18-.01.27-.03l2.35-.6c.08-.02.15-.03.21-.03.12 0 .21.04.27.13.06.087.05.177-.03.267-.66.63-1.49 1.12-2.48 1.47-.993.35-2.01.523-3.053.523-1.04 0-2.01-.175-2.91-.524-.9-.35-1.68-.84-2.34-1.47-1.09-1.09-1.63-2.44-1.63-4.05 0-1.58.55-2.91 1.65-3.99 1.1-1.08 2.46-1.62 4.08-1.62 1.46 0 2.75.47 3.87 1.41l.37.37.37-.37c.87-.79 1.98-1.3 3.33-1.53l.16-.02c1.51-.19 2.82.24 3.92 1.3.37.36.37.64 0 .84l-.19.11c-.34.19-.64.12-.92-.21-.64-.72-1.46-1.12-2.46-1.2-1-.08-1.9.24-2.7.96l-.37.37.37.37c1.06 1.0 1.59 2.22 1.59 3.67 0 .7-.13 1.36-.38 1.98l-.24.52c-.1.22-.07.39.09.51.155.12.33.1.52-.06l.16-.14c.73-.65 1.14-1.54 1.22-2.67.02-.22.13-.33.33-.33h1.94c.2 0 .33.11.39.33.12.86.03 1.63-.28 2.3z"/></svg>  
    </div>  
    <span class="social-name">Amazon</span>  
  </a>  
  
</div><!-- /social-grid -->  
```  
  
  </div>  
</section>  
  
<!-- ─── CONTACT ─── -->  
  
<section id="contact">  
  <div class="container">  
    <p class="section-label" style="text-align:center;margin-bottom:20px">Get in Touch</p>  
    <p class="contact-pull reveal">  
      For press, reviews, collaborations, or anything else — <strong>the door is open.</strong>  
    </p>  
    <a href="mailto:kofibismark@aol.com" class="contact-email reveal">  
      <svg viewBox="0 0 24 24" stroke-width="1.5"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>  
      kofibismark@aol.com  
    </a>  
  </div>  
</section>  
  
<!-- ─── FOOTER ─── -->  
  
<footer>  
  <div class="footer-brand">Kofi Bismark</div>  
  <p class="footer-copy">© 2025 Kofi Bismark. All rights reserved.</p>  
  <div class="footer-links">  
    <a href="#books">Books</a>  
    <a href="#about">About</a>  
    <a href="#connect">Connect</a>  
    <a href="https://www.amazon.com/author/kofibismark" target="_blank" rel="noopener">Amazon</a>  
  </div>  
</footer>  
  
<!-- ─── SCRIPTS ─── -->  
  
<script>  
  // Nav scroll behaviour  
  const nav = document.getElementById('mainNav');  
  window.addEventListener('scroll', () => {  
    nav.classList.toggle('scrolled', window.scrollY > 60);  
  });  
  
  // Mobile nav  
  function openMobileNav() {  
    document.getElementById('mobileNav').classList.add('open');  
    document.body.style.overflow = 'hidden';  
  }  
  function closeMobileNav() {  
    document.getElementById('mobileNav').classList.remove('open');  
    document.body.style.overflow = '';  
  }  
  
  // Scroll reveal  
  const reveals = document.querySelectorAll('.reveal');  
  const observer = new IntersectionObserver((entries) => {  
    entries.forEach(e => {  
      if (e.isIntersecting) {  
        e.target.classList.add('visible');  
        observer.unobserve(e.target);  
      }  
    });  
  }, { threshold: 0.12 });  
  reveals.forEach(el => observer.observe(el));  
</script>  
  
</body>  
</html>  
