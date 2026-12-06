<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const services = [
  {
    number: '01',
    title: 'Data privacy',
    description:
      'Make privacy part of how you work, from data protection assessments to policies your team can actually use.',
    link: 'Explore privacy',
    href: '#contact',
  },
  {
    number: '02',
    title: 'Cybersecurity',
    description:
      'Understand your risks, strengthen your defences, and prepare your people to respond with confidence.',
    link: 'Explore security',
    href: '#contact',
  },
  {
    number: '03',
    title: 'Advisory & training',
    description:
      'Give your leaders and teams the clarity and practical skills to make security everyone’s responsibility.',
    link: 'Build your capability',
    href: '#contact',
  },
]

const insights = [
  {
    category: 'DATA PRIVACY',
    date: 'A practical guide',
    title: 'Building a privacy-first culture, one decision at a time',
    href: '#contact',
    tone: 'insight-card--mint',
    mark: '01',
  },
  {
    category: 'CYBERSECURITY',
    date: 'For growing teams',
    title: 'The security essentials every African business should know',
    href: '#contact',
    tone: 'insight-card--peach',
    mark: '02',
  },
  {
    category: 'GOOD GOVERNANCE',
    date: 'A better starting point',
    title: 'Turning compliance into a real competitive advantage',
    href: '#contact',
    tone: 'insight-card--lavender',
    mark: '03',
  },
]
</script>

