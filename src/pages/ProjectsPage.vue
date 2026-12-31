<template>
  <div class="min-h-screen pt-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <!-- Page Header -->
      <div class="text-center mb-16" v-reveal>
        <h1 class="text-4xl lg:text-5xl font-bold heading-gradient mb-4">
          Projects
        </h1>
        <p class="text-xl text-gray-600 max-w-3xl mx-auto">
          A selection of the software I have built, from full-stack learning platforms and real-time web applications to machine learning and algorithms.
        </p>
      </div>

      <!-- Projects Grid -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div v-for="p in projects" :key="p.title" v-reveal>
          <ProjectCard
            :title="p.title"
            :year="p.year"
            :description="p.description"
            :points="p.points"
            :tags="p.tags"
            :image="base + p.image"
            :github="p.github || ''"
            :demo="p.demo || ''"
          />
        </div>
      </div>

      <!-- Call to Action -->
      <div class="text-center mt-16" v-reveal>
        <div class="card p-8 max-w-2xl mx-auto">
          <h2 class="text-2xl font-semibold text-gray-900 mb-4">
            Interested in working together?
          </h2>
          <p class="text-gray-600 mb-6">
            I'm open to software engineering roles, particularly full-stack development, Python and applied AI. Let's talk.
          </p>
          <RouterLink to="/contact" class="btn btn-primary">
            Get In Touch
          </RouterLink>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import ProjectCard from '../components/ProjectCard.vue'

const base = import.meta.env.BASE_URL

