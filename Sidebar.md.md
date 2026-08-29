<!DOCTYPE html>

<html class="dark" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Full-stack AI SaaS - NISAR AI WORKS</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&amp;family=JetBrains+Mono:wght@500;700&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
          darkMode: "class",
          theme: {
            extend: {
              "colors": {
                      "outline-variant": "#424656",
                      "on-secondary": "#2f3035",
                      "on-tertiary-fixed": "#181c23",
                      "on-surface-variant": "#c2c6d8",
                      "on-tertiary": "#2d3138",
                      "error": "#ffb4ab",
                      "inverse-primary": "#0054d6",
                      "surface-container-highest": "#323537",
                      "surface-container": "#1d2022",
                      "surface-variant": "#323537",
                      "on-secondary-fixed": "#1a1c20",
                      "tertiary-fixed-dim": "#c3c6d0",
                      "on-background": "#e0e3e5",
                      "secondary-container": "#47494e",
                      "tertiary-container": "#6e727a",
                      "secondary-fixed": "#e2e2e8",
                      "surface-bright": "#363a3b",
                      "on-error": "#690005",
                      "tertiary": "#c3c6d0",
                      "inverse-on-surface": "#2d3133",
                      "on-secondary-fixed-variant": "#45474b",
                      "tertiary-fixed": "#dfe2ec",
                      "inverse-surface": "#e0e3e5",
                      "on-tertiary-fixed-variant": "#43474f",
                      "on-tertiary-container": "#f7f8ff",
                      "primary-fixed": "#dae1ff",
                      "secondary": "#c6c6cc",
                      "outline": "#8c90a1",
                      "background": "#101415",
                      "primary": "#b3c5ff",
                      "surface-container-high": "#272a2c",
                      "on-error-container": "#ffdad6",
                      "secondary-fixed-dim": "#c6c6cc",
                      "on-primary-container": "#f8f7ff",
                      "surface-tint": "#b3c5ff",
                      "primary-container": "#0066ff",
                      "primary-fixed-dim": "#b3c5ff",
                      "on-secondary-container": "#b7b8be",
                      "surface": "#101415",
                      "on-primary-fixed-variant": "#003fa4",
                      "surface-container-low": "#191c1e",
                      "on-surface": "#e0e3e5",
                      "on-primary-fixed": "#001849",
                      "surface-container-lowest": "#0b0f10",
                      "error-container": "#93000a",
                      "on-primary": "#002b75",
                      "surface-dim": "#101415"
              },
              "borderRadius": {
                      "DEFAULT": "0.125rem",
                      "lg": "0.25rem",
                      "xl": "0.5rem",
                      "full": "0.75rem"
              },
              "spacing": {
                      "container-max": "1280px",
                      "margin-desktop": "64px",
                      "margin-mobile": "16px",
                      "unit": "4px",
                      "gutter-mobile": "16px",
                      "gutter-desktop": "24px"
              },
              "fontFamily": {
                      "label-sm": [
                              "JetBrains Mono"
                      ],
                      "headline-lg": [
                              "Inter"
                      ],
                      "body-md": [
                              "Inter"
                      ],
                      "headline-lg-mobile": [
                              "Inter"
                      ],
                      "body-lg": [
                              "Inter"
                      ],
                      "label-md": [
                              "JetBrains Mono"
                      ],
                      "body-sm": [
                              "Inter"
                      ],
                      "display-lg": [
                              "Inter"
                      ],
                      "headline-md": [
                              "Inter"
                      ]
              },
              "fontSize": {
                      "label-sm": [
                              "12px",
                              {
                                      "lineHeight": "14px",
                                      "letterSpacing": "0.03em",
                                      "fontWeight": "500"
                              }
                      ],
                      "headline-lg": [
                              "32px",
                              {
                                      "lineHeight": "40px",
                                      "letterSpacing": "-0.01em",
                                      "fontWeight": "600"
                              }
                      ],
                      "body-md": [
                              "16px",
                              {
                                      "lineHeight": "24px",
                                      "fontWeight": "400"
                              }
                      ],
                      "headline-lg-mobile": [
                              "24px",
                              {
                                      "lineHeight": "32px",
                                      "letterSpacing": "-0.01em",
                                      "fontWeight": "600"
                              }
                      ],
                      "body-lg": [
                              "18px",
                              {
                                      "lineHeight": "28px",
                                      "fontWeight": "400"
                              }
                      ],
                      "label-md": [
                              "14px",
                              {
                                      "lineHeight": "16px",
                                      "letterSpacing": "0.02em",
                                      "fontWeight": "500"
                              }
                      ],
                      "body-sm": [
                              "14px",
                              {
                                      "lineHeight": "20px",
                                      "fontWeight": "400"
                              }
                      ],
                      "display-lg": [
                              "48px",
                              {
                                      "lineHeight": "56px",
                                      "letterSpacing": "-0.02em",
                                      "fontWeight": "700"
                              }
                      ],
                      "headline-md": [
                              "20px",
                              {
                                      "lineHeight": "28px",
                                      "fontWeight": "600"
                              }
                      ]
              }
      },
          },
        }
    </script>
