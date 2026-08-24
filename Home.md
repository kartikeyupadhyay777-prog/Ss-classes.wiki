<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>SS Classes | Learn. Prepare. Excel.</title>

<meta name="description"
content="SS Classes — Sadhguru Sai Classes. Concept-first coaching for Boards, IIT-JEE, NEET, NDA, CUET and Olympiads.">

<style>

/* =========================================================
   1. VARIABLES
========================================================= */

:root {
    --primary: #2563eb;
    --primary-dark: #1d4ed8;
    --secondary: #7c3aed;
    --accent: #f97316;

    --dark: #081426;
    --dark-2: #101d31;

    --text: #0b1730;
    --muted: #64748b;

    --bg: #f7f9fc;
    --card: #ffffff;
    --border: #e5eaf1;

    --radius: 22px;

    --shadow:
        0 15px 45px rgba(15, 23, 42, .08);

    --transition: .3s ease;
}


/* DARK MODE */

body.dark-mode {
    --bg: #070e1a;
    --card: #101b2c;
    --text: #f8fafc;
    --muted: #a7b4c8;
    --border: #1d2b40;

    background: var(--bg);
    color: var(--text);
}

body.dark-mode nav {
    background: rgba(7, 14, 26, .85);
}

body.dark-mode .nav-links a {
    color: #cbd5e1;
}

body.dark-mode .stat,
body.dark-mode .card,
body.dark-mode .result-card,
body.dark-mode .facility,
body.dark-mode .teacher,
body.dark-mode .faq details,
body.dark-mode .testimonial {
    background: var(--card);
    border-color: var(--border);
}

body.dark-mode .button-secondary {
    background: var(--card);
    color: var(--text);
    border-color: var(--border);
}


/* =========================================================
   2. RESET
========================================================= */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family:
        Inter,
        system-ui,
        -apple-system,
        BlinkMacSystemFont,
        "Segoe UI",
        sans-serif;

    background: var(--bg);
    color: var(--text);

    line-height: 1.6;

    overflow-x: hidden;

    transition:
        background .3s ease,
        color .3s ease;
}

a {
    color: inherit;
    text-decoration: none;
}

button,
input,
textarea,
select {
    font: inherit;
}

button {
    cursor: pointer;
}

.container {
    width: min(1180px, 92%);
    margin: auto;
}


/* =========================================================
   3. NAVBAR
========================================================= */

nav {
    position: sticky;
    top: 0;
    z-index: 1000;

    background: rgba(255,255,255,.88);

    backdrop-filter: blur(18px);

    border-bottom: 1px solid var(--border);

    transition: .3s;
}

