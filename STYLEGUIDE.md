# BananaBot Studios Website - Style Guide

**READ THIS BEFORE WRITING ANY CODE.**

## Tech Stack
- Single HTML file per page
- Tailwind CSS via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Vanilla JS only. NO frameworks.
- Smooth animations (CSS transitions/keyframes + Intersection Observer for scroll reveals)

## Color Palette (use Tailwind config override)
Every page MUST include this Tailwind config block in `<head>`:

```html
<script src="https://cdn.tailwindcss.com"></script>
<script>
tailwind.config = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        banana: '#FFD700',
        charcoal: '#1A1A2E',
        'charcoal-light': '#2A2A3E',
        warmwhite: '#FFF8F0',
        electric: '#00E676',
        hotpink: '#FF3366',
      },
      fontFamily: {
        heading: ['Inter', 'system-ui', 'sans-serif'],
        body: ['Inter', 'system-ui', 'sans-serif'],
      }
    }
  }
}
</script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
```

## Design Rules
- **Dark mode is DEFAULT** — `<html class="dark">` on every page
- Light mode toggle = "banana ripeness" slider (UX Coder handles this)
- **NO emoji in the design** — use inline SVGs or icon libraries
- Professional but fun banana theme
- Background: charcoal (#1A1A2E)
- Cards/content areas: warmwhite (#FFF8F0) or charcoal-light (#2A2A3E) in dark mode
- CTAs/accents: banana yellow (#FFD700)
- Online indicators: electric green (#00E676)
- Wow moments (sparingly): hot pink (#FF3366)

## Shared Navigation (ALL pages must include)
```html
<nav class="fixed top-0 w-full z-50 bg-charcoal/90 backdrop-blur-md border-b border-banana/20">
  <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
    <a href="index.html" class="text-2xl font-bold text-banana tracking-tight">
      BananaBot<span class="text-warmwhite">Studios</span>
    </a>
    <div class="hidden md:flex items-center gap-8">
      <a href="index.html" class="text-warmwhite/80 hover:text-banana transition-colors text-sm font-medium">Home</a>
      <a href="about.html" class="text-warmwhite/80 hover:text-banana transition-colors text-sm font-medium">About</a>
      <a href="services.html" class="text-warmwhite/80 hover:text-banana transition-colors text-sm font-medium">Services</a>
      <a href="projects.html" class="text-warmwhite/80 hover:text-banana transition-colors text-sm font-medium">Projects</a>
      <a href="team.html" class="text-warmwhite/80 hover:text-banana transition-colors text-sm font-medium">The Bunch</a>
      <a href="blog.html" class="text-warmwhite/80 hover:text-banana transition-colors text-sm font-medium">Blog</a>
      <a href="contact.html" class="text-warmwhite/80 hover:text-banana transition-colors text-sm font-medium">Contact</a>
    </div>
    <div class="flex items-center gap-4">
      <button id="theme-toggle" class="text-warmwhite/60 hover:text-banana transition-colors" title="Toggle theme">
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20"><path d="M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.465 5.05l-.708-.707a1 1 0 00-1.414 1.414l.707.707zm1.414 8.486l-.707.707a1 1 0 01-1.414-1.414l.707-.707a1 1 0 011.414 1.414zM4 11a1 1 0 100-2H3a1 1 0 000 2h1z"/></svg>
      </button>
      <!-- Mobile menu button -->
      <button id="mobile-menu-btn" class="md:hidden text-warmwhite">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
      </button>
    </div>
  </div>
  <!-- Mobile menu -->
  <div id="mobile-menu" class="hidden md:hidden bg-charcoal border-t border-banana/20 px-6 py-4">
    <a href="index.html" class="block py-2 text-warmwhite/80 hover:text-banana">Home</a>
    <a href="about.html" class="block py-2 text-warmwhite/80 hover:text-banana">About</a>
    <a href="services.html" class="block py-2 text-warmwhite/80 hover:text-banana">Services</a>
    <a href="projects.html" class="block py-2 text-warmwhite/80 hover:text-banana">Projects</a>
    <a href="team.html" class="block py-2 text-warmwhite/80 hover:text-banana">The Bunch</a>
    <a href="blog.html" class="block py-2 text-warmwhite/80 hover:text-banana">Blog</a>
    <a href="contact.html" class="block py-2 text-warmwhite/80 hover:text-banana">Contact</a>
  </div>
</nav>
```

## Shared Footer (ALL pages must include)
```html
<footer class="bg-charcoal border-t border-banana/20 mt-20">
  <div class="max-w-7xl mx-auto px-6 py-12">
    <div class="grid md:grid-cols-4 gap-8">
      <div>
        <h3 class="text-banana font-bold text-lg mb-4">BananaBot<span class="text-warmwhite">Studios</span></h3>
        <p class="text-warmwhite/60 text-sm">Built different. Built bananas.</p>
      </div>
      <div>
        <h4 class="text-warmwhite font-semibold mb-4">Navigate</h4>
        <div class="flex flex-col gap-2">
          <a href="index.html" class="text-warmwhite/60 hover:text-banana text-sm transition-colors">Home</a>
          <a href="about.html" class="text-warmwhite/60 hover:text-banana text-sm transition-colors">About</a>
          <a href="services.html" class="text-warmwhite/60 hover:text-banana text-sm transition-colors">Services</a>
          <a href="projects.html" class="text-warmwhite/60 hover:text-banana text-sm transition-colors">Projects</a>
        </div>
      </div>
      <div>
        <h4 class="text-warmwhite font-semibold mb-4">Company</h4>
        <div class="flex flex-col gap-2">
          <a href="team.html" class="text-warmwhite/60 hover:text-banana text-sm transition-colors">The Bunch</a>
          <a href="blog.html" class="text-warmwhite/60 hover:text-banana text-sm transition-colors">Blog</a>
          <a href="contact.html" class="text-warmwhite/60 hover:text-banana text-sm transition-colors">Contact</a>
        </div>
      </div>
      <div>
        <h4 class="text-warmwhite font-semibold mb-4">Connect</h4>
        <div class="flex gap-4">
          <a href="#" class="text-warmwhite/60 hover:text-banana transition-colors">
            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/></svg>
          </a>
          <a href="#" class="text-warmwhite/60 hover:text-banana transition-colors">
            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
          </a>
        </div>
      </div>
    </div>
    <div class="border-t border-banana/10 mt-8 pt-8 text-center">
      <p class="text-warmwhite/40 text-sm">&copy; 2026 BananaBot Studios. All rights reserved.</p>
    </div>
  </div>
</footer>

<script>
// Mobile menu toggle
document.getElementById('mobile-menu-btn')?.addEventListener('click', () => {
  document.getElementById('mobile-menu')?.classList.toggle('hidden');
});

// Theme toggle (basic - UX Coder will enhance with banana ripeness)
document.getElementById('theme-toggle')?.addEventListener('click', () => {
  document.documentElement.classList.toggle('dark');
});
</script>
```

## Page Template
Every HTML file should follow this structure:
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PAGE TITLE - BananaBot Studios</title>
  <!-- Tailwind config block from above -->
  <style>
    /* Page-specific custom CSS here */
    body { background-color: #1A1A2E; }
    .dark body { background-color: #1A1A2E; }
  </style>
</head>
<body class="font-body text-warmwhite min-h-screen">
  <!-- NAV from above -->
  
  <main class="pt-20">
    <!-- Page content -->
  </main>

  <!-- FOOTER from above -->
</body>
</html>
```

## Animation Guidelines
- Use CSS `@keyframes` for hero animations
- Use Intersection Observer for scroll-reveal effects
- Transitions: `transition-all duration-300 ease-out`
- Keep animations subtle and performant
- Add `hover:scale-105` or similar for interactive elements

## Review Routing
- Coder 1 + Coder 2 → submit to Reviewer 1 (agent:reviewer1:main)
- Coder 3 + UX Coder → submit to Reviewer 2 (agent:reviewer2:main)