<style>
        .ghost-border {
            border: 1px solid #2D333D;
        }
        .code-block {
            background-color: #0F1115;
            border: 1px solid #2D333D;
            border-radius: 0.125rem;
            padding: 16px;
            font-family: 'JetBrains Mono', monospace;
            color: #b3c5ff;
            overflow-x: auto;
        }
        .tech-chip {
            background-color: rgba(179, 197, 255, 0.1);
            color: #b3c5ff;
            border: 1px solid rgba(179, 197, 255, 0.2);
            border-radius: 0.125rem;
            padding: 4px 12px;
            font-family: 'JetBrains Mono', monospace;
            font-size: 12px;
            font-weight: 500;
        }
    </style>
</head>
<body class="bg-background text-on-background min-h-screen flex flex-col font-body-md">
<!-- TopNavBar -->
<nav class="bg-background border-b border-outline-variant w-full sticky top-0 z-50">
<div class="flex justify-between items-center w-full px-margin-desktop py-4 max-w-container-max mx-auto md:px-margin-desktop px-margin-mobile">
<div class="font-headline-md text-headline-md font-bold tracking-tighter text-on-background">NISAR AI WORKS</div>
<div class="hidden md:flex gap-8">
<a class="text-primary font-bold border-b-2 border-primary pb-1 font-body-md text-body-md label:font-label-md text-label-md" href="#">Services</a>
<a class="text-on-surface-variant hover:text-primary transition-colors duration-200 cursor-pointer active:opacity-80 font-body-md text-body-md label:font-label-md text-label-md" href="#">Packages</a>
<a class="text-on-surface-variant hover:text-primary transition-colors duration-200 cursor-pointer active:opacity-80 font-body-md text-body-md label:font-label-md text-label-md" href="#">Pricing</a>
<a class="text-on-surface-variant hover:text-primary transition-colors duration-200 cursor-pointer active:opacity-80 font-body-md text-body-md label:font-label-md text-label-md" href="#">Portfolio</a>
</div>
<button class="bg-primary-container text-on-primary-container font-label-md text-label-md uppercase px-4 py-2 rounded-DEFAULT hover:opacity-90 transition-opacity">
                Client Portal
            </button>
