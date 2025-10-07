<template>
  <div :class="['min-h-screen transition-colors duration-300', darkMode ? 'bg-slate-900 text-gray-100' : 'bg-gray-50 text-gray-900']">

    <!-- Navigation -->
    <nav :class="['fixed top-0 w-full shadow-sm z-50 transition-colors duration-300', darkMode ? 'bg-slate-800' : 'bg-white']">
      <div class="max-w-6xl mx-auto px-4 py-4">
        <div class="flex justify-between items-center">
          <h1 :class="['text-xl font-bold', darkMode ? 'text-teal-400' : 'text-teal-600']">
            {{ config.name.split(' ')[0] }}
          </h1>

          <div class="hidden md:flex space-x-6">
            <button
              v-for="item in navItems"
              :key="item"
              @click="scrollToSection(item)"
              :class="['capitalize transition-colors',
                activeSection === item ? (darkMode ? 'text-teal-400' : 'text-teal-600') : (darkMode ? 'text-gray-400' : 'text-gray-600'),
                darkMode ? 'hover:text-teal-400' : 'hover:text-teal-600'
              ]"
            >
              {{ item }}
            </button>
          </div>

          <button
            @click="toggleDarkMode"
            :class="['p-2 rounded-lg border transition-all',
              darkMode ? 'bg-slate-800 border-slate-700 hover:text-teal-400' : 'bg-white border-gray-200 hover:text-teal-600'
            ]"
          >
            <Sun v-if="darkMode" :size="20" />
            <Moon v-else :size="20" />
          </button>
        </div>
      </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="pt-32 pb-20 px-4">
      <div class="max-w-6xl mx-auto">
        <div class="text-center">
          <div :class="['inline-block px-4 py-2 rounded-full mb-4', darkMode ? 'bg-teal-900/30 text-teal-400' : 'bg-teal-100 text-teal-600']">
            <span class="text-sm font-medium">Available for hire</span>
          </div>
          <h1 class="text-5xl md:text-6xl font-bold mb-4">
            {{ config.name }}
          </h1>
          <p :class="['text-2xl md:text-3xl mb-4', darkMode ? 'text-gray-400' : 'text-gray-600']">
            {{ config.title }}
          </p>
          <p :class="['text-lg mb-8 max-w-2xl mx-auto', darkMode ? 'text-gray-400' : 'text-gray-600']">
            {{ config.tagline }}
          </p>
          <div class="flex justify-center space-x-4">
            <a
              :href="config.github"
              target="_blank"
              rel="noopener noreferrer"
              :class="['p-3 rounded-lg border transition-all',
                darkMode ? 'bg-slate-800 border-slate-700 hover:text-teal-400' : 'bg-white border-gray-200 hover:text-teal-600'
              ]"
            >
              <Github :size="24" />
            </a>
            <a
              :href="config.linkedin"
              target="_blank"
              rel="noopener noreferrer"
              :class="['p-3 rounded-lg border transition-all',
                darkMode ? 'bg-slate-800 border-slate-700 hover:text-teal-400' : 'bg-white border-gray-200 hover:text-teal-600'
              ]"
            >
              <Linkedin :size="24" />
            </a>
            <a
              :href="`mailto:${config.email}`"
              :class="['p-3 rounded-lg border transition-all',
                darkMode ? 'bg-slate-800 border-slate-700 hover:text-teal-400' : 'bg-white border-gray-200 hover:text-teal-600'
              ]"
            >
              <Mail :size="24" />
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 px-4">
      <div class="max-w-6xl mx-auto">
        <h2 :class="['text-3xl font-bold mb-8', darkMode ? 'text-teal-400' : 'text-teal-600']">About Me</h2>
        <div :class="['rounded-xl p-8 border shadow-lg', darkMode ? 'bg-slate-800 border-slate-700' : 'bg-white border-gray-200']">
          <p :class="['text-lg mb-4 leading-relaxed', darkMode ? 'text-gray-400' : 'text-gray-600']">
            {{ config.about.description }}
          </p>
          <p :class="['text-lg font-medium', darkMode ? 'text-teal-400' : 'text-teal-600']">
            {{ config.about.highlight }}
          </p>
        </div>
      </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="py-20 px-4">
      <div class="max-w-6xl mx-auto">
        <h2 :class="['text-3xl font-bold mb-8', darkMode ? 'text-teal-400' : 'text-teal-600']">Skills & Technologies</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="(skill, idx) in config.skills"
            :key="idx"
            :class="['rounded-xl p-6 border shadow-lg hover:shadow-xl transition-shadow', darkMode ? 'bg-slate-800 border-slate-700' : 'bg-white border-gray-200']"
          >
            <component :is="skill.icon" :class="['mb-4', darkMode ? 'text-teal-400' : 'text-teal-600']" :size="32" />
            <h3 class="text-xl font-semibold mb-4">{{ skill.category }}</h3>
            <ul class="space-y-2">
              <li
                v-for="(item, i) in skill.items"
                :key="i"
                :class="['flex items-center', darkMode ? 'text-gray-400' : 'text-gray-600']"
              >
                <span :class="['w-2 h-2 rounded-full mr-2', darkMode ? 'bg-teal-400' : 'bg-teal-600']"></span>
                {{ item }}
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="py-20 px-4">
      <div class="max-w-6xl mx-auto">
        <h2 :class="['text-3xl font-bold mb-8', darkMode ? 'text-teal-400' : 'text-teal-600']">Featured Projects</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div
            v-for="(project, idx) in config.projects"
            :key="idx"
            :class="['rounded-xl p-6 border shadow-lg hover:shadow-xl transition-all hover:scale-105', darkMode ? 'bg-slate-800 border-slate-700' : 'bg-white border-gray-200']"
          >
            <h3 class="text-xl font-semibold mb-3">{{ project.title }}</h3>
            <p :class="['mb-4', darkMode ? 'text-gray-400' : 'text-gray-600']">{{ project.description }}</p>
            <div class="flex flex-wrap gap-2 mb-4">
              <span
                v-for="(tech, i) in project.tech"
                :key="i"
                :class="['text-xs px-3 py-1 rounded-full', darkMode ? 'bg-teal-900/30 text-teal-400' : 'bg-teal-100 text-teal-700']"
              >
                {{ tech }}
              </span>
            </div>
            <div class="flex space-x-4">
              <a
                :href="project.link"
                :class="['flex items-center hover:underline', darkMode ? 'text-teal-400' : 'text-teal-600']"
              >
                <ExternalLink :size="16" class="mr-1" /> Demo
              </a>
              <a
                :href="project.github"
                :class="['flex items-center hover:underline', darkMode ? 'text-teal-400' : 'text-teal-600']"
              >
                <Github :size="16" class="mr-1" /> Code
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Experience Section -->
    <section id="experience" class="py-20 px-4">
      <div class="max-w-6xl mx-auto">
        <h2 :class="['text-3xl font-bold mb-8', darkMode ? 'text-teal-400' : 'text-teal-600']">Experience</h2>
        <div class="space-y-6">
          <div
            v-for="(exp, idx) in config.experience"
            :key="idx"
            :class="['rounded-xl p-6 border shadow-lg', darkMode ? 'bg-slate-800 border-slate-700' : 'bg-white border-gray-200']"
          >
            <h3 class="text-xl font-semibold mb-2">{{ exp.role }}</h3>
            <p :class="['mb-3', darkMode ? 'text-teal-400' : 'text-teal-600']">{{ exp.period }}</p>
            <p :class="darkMode ? 'text-gray-400' : 'text-gray-600'">{{ exp.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 px-4">
      <div class="max-w-6xl mx-auto text-center">
        <h2 :class="['text-3xl font-bold mb-8', darkMode ? 'text-teal-400' : 'text-teal-600']">Get In Touch</h2>
        <p :class="['text-lg mb-8 max-w-2xl mx-auto', darkMode ? 'text-gray-400' : 'text-gray-600']">
          Tertarik untuk berkolaborasi atau memiliki project? Jangan ragu untuk menghubungi saya!
        </p>
        <a
          :href="`mailto:${config.email}`"
          class="inline-block px-8 py-4 bg-teal-600 hover:bg-teal-700 text-white rounded-lg font-semibold transition-colors"
        >
          Hubungi Saya
        </a>
      </div>
    </section>

    <!-- Footer -->
    <footer :class="['border-t py-8 px-4', darkMode ? 'bg-slate-800 border-slate-700' : 'bg-white border-gray-200']">
      <div class="max-w-6xl mx-auto text-center">
        <p :class="darkMode ? 'text-gray-400' : 'text-gray-600'">
          © 2024 {{ config.name }}. Built with Vue.js & Tailwind CSS.
        </p>
      </div>
    </footer>

  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { Moon, Sun, Github, Linkedin, Mail, ExternalLink, Code, Database, Server, Layout } from 'lucide-vue-next';

// State
const darkMode = ref(false);
const activeSection = ref('home');
const navItems = ['home', 'about', 'skills', 'projects', 'experience', 'contact'];

// Initialize dark mode from memory
const initDarkMode = () => {
  const saved = localStorage.getItem('CodeOff_DarkMode')
  if (saved !== undefined || saved !== null) {
    darkMode.value = saved === 'true';
  }
};

// TEMPLATE CONFIGURATION
const config = {
  name: "Satya Febi Nugroho",
  title: "Fullstack Web Developer",
  tagline: "Membangun solusi web yang scalable dan user-friendly",
  email: "satya@codeoff.dev",
  github: "https://github.com/SatyaFebi",
  linkedin: "https://www.linkedin.com/in/satyafbi/",

  about: {
    description: "Saya adalah seorang junior fullstack web developer yang passionate dalam menciptakan aplikasi web yang inovatif dan efisien. Dengan pengalaman dalam frontend dan backend development, saya selalu eager untuk belajar teknologi baru dan best practices.",
    highlight: "Fokus pada clean code, responsive design, dan user experience yang optimal."
  },

  skills: [
    {
      category: "Frontend",
      icon: Layout,
      items: ["Vue.js", "React", "JavaScript", "HTML5", "CSS3", "Tailwind CSS"]
    },
    {
      category: "Backend",
      icon: Server,
      items: ["Node.js", "Express", "PHP", "REST API", "Authentication"]
    },
    {
      category: "Database",
      icon: Database,
      items: ["MySQL", "MongoDB", "PostgreSQL", "Firebase"]
    },
    {
      category: "Tools",
      icon: Code,
      items: ["Git", "VS Code", "Postman", "npm/yarn", "Docker"]
    }
  ],

  projects: [
    {
      title: "E-Commerce Platform",
      description: "Platform e-commerce fullstack dengan fitur cart, payment gateway, dan admin dashboard.",
      tech: ["Vue.js", "Node.js", "MongoDB", "Stripe"],
      link: "#",
      github: "#"
    },
    {
      title: "Task Management App",
      description: "Aplikasi manajemen tugas real-time dengan fitur kolaborasi tim.",
      tech: ["Vue.js", "Express", "Socket.io", "MySQL"],
      link: "#",
      github: "#"
    },
    {
      title: "Blog CMS",
      description: "Content Management System untuk blog dengan rich text editor dan SEO optimization.",
      tech: ["Vue.js", "PHP", "PostgreSQL", "TailwindCSS"],
      link: "#",
      github: "#"
    }
  ],

  experience: [
    {
      role: "Freelance Web Developer",
      period: "2023 - Present",
      description: "Mengerjakan berbagai project web untuk client, dari landing page hingga aplikasi fullstack."
    },
    {
      role: "Internship - Web Developer",
      period: "2022 - 2023",
      description: "Membantu development dan maintenance website perusahaan menggunakan modern web technologies."
    }
  ]
};

// Methods
const toggleDarkMode = () => {
  darkMode.value = !darkMode.value;
  localStorage.setItem('CodeOff_DarkMode', darkMode.value);
};

const scrollToSection = (id) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
};

const handleScroll = () => {
  const sections = navItems;
  const current = sections.find(section => {
    const element = document.getElementById(section);
    if (element) {
      const rect = element.getBoundingClientRect();
      return rect.top <= 100 && rect.bottom >= 100;
    }
    return false;
  });
  if (current) activeSection.value = current;
};

// Lifecycle
onMounted(() => {
  initDarkMode();
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<style scoped>
html {
  scroll-behavior: smooth;
}
</style>
