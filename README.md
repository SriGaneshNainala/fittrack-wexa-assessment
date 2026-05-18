# FitTrack — Fitness \& Wellness Platform

> Built for the Wexa AI Junior Frontend Developer Technical Assessment

A premium fitness \& wellness platform featuring a stunning landing page, 5-step onboarding flow, and interactive dashboard — built with modern web technologies and exceptional attention to design detail.

\---

## 🚀 Live Demo

[**View Live Demo →**](https://your-deployment-url.vercel.app)

\---

## 📸 Screenshots

\## 📸 Screenshots



\### Landing Page — Desktop

!\[Landing Desktop](screenshots/screenshot-landing-desktop.png)



\### Landing Page — Mobile

!\[Landing Mobile](screenshots/screenshot-landing-mobile.png)



\### Auth / Onboarding Flow

!\[Auth Flow](screenshots/screenshot-auth.png)



\### Dashboard

!\[Dashboard](screenshots/screenshot-dashboard.png)✨ Features Implemented

### 🌟 Landing Page

* **Sticky Navbar** — transparent to solid on scroll, mobile hamburger with slide-in drawer
* **Hero Section** — animated floating chips, social proof with avatars, dual CTA buttons
* **Social Proof** — partner logos bar, star ratings, user count
* **Features Section** — 6 feature cards with hover effects and bottom gradient reveal animation
* **How It Works** — 3-step visual flow with connecting gradient line
* **Testimonials** — 3 review cards with avatar initials, ratings, and hover lift effect
* **Pricing** — 3 tiers (Free / Pro / Elite) with Popular badge, feature lists
* **CTA Section** — email input with gradient background
* **Footer** — links, social icons, copyright

### 🔐 5-Step Auth \& Onboarding

|Step|Feature|
|-|-|
|1 — Create Account|Full name, email, password with **real-time strength indicator**, confirm password, Google button|
|2 — Personal Details|Date picker, gender pill toggles, height/weight sliders with unit toggle (cm/ft, kg/lbs)|
|3 — Fitness Goals|6 selectable goal cards (max 3), animated checkmark on select|
|4 — Activity Level|5 radio-style cards with icons and descriptions|
|5 — Profile Setup|Avatar drag-and-drop preview, username, bio, notification toggle switches|

**Flow extras:** animated progress bar, slide-up transitions per step, real-time inline validation, Back/Continue buttons, Skip links on optional steps (4 \& 5), 🎉 confetti animation on completion.

### 📊 Dashboard

* Welcome header with dynamic user name from onboarding
* 4 stats cards: Calories Burned, Workouts This Week, Streak Days, Goal Progress
* Interactive weekly activity bar chart (Chart.js)
* Today's workout list with **clickable checkboxes** (toggle done state)
* 3 quick action buttons: Start Workout, Log Meal, View Progress
* Goal progress bars with animated fills
* Collapsible sidebar navigation
* Mobile bottom tab bar

### 🎨 Design \& UX

* **Dark/Light mode toggle** with smooth CSS variable transitions
* **Fully responsive** — desktop (1440px+), tablet (768px), mobile (375px)
* Custom color system with CSS variables (primary green #00D46A, accent orange #FF6B35)
* Typography: Syne (display/headings) + DM Sans (body) — distinctive pairing
* Micro-interactions: hover lifts, button press states, animated progress fill
* Mobile: full-screen auth steps, thumb-friendly buttons, bottom tab bar instead of sidebar
* Floating animated chips on hero section
* Animated gradient reveal on feature cards hover

\---

## 🛠 Tech Stack

|Category|Technology|
|-|-|
|Framework|Vanilla HTML/CSS/JS (single-file, no build step needed)|
|Fonts|Google Fonts — Syne + DM Sans|
|Charts|Chart.js 4.4.1|
|Confetti|canvas-confetti 1.9.2|
|Icons|Inline SVG (Google logo), emoji icons|
|Deployment|Vercel / Netlify (drop the HTML file)|

> \*\*Note:\*\* Built as a polished single-file deliverable for maximum portability. Can be converted to a React + Vite + Tailwind project following the same component structure described below.

\---

## 📐 Component Architecture

If converting to React, the recommended structure:

```
src/
├── components/
│   ├── ui/
│   │   ├── Button.jsx          # variant, size, disabled props
│   │   ├── Input.jsx           # label, error, type props
│   │   ├── ProgressBar.jsx     # value, max props
│   │   ├── Toggle.jsx          # checked, onChange props
│   │   └── Card.jsx            # padding, border variant props
│   │
│   ├── landing/
│   │   ├── Navbar.jsx          # scrolled state, mobile drawer
│   │   ├── Hero.jsx            # floating chips, social proof
│   │   ├── Features.jsx        # feature cards grid
│   │   ├── HowItWorks.jsx      # step items with connector
│   │   ├── Testimonials.jsx    # review cards
│   │   ├── Pricing.jsx         # pricing tiers
│   │   ├── CtaSection.jsx      # email capture
│   │   └── Footer.jsx
│   │
│   ├── auth/
│   │   ├── StepIndicator.jsx   # progress bar + labels
│   │   ├── Step1Account.jsx    # email/password + strength bar
│   │   ├── Step2Personal.jsx   # dob, gender, sliders
│   │   ├── Step3Goals.jsx      # goal card grid
│   │   ├── Step4Activity.jsx   # activity radio cards
│   │   ├── Step5Profile.jsx    # avatar upload, toggles
│   │   └── SuccessScreen.jsx   # confetti + CTA
│   │
│   └── dashboard/
│       ├── Sidebar.jsx         # collapsible nav
│       ├── StatCard.jsx        # icon, label, value, change props
│       ├── ActivityChart.jsx   # Chart.js wrapper
│       ├── WorkoutList.jsx     # checkbox workout items
│       ├── GoalProgress.jsx    # progress bar list
│       └── QuickActions.jsx    # action buttons
│
├── context/
│   ├── AuthContext.jsx         # user state, onboarding data
│   └── ThemeContext.jsx        # dark/light mode
│
├── hooks/
│   ├── useScrolled.js          # navbar scroll detection
│   └── usePasswordStrength.js  # password scoring
│
└── pages/
    ├── LandingPage.jsx
    ├── AuthPage.jsx
    └── Dashboard.jsx
```

### Reusable Patterns

**Button component with variants:**

```jsx
<Button variant="primary" size="lg" onClick={handleSignup}>
  Get Started Free
</Button>
// variant: 'primary' | 'outline' | 'ghost'
// size: 'sm' | 'md' | 'lg'
```

**StatCard with semantic props:**

```jsx
<StatCard
  icon="🔥"
  label="Calories Burned"
  value={2340}
  change="+8% vs last week"
  changeType="positive"
/>
```

**Multi-step form with Zod validation:**

```js
// Step 1 schema
const accountSchema = z.object({
  fullName: z.string().min(2, 'Enter your full name'),
  email: z.string().email('Enter a valid email'),
  password: z.string().min(8, 'At least 8 characters'),
  confirmPassword: z.string()
}).refine(d => d.password === d.confirmPassword, {
  message: 'Passwords do not match',
  path: \['confirmPassword']
});
```

\---

## 🎯 Design Decisions

1. **Dark-first design** — fitness apps skew dark for a premium, performance feel. Light mode is fully supported via CSS variables.
2. **Syne + DM Sans pairing** — Syne's geometric boldness for headings creates authority and energy; DM Sans's clean readability for body text prevents fatigue.
3. **Single accent color** — One dominant green (#00D46A) for all interactive states. Orange (#FF6B35) used sparingly as a counter-accent for energy/caution. This avoids visual noise common in fitness apps.
4. **Progressive disclosure in onboarding** — Steps get progressively more optional. Steps 1–3 are required for core personalization; Steps 4–5 have "Skip for now" options. This reduces drop-off while collecting data.
5. **Confetti on completion** — Small delight moment that makes signing up feel like an achievement, not a chore. Sets the tone for the gamification elements in the app.

\---

## 🚀 Setup \& Run

### Option A — Open directly

```bash
# Just open the HTML file in any browser
open fittrack/index.html
```

### Option B — Local server

```bash
# Python
python3 -m http.server 3000
# Node
npx serve fittrack/
```

### Option C — Deploy to Vercel

```bash
npm i -g vercel
vercel fittrack/
```

\---

## 📦 Bonus Features Implemented

* ✅ Dark mode with smooth CSS variable transitions
* ✅ Confetti animation on onboarding completion
* ✅ Password strength indicator (4-segment bar, real-time)
* ✅ Mobile-first responsive with bottom tab bar
* ✅ Collapsible sidebar navigation
* ✅ Interactive workout checklist (toggle done state)
* ✅ Dynamic user data flows from onboarding to dashboard
* ✅ Chart.js activity visualization with custom tooltips
* ✅ Drag-and-drop avatar upload with live preview circle

\---

*Built with care for the Wexa AI Junior Frontend Developer assessment. Questions? Reply to the assessment email.*