</div>
</nav>
<!-- Main Content -->
<main class="flex-grow w-full max-w-container-max mx-auto px-margin-mobile md:px-margin-desktop py-12 md:py-24">
<!-- Breadcrumbs -->
<div class="font-label-sm text-label-sm text-on-surface-variant mb-8 flex items-center gap-2">
<span>Home</span>
<span class="material-symbols-outlined text-sm">chevron_right</span>
<span>Services</span>
<span class="material-symbols-outlined text-sm">chevron_right</span>
<span class="text-primary">Full-stack AI SaaS</span>
</div>
<!-- Hero Section -->
<header class="mb-24 grid grid-cols-1 md:grid-cols-12 gap-gutter-desktop items-center">
<div class="md:col-span-7">
<div class="tech-chip inline-block mb-6">PRODUCTION-READY</div>
<h1 class="font-display-lg text-display-lg text-on-background mb-6">Full-stack AI SaaS Architecture</h1>
<p class="font-body-lg text-body-lg text-on-surface-variant mb-8 max-w-2xl">
                    End-to-end development of scalable, AI-powered software applications. We build resilient architectures combining modern frontend frameworks, robust Python backends, and specialized vector databases for high-performance machine learning workloads.
                </p>
<div class="flex gap-4">
<button class="bg-primary-container text-on-primary-container font-label-md text-label-md uppercase px-6 py-3 rounded-DEFAULT hover:opacity-90 transition-opacity">
                        Request Architecture Review
                    </button>
<button class="ghost-border text-on-background font-label-md text-label-md uppercase px-6 py-3 rounded-DEFAULT hover:bg-surface-variant transition-colors">
                        View Documentation
                    </button>
</div>
</div>
<div class="md:col-span-5 h-96 relative ghost-border rounded-lg overflow-hidden bg-surface-container-high flex items-center justify-center">
<div class="absolute inset-0 bg-cover bg-center w-full h-full opacity-50 mix-blend-screen" data-alt="A futuristic, high-tech abstract representation of a cloud computing architecture. The scene features glowing blue and purple data streams flowing through a dark, monolithic server structure. Minimalist design, high contrast, sleek engineering aesthetic, subtle reflections on dark metallic surfaces. The mood is highly technical and secure." style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuDlX65gJ_r8Qpx_mgYpfGPz7EZHBrvg0vtDF8hZI-cHxetO7hv2NRkAQmCUq4BthBKurC6NIrpmvgFTDCOMv23CUvrxPR4ZQkTemX5uQsTKgYCYNe7I1v9G0fJYGGChZMbANV7UbvjHRUiD-iwlJtXeA0jVfvwnh8X2CkaSMh4uL3ABWXCWUptE3-QDkmrProGMuAYNZBMX7HM-AhTuJSgzkM_O8ozkOw6uaYQIpVeMt_NLh_mAIzr4bg')"></div>
<span class="material-symbols-outlined text-6xl text-primary z-10" data-weight="fill" style="font-variation-settings: 'FILL' 1;">schema</span>
</div>
</header>
<!-- Tech Stack Bento Grid -->
<section class="mb-24">
<h2 class="font-headline-lg text-headline-lg mb-8 text-on-background flex items-center gap-3">
<span class="material-symbols-outlined text-primary">dns</span>
                Core Technology Stack
            </h2>