.nav-inner {
    height: 74px;

    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo-wrapper {
    display: flex;
    align-items: center;
    gap: 11px;

    font-weight: 900;
}

.logo {
    width: 44px;
    height: 44px;

    border-radius: 14px;

    display: grid;
    place-items: center;

    color: white;

    background:
        linear-gradient(
            135deg,
            var(--primary),
            var(--secondary)
        );

    box-shadow:
        0 10px 25px rgba(37,99,235,.25);
}

.logo-text {
    line-height: 1.05;
}

.logo-text small {
    display: block;

    margin-top: 4px;

    color: var(--muted);

    font-size: .67rem;
    font-weight: 600;
}

.nav-links {
    display: flex;
    gap: 22px;

    color: #475569;

    font-size: .9rem;
}

.nav-links a {
    position: relative;

    transition: var(--transition);
}

.nav-links a::after {
    content: "";

    position: absolute;

    left: 0;
    bottom: -7px;

    width: 0;
    height: 2px;

    background: var(--primary);

    transition: var(--transition);
}

.nav-links a:hover {
    color: var(--primary);
}

.nav-links a:hover::after {
    width: 100%;
}

.nav-actions {
    display: flex;
    align-items: center;
    gap: 9px;
}

.theme-toggle,
.menu-toggle {
    width: 40px;
    height: 40px;

    display: grid;
    place-items: center;

    border: 1px solid var(--border);

    border-radius: 12px;

    background: var(--card);

    color: var(--text);

    font-size: 1.05rem;
}

.admission-nav {
    padding: 10px 15px;

    border-radius: 12px;

    color: white;

    background: var(--dark);

    font-weight: 800;
}

.menu-toggle {
    display: none;
}


/* =========================================================
   4. HERO
========================================================= */

.hero {
    position: relative;

    padding: 105px 0 85px;

    overflow: hidden;

    background:
        radial-gradient(
            circle at 85% 15%,
            rgba(37,99,235,.18),
            transparent 30%
        ),
        radial-gradient(
            circle at 10% 10%,
            rgba(249,115,22,.12),
            transparent 28%
        );
}

.hero::before {
    content: "";

    position: absolute;

    width: 350px;
    height: 350px;

    left: -180px;
    bottom: -200px;

    border-radius: 50%;

    background: rgba(124,58,237,.12);

    filter: blur(80px);
}

.hero-grid {
    display: grid;

    grid-template-columns:
        1.08fr
        .92fr;

    gap: 65px;

    align-items: center;
}

.badge {
    display: inline-flex;

    align-items: center;

    gap: 8px;

    padding: 8px 13px;

    background: var(--card);

    border: 1px solid var(--border);

    border-radius: 999px;

    font-size: .78rem;

    font-weight: 800;
}

.online-dot {
    width: 8px;
    height: 8px;

    border-radius: 50%;

    background: #22c55e;

    box-shadow:
        0 0 0 5px rgba(34,197,94,.12);
}

.hero h1 {
    margin: 24px 0 20px;

    font-size:
        clamp(
            3.2rem,
            7vw,
            6.2rem
        );

    line-height: .92;

    letter-spacing: -.075em;
}

.gradient {
    color: transparent;

    background:
        linear-gradient(
            90deg,
            var(--primary),
            var(--secondary),
            var(--accent)
        );

    background-clip: text;
    -webkit-background-clip: text;
}

.hero-text {
    max-width: 660px;

    color: var(--muted);

    font-size: 1.1rem;
}

.hero-buttons {
    display: flex;

    flex-wrap: wrap;

    gap: 12px;

    margin-top: 30px;
}

.btn {
    display: inline-flex;

    align-items: center;
    justify-content: center;

    gap: 8px;

    padding: 14px 19px;

    border-radius: 14px;

    font-weight: 850;

    transition:
        transform .25s,
        box-shadow .25s;
}

.btn:hover {
    transform: translateY(-3px);
}

.btn-primary {
    color: white;

    background: var(--dark);

    box-shadow:
        0 15px 35px rgba(8,20,38,.18);
}

.btn-secondary {
    color: var(--text);

    background: var(--card);

    border: 1px solid var(--border);
}


/* HERO VISUAL */

.hero-visual {
    position: relative;

    min-height: 460px;

    display: flex;
    align-items: center;
    justify-content: center;
}

.glow {
    position: absolute;

    width: 330px;
    height: 330px;

    border-radius: 50%;

    background:
        linear-gradient(
            135deg,
            var(--primary),
            var(--secondary)
        );

    filter: blur(70px);

    opacity: .2;
}

.learning-card {
    position: relative;

    width: min(100%, 430px);

    padding: 32px;

    border-radius: 30px;

    color: white;

    background:
        linear-gradient(
            145deg,
            #0b1730,
            #14243c
        );

    box-shadow:
        0 35px 90px rgba(7,20,38,.28);

    overflow: hidden;

    transform:
        perspective(1000px)
        rotateY(-5deg);
}

.learning-card::after {
    content: "";

    position: absolute;

    width: 220px;
    height: 220px;

    right: -80px;
    top: -70px;

    border-radius: 50%;

    background: var(--primary);

    filter: blur(70px);

    opacity: .5;
}

.learning-content {
    position: relative;
    z-index: 2;
}

.learning-label {
    color: #93c5fd;

    font-size: .72rem;

    font-weight: 900;

    letter-spacing: .15em;

    text-transform: uppercase;
}

.learning-card h2 {
    margin: 10px 0 20px;

    font-size: 2.5rem;

    line-height: 1;
}

.learning-card p {
    color: #b7c6d9;
}

.floating-card {
    position: absolute;

    z-index: 5;

    padding: 15px 18px;

    background: var(--card);

    color: var(--text);

    border: 1px solid var(--border);

    border-radius: 16px;

    box-shadow: var(--shadow);

    font-size: .85rem;

    font-weight: 800;

    animation:
        floating 4s ease-in-out infinite;
}

.float-one {
    top: 50px;
    left: 0;
}

.float-two {
    bottom: 55px;
    right: 0;

    animation-delay: 1.3s;
}

@keyframes floating {

    0%,100% {
        transform: translateY(0);
    }

    50% {
        transform: translateY(-12px);
    }
}


/* =========================================================
   5. STATS
========================================================= */

.stats {
    display: grid;

    grid-template-columns:
        repeat(4,1fr);

    gap: 14px;

    margin-top: 45px;
}

.stat {
    padding: 21px;

    background: var(--card);

    border: 1px solid var(--border);

    border-radius: 18px;

    transition: .3s;
}

.stat:hover {
    transform: translateY(-5px);
}

.stat-number {
    font-size: 1.8rem;

    font-weight: 950;
}

.stat-label {
    color: var(--muted);

    font-size: .84rem;
}


/* =========================================================
   6. GENERAL SECTIONS
========================================================= */

section {
    padding: 95px 0;
}

.section-head {
    display: flex;

    justify-content: space-between;
    align-items: flex-end;

    gap: 35px;

    margin-bottom: 35px;
}

.eyebrow {
    color: var(--primary);

    font-size: .74rem;

    font-weight: 900;

    letter-spacing: .15em;

    text-transform: uppercase;
}

.section-head h2 {
    margin-top: 8px;

    font-size:
        clamp(
            2.1rem,
            4vw,
            3.5rem
        );

    line-height: 1;

    letter-spacing: -.055em;
}

.section-description {
    max-width: 570px;

    color: var(--muted);
}


/* =========================================================
   7. PROGRAMMES
========================================================= */

.filter-buttons {
    display: flex;

    flex-wrap: wrap;

    gap: 9px;

    margin-bottom: 25px;
}

.filter {
    padding: 9px 14px;

    border: 1px solid var(--border);

    border-radius: 999px;

    background: var(--card);

    color: var(--muted);

    font-weight: 750;

    cursor: pointer;

    transition: .25s;
}

.filter.active,
.filter:hover {
    color: white;

    background: var(--primary);

    border-color: var(--primary);
}

.programmes-grid {
    display: grid;

    grid-template-columns:
        repeat(3,1fr);

    gap: 17px;
}

.programme {
    padding: 28px;

    background: var(--card);

    border: 1px solid var(--border);

    border-radius: var(--radius);

    box-shadow:
        0 7px 25px rgba(15,23,42,.035);

    transition: .3s;
}

.programme:hover {
    transform: translateY(-7px);

    box-shadow:
        0 25px 55px rgba(15,23,42,.1);
}

.programme.hidden {
    display: none;
}

.programme-icon {
    width: 49px;
    height: 49px;

    display: grid;
    place-items: center;

    margin-bottom: 18px;

    color: var(--primary);

    background: #eff6ff;

    border-radius: 15px;

    font-weight: 900;
}

.programme h3 {
    margin-bottom: 8px;
}

.programme p {
    color: var(--muted);
}

.tags {
    display: flex;

    flex-wrap: wrap;

    gap: 7px;

    margin-top: 17px;
}

.tag {
    padding: 5px 9px;

    border-radius: 999px;

    color: #475569;

    background: #f1f5f9;

    font-size: .7rem;

    font-weight: 800;
}


/* =========================================================
   8. DARK SECTION
========================================================= */

.dark-section {
    color: white;

    background: var(--dark);
}

.dark-section .section-description {
    color: #a9b8cc;
}

.dark-section .eyebrow {
    color: #93c5fd;
}

.faculty-grid {
    display: grid;

    grid-template-columns:
        repeat(3,1fr);

    gap: 16px;
}

.teacher {
    display: flex;

    align-items: center;

    gap: 15px;

    padding: 21px;

    background: white;

    color: var(--text);

    border-radius: 20px;
}

.teacher-avatar {
    width: 58px;
    height: 58px;

    flex-shrink: 0;

    display: grid;
    place-items: center;

    border-radius: 17px;

    color: #3730a3;

    background:
        linear-gradient(
            135deg,
            #dbeafe,
            #ede9fe
        );

    font-weight: 900;
}

.teacher h3 {
    font-size: 1rem;
}

.teacher small {
    color: #64748b;
}


/* =========================================================
   9. RESULTS
========================================================= */

.results-grid {
    display: grid;

    grid-template-columns:
        repeat(3,1fr);

    gap: 17px;
}

.result-card {
    position: relative;

    overflow: hidden;

    padding: 27px;

    background: var(--card);

    border: 1px solid var(--border);

    border-radius: 24px;

    transition: .3s;
}

.result-card:hover {
    transform: translateY(-6px);
}

.result-card::before {
    content: "";

    position: absolute;

    width: 100px;
    height: 100px;

    right: -40px;
    top: -40px;

    border-radius: 50%;

    background: #dbeafe;
}

.result-number {
    position: relative;

    color: var(--primary);

    font-size: 3.1rem;

    line-height: 1;

    font-weight: 950;

    letter-spacing: -.06em;
}

.result-card p {
    margin-top: 9px;

    color: var(--muted);
}


/* =========================================================
   10. FACILITIES
========================================================= */

.facilities-section {
    background: #eef3f9;
}

.facility-grid {
    display: grid;

    grid-template-columns:
        repeat(4,1fr);

    gap: 15px;
}

.facility {
    padding: 22px;

    background: var(--card);

    border: 1px solid var(--border);

    border-radius: 20px;

    transition: .3s;
}

.facility:hover {
    transform: translateY(-5px);
}

.facility-icon {
    font-size: 1.4rem;

    margin-bottom: 10px;
}

.facility strong {
    display: block;

    margin-bottom: 5px;
}

.facility span {
    color: var(--muted);

    font-size: .9rem;
}


/* =========================================================
   11. TESTIMONIALS
========================================================= */

.testimonials-section {
    overflow: hidden;
}

.testimonial-slider {
    position: relative;

    max-width: 850px;

    margin: auto;
}

.testimonial {
    display: none;

    padding: 40px;

    background: var(--card);

    border: 1px solid var(--border);

    border-radius: 26px;

    box-shadow: var(--shadow);

    text-align: center;
}

.testimonial.active {
    display: block;

    animation:
        testimonialFade .5s ease;
}

@keyframes testimonialFade {

    from {
        opacity: 0;
        transform: translateX(15px);
    }

    to {
        opacity: 1;
        transform: translateX(0);
    }
}

.stars {
    color: #f59e0b;

    font-size: 1.2rem;

    margin-bottom: 15px;
}

.testimonial blockquote {
    font-size: 1.25rem;

    font-weight: 650;

    line-height: 1.5;
}

.testimonial-name {
    margin-top: 18px;

    color: var(--muted);

    font-size: .9rem;
}

.slider-controls {
    display: flex;

    justify-content: center;

    gap: 10px;

    margin-top: 18px;
}

.slider-btn {
    width: 42px;
    height: 42px;

    border: 1px solid var(--border);

    border-radius: 50%;

    background: var(--card);

    color: var(--text);
}


/* =========================================================
   12. ADMISSIONS
========================================================= */

.steps {
    display: grid;

    grid-template-columns:
        repeat(4,1fr);

    gap: 15px;
}

.step {
    padding: 23px;

    border-top: 2px solid var(--primary);
}

.step-number {
    color: var(--primary);

    font-size: .72rem;

    font-weight: 900;
}

.step h3 {
    margin-top: 7px;
}

.step p {
    margin-top: 7px;

    color: var(--muted);
}


/* =========================================================
   13. ENQUIRY FORM
========================================================= */

.contact-grid {
    display: grid;

    grid-template-columns:
        .9fr
        1.1fr;

    gap: 25px;

    align-items: stretch;
}

.contact-info {
    padding: 35px;

    color: white;

    border-radius: 28px;

    background:
        linear-gradient(
            145deg,
            #0b1730,
            #172c4b
        );
}

.contact-info h2 {
    margin: 8px 0 15px;

    font-size: 2.5rem;

    line-height: 1.05;
}

.contact-info p {
    color: #b6c5d8;
}

.contact-item {
    margin-top: 25px;
}

.contact-item strong {
    display: block;

    margin-bottom: 4px;
}

.contact-item span {
    color: #b6c5d8;
}

.enquiry-form {
    padding: 30px;

    background: var(--card);

    border: 1px solid var(--border);

    border-radius: 28px;

    box-shadow: var(--shadow);
}

.form-row {
    display: grid;

    grid-template-columns:
        repeat(2,1fr);

    gap: 13px;
}

.form-group {
    margin-bottom: 15px;
}

.form-group label {
    display: block;

    margin-bottom: 6px;

    font-size: .84rem;

    font-weight: 800;
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;

    padding: 13px 14px;

    color: var(--text);

    background: var(--bg);

    border: 1px solid var(--border);

    border-radius: 12px;

    outline: none;

    transition: .2s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    border-color: var(--primary);

    box-shadow:
        0 0 0 3px rgba(37,99,235,.1);
}

.form-group textarea {
    min-height: 115px;

    resize: vertical;
}

.form-success {
    display: none;

    margin-top: 12px;

    padding: 11px;

    color: #166534;

    background: #dcfce7;

    border-radius: 10px;

    font-size: .9rem;
}


/* =========================================================
   14. MAP
========================================================= */

.map-wrapper {
    overflow: hidden;

    height: 350px;

    margin-top: 25px;

    border-radius: 25px;

    border: 1px solid var(--border);
}

.map-wrapper iframe {
    width: 100%;
    height: 100%;

    border: 0;
}


/* =========================================================
   15. FAQ
========================================================= */

.faq {
    max-width: 850px;

    margin: auto;
}

.faq details {
    margin: 10px 0;

    padding: 18px 20px;

    background: var(--card);

    border: 1px solid var(--border);

    border-radius: 16px;
}

.faq summary {
    cursor: pointer;

    font-weight: 850;
}

.faq p {
    padding-top: 10px;

    color: var(--muted);
}


/* =========================================================
   16. CTA
========================================================= */

.cta {
    display: flex;

    align-items: center;

    justify-content: space-between;

    gap: 30px;

    padding: 50px;

    color: white;

    border-radius: 30px;

    background:
        linear-gradient(
            135deg,
            #1d4ed8,
            #5b21b6
        );
}

.cta h2 {
    margin-top: 7px;

    font-size: 2.5rem;

    line-height: 1.05;
}

.cta p {
    margin-top: 9px;

    color: #dbeafe;
}

.cta .btn {
    color: var(--dark);

    background: white;

    white-space: nowrap;
}


/* =========================================================
   17. FOOTER
========================================================= */

footer {
    padding: 42px 0;

    color: #9eb0c7;

    background: #061120;
}

.footer {
    display: grid;

    grid-template-columns:
        2fr 1fr 1fr;

    gap: 30px;
}

.footer h3 {
    color: white;

    margin-bottom: 9px;
}

.footer p {
    font-size: .9rem;
}

.footer-links {
    display: flex;

    flex-direction: column;

    gap: 7px;

    font-size: .9rem;
}

.footer-links a:hover {
    color: white;
}

.copyright {
    margin-top: 35px;

    padding-top: 20px;

    border-top: 1px solid #1d2b40;

    text-align: center;

    font-size: .82rem;
}


/* =========================================================
   18. SCROLL ANIMATION
========================================================= */

.reveal {
    opacity: 0;

    transform: translateY(25px);

    transition:
        opacity .7s ease,
        transform .7s ease;
}

.reveal.visible {
    opacity: 1;

    transform: translateY(0);
}


/* =========================================================
   19. RESPONSIVE
========================================================= */

@media(max-width: 950px) {

    .nav-links {
        display: none;

        position: absolute;

        left: 4%;
        right: 4%;
        top: 80px;

        padding: 20px;

        flex-direction: column;

        background: var(--card);

        border: 1px solid var(--border);

        border-radius: 18px;

        box-shadow: var(--shadow);
    }

    .nav-links.open {
        display: flex;
    }

    .menu-toggle {
        display: grid;
    }

    .hero-grid {
        grid-template-columns: 1fr;
    }

    .programmes-grid,
    .faculty-grid,
    .results-grid {
        grid-template-columns:
            repeat(2,1fr);
    }

    .facility-grid {
        grid-template-columns:
            repeat(2,1fr);
    }

    .steps {
        grid-template-columns:
            repeat(2,1fr);
    }

    .stats {
        grid-template-columns:
            repeat(2,1fr);
    }

    .contact-grid {
        grid-template-columns: 1fr;
    }

    .section-head {
        display: block;
    }

    .section-description {
        margin-top: 14px;
    }

    .cta {
        display: block;
    }

    .cta .btn {
        margin-top: 24px;
    }

    .footer {
        grid-template-columns:
            repeat(2,1fr);
    }
}


@media(max-width:600px) {

    .admission-nav {
        display: none;
    }

    .hero {
        padding-top: 65px;
    }

    .hero h1 {
        font-size: 3.4rem;
    }

    .learning-card {
        transform: none;
    }

    .floating-card {
        display: none;
    }

    .programmes-grid,
    .faculty-grid,
    .results-grid,
    .facility-grid,
    .steps {
        grid-template-columns: 1fr;
    }

    .stats {
        grid-template-columns:
            repeat(2,1fr);
    }

    .form-row {
        grid-template-columns: 1fr;
    }

    .testimonial {
        padding: 28px 20px;
    }

    .testimonial blockquote {
        font-size: 1.05rem;
    }

    .cta {
        padding: 32px;
    }

    .cta h2 {
        font-size: 2rem;
    }

    .footer {
        grid-template-columns: 1fr;
    }

    section {
        padding: 72px 0;
    }
}

</style>
</head>


<body>


<!-- =========================================================
     NAVIGATION
========================================================= -->

<nav>

<div class="container nav-inner">

<a href="#" class="logo-wrapper">

<div class="logo">
SS
</div>

<div class="logo-text">

SS Classes

<small>
Sadhguru Sai Classes
</small>

</div>

</a>


<div class="nav-links" id="navLinks">

<a href="#programmes">
Programmes
</a>

<a href="#faculty">
Faculty
</a>

<a href="#results">
Results
</a>

<a href="#campus">
Campus
</a>

<a href="#contact">
Contact
</a>

<a href="#faq">
FAQ
</a>

</div>


<div class="nav-actions">

<button
class="theme-toggle"
id="themeToggle"
aria-label="Toggle dark mode"
>
☾
</button>

<button
class="menu-toggle"
id="menuToggle"
aria-label="Open menu"
>
☰
</button>

<a
href="#admissions"
class="admission-nav"
>
Admissions
</a>

</div>

</div>

</nav>



<!-- =========================================================
     HERO
========================================================= -->

<header class="hero">

<div class="container">

<div class="hero-grid">


<div class="reveal">

<div class="badge">

<span class="online-dot"></span>

Admissions Open · Roorkee & Haridwar

</div>


<h1>

Learn deeply.

<br>

<span class="gradient">
Perform brilliantly.
</span>

</h1>


<p class="hero-text">

13+ years of disciplined teaching and
20,000+ students guided through Boards,
Olympiads, IIT-JEE, NEET, NDA and CUET.

<br><br>

Our approach is simple:

<strong>
understand the concept,
then master the problem.
</strong>

</p>


<div class="hero-buttons">

<a
href="#admissions"
class="btn btn-primary"
>
Start Your Journey →
</a>

<a
href="#programmes"
class="btn btn-secondary"
>
Explore Programmes
</a>

</div>

</div>



<!-- HERO VISUAL -->

<div class="hero-visual reveal">

<div class="glow"></div>


<div class="floating-card float-one">

🎯 Concept First

</div>


<div class="learning-card">

<div class="learning-content">

<div class="learning-label">
THE SS METHOD
</div>


<h2>

Concepts first.

<br>

Confidence follows.

</h2>


<p>

Small batches. Personal attention.
Weekly testing. Experienced faculty.

</p>


<div class="mini-stat">

<strong>
20,000+
</strong>

<span>
students guided
</span>

</div>


<div class="mini-stat">

<strong>
99.81%ile
</strong>

<span>
top 2026 JEE Maths percentile
listed on the institute site
</span>

</div>

</div>

</div>


<div class="floating-card float-two">

📈 Weekly Testing

</div>

</div>

</div>



<!-- STATS -->

<div class="stats reveal">

<div class="stat">

<div
class="stat-number counter"
data-target="13"
data-suffix="+"
>
0
</div>

<div class="stat-label">
Years of experience
</div>

</div>


<div class="stat">

<div
class="stat-number counter"
data-target="20000"
data-suffix="+"
>
0
</div>

<div class="stat-label">
Students guided
</div>

</div>


<div class="stat">

<div
class="stat-number counter"
data-target="500"
data-suffix="+"
>
0
</div>

<div class="stat-label">
Board toppers
</div>

</div>


<div class="stat">

<div
class="stat-number counter"
data-target="2"
data-suffix=""
>
0
</div>

<div class="stat-label">
Centres
</div>

</div>

</div>

</div>

</header>



<!-- =========================================================
     PROGRAMMES
========================================================= -->

<section id="programmes">

<div class="container">


<div class="section-head reveal">

<div>

<div class="eyebrow">
Programmes
</div>

<h2>
One foundation.
<br>
Many destinations.
</h2>

</div>


<p class="section-description">

Choose a programme based on your class,
academic stage and target examination.

</p>

</div>


<!-- FILTER -->

<div class="filter-buttons reveal">

<button
class="filter active"
data-filter="all"
>
All
</button>

<button
class="filter"
data-filter="school"
>
School
</button>

<button
class="filter"
data-filter="boards"
>
Boards
</button>

<button
class="filter"
data-filter="competitive"
>
Competitive
</button>

</div>


<div class="programmes-grid">


<!-- CARD 1 -->

<article
class="programme reveal"
data-category="school"
>

<div class="programme-icon">
01
</div>

<h3>
Foundation · Classes 1–8
</h3>

<p>

All subjects with emphasis on
strong fundamentals, numerical
confidence, curiosity and Olympiads.

</p>


<div class="tags">

<span class="tag">
All Subjects
</span>

<span class="tag">
Olympiads
</span>

<span class="tag">
School
</span>

</div>

</article>



<!-- CARD 2 -->

<article
class="programme reveal"
data-category="boards"
>

<div class="programme-icon">
02
</div>

<h3>
Secondary · Classes 9–10
</h3>

<p>

Mathematics and Science for boards
and Olympiads while developing the
foundation for higher studies.

</p>


<div class="tags">

<span class="tag">
Mathematics
</span>

<span class="tag">
Science
</span>

<span class="tag">
Boards
</span>

</div>

</article>



<!-- CARD 3 -->

<article
class="programme reveal"
data-category="competitive"
>

<div class="programme-icon">
03
</div>

<h3>
Senior · Classes 11–12
</h3>

<p>

Physics, Chemistry and Mathematics
with intensive preparation for
competitive examinations.

</p>


<div class="tags">

<span class="tag">
IIT-JEE
</span>

<span class="tag">
NEET
</span>

<span class="tag">
NDA
</span>

<span class="tag">
CUET
</span>

</div>

</article>



<!-- CARD 4 -->

<article
class="programme reveal"
data-category="competitive"
>

<div class="programme-icon">
04
</div>

<h3>
Dropper Programme
</h3>

<p>

Focused preparation for students
taking another attempt at their
target competitive examination.

</p>


<div class="tags">

<span class="tag">
JEE
</span>

<span class="tag">
NEET
</span>

<span class="tag">
Intensive
</span>

</div>

</article>



<!-- CARD 5 -->

<article
class="programme reveal"
data-category="school"
>

<div class="programme-icon">
05
</div>

<h3>
Olympiad Preparation
</h3>

<p>

Build problem-solving ability,
logical thinking and deeper
conceptual understanding.

</p>


<div class="tags">

<span class="tag">
Maths
</span>

<span class="tag">
Science
</span>

<span class="tag">
Olympiads
</span>

</div>

</article>



<!-- CARD 6 -->

<article
class="programme reveal"
data-category="boards"
>

<div class="programme-icon">
06
</div>

<h3>
Board Excellence
</h3>

<p>

Structured preparation, regular
tests and examination-oriented
practice for stronger board results.

</p>


<div class="tags">

<span class="tag">
Class 10
</span>

<span class="tag">
Class 12
</span>

<span class="tag">
Boards
</span>

</div>

</article>


</div>

</div>

</section>



<!-- =========================================================
     FACULTY
========================================================= -->

<section
class="dark-section"
id="faculty"
>

<div class="container">


<div class="section-head reveal">

<div>

<div class="eyebrow">
Faculty
</div>

<h2>
Teachers who know
<br>
the road.
</h2>

</div>


<p class="section-description">

Experienced faculty who guide students
through concepts, practice and
examination strategy.

</p>

</div>


<div class="faculty-grid">


<div class="teacher reveal">

<div class="teacher-avatar">
SS
</div>

<div>

<h3>
Saurabh Sir
</h3>

<small>
Mathematics · IIT Roorkee
<br>
Classes 9–12 & Droppers
</small>

</div>

</div>



<div class="teacher reveal">

<div class="teacher-avatar">
MS
</div>

<div>

<h3>
Manoj Sir
</h3>

<small>
Physics · Roorkee University
<br>
Classes 11–12 & Droppers
</small>

</div>

</div>



<div class="teacher reveal">

<div class="teacher-avatar">
AS
</div>

<div>

<h3>
Abhinav Sir
</h3>

<small>
Chemistry · IIT Roorkee
<br>
Classes 11–12 & Droppers
</small>

</div>

</div>



<div class="teacher reveal">

<div class="teacher-avatar">
TM
</div>

<div>

<h3>
Tanvi Ma'am
</h3>

<small>
Science · BTech
<br>
Classes 9–10
</small>

</div>

</div>



<div class="teacher reveal">

<div class="teacher-avatar">
CM
</div>

<div>

<h3>
Chavi Ma'am
</h3>

<small>
All Subjects · BSc MSc
<br>
Classes 6–8
</small>

</div>

</div>



<div class="teacher reveal">

<div class="teacher-avatar">
PM
</div>

<div>

<h3>
Pooja Ma'am
</h3>

<small>
All Subjects · MBA
<br>
Classes 1–5
</small>

</div>

</div>


</div>

</div>

</section>



<!-- =========================================================
     RESULTS
========================================================= -->

<section id="results">

<div class="container">


<div class="section-head reveal">

<div>

<div class="eyebrow">
Results
</div>

<h2>
Performance that
<br>
speaks.
</h2>

</div>


<p class="section-description">

Selected results displayed by SS Classes.
Always verify published results with
the institute before using them officially.

</p>

</div>


<div class="results-grid">


<div class="result-card reveal">

<div class="result-number">
99.81
</div>

<strong>
Suryansh Singh
</strong>

<p>
Maths percentile · 2026
</p>

</div>



<div class="result-card reveal">

<div class="result-number">
99.32
</div>

<strong>
Rachit Shandilya
</strong>

<p>
Maths percentile · 2026
</p>

</div>



<div class="result-card reveal">

<div class="result-number">
99.18
</div>

<strong>
Uday Vashisht
</strong>

<p>
Overall percentile · 2026
</p>

</div>


</div>

</div>

</section>



<!-- =========================================================
     FACILITIES
========================================================= -->

<section
class="facilities-section"
id="campus"
>

<div class="container">


<div class="section-head reveal">

<div>

<div class="eyebrow">
Campus
</div>

<h2>
Everything around
<br>
the learning.
</h2>

</div>


<p class="section-description">

A comfortable and student-focused
environment designed to keep
attention where it belongs.

</p>

</div>


<div class="facility-grid">


<div class="facility reveal">

<div class="facility-icon">
❄️
</div>

<strong>
Air-Conditioned Classrooms
</strong>

<span>
Comfortable classrooms throughout
the academic session.
</span>

</div>



<div class="facility reveal">

<div class="facility-icon">
🖥️
</div>

<strong>
Digital Classrooms
</strong>

<span>
Smart boards and projection systems
for clearer concepts.
</span>

</div>



<div class="facility reveal">

<div class="facility-icon">
🌐
</div>

<strong>
Live Google Meet Classes
</strong>

<span>
Join classes online with the
same faculty.
</span>

</div>



<div class="facility reveal">

<div class="facility-icon">
📹
</div>

<strong>
CCTV Surveillance
</strong>

<span>
Campus monitoring for a secure
learning environment.
</span>

</div>



<div class="facility reveal">

<div class="facility-icon">
💧
</div>

<strong>
Drinking Water
</strong>

<span>
Drinking water facilities
available for students.
</span>

</div>



<div class="facility reveal">

<div class="facility-icon">
🧼
</div>

<strong>
Maintained Washrooms
</strong>

<span>
Clean and maintained student
facilities.
</span>

</div>



<div class="facility reveal">

<div class="facility-icon">
📄
</div>

<strong>
Photocopy Facility
</strong>

<span>
In-house support for notes
and academic material.
</span>

</div>



<div class="facility reveal">

<div class="facility-icon">
🛵
</div>

<strong>
Parking
</strong>

<span>
Cycle and two-wheeler parking
available.
</span>

</div>


</div>

</div>

</section>



<!-- =========================================================
     TESTIMONIALS
========================================================= -->

<section class="testimonials-section">

<div class="container">


<div class="section-head reveal">

<div>

<div class="eyebrow">
Student Voice
</div>

<h2>
The experience
<br>
behind the result.
</h2>

</div>

</div>


<div class="testimonial-slider">


<!--
  Replace these placeholder testimonials
  with verified student/parent reviews.
-->

<div class="testimonial active">

<div class="stars">
★★★★★
</div>

<blockquote>

“Replace this text with a genuine
verified student testimonial from
SS Classes.”

</blockquote>

<div class="testimonial-name">
— Student · SS Classes
</div>

</div>



<div class="testimonial">

<div class="stars">
★★★★★
</div>

<blockquote>

“Add a real parent testimonial here
to make the website more trustworthy
and authentic.”

</blockquote>

<div class="testimonial-name">
— Parent · SS Classes
</div>

</div>



<div class="testimonial">

<div class="stars">
★★★★★
</div>

<blockquote>

“Use this section to highlight a
specific improvement in academics,
confidence or exam preparation.”

</blockquote>

<div class="testimonial-name">
— Student · SS Classes
</div>

</div>


</div>


<div class="slider-controls">

<button
class="slider-btn"
id="prevTestimonial"
>
←
</button>

<button
class="slider-btn"
id="nextTestimonial"
>
→
</button>

</div>

</div>

</section>



<!-- =========================================================
     ADMISSIONS
========================================================= -->

<section id="admissions">

<div class="container">


<div class="section-head reveal">

<div>

<div class="eyebrow">
Admissions
</div>

<h2>
Four steps from
<br>
enquiry to class.
</h2>

</div>


<p class="section-description">

A simple process to understand
the student's level and find
the appropriate programme.

</p>

</div>


<div class="steps">


<div class="step reveal">

<div class="step-number">
01
</div>

<h3>
Register
</h3>

<p>
Submit student and parent
details through the enquiry form.
</p>

</div>



<div class="step reveal">

<div class="step-number">
02
</div>

<h3>
Get Credentials
</h3>

<p>
Receive the necessary login
or registration information.
</p>

</div>



<div class="step reveal">

<div class="step-number">
03
</div>

<h3>
Counselling
</h3>

<p>
Discuss the student's level,
goals and appropriate batch.
</p>

</div>



<div class="step reveal">

<div class="step-number">
04
</div>

<h3>
Start Learning
</h3>

<p>
Begin offline classes or
join live online sessions.
</p>

</div>


</div>

</div>

</section>



<!-- =========================================================
     CONTACT / FORM
========================================================= -->

<section id="contact">

<div class="container">


<div class="contact-grid">


<div class="contact-info reveal">

<div class="eyebrow"
style="color:#93c5fd;">
Contact SS Classes
</div>

<h2>
Let's find the
right class for you.
</h2>

<p>

Have questions about courses,
batches, fees or admissions?
Send an enquiry and the team
can get in touch.

</p>


<div class="contact-item">

<strong>
📞 Phone / WhatsApp
</strong>

<span>
+91 93890 92962
</span>

</div>


<div class="contact-item">

<strong>
📍 Roorkee
</strong>

<span>
A54, Lane 2, Near Shiv Chowk,
Ramnagar, Roorkee,
Uttarakhand 247667
</span>

</div>


<div class="contact-item">

<strong>
📍 Haridwar
</strong>

<span>
Near Shivalik Junior High School,
Arya Nagar Chowk, Haridwar,
Uttarakhand 249401
</span>

</div>


</div>



<!-- FORM -->

<form
class="enquiry-form reveal"
id="enquiryForm"
>

<div class="form-row">


<div class="form-group">

<label>
Student Name
</label>

<input
type="text"
id="studentName"
placeholder="Enter student name"
required
>

</div>


<div class="form-group">

<label>
Parent Name
</label>

<input
type="text"
placeholder="Enter parent name"
required
>

</div>


</div>


<div class="form-row">


<div class="form-group">

<label>
Phone Number
</label>

<input
type="tel"
id="phone"
placeholder="10-digit mobile number"
pattern="[0-9]{10}"
required
>

</div>


<div class="form-group">

<label>
Class
</label>

<select required>

<option value="">
Select class
</option>

<option>
Class 1–5
</option>

<option>
Class 6–8
</option>

<option>
Class 9
</option>

<option>
Class 10
</option>

<option>
Class 11
</option>

<option>
Class 12
</option>

<option>
Dropper
</option>

</select>

</div>


</div>


<div class="form-group">

<label>
Interested Programme
</label>

<select required>

<option value="">
Select programme
</option>

<option>
Foundation
</option>

<option>
Boards
</option>

<option>
IIT-JEE
</option>

<option>
NEET
</option>

<option>
NDA
</option>

<option>
CUET
</option>

<option>
Olympiad
</option>

</select>

</div>


<div class="form-group">

<label>
Message
</label>

<textarea
placeholder="Tell us what you would like to know..."
></textarea>

</div>


<button
type="submit"
class="btn btn-primary"
style="border:none;width:100%;"
>
Send Enquiry →
</button>


<div
class="form-success"
id="formSuccess"
>

Your enquiry has been prepared.
Connect through WhatsApp to send it to SS Classes.

</div>

</form>

</div>


<!-- MAP -->

<div class="map-wrapper reveal">

<iframe
src="https://www.google.com/maps?q=Roorkee,Uttarakhand&output=embed"
loading="lazy"
allowfullscreen
>
</iframe>

</div>

</div>

</section>



<!-- =========================================================
     FAQ
========================================================= -->

<section id="faq">

<div class="container">


<div class="section-head">

<div>

<div class="eyebrow">
FAQ
</div>

<h2>
Questions,
<br>
answered.
</h2>

</div>

</div>


<div class="faq">


<details>

<summary>
Which classes does SS Classes teach?
</summary>

<p>

SS Classes offers programmes from
Classes 1–12 and also has programmes
for droppers and competitive
examination preparation.

</p>

</details>



<details>

<summary>
Which competitive examinations
are covered?
</summary>

<p>

The programmes listed by SS Classes
include IIT-JEE, NEET, NDA, CUET
and Olympiad preparation.

</p>

</details>



<details>

<summary>
Are online classes available?
</summary>

<p>

The institute's website states that
programmes are available live through
Google Meet with the same faculty.

</p>

</details>



<details>

<summary>
Where are the centres located?
</summary>

<p>

SS Classes has centres in Roorkee
and Haridwar, Uttarakhand.

</p>

</details>



<details>

<summary>
How can I enquire about admission?
</summary>

<p>

Use the enquiry form above or contact
SS Classes directly through the
WhatsApp button.

</p>

</details>


</div>

</div>

</section>



<!-- =========================================================
     FINAL CTA
========================================================= -->

<section>

<div class="container">

<div class="cta reveal">


<div>

<div
class="eyebrow"
style="color:#bfdbfe;"
>
Ready when you are
</div>

<h2>
Give your preparation
<br>
a stronger direction.
</h2>

<p>
Talk to SS Classes about the
right programme and batch.
</p>

</div>


<a
href="https://wa.me/919389092962"
target="_blank"
rel="noopener"
class="btn"
>
💬 WhatsApp SS Classes
</a>


</div>

</div>

</section>



<!-- =========================================================
     FOOTER
========================================================= -->

<footer>

<div class="container">


<div class="footer">


<div>

<h3>
SS Classes
</h3>

<p>
Sadhguru Sai Classes
</p>

<p>
Concept-first coaching for
students who want to understand,
practice and perform.
</p>

</div>


<div>

<h3>
Explore
</h3>

<div class="footer-links">

<a href="#programmes">
Programmes
</a>

<a href="#faculty">
Faculty
</a>

<a href="#results">
Results
</a>

<a href="#campus">
Campus
</a>

</div>

</div>


<div>

<h3>
Contact
</h3>

<div class="footer-links">

<a href="#contact">
Enquiry
</a>

<a href="https://wa.me/919389092962">
WhatsApp
</a>

<a href="#admissions">
Admissions
</a>

</div>

</div>


</div>


<div class="copyright">

© 2026 SS Classes · Sadhguru Sai Classes.
All rights reserved.

</div>


</div>

</footer>



<!-- =========================================================
     JAVASCRIPT
========================================================= -->

<script>


/* =========================================================
   MOBILE MENU
========================================================= */

const menuToggle =
    document.getElementById("menuToggle");

const navLinks =
    document.getElementById("navLinks");


menuToggle.addEventListener(
    "click",
    () => {

        navLinks.classList.toggle("open");

    }
);


document
    .querySelectorAll(".nav-links a")
    .forEach(link => {

        link.addEventListener(
            "click",
            () => {

                navLinks.classList.remove(
                    "open"
                );

            }
        );

    });



/* =========================================================
   DARK MODE
========================================================= */

const themeToggle =
    document.getElementById("themeToggle");


const savedTheme =
    localStorage.getItem("ss-theme");


if (savedTheme === "dark") {

    document.body.classList.add(
        "dark-mode"
    );

    themeToggle.textContent = "☀";

}


themeToggle.addEventListener(
    "click",
    () => {

        document.body.classList.toggle(
            "dark-mode"
        );


        const dark =
            document.body.classList.contains(
                "dark-mode"
            );


        themeToggle.textContent =
            dark ? "☀" : "☾";


        localStorage.setItem(
            "ss-theme",
            dark ? "dark" : "light"
        );

    }
);



/* =========================================================
   SCROLL REVEAL
========================================================= */

const revealObserver =
    new IntersectionObserver(

        entries => {

            entries.forEach(entry => {

                if (
                    entry.isIntersecting
                ) {

                    entry.target.classList.add(
                        "visible"
                    );

                    revealObserver.unobserve(
                        entry.target
                    );

                }

            });

        },

        {
            threshold: .08
        }

    );


document
    .querySelectorAll(".reveal")
    .forEach(element => {

        revealObserver.observe(
            element
        );

    });



/* =========================================================
   ANIMATED COUNTERS
========================================================= */

const counters =
    document.querySelectorAll(
        ".counter"
    );


let countersStarted = false;


function animateCounters() {

    if (countersStarted) return;

    countersStarted = true;


    counters.forEach(counter => {

        const target =
            Number(
                counter.dataset.target
            );

        const suffix =
            counter.dataset.suffix || "";


        let current = 0;

        const duration = 1500;

        const start =
            performance.now();


        function update(time) {

            const progress =
                Math.min(
                    (time - start) /
                    duration,
                    1
                );


            const eased =
                1 -
                Math.pow(
                    1 - progress,
                    3
                );


            current =
                Math.floor(
                    eased * target
                );


            counter.textContent =
                current.toLocaleString() +
                suffix;


            if (progress < 1) {

                requestAnimationFrame(
                    update
                );

            }

        }


        requestAnimationFrame(
            update
        );

    });

}


const statsSection =
    document.querySelector(".stats");


const counterObserver =
    new IntersectionObserver(

        entries => {

            if (
                entries[0].isIntersecting
            ) {

                animateCounters();

                counterObserver.disconnect();

            }

        },

        {
            threshold: .3
        }

    );


counterObserver.observe(
    statsSection
);



/* =========================================================
   PROGRAMME FILTER
========================================================= */

const filterButtons =
    document.querySelectorAll(
        ".filter"
    );


const programmes =
    document.querySelectorAll(
        ".programme"
    );


filterButtons.forEach(button => {

    button.addEventListener(
        "click",
        () => {

            filterButtons.forEach(btn => {

                btn.classList.remove(
                    "active"
                );

            });


            button.classList.add(
                "active"
            );


            const filter =
                button.dataset.filter;


            programmes.forEach(programme => {

                if (
                    filter === "all" ||
                    programme.dataset.category === filter
                ) {

                    programme.classList.remove(
                        "hidden"
                    );

                } else {

                    programme.classList.add(
                        "hidden"
                    );

                }

            });

        }
    );

});



/* =========================================================
   TESTIMONIAL SLIDER
========================================================= */

const testimonials =
    document.querySelectorAll(
        ".testimonial"
    );


let testimonialIndex = 0;


function showTestimonial(index) {

    testimonials.forEach(
        testimonial => {

            testimonial.classList.remove(
                "active"
            );

        }
    );


    testimonials[index]
        .classList.add(
            "active"
        );

}


document
    .getElementById(
        "nextTestimonial"
    )
    .addEventListener(
        "click",
        () => {

            testimonialIndex =
                (
                    testimonialIndex + 1
                ) %
                testimonials.length;


            showTestimonial(
                testimonialIndex
            );

        }
    );


document
    .getElementById(
        "prevTestimonial"
    )
    .addEventListener(
        "click",
        () => {

            testimonialIndex =
                (
                    testimonialIndex -
                    1 +
                    testimonials.length
                ) %
                testimonials.length;


            showTestimonial(
                testimonialIndex
            );

        }
    );



/* =========================================================
   AUTO TESTIMONIAL ROTATION
========================================================= */

setInterval(
    () => {

        testimonialIndex =
            (
                testimonialIndex + 1
            ) %
            testimonials.length;


        showTestimonial(
            testimonialIndex
        );

    },

    6000
);



/* =========================================================
   ENQUIRY FORM
========================================================= */

const enquiryForm =
    document.getElementById(
        "enquiryForm"
    );


const formSuccess =
    document.getElementById(
        "formSuccess"
    );


enquiryForm.addEventListener(
    "submit",
    event => {

        event.preventDefault();


        const name =
            document.getElementById(
                "studentName"
            ).value;


        const phone =
            document.getElementById(
                "phone"
            ).value;


        if (
            !name ||
            !phone
        ) {

            return;

        }


        /*
          This is a FRONT-END demo.

          For a real website, connect the form
          to your backend, Formspree, Firebase,
          Supabase, Google Forms, etc.
        */


        formSuccess.style.display =
            "block";


        const message =
            encodeURIComponent(
                `Hello SS Classes,

I am enquiring about admission.

Student Name: ${name}
Phone: ${phone}

Please share the available programmes and batch details.`
            );


        setTimeout(
            () => {

                window.open(
                    `https://wa.me/919389092962?text=${message}`,
                    "_blank"
                );

            },

            700
        );

    }
);



/* =========================================================
   NAVBAR SCROLL EFFECT
========================================================= */

window.addEventListener(
    "scroll",
    () => {

        const nav =
            document.querySelector("nav");


        if (
            window.scrollY > 15
        ) {

            nav.style.boxShadow =
                "0 8px 30px rgba(15,23,42,.07)";

        } else {

            nav.style.boxShadow =
                "none";

        }

    }
);

</script>

</body>
</html>