<template>
  <header class="site-header">
    <a class="brand" href="#home" aria-label="Cypher360 Africa home" @click="menuOpen = false">
      <span class="brand-mark" aria-hidden="true">
        <svg viewBox="0 0 36 36" fill="none">
          <path d="M18 3.5 31 11v14L18 32.5 5 25V11L18 3.5Z" />
          <path d="M22.8 12.6a7 7 0 1 0 0 10.8M23 18h8" />
          <path d="M27.5 14.5v7" />
        </svg>
      </span>
      <span class="brand-name">cypher<span>360</span><small>AFRICA</small></span>
    </a>

    <button
      class="menu-toggle"
      type="button"
      :aria-expanded="menuOpen"
      aria-controls="primary-navigation"
      aria-label="Toggle navigation"
      @click="menuOpen = !menuOpen"
    >
      <span></span>
      <span></span>
    </button>

    <nav id="primary-navigation" class="main-nav" :class="{ 'main-nav--open': menuOpen }">
      <a href="#services" @click="menuOpen = false">What we do</a>
      <a href="#about" @click="menuOpen = false">Who we are</a>
      <a href="#insights" @click="menuOpen = false">Insights</a>
      <a class="nav-cta" href="#contact" @click="menuOpen = false">
        Let’s talk <span aria-hidden="true">↗</span>
      </a>
    </nav>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="hero-grid">
        <div class="hero-copy">
          <p class="eyebrow"><span class="status-dot"></span> YOUR TRUSTED DIGITAL PARTNER</p>
          <h1>Protect what<br />moves you<span class="hero-period">.</span></h1>
          <p class="hero-description">
            Helping African organisations protect their data, strengthen their security, and grow
            with confidence.
          </p>
          <div class="hero-actions">
            <a class="button button--lime" href="#contact">
              Let’s work together <span aria-hidden="true">↗</span>
            </a>
            <a class="text-link text-link--light" href="#services">
              Discover what we do <span aria-hidden="true">↓</span>
            </a>
          </div>
          <div class="hero-footnote">
            <span class="footnote-line"></span>
            <span>Privacy. Security. Trust.</span>
          </div>
        </div>

        <div class="hero-art" aria-label="Illustration representing connected, secure digital systems" role="img">
          <div class="art-orbit art-orbit--outer"></div>
          <div class="art-orbit art-orbit--inner"></div>
          <div class="art-sun"></div>
          <div class="art-cross art-cross--one"></div>
          <div class="art-cross art-cross--two"></div>
          <div class="art-core">
            <svg viewBox="0 0 160 180" fill="none" aria-hidden="true">
              <path
                d="m75 11 56 21-4 49c-2 39-21 65-48 83-27-15-47-39-53-77l-8-49 57-27Z"
                fill="currentColor"
                fill-opacity=".08"
                stroke="currentColor"
                stroke-width="2"
              />
              <path d="M57 89 72 104l34-36" stroke="currentColor" stroke-width="5" stroke-linecap="round" stroke-linejoin="round" />
              <circle cx="80" cy="87" r="52" stroke="currentColor" stroke-opacity=".18" />
            </svg>
          </div>
          <div class="art-label art-label--top">
            <span class="label-pulse"></span>
            <span>SECURE BY DESIGN</span>
          </div>
          <div class="art-label art-label--bottom">
            <span class="label-number">360°</span>
            <span>THINKING AHEAD</span>
          </div>
          <div class="art-coordinate">01°17′S<br />36°49′E</div>
        </div>

        <div class="hero-bottom">
          <span>BUILT FOR AFRICA. READY FOR WHAT’S NEXT.</span>
          <span class="scroll-hint">SCROLL TO EXPLORE <span aria-hidden="true">↓</span></span>
        </div>
      </div>
    </section>

    <section id="about" class="intro section-wrap">
      <div class="section-kicker"><span>01</span> A SAFER DIGITAL FUTURE</div>
      <div class="intro-content">
        <h2>Make trust your<br /><span>strongest advantage.</span></h2>
        <div class="intro-aside">
          <p>
            Your data and your people deserve more than a checklist. We bring privacy, cybersecurity,
            and clear thinking together to help your organisation move forward, securely.
          </p>
          <a class="text-link" href="#contact">Get to know us <span aria-hidden="true">↗</span></a>
        </div>
      </div>
      <div class="intro-rule">
        <span>LOCAL KNOWLEDGE</span>
        <span>GLOBAL PERSPECTIVE</span>
        <span>PEOPLE-FIRST APPROACH</span>
      </div>
    </section>

    <section id="services" class="services section-wrap">
      <div class="section-heading">
        <div>
          <div class="section-kicker"><span>02</span> HOW WE HELP</div>
          <h2>Clarity for a<br /><span>complex world.</span></h2>
        </div>
        <p>Practical expertise for the challenges shaping your digital future.</p>
      </div>
      <div class="service-list">
        <article v-for="service in services" :key="service.number" class="service-item">
          <span class="service-number">{{ service.number }}</span>
          <div class="service-copy">
            <h3>{{ service.title }}</h3>
            <p>{{ service.description }}</p>
          </div>
          <a class="service-link" :href="service.href" :aria-label="service.link">
            <span>{{ service.link }}</span><span class="service-arrow" aria-hidden="true">↗</span>
          </a>
        </article>
      </div>
    </section>

    <section class="statement">
      <div class="statement-inner">
        <span class="statement-mark" aria-hidden="true">“</span>
        <p>When people trust how you protect their data, <span>your business can go further.</span></p>
        <span class="statement-caption">THAT’S THE CYPHER360 PERSPECTIVE</span>
      </div>
    </section>

    <section id="insights" class="insights section-wrap">
      <div class="section-heading insights-heading">
        <div>
          <div class="section-kicker"><span>03</span> FROM OUR DESK</div>
          <h2>Ideas for a safer<br /><span>digital tomorrow.</span></h2>
        </div>
        <a class="text-link" href="#contact">Explore all insights <span aria-hidden="true">↗</span></a>
      </div>
      <div class="insight-grid">
        <article v-for="insight in insights" :key="insight.mark" class="insight-card">
          <a class="insight-art" :class="insight.tone" :href="insight.href">
            <span class="insight-art-label">{{ insight.category }}</span>
            <span class="insight-art-mark">{{ insight.mark }}</span>
            <span class="insight-art-arrow" aria-hidden="true">↗</span>
          </a>
          <div class="insight-meta"><span>{{ insight.category }}</span><span>{{ insight.date }}</span></div>
          <h3><a :href="insight.href">{{ insight.title }}</a></h3>
        </article>
      </div>
    </section>

    <section id="contact" class="contact">
      <div class="contact-inner">
        <div class="section-kicker section-kicker--light"><span>04</span> START A CONVERSATION</div>
        <div class="contact-content">
          <h2>Let’s make your<br />next move <span>secure.</span></h2>
          <div class="contact-aside">
            <p>Big plans, pressing questions, or just figuring out where to start? We’re here.</p>
            <a class="button button--lime" href="mailto:hello@cypher360africa.com">
              hello@cypher360africa.com <span aria-hidden="true">↗</span>
            </a>
          </div>
        </div>
        <div class="contact-decoration" aria-hidden="true">C360</div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <a class="brand brand--footer" href="#home" aria-label="Cypher360 Africa home">
      <span class="brand-mark" aria-hidden="true">
        <svg viewBox="0 0 36 36" fill="none">
          <path d="M18 3.5 31 11v14L18 32.5 5 25V11L18 3.5Z" />
          <path d="M22.8 12.6a7 7 0 1 0 0 10.8M23 18h8" />
          <path d="M27.5 14.5v7" />
        </svg>
      </span>
      <span class="brand-name">cypher<span>360</span><small>AFRICA</small></span>
    </a>
    <p>Privacy. Security. Trust.</p>
    <span class="copyright">© {{ new Date().getFullYear() }} CYPHER360 AFRICA</span>
  </footer>
</template>