const projects = [
  {
    title: 'Academy ZareZadeh',
    year: '2026',
    description: 'An educational platform with three roles (student, instructor, admin) and Persian right-to-left support.',
    points: [
      'Authentication and authorization with Laravel Sanctum.',
      'Payments through ZarinPal and Zibal, priced in Toman.',
      'Real-time features with Laravel Reverb and search with Meilisearch.',
      'Runs on Ubuntu 24 without Docker, deployed with GitLab Runner.'
    ],
    tags: ['Laravel 12', 'PHP 8.2', 'Vue', 'Inertia.js', 'TypeScript', 'Tailwind 4', 'PostgreSQL', 'Redis'],
    image: 'images/projects/ecommerce.svg',
    demo: 'https://zarezadeh.academy'
  },
  {
    title: 'LyndaKade',
    year: '2020 – 2023 (initial platform)',
    description: 'An online learning platform with server-side rendering, user accounts and online payments, in Persian and English.',
    points: [
      'Catalog of about 10,000 courses, 650 learning paths, 2,277 authors and 1,527 subjects, searched with Meilisearch.',
      'Subscription access with a separate download-credit balance, signed download links and embedded subtitles.',
      'Optimized database queries and backend code to improve page load times.',
      'Built a Flutter companion app with offline video downloads and encrypted media handling.'
    ],
    tags: ['Laravel 9', 'Vue 3', 'Inertia.js', 'MySQL', 'Meilisearch', 'Flutter'],
    image: 'images/projects/flutter-apps.svg',
    demo: 'https://lyndakade.ir'
  },
  {
    title: 'Open Huddle',
    year: '2026',
    description: 'A self-hosted video-call app in the style of Google Meet, with mesh WebRTC for up to 8 participants.',
    points: [
      'React and TypeScript front end, Express signaling over Socket.IO, and a self-hosted coturn STUN/TURN server.',
      'Link-based rooms, host approval lobby, in-meeting chat and client-side background blur with TensorFlow.js.',
      'Documented Linux and Docker deployment.'
    ],
    tags: ['React', 'TypeScript', 'Express', 'WebRTC', 'Socket.IO', 'coturn', 'SQLite'],
    image: 'images/projects/video-call.svg',
    github: 'https://github.com/HadiZareZadeh/open-huddle'
  },
  {
    title: 'Pentago: Reinforcement Learning',
    year: '2026',
    description: 'An AlphaZero-style agent for a 9×9 variant of Pentago, with parallel self-play and an interactive game interface.',
    points: [
      'Monte Carlo Tree Search and a PyTorch policy/value network with residual blocks.',
      'Parallel self-play, checkpointing, model evaluation and graphical training controls.'
    ],
    tags: ['Python', 'PyTorch', 'MCTS', 'Reinforcement Learning'],
    image: 'images/projects/game-dev.svg',
    github: 'https://github.com/HadiZareZadeh/pentagon'
  },
  {
    title: 'Machine Learning from Scratch',
    year: '2025',
    description: 'Small experiments to understand how machine learning models train, rather than only calling library functions.',
    points: [
      'Implemented linear and logistic regression in NumPy, including gradient descent and regularization.',
      'Explored feature engineering, training dynamics and alternative sampling strategies.'
    ],
    tags: ['Python', 'NumPy', 'scikit-learn', 'Jupyter'],
    image: 'images/projects/local-ai.svg',
    github: 'https://github.com/HadiZareZadeh/ml-from-scratch-numpy'
  },
  {
    title: 'Reproducible ML Experiments',
    year: '2025',
    description: 'An experiment pipeline for configuration, metrics, model versions and reproducibility.',
    points: [
      'Used a real housing dataset to demonstrate comparison and reproducibility.',
      'Separately compared genetic algorithm-based hyperparameter search with grid search.'
    ],
    tags: ['Python', 'scikit-learn', 'pandas', 'YAML', 'Genetic Algorithms'],
    image: 'images/projects/local-ai.svg',
    github: 'https://github.com/HadiZareZadeh/reproducible-ml-experiment-pipeline'
  },
  {
    title: 'Persian Number Normalization',
    year: '2025',
    description: 'An NLP project that converts Persian number words into digits.',
    points: [
      'Explored sequence models alongside rule-based normalization.',
      'Built a dataset generation and error analysis workflow.'
    ],
    tags: ['Python', 'NLP', 'Sequence Models', 'Jupyter'],
    image: 'images/projects/local-ai.svg',
    github: 'https://github.com/HadiZareZadeh/persian-number-normalization'
  },
  {
    title: 'Algorithms and Data Structures',
    year: '2019',
    description: 'University-era implementations of graph search and foundational data structures.',
    points: [
      'Dijkstra shortest paths, A* and depth-first search.',
      'Prim minimum spanning tree and min-heap implementations.'
    ],
    tags: ['C++', 'C#', 'Algorithms', 'Data Structures'],
    image: 'images/projects/game-dev.svg',
    github: 'https://github.com/HadiZareZadeh?tab=repositories'
  },
  {
    title: 'Plato Mobile Game Automation',
    year: '2025',
    description: 'A Python system that automates Android mobile games on emulators, built around a modular, strategy-based design.',
    points: [
      'Runs several emulator instances in parallel and starts and stops Appium servers on its own.',
      'OpenCV and PIL image matching finds UI elements and recognizes the game state.'
    ],
    tags: ['Python', 'Appium', 'UiAutomator2', 'ADB', 'OpenCV', 'PIL'],
    image: 'images/projects/python-bot.svg'
  },
  {
    title: 'Telegram Automation Bot',
    year: '2024',
    description: 'A bot for Hamster Kombat and other Web3 tap-to-earn games that runs repetitive tasks across multiple accounts.',
    points: [
      'Keeps long sessions running reliably.',
      'Added concurrency, monitoring and blockchain integrations to keep it stable.'
    ],
    tags: ['Python', 'Telegram API', 'TON'],
    image: 'images/projects/python-bot.svg'
  },
  {
    title: 'Local AI Setup',
    year: 'Ongoing',
    description: 'Personal experiments with running open language models on my own machine.',
    points: [
      'Serve open models through local APIs and connect them to VS Code.',
      'Tried multimodal models and fully offline setups.'
    ],
    tags: ['Ollama', 'llama.cpp', 'Qwen3-Coder', 'Gemma'],
    image: 'images/projects/local-ai.svg'
  },
  {
    title: '3D Car Racing Game',
    year: '2017 – 2018',
    description: 'A driving simulation built for educational research at my university.',
    points: [
      'Wrote core gameplay modules and ran user testing.',
      'Co-authored the IEEE conference paper Driving based on realistic map in the city of Torshiz (2018).'
    ],
    tags: ['Unity', 'C#'],
    image: 'images/projects/game-dev.svg'
  }
]
</script>