<div class="grid grid-cols-1 md:grid-cols-12 gap-gutter-desktop auto-rows-[250px]">
<!-- React/Frontend -->
<div class="md:col-span-4 bg-[#1E2229] ghost-border p-6 rounded-lg flex flex-col justify-between group hover:border-primary transition-colors">
<div>
<div class="flex items-center justify-between mb-4">
<span class="font-label-md text-label-md text-primary">01 // FRONTEND</span>
<span class="material-symbols-outlined text-on-surface-variant group-hover:text-primary transition-colors">web</span>
</div>
<h3 class="font-headline-md text-headline-md mb-2">React &amp; Next.js</h3>
<p class="font-body-sm text-body-sm text-on-surface-variant">High-performance, SSR-capable interfaces optimized for complex AI dashboard rendering and real-time state management.</p>
</div>
<div class="flex gap-2 flex-wrap mt-4">
<span class="tech-chip">React 18</span>
<span class="tech-chip">TypeScript</span>
<span class="tech-chip">Tailwind</span>
</div>
</div>
<!-- Python/Backend -->
<div class="md:col-span-4 bg-[#1E2229] ghost-border p-6 rounded-lg flex flex-col justify-between group hover:border-primary transition-colors">
<div>
<div class="flex items-center justify-between mb-4">
<span class="font-label-md text-label-md text-primary">02 // BACKEND</span>
<span class="material-symbols-outlined text-on-surface-variant group-hover:text-primary transition-colors">terminal</span>
</div>
<h3 class="font-headline-md text-headline-md mb-2">Python &amp; FastAPI</h3>
<p class="font-body-sm text-body-sm text-on-surface-variant">Asynchronous, highly concurrent API layers designed specifically to handle computationally expensive AI inference requests.</p>
</div>
<div class="flex gap-2 flex-wrap mt-4">
<span class="tech-chip">FastAPI</span>
<span class="tech-chip">Pydantic</span>
<span class="tech-chip">Celery</span>
</div>
</div>
<!-- Infrastructure -->
<div class="md:col-span-4 bg-[#1E2229] ghost-border p-6 rounded-lg flex flex-col justify-between group hover:border-primary transition-colors">
<div>
<div class="flex items-center justify-between mb-4">
<span class="font-label-md text-label-md text-primary">03 // INFRA</span>
<span class="material-symbols-outlined text-on-surface-variant group-hover:text-primary transition-colors">cloud</span>
</div>
<h3 class="font-headline-md text-headline-md mb-2">AWS Scalability</h3>
<p class="font-body-sm text-body-sm text-on-surface-variant">Containerized deployments on EKS with auto-scaling GPU nodes to ensure cost-effective performance during peak loads.</p>
</div>
<div class="flex gap-2 flex-wrap mt-4">
<span class="tech-chip">Docker</span>
<span class="tech-chip">Kubernetes</span>
<span class="tech-chip">Terraform</span>
</div>
</div>
<!-- Vector DB - Wide -->
<div class="md:col-span-12 bg-[#1E2229] ghost-border p-6 rounded-lg flex flex-col md:flex-row justify-between items-start md:items-center group hover:border-primary transition-colors">
<div class="max-w-2xl">
<div class="flex items-center gap-2 mb-4">
<span class="font-label-md text-label-md text-primary">04 // DATA LAYER</span>
<span class="tech-chip border-error text-error bg-error-container/10">CRITICAL INFRASTRUCTURE</span>
</div>
<h3 class="font-headline-md text-headline-md mb-2">Vector Databases for RAG</h3>
<p class="font-body-sm text-body-sm text-on-surface-variant">Enterprise-grade integration of Pinecone, Milvus, or Qdrant for semantic search and Retrieval-Augmented Generation workflows. Engineered for sub-millisecond similarity search across millions of embeddings.</p>
</div>
<div class="mt-6 md:mt-0 flex gap-4">
<div class="h-24 w-24 bg-surface-container rounded border border-outline-variant flex items-center justify-center">
<span class="font-label-md text-on-surface">Pinecone</span>
</div>
<div class="h-24 w-24 bg-surface-container rounded border border-outline-variant flex items-center justify-center">
<span class="font-label-md text-on-surface">Milvus</span>
</div>
</div>
</div>
</div>
</section>
<!-- API-First & UI Excellence (Split Section) -->
<section class="mb-24 grid grid-cols-1 md:grid-cols-2 gap-gutter-desktop">
<!-- API Documentation -->
<div class="bg-[#1E2229] ghost-border rounded-lg p-8 flex flex-col">
<h3 class="font-headline-lg text-headline-lg mb-4 text-on-background flex items-center gap-3">
<span class="material-symbols-outlined text-primary">api</span>
                    API-First Design
                </h3>
<p class="font-body-md text-body-md text-on-surface-variant mb-6 flex-grow">
                    Every feature is accessible via well-documented REST or GraphQL APIs. We prioritize developer experience and system interoperability.
                </p>
