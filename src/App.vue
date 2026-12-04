<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { ArrowDown, ArrowUpRight, BadgeCheck, BriefcaseBusiness, Code2, FileText, GraduationCap } from '@lucide/vue'
import portfolio from '../data.json'

const degrees = portfolio.training.filter((item) => item.icon !== 'badge-check')
const certificates = portfolio.training.filter((item) => item.icon === 'badge-check')

const roles = ['Desarrollador Full-Stack', 'Ingeniero de Software', 'Creador de producto']
const activeRole = ref(0)
const typedRole = ref('')
let timer
let wordTimer

const typeRole = () => {
  const word = roles[activeRole.value]
  typedRole.value = word.slice(0, typedRole.value.length + 1)
  if (typedRole.value.length === word.length) {
    wordTimer = window.setTimeout(() => {
      activeRole.value = (activeRole.value + 1) % roles.length
      typedRole.value = ''
      typeRole()
    }, 1800)
  } else {
    timer = window.setTimeout(typeRole, 72)
  }
}

onMounted(() => {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    typedRole.value = roles[0]
  } else {
    typeRole()
  }
})

onUnmounted(() => {
  window.clearTimeout(timer)
  window.clearTimeout(wordTimer)
})
</script>

<template>
  <div class="site-shell">
    <header class="topbar">
      <a class="brand" href="#inicio" aria-label="Ir al inicio">portfolio<span>.</span></a>
      <nav aria-label="Navegación principal">
        <a href="#perfil">Sobre mí</a>
        <a href="#proyectos">Proyectos</a>
        <a href="#habilidades">Habilidades</a>
        <a href="#certificados">Certificados</a>
      </nav>
      <a class="header-contact" :href="`mailto:${portfolio.media.email}`">Hablemos <ArrowUpRight :size="15" aria-hidden="true" /></a>
    </header>

    <main>
      <section id="inicio" class="hero" aria-labelledby="hero-title">
        <div class="hero-copy">
          <p class="eyebrow"><span class="status-dot" aria-hidden="true"></span> Disponible para nuevos proyectos</p>
          <h1 id="hero-title">Creo experiencias digitales que dejan huella.</h1>
          <p class="hero-text">Graduado en Ingeniería del Software especializado en convertir ideas complejas en productos web y móviles claros, robustos y humanos.</p>
          <div class="hero-actions">
            <a class="button button-primary" href="#proyectos">Ver proyectos <ArrowDown :size="15" aria-hidden="true" /></a>
          </div>
          <p class="role-line" aria-live="polite"><span class="role-prefix">/</span> {{ typedRole }}<span class="cursor" aria-hidden="true"></span></p>
        </div>
        <div class="hero-aside" aria-label="Presentación">
          <div class="portrait-mark" aria-hidden="true"><Code2 :size="42" :stroke-width="1.4" /></div>
          <p class="hero-note">Diseño y desarrollo<br /><strong>con intención.</strong></p>
          <span class="hero-index">01 / 04</span>
        </div>
      </section>

      <section id="perfil" class="intro-band" aria-labelledby="profile-title">
        <p class="section-label">01 — Perfil</p>
        <div>
          <p id="profile-title" class="intro-title"><span>{{ portfolio.name }}</span> <span class="muted">/</span> <span>{{ portfolio.skill.split(' | ')[0] }}</span></p>
          <p class="intro-copy">{{ portfolio.about }}</p>
        </div>
      </section>

      <section id="proyectos" class="content-section projects-section" aria-labelledby="projects-title">
        <div class="section-heading">
          <div>
            <p class="section-label">02 — Trabajo seleccionado</p>
            <h2 id="projects-title">Proyectos recientes</h2>
          </div>
          <p class="section-caption">Una selección de ideas convertidas<br />en experiencias funcionales.</p>
        </div>
        <div class="project-grid">
          <article v-for="(project, index) in portfolio.projects" :key="project.title" class="project-card">
            <span class="project-number">0{{ index + 1 }}</span>
            <p class="project-kind">{{ project.subtitle }}</p>
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
            <div class="tag-list" aria-label="Tecnologías utilizadas">
              <span v-for="technology in project.technologies" :key="technology.name" class="tech-tag">
                <i :class="['tech-icon', technology.icon]" :title="technology.name" aria-hidden="true"></i>
                {{ technology.name }}
              </span>
            </div>
            <div class="project-links">
              <a v-if="project.demo" class="project-link project-link-demo" :href="project.demo" target="_blank" rel="noreferrer">
                Probar demo sin registro <ArrowUpRight :size="15" aria-hidden="true" />
              </a>
              <a v-if="project.github" class="project-link" :href="project.github" target="_blank" rel="noreferrer">
                Ver repositorio <ArrowUpRight :size="15" aria-hidden="true" />
              </a>
            </div>
          </article>
        </div>
      </section>

      <section id="habilidades" class="skills-section" aria-labelledby="skills-title">
        <div>
          <p class="section-label">03 — Herramientas</p>
          <h2 id="skills-title">Lo que manejo</h2>
        </div>
        <div class="skills-list">
          <span v-for="technology in portfolio.technologies" :key="technology.name" class="skill">
            <i :class="['tech-icon', technology.icon]" :title="technology.name" aria-hidden="true"></i>
            {{ technology.name }}
          </span>
        </div>
      </section>

      <section id="certificados" class="content-section credentials-section" aria-labelledby="credentials-title">
        <div class="section-heading">
          <div>
            <p class="section-label">04 — Formación</p>
            <h2 id="credentials-title">Certificados y titulaciones</h2>
          </div>
          <p class="section-caption">Lo que he estudiado<br />y lo que sigo aprendiendo.</p>
        </div>
        <div class="credential-grid">
          <article v-for="item in degrees" :key="item.title" class="credential-card">
            <GraduationCap class="credential-icon" :size="22" :stroke-width="1.6" aria-hidden="true" />
            <p class="project-kind">{{ item.date }}</p>
            <h3>{{ item.subtitle }}</h3>
            <p class="credential-issuer">{{ item.title }}</p>
            <p>{{ item.description }}</p>
          </article>
          <article v-for="item in certificates" :key="item.title" class="credential-card">
            <BadgeCheck class="credential-icon" :size="22" :stroke-width="1.6" aria-hidden="true" />
            <p class="project-kind">{{ item.subtitle }}</p>
            <h3>{{ item.title }}</h3>
            <p>{{ item.description }}</p>
            <a v-if="item.certificate" class="project-link" :href="item.certificate" target="_blank" rel="noreferrer">
              Ver certificado <ArrowUpRight :size="15" aria-hidden="true" />
            </a>
          </article>
        </div>
      </section>

      <section id="contacto" class="contact-section" aria-labelledby="contact-title">
        <div>
          <p class="eyebrow">¿Hablamos?</p>
          <h2 id="contact-title">Hagamos algo<br /><em>que importe.</em></h2>
        </div>
        <div class="contact-details">
          <p>Si tienes una idea, un reto o simplemente quieres saludar, mi bandeja está abierta.</p>
          <a class="email-link" :href="`mailto:${portfolio.media.email}`">{{ portfolio.media.email }} <ArrowUpRight :size="18" aria-hidden="true" /></a>
          <div class="social-links">
            <a class="social-link" :href="portfolio.media.github" target="_blank" rel="noreferrer">
              <Code2 :size="18" :stroke-width="1.7" aria-hidden="true" />
              GitHub
            </a>
            <a class="social-link" :href="portfolio.media.likedin" target="_blank" rel="noreferrer">
              <BriefcaseBusiness :size="18" :stroke-width="1.7" aria-hidden="true" />
              LinkedIn
            </a>
            <a class="social-link" :href="portfolio.media.cv" target="_blank" rel="noreferrer">
              <FileText :size="18" :stroke-width="1.7" aria-hidden="true" />
              CV
            </a>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer">
      <span>Construido con curiosidad y código.</span>
      <span>© {{ new Date().getFullYear() }} {{ portfolio.name }}</span>
    </footer>
  </div>
</template>
