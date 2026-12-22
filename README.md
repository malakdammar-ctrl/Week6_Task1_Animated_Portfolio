# Animated Portfolio — Week 6, Task 1

A responsive, dark-themed portfolio webpage built with pure HTML5 and CSS3 as part of the **Web Development 1** course at **Al-Aqsa University**.

## Features Implemented

- **CSS Custom Properties (`:root`)**: Centralized variables for colors (`--primary`, `--bg-dark`, `--bg-card`, `--text`), border radius (`--radius`), and transitions (`--transition`).
- **Animated Navbar**: Smooth link color transitions with a sliding underline effect using `::after` and `transform: scaleX()`.
- **Hero Entrance Animation**: Staggered `fadeInUp` keyframe animations applied to the greeting, title, role, subtitle, and action buttons.
- **Interactive Skill Cards**: Hover scaling (`scale(1.05)`) paired with a subtle green glow shadow.
- **Project Overlay Cards**: Smooth fade-in overlay displaying project details and a **View Project** button on hover.
- **Scroll-Triggered Animations**: CSS-only section reveals using `animation-timeline: view()` with a `fadeInUp` fallback for unsupported browsers.

## Project Structure

```text
Week6_Task1_Animated_Portfolio/
├── index.html      # Semantic HTML structure (Navbar, Hero, Skills, Projects, Contact, Footer)
├── portfolio.css   # Variables, layout, transitions, transforms, and keyframe animations
└── README.md       # Project documentation