<div class="code-block text-sm">
<pre><code><span class="text-secondary"># POST /v1/ai/generate</span>
{
  <span class="text-primary">"model"</span>: <span class="text-[#f8f7ff]">"claude-3-opus"</span>,
  <span class="text-primary">"prompt"</span>: <span class="text-[#f8f7ff]">"Analyze architecture metrics"</span>,
  <span class="text-primary">"context_vector_id"</span>: <span class="text-[#f8f7ff]">"vec_89f2a1"</span>,
  <span class="text-primary">"parameters"</span>: {
    <span class="text-primary">"temperature"</span>: <span class="text-on-primary-container">0.2</span>,
    <span class="text-primary">"max_tokens"</span>: <span class="text-on-primary-container">2048</span>
  }
}</code></pre>
</div>
</div>
<!-- UI/UX Excellence -->
<div class="bg-[#1E2229] ghost-border rounded-lg p-8 flex flex-col overflow-hidden relative group">
<h3 class="font-headline-lg text-headline-lg mb-4 text-on-background flex items-center gap-3 relative z-10">
<span class="material-symbols-outlined text-primary">space_dashboard</span>
                    UI/UX Excellence
                </h3>
<p class="font-body-md text-body-md text-on-surface-variant mb-6 relative z-10">
                    Complex AI capabilities distilled into intuitive, high-performance dashboards. We focus on data visualization and seamless user workflows.
                </p>
<div class="mt-auto relative z-10 w-full h-48 ghost-border rounded-lg overflow-hidden bg-surface-container">
<div class="w-full h-full bg-cover bg-top" data-alt="A sleek, dark-mode software dashboard UI. It displays complex data visualizations, line charts with glowing blue and green lines, and minimalist data tables. The typography is monospaced and precise. The overall aesthetic is professional, technical, and analytical, resembling a high-end financial or engineering tool." style="background-image: url('https://lh3.googleusercontent.com/aida-public/AB6AXuBqY2vP1sLFBTcSMzaw-FLDH2Lfs9P9FzHLoLNdsZ9Bi7IkgKBJ7h-z1SyR-dJ0SVRxmGVeA-6BTSFdmdvBwofmiOYmgzJnzILX1TXWJn6SdlAcQ9TgS5gg6fU18S19fC2qP1VyNrshdOrwLCat5sKGxHUMNDPPEqvdHlIquLDYuhvc3YnXmWe2ZeUDEc84aLB3GVUeVIChwBfJWdH6GG5_5LKKgvtpCDZuzWndI6jjKnr_yPxbTGB2KQ')"></div>
</div>
<!-- Subtle background gradient -->
<div class="absolute bottom-0 right-0 w-64 h-64 bg-primary/5 rounded-full blur-3xl group-hover:bg-primary/10 transition-colors"></div>
</div>
</section>
</main>
<!-- Footer -->
<footer class="bg-surface-container border-t border-outline-variant w-full mt-auto">
<div class="flex flex-col md:flex-row justify-between items-center w-full px-margin-desktop py-8 max-w-container-max mx-auto md:px-margin-desktop px-margin-mobile gap-6">
<div class="font-label-md text-label-md font-black uppercase text-on-surface tracking-widest">NISAR AI WORKS</div>
<div class="flex flex-wrap justify-center gap-6">
<a class="font-body-sm text-body-sm label:font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors duration-200 cursor-pointer" href="#">Privacy Policy</a>
<a class="font-body-sm text-body-sm label:font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors duration-200 cursor-pointer" href="#">Terms of Service</a>
<a class="font-body-sm text-body-sm label:font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors duration-200 cursor-pointer" href="#">LinkedIn</a>
<a class="font-body-sm text-body-sm label:font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors duration-200 cursor-pointer" href="#">GitHub</a>
<a class="font-body-sm text-body-sm label:font-label-sm text-label-sm text-on-surface-variant hover:text-primary transition-colors duration-200 cursor-pointer" href="#">Twitter</a>
</div>
<div class="font-body-sm text-body-sm label:font-label-sm text-label-sm text-on-surface-variant">
                © 2024 NISAR AI WORKS. Engineering Intelligence.
            </div>
</div>
</footer>
</body></html>