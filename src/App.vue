<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'

const resumeOpen = ref(false)
const resumeUrl = '/pdf/resume.pdf'

function openResume() {
  resumeOpen.value = true
}

function closeResume() {
  resumeOpen.value = false
}

function onResumeKeydown(event) {
  if (event.key === 'Escape') {
    closeResume()
  }
}

onMounted(() => {
  window.addEventListener('keydown', onResumeKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', onResumeKeydown)
})

const projects = [
  {
    title: 'Project One',
    description: 'A web application focused on clean UI and responsive design.',
    tags: ['Vue', 'Tailwind'],
  },
  {
    title: 'Project Two',
    description: 'An API-driven dashboard with real-time data visualization.',
    tags: ['JavaScript', 'REST API'],
  },
  {
    title: 'Project Three',
    description: 'A personal tool that streamlines everyday workflows.',
    tags: ['Node.js', 'SQLite'],
  },
]

const skills = ['HTML & CSS', 'JavaScript', 'Vue.js', 'Tailwind CSS', 'Git', 'Responsive Design']

const experience = [
  {
    period: 'Aug – Sep 2022',
    role: 'PHP Developer (Laravel)',
    company: 'Unijaya Resources Sdn Bhd',
  },
  {
    period: 'Oct 2022 – Mar 2023',
    role: 'Associate Technical Consultant',
    company: 'SecureKi Sdn Bhd',
  },
  {
    period: 'May 2023 – Apr 2025',
    role: 'Analyst Programmer',
    company: 'Fintos Venture Group Sdn Bhd',
  },
  {
    period: 'May 2025 – Apr 2026',
    role: 'Software Developer',
    company: 'Datakraf Solution',
  },
]

const contactEmail = 'Amirhafidz21@gmail.com'

const socialLinks = [
  {
    label: 'GitHub',
    handle: 'github.com/AmirHafidz',
    href: 'https://github.com/AmirHafidz',
    icon: '/icons/github.png',
  },
  {
    label: 'LinkedIn',
    handle: '/in/amir-hafidz',
    href: 'https://linkedin.com/in/amir-hafidz',
    icon: '/icons/linkedin.png',
  },
  { label: 'Twitter / X', handle: '@your-handle', href: 'https://x.com/' },
]
</script>

<template>
  <div class="app-surface min-h-screen bg-brand-dark text-brand-pale">
    <Navbar />

    <main>
      <!-- Hero -->
      <section id="home" class="flex min-h-screen items-center px-6 pt-28">
        <div class="mx-auto flex w-full max-w-6xl flex-col items-center text-center">
          <a
            href="#projects"
            class="group inline-flex items-center gap-2 rounded-full border border-brand/30 bg-brand-dark/40 px-4 py-2 text-xs font-medium text-brand-pale/90 backdrop-blur transition hover:border-brand-light/60"
          >
            <span class="rounded-full bg-brand/25 px-2 py-1 text-[11px] font-semibold tracking-wide text-brand-light">
              New
            </span>
            <span class="text-brand-pale/80">AI Chatbots and Agents Repo</span>
            <span class="text-brand-pale/50 transition group-hover:text-brand-light">↗</span>
          </a>

          <h1 class="mt-10 text-5xl font-semibold tracking-tight text-brand-pale sm:text-6xl lg:text-7xl">
            AMIR HAFIDZ
          </h1>
          <p class="mt-5 text-sm font-medium uppercase tracking-[0.35em] text-brand-light">
            Gen AI Development
          </p>

          <div class="mt-10 flex flex-wrap items-center justify-center gap-3">
            <a
              href="#projects"
              class="inline-flex items-center gap-2 rounded-full bg-brand-pale px-6 py-3 text-sm font-semibold text-brand-dark transition hover:bg-brand-pale/90"
            >
              <span
                class="inline-flex h-8 w-8 items-center justify-center rounded-full bg-brand-dark text-brand-pale"
                aria-hidden="true"
              >
                ⚡
              </span>
              Explore Work
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 rounded-full border border-brand/30 bg-brand-dark/40 px-6 py-3 text-sm font-semibold text-brand-pale backdrop-blur transition hover:border-brand-light/60"
            >
              Contact Me <span aria-hidden="true">→</span>
            </a>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="border-t border-brand/30 px-6 py-24">
        <div class="mx-auto max-w-6xl">
          <div class="grid items-start gap-12 lg:grid-cols-[1fr_minmax(0,340px)] lg:gap-16">
            <div>
              <h2 class="text-3xl font-bold text-brand-pale">About</h2>
              <p class="mt-4 text-brand-pale/70 leading-relaxed">
                I am a Full Stack Developer who is still in the learning process and continuously striving
                to grow to a higher level in the field of technology and system development. I am someone who
                enjoys exploring new things, learns quickly, and has a strong passion for the IT world, especially
                in web development, backend, frontend, as well as cloud and server technologies.
              </p>

              <div class="mt-12">
                <h3 class="text-sm font-medium uppercase tracking-widest text-brand-light">Skills</h3>
                <ul class="mt-6 flex flex-wrap gap-3">
                  <li
                    v-for="skill in skills"
                    :key="skill"
                    class="rounded-full border border-brand/40 bg-brand-deeper/80 px-4 py-2 text-sm text-brand-pale/85"
                  >
                    {{ skill }}
                  </li>
                </ul>
              </div>
            </div>

            <div class="mx-auto w-full max-w-xs sm:max-w-sm lg:mx-0 lg:max-w-none lg:self-start">
              <img
                src="/images/DSC_8358.JPG"
                alt="Amir Hafidz"
                class="w-full object-cover object-top"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Experience -->
      <section id="experience" class="border-t border-brand/30 px-6 py-24">
        <div class="mx-auto max-w-6xl">
          <h2 class="text-3xl font-bold text-brand-pale">Experience</h2>
          <p class="mt-4 max-w-2xl text-brand-pale/70">
            My professional journey across software development and technical consulting.
          </p>

          <ol class="relative mt-12 space-y-8 border-l border-brand/30 pl-8">
            <li
              v-for="job in experience"
              :key="`${job.period}-${job.company}`"
              class="relative"
            >
              <span
                class="absolute -left-[2.125rem] top-1.5 h-3 w-3 rounded-full border-2 border-brand-light bg-brand-dark"
                aria-hidden="true"
              />
              <p class="text-sm font-medium uppercase tracking-widest text-brand-light">
                {{ job.period }}
              </p>
              <h3 class="mt-2 text-lg font-semibold text-brand-pale">{{ job.role }}</h3>
              <p class="mt-1 text-brand-pale/70">{{ job.company }}</p>
            </li>
          </ol>
        </div>
      </section>

      <!-- Projects -->
      <section id="projects" class="border-t border-brand/30 px-6 py-24">
        <div class="mx-auto max-w-6xl">
          <h2 class="text-3xl font-bold text-brand-pale">Projects</h2>
          <p class="mt-4 max-w-2xl text-brand-pale/70">
            A selection of work I've built. Replace these placeholders with your real projects.
          </p>

          <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <article
              v-for="project in projects"
              :key="project.title"
              class="rounded-xl border border-brand/30 bg-brand-deeper/60 p-6 transition hover:border-brand-light/50"
            >
              <h3 class="text-lg font-semibold text-brand-pale">{{ project.title }}</h3>
              <p class="mt-3 text-sm text-brand-pale/70">{{ project.description }}</p>
              <ul class="mt-4 flex flex-wrap gap-2">
                <li
                  v-for="tag in project.tags"
                  :key="tag"
                  class="rounded-md bg-brand/25 px-2 py-1 text-xs font-medium text-brand-light"
                >
                  {{ tag }}
                </li>
              </ul>
            </article>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="border-t border-brand/30 px-6 py-24 lg:min-h-[calc(100vh-5rem)] lg:py-32">
        <div class="mx-auto max-w-6xl">
          <div class="grid gap-16 lg:grid-cols-2 lg:gap-24">
            <div>
              <h2 class="mt-8 text-4xl font-semibold leading-[1.15] tracking-tight text-brand-pale sm:text-5xl lg:text-6xl">
                Let's build<br />
                something <span class="text-brand-light">great.</span>
              </h2>

              <p class="mt-8 max-w-md text-base leading-relaxed text-brand-pale/70">
                I'm always open to interesting conversations, new opportunities, and collaborations.
                If you have a project in mind or just want to say hello, email me below.
              </p>

              <a
                :href="`mailto:${contactEmail}`"
                class="mt-10 inline-block border-b border-brand-light/50 pb-1 text-2xl font-medium text-brand-light transition hover:border-brand-light sm:text-3xl lg:text-4xl"
              >
                {{ contactEmail }}
              </a>
            </div>

            <div class="lg:pt-28">
              <ul class="divide-y divide-brand/30">
                <li v-for="link in socialLinks" :key="link.label">
                  <a
                    :href="link.href"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="group flex items-center justify-between gap-6 py-6 transition"
                  >
                    <span class="flex items-center gap-3 text-base font-medium text-brand-pale transition group-hover:text-brand-light">
                      <img
                        v-if="link.icon"
                        :src="link.icon"
                        :alt="`${link.label} icon`"
                        class="h-5 w-5 shrink-0 object-contain opacity-80 transition group-hover:opacity-100"
                      />
                      {{ link.label }}
                    </span>
                    <span class="text-sm text-brand-pale/50 transition group-hover:text-brand-pale/80">
                      {{ link.handle }}
                    </span>
                  </a>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>
    </main>

    <Footer />

    <button
      type="button"
      class="fixed right-4 top-1/2 z-40 hidden -translate-y-1/2 rounded-full border border-brand/30 bg-brand-dark/60 px-4 py-3 text-xs font-semibold uppercase tracking-[0.3em] text-brand-pale/90 backdrop-blur transition hover:border-brand-light/60 lg:inline-block"
      @click="openResume"
    >
      Resume
    </button>

    <Teleport to="body">
      <div
        v-if="resumeOpen"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-brand-deeper/90 p-4 backdrop-blur-sm"
        role="dialog"
        aria-modal="true"
        aria-label="Resume preview"
        @click.self="closeResume"
      >
        <div
          class="flex h-[min(90vh,900px)] w-full max-w-4xl flex-col overflow-hidden rounded-xl border border-brand/30 bg-brand-dark shadow-2xl"
        >
          <div class="flex shrink-0 items-center justify-between gap-4 border-b border-brand/30 px-4 py-3 sm:px-5">
            <h2 class="text-sm font-semibold text-brand-pale">Resume</h2>
            <div class="flex items-center gap-2">
              <a
                :href="resumeUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="rounded-full border border-brand/40 px-3 py-1.5 text-xs font-medium text-brand-pale transition hover:border-brand-light/60"
              >
                Open in tab
              </a>
              <button
                type="button"
                class="rounded-full border border-brand/40 px-3 py-1.5 text-xs font-medium text-brand-pale transition hover:border-brand-light/60"
                @click="closeResume"
              >
                Close
              </button>
            </div>
          </div>
          <iframe
            :src="resumeUrl"
            class="min-h-0 w-full flex-1 bg-brand-pale"
            title="Amir Hafidz Resume"
          />
        </div>
      </div>
    </Teleport>
  </div>
</template>
