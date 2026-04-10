# StaffLink — Ready-to-Copy Vite Project Structure

Create a folder named `stafflink-website` and add these files exactly as shown.

---

## 1) `package.json`

```json
{
  "name": "stafflink-website",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "framer-motion": "^11.11.17",
    "lucide-react": "^0.468.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^5.4.10"
  }
}
```

---

## 2) `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>StaffLink | Premium Workforce Solutions</title>
    <meta
      name="description"
      content="StaffLink is a premium digital workforce platform designed for modern staffing solutions in the Sultanate of Oman."
    />
    <link rel="icon" type="image/jpeg" href="/logo.jpg" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

## 3) `vite.config.js`

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

---

## 4) `src/main.jsx`

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'
import './styles.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

---

## 5) `src/App.jsx`

```jsx
import { motion } from 'framer-motion'
import {
  BriefcaseBusiness,
  Building2,
  CheckCircle2,
  CircleHelp,
  Handshake,
  Landmark,
  MapPin,
  Phone,
  ShieldCheck,
  Smartphone,
  Star,
  Users,
  Wallet,
} from 'lucide-react'

function SectionTitle({ eyebrow, title, text }) {
  return (
    <div className="section-title">
      <div className="eyebrow">{eyebrow}</div>
      <h2>{title}</h2>
      {text ? <p>{text}</p> : null}
    </div>
  )
}

function Card({ className = '', children }) {
  return <div className={`card ${className}`}>{children}</div>
}

function ButtonLink({ href, children, variant = 'primary' }) {
  return (
    <a href={href} className={`btn ${variant === 'secondary' ? 'btn-secondary' : 'btn-primary'}`}>
      {children}
    </a>
  )
}

export default function App() {
  const navItems = ['Home', 'About', 'Services', 'App', 'Why StaffLink', 'Founder', 'Investors', 'Contact']

  const services = [
    {
      icon: BriefcaseBusiness,
      title: 'On-Demand Staffing',
      text: 'Rapid workforce deployment for urgent and short-notice requirements across operations, events, facilities, and service environments.',
    },
    {
      icon: Users,
      title: 'Corporate Workforce Support',
      text: 'Reliable manpower partnerships for companies that need structured, dependable, and scalable support for daily business operations.',
    },
    {
      icon: ShieldCheck,
      title: 'Verified Professionals',
      text: 'A trust-first service model with stronger workforce screening, professional presentation, and quality-focused positioning.',
    },
    {
      icon: Smartphone,
      title: 'Smart Booking Experience',
      text: 'A premium mobile experience that allows customers to browse categories, choose time slots, and confirm service bookings with ease.',
    },
    {
      icon: Building2,
      title: 'Facility & Office Support',
      text: 'Designed for commercial spaces, office operations, and business environments that require dependable and presentable workforce solutions.',
    },
    {
      icon: Handshake,
      title: 'Long-Term Service Relationships',
      text: 'Built for repeat engagements, service continuity, and long-term customer trust rather than one-time informal sourcing only.',
    },
  ]

  const categories = [
    'Cleaners',
    'Helpers',
    'Drivers',
    'Loading & Unloading',
    'Tea Boys',
    'Event Staff',
    'Hospitality Support',
    'General Workforce',
  ]

  const reasons = [
    'Premium and trustworthy brand identity',
    'Mobile-first service booking journey',
    'Faster access than traditional sourcing channels',
    'Suitable for homes, events, and businesses',
    'Strong local positioning in the Sultanate of Oman',
    'Scalable model for future growth and partnerships',
  ]

  const investorPoints = [
    {
      title: 'Clear Market Positioning',
      text: 'StaffLink is positioned as a premium workforce access brand with a more modern identity than informal manpower channels.',
    },
    {
      title: 'Digital + Service Hybrid Model',
      text: 'The combination of mobile booking, branded service quality, and operational execution creates a stronger long-term business foundation.',
    },
    {
      title: 'Expansion Potential',
      text: 'The model has room to scale across services, customer segments, commercial partnerships, and regional market opportunities.',
    },
    {
      title: 'Investor-Ready Narrative',
      text: 'StaffLink can be presented as a growth-led workforce platform with strong brand value, local relevance, and strategic positioning.',
    },
  ]

  const faq = [
    {
      q: 'What is StaffLink?',
      a: 'StaffLink is a premium workforce solutions platform designed to connect clients with reliable manpower through a professional and technology-enabled experience.',
    },
    {
      q: 'Who can use StaffLink?',
      a: 'Businesses, offices, event organizers, commercial operators, and households looking for dependable workforce support can benefit from StaffLink.',
    },
    {
      q: 'What makes StaffLink different?',
      a: 'Its modern brand identity, app-led booking approach, focus on reliability, and premium customer experience help distinguish it from traditional sourcing methods.',
    },
    {
      q: 'Is StaffLink built for Oman?',
      a: 'Yes. StaffLink is positioned specifically for the Sultanate of Oman with local relevance and strong long-term growth potential.',
    },
  ]

  return (
    <div className="page-shell">
      <section id="Home" className="hero-section">
        <div className="hero-bg" />
        <div className="container">
          <header className="topbar">
            <div className="brand-wrap">
              <img src="/logo.jpg" alt="StaffLink logo" className="brand-logo" />
              <div>
                <div className="brand-name">StaffLink</div>
                <div className="brand-tagline">Reliable Workforce • Anytime • Anywhere</div>
              </div>
            </div>

            <nav className="nav-links">
              {navItems.map((item) => (
                <a key={item} href={`#${item}`}>
                  {item}
                </a>
              ))}
            </nav>
          </header>

          <div className="hero-grid">
            <div>
              <motion.div
                initial={{ opacity: 0, y: 18 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.6 }}
                className="pill"
              >
                Corporate • Luxury • Modern Tech
              </motion.div>

              <motion.h1
                initial={{ opacity: 0, y: 22 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.7, delay: 0.1 }}
              >
                Oman’s premium digital workforce platform for a smarter staffing future.
              </motion.h1>

              <motion.p
                initial={{ opacity: 0, y: 22 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.7, delay: 0.2 }}
                className="hero-copy"
              >
                StaffLink combines elegant brand trust, verified workforce messaging, and a modern booking experience to help businesses and clients access manpower with more confidence, speed, and professionalism.
              </motion.p>

              <div className="button-row">
                <ButtonLink href="#Contact">Request Consultation</ButtonLink>
                <ButtonLink href="#App" variant="secondary">
                  Explore Platform
                </ButtonLink>
              </div>

              <div className="stats-grid">
                {[
                  ['24/7', 'Reliable Access'],
                  ['Smart App', 'Booking Flow'],
                  ['Verified', 'Professionals'],
                  ['Muscat', 'Launch Focus'],
                ].map(([value, label]) => (
                  <Card key={label}>
                    <div className="stat-value">{value}</div>
                    <div className="stat-label">{label}</div>
                  </Card>
                ))}
              </div>
            </div>

            <motion.div
              initial={{ opacity: 0, scale: 0.97 }}
              animate={{ opacity: 1, scale: 1 }}
              transition={{ duration: 0.7, delay: 0.2 }}
              className="visual-wrap"
            >
              <div className="visual-glow" />
              <div className="main-visual-card">
                <img src="/app-showcase.jpg" alt="StaffLink app showcase" className="main-visual-image" />
              </div>
              <div className="floating-badge">Reliable Workforce • Anytime • Anywhere</div>
            </motion.div>
          </div>
        </div>
      </section>

      <section className="section-tight">
        <div className="container">
          <div className="mini-grid four-up">
            {[
              ['Smart Mobile App', 'Elegant booking experience for clients and businesses.'],
              ['24/7 Reliability', 'Built around speed, accessibility, and operational responsiveness.'],
              ['Verified Workforce', 'Professional screening and quality-first positioning.'],
              ['Sultanate of Oman', 'Premium local market focus with scalable future expansion.'],
            ].map(([title, text]) => (
              <Card key={title}>
                <div className="mini-title">{title}</div>
                <div className="mini-text">{text}</div>
              </Card>
            ))}
          </div>
        </div>
      </section>

      <section id="About" className="section-block">
        <div className="container two-col">
          <div>
            <SectionTitle
              eyebrow="About StaffLink"
              title="A premium staffing ecosystem built for modern Oman."
              text="StaffLink brings together workforce technology, operational efficiency, and service elegance to help businesses and clients access trusted manpower with more speed, transparency, and professionalism."
            />
            <p className="body-copy">
              It is not positioned as a basic manpower listing platform. It is designed as a premium workforce brand that communicates confidence, quality, structure, and a modern customer journey from first contact to booking confirmation.
            </p>
          </div>

          <Card className="feature-panel">
            <div className="panel-title">Brand Vision</div>
            <div className="panel-stack">
              <p>To build one of the most trusted workforce access brands in the Sultanate of Oman.</p>
              <p>To modernize service booking through a high-quality digital interface and premium customer presentation.</p>
              <p>To create long-term value through reliability, market trust, partnerships, and scalable service execution.</p>
            </div>
          </Card>
        </div>
      </section>

      <section id="Services" className="section-block section-soft">
        <div className="container">
          <SectionTitle
            eyebrow="Services"
            title="Designed for efficient manpower deployment across multiple use cases."
          />

          <div className="cards-grid three-up">
            {services.map((item) => {
              const Icon = item.icon
              return (
                <Card key={item.title} className="service-card">
                  <div className="icon-box">
                    <Icon size={20} />
                  </div>
                  <h3>{item.title}</h3>
                  <p>{item.text}</p>
                </Card>
              )
            })}
          </div>
        </div>
      </section>

      <section id="App" className="section-block">
        <div className="container two-col reverse-mobile align-center">
          <Card className="image-panel">
            <img src="/app-poster.jpg" alt="StaffLink app features and Oman vision" className="cover-image" />
          </Card>

          <div>
            <SectionTitle
              eyebrow="App Experience"
              title="A smart and elegant digital interface for booking workforce services."
              text="The StaffLink app is designed to simplify workforce access. Clients can select service categories, choose time slots, confirm bookings, and manage requests through a visually strong and intuitive mobile experience."
            />

            <div className="mini-grid two-up">
              {categories.map((category) => (
                <Card key={category} className="tag-card">
                  {category}
                </Card>
              ))}
            </div>
          </div>
        </div>
      </section>

      <section id="Why StaffLink" className="section-block section-gradient">
        <div className="container two-col">
          <div>
            <SectionTitle
              eyebrow="Why StaffLink"
              title="Built to earn trust faster than traditional manpower sourcing."
              text="The strength of StaffLink is not only in the services offered, but in how the brand is presented. It makes the experience clearer, cleaner, and more premium for customers who value reliability and confidence."
            />
          </div>

          <div className="mini-grid two-up">
            {reasons.map((item) => (
              <Card key={item} className="check-card">
                <CheckCircle2 size={18} className="check-icon" />
                <span>{item}</span>
              </Card>
            ))}
          </div>
        </div>
      </section>

      <section id="Founder" className="section-block">
        <div className="container founder-grid align-center">
          <div className="founder-photo-wrap">
            <div className="visual-glow founder-glow" />
            <div className="founder-photo-card">
              <img src="/founder.jpg" alt="Viqhar Alam Khan Mohammed" className="founder-photo" />
            </div>
          </div>

          <div>
            <SectionTitle
              eyebrow="Founder Leadership"
              title="Viqhar Alam Khan Mohammed"
              text="Founder & CEO"
            />
            <p className="body-copy">
              StaffLink is led by a founder-driven vision focused on transforming workforce access into a more dependable, premium, and technology-enabled service model. The leadership behind StaffLink emphasizes execution, trust, modern branding, and long-term market relevance in the Sultanate of Oman.
            </p>

            <div className="mini-grid two-up founder-info-grid">
              <Card>
                <div className="info-label">Phone</div>
                <div className="info-value">+968 97771655</div>
              </Card>
              <Card>
                <div className="info-label">Email</div>
                <div className="info-value break">info@stafflink-oman.com</div>
              </Card>
              <Card className="wide-card">
                <div className="info-label">Location</div>
                <div className="info-value">Bousher Business Square, Muscat, Sultanate of Oman</div>
              </Card>
            </div>
          </div>
        </div>
      </section>

      <section id="Investors" className="section-block section-soft">
        <div className="container two-col">
          <div>
            <SectionTitle
              eyebrow="Investors"
              title="A premium workforce platform with strategic growth potential."
              text="StaffLink can be positioned for investors and strategic partners as a digitally enabled workforce solutions brand serving a real market need with stronger branding, customer trust, and service scalability."
            />

            <div className="mini-grid two-up">
              {[
                ['Brand-Led', 'Premium market perception'],
                ['Scalable', 'Multi-category growth path'],
                ['Digital Model', 'Mobile booking foundation'],
                ['Local Relevance', 'Built for Oman'],
              ].map(([title, text]) => (
                <Card key={title}>
                  <div className="mini-title">{title}</div>
                  <div className="mini-text">{text}</div>
                </Card>
              ))}
            </div>
          </div>

          <div className="stack-grid">
            {investorPoints.map((item) => (
              <Card key={item.title} className="investor-card">
                <div className="investor-head">
                  <Wallet size={18} className="check-icon" />
                  <h3>{item.title}</h3>
                </div>
                <p>{item.text}</p>
              </Card>
            ))}
          </div>
        </div>
      </section>

      <section className="section-block">
        <div className="container">
          <Card className="expansion-panel">
            <div className="two-col">
              <div>
                <SectionTitle
                  eyebrow="More Website Ideas"
                  title="Extra premium sections that make the platform feel even stronger."
                />
              </div>
              <div className="mini-grid two-up">
                {[
                  'Client testimonials and success stories',
                  'How it works step-by-step flow',
                  'FAQ for service clarity and trust',
                  'Business inquiry and partner form',
                  'Dedicated corporate packages section',
                  'Arabic + English bilingual expansion',
                ].map((idea) => (
                  <Card key={idea} className="idea-card">
                    {idea}
                  </Card>
                ))}
              </div>
            </div>
          </Card>
        </div>
      </section>

      <section className="faq-block">
        <div className="container">
          <div className="cards-grid three-up">
            {faq.map((item) => (
              <Card key={item.q} className="faq-card">
                <div className="faq-head">
                  <CircleHelp size={18} className="check-icon" />
                  <h3>{item.q}</h3>
                </div>
                <p>{item.a}</p>
              </Card>
            ))}
          </div>
        </div>
      </section>

      <section id="Contact" className="contact-section">
        <div className="container">
          <div className="contact-panel">
            <div>
              <div className="contact-eyebrow">Contact StaffLink</div>
              <h2>Build the future of workforce solutions with confidence.</h2>
              <p>
                Whether you are looking for workforce support, strategic collaboration, or early-stage partnership opportunities, StaffLink is positioned to serve the Sultanate of Oman with a premium, dependable, and scalable model.
              </p>
            </div>

            <div className="contact-card">
              <div className="contact-list">
                <div className="contact-item"><Star size={16} /><span><strong>Founder & CEO:</strong> Viqhar Alam Khan Mohammed</span></div>
                <div className="contact-item"><Phone size={16} /><span><strong>Phone:</strong> +968 97771655</span></div>
                <div className="contact-item"><Landmark size={16} /><span><strong>Email:</strong> info@stafflink-oman.com</span></div>
                <div className="contact-item"><MapPin size={16} /><span><strong>Location:</strong> Bousher Business Square, Muscat, Sultanate of Oman</span></div>
              </div>

              <div className="button-row compact">
                <ButtonLink href="tel:+96897771655">Call Now</ButtonLink>
                <ButtonLink href="mailto:info@stafflink-oman.com" variant="secondary">
                  Email Us
                </ButtonLink>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  )
}
```

---

## 6) `src/styles.css`

```css
:root {
  font-family: Inter, Arial, sans-serif;
  color: #3f1f1f;
  background: #f7f1ea;
  line-height: 1.5;
  font-weight: 400;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  min-width: 320px;
  background: #f7f1ea;
  color: #3f1f1f;
}

a {
  color: inherit;
  text-decoration: none;
}

img {
  display: block;
  max-width: 100%;
}

.page-shell {
  overflow-x: hidden;
}

.container {
  width: min(1200px, calc(100% - 32px));
  margin: 0 auto;
}

.hero-section {
  position: relative;
  overflow: hidden;
  padding: 32px 0 48px;
}

.hero-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at top right, rgba(183, 134, 74, 0.22), transparent 30%),
    radial-gradient(circle at left, rgba(109, 35, 35, 0.14), transparent 35%),
    linear-gradient(180deg, #f8f2eb 0%, #efe4d8 100%);
}

.topbar {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 24px;
  margin-bottom: 56px;
}

.brand-wrap {
  display: flex;
  align-items: center;
  gap: 16px;
  width: fit-content;
  padding: 12px 16px;
  border: 1px solid rgba(213, 183, 141, 0.5);
  border-radius: 28px;
  background: rgba(255, 255, 255, 0.7);
  box-shadow: 0 16px 34px rgba(185, 138, 85, 0.12);
  backdrop-filter: blur(10px);
}

.brand-logo {
  height: 64px;
  width: auto;
  object-fit: contain;
  border-radius: 12px;
}

.brand-name {
  font-size: 32px;
  font-weight: 700;
  color: #6b2a2b;
  letter-spacing: -0.03em;
}

.brand-tagline {
  font-size: 14px;
  color: #7b5a46;
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.nav-links a {
  padding: 10px 14px;
  border-radius: 999px;
  color: #6a4d3d;
  transition: 0.2s ease;
}

.nav-links a:hover {
  background: rgba(255, 255, 255, 0.6);
  color: #6b2a2b;
}

.hero-grid {
  position: relative;
  display: grid;
  gap: 48px;
  align-items: center;
}

.pill {
  display: inline-flex;
  align-items: center;
  padding: 10px 16px;
  border: 1px solid rgba(200, 165, 107, 0.4);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.6);
  color: #9b6f3f;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  backdrop-filter: blur(10px);
}

.hero-section h1 {
  max-width: 760px;
  margin: 24px 0 0;
  color: #5e2324;
  font-size: clamp(42px, 7vw, 64px);
  line-height: 1.04;
  letter-spacing: -0.04em;
}

.hero-copy,
.body-copy,
.section-title p,
.service-card p,
.investor-card p,
.faq-card p,
.contact-panel p,
.panel-stack p,
.mini-text {
  color: #6a4d3d;
  font-size: 16px;
  line-height: 1.9;
}

.button-row {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 32px;
}

.button-row.compact {
  margin-top: 24px;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 52px;
  padding: 0 24px;
  border-radius: 18px;
  font-size: 14px;
  font-weight: 700;
  transition: transform 0.2s ease, background 0.2s ease, color 0.2s ease;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  background: #6b2a2b;
  color: white;
  box-shadow: 0 18px 40px rgba(107, 42, 43, 0.18);
}

.btn-primary:hover {
  background: #5b2021;
}

.btn-secondary {
  border: 1px solid rgba(200, 165, 107, 0.9);
  background: rgba(255, 255, 255, 0.75);
  color: #6b2a2b;
}

.stats-grid,
.cards-grid,
.mini-grid,
.stack-grid {
  display: grid;
  gap: 16px;
}

.stats-grid {
  margin-top: 40px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.card {
  border: 1px solid rgba(220, 193, 154, 0.6);
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.72);
  box-shadow: 0 10px 24px rgba(201, 168, 126, 0.08);
  backdrop-filter: blur(8px);
  padding: 20px;
}

.stat-value {
  color: #8b5f32;
  font-size: 24px;
  font-weight: 700;
}

.stat-label,
.info-label,
.contact-eyebrow,
.eyebrow {
  color: #9b6f3f;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 12px;
  font-weight: 700;
}

.visual-wrap {
  position: relative;
}

.visual-glow {
  position: absolute;
  inset: -24px;
  border-radius: 40px;
  background: radial-gradient(circle, rgba(199, 157, 91, 0.24), transparent 55%);
  filter: blur(30px);
}

.main-visual-card,
.founder-photo-card,
.image-panel {
  position: relative;
  overflow: hidden;
  border-radius: 32px;
  border: 1px solid rgba(215, 185, 143, 0.5);
  background: rgba(255, 255, 255, 0.55);
  box-shadow: 0 24px 50px rgba(155, 127, 93, 0.2);
}

.main-visual-card {
  padding: 12px;
}

.main-visual-image,
.cover-image,
.founder-photo {
  width: 100%;
  border-radius: 24px;
  object-fit: cover;
}

.floating-badge {
  position: absolute;
  left: 24px;
  bottom: -18px;
  padding: 12px 18px;
  border-radius: 18px;
  border: 1px solid rgba(215, 185, 143, 0.6);
  background: #6b2a2b;
  color: white;
  font-size: 14px;
  box-shadow: 0 14px 30px rgba(107, 42, 43, 0.2);
}

.section-tight {
  padding: 12px 0 20px;
}

.section-block {
  padding: 80px 0;
}

.section-soft {
  background: rgba(255, 255, 255, 0.45);
  border-top: 1px solid rgba(226, 205, 176, 0.6);
  border-bottom: 1px solid rgba(226, 205, 176, 0.6);
}

.section-gradient {
  background: linear-gradient(180deg, rgba(255, 250, 245, 0.8), rgba(245, 236, 226, 0.95));
  border-top: 1px solid rgba(226, 205, 176, 0.6);
  border-bottom: 1px solid rgba(226, 205, 176, 0.6);
}

.section-title h2,
.contact-panel h2 {
  margin: 12px 0 0;
  color: #5e2324;
  font-size: clamp(30px, 4vw, 46px);
  line-height: 1.15;
  letter-spacing: -0.03em;
}

.section-title p {
  margin-top: 20px;
  max-width: 720px;
}

.two-col,
.founder-grid,
.contact-panel {
  display: grid;
  gap: 28px;
}

.feature-panel {
  padding: 32px;
}

.panel-title,
.service-card h3,
.investor-card h3,
.faq-card h3,
.mini-title,
.info-value {
  color: #5e2324;
  font-weight: 700;
}

.panel-title {
  font-size: 18px;
  color: #6b2a2b;
}

.panel-stack {
  display: grid;
  gap: 16px;
  margin-top: 20px;
}

.three-up {
  grid-template-columns: 1fr;
}

.four-up,
.two-up {
  grid-template-columns: 1fr;
}

.service-card .icon-box {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  margin-bottom: 16px;
  border-radius: 16px;
  background: linear-gradient(135deg, #6b2a2b, #c79c5b);
  color: white;
}

.service-card h3,
.investor-card h3,
.faq-card h3 {
  margin: 0;
  font-size: 20px;
}

.service-card p,
.investor-card p,
.faq-card p {
  margin: 16px 0 0;
  font-size: 14px;
}

.tag-card {
  font-size: 14px;
  font-weight: 600;
  color: #6b2a2b;
}

.check-card,
.faq-head,
.investor-head,
.contact-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.check-icon {
  color: #9b6f3f;
  flex-shrink: 0;
  margin-top: 2px;
}

.founder-photo-wrap {
  position: relative;
  max-width: 430px;
}

.founder-glow {
  inset: -28px;
}

.founder-photo-card {
  padding: 12px;
}

.founder-photo {
  border-radius: 26px;
  object-position: top;
}

.founder-info-grid .wide-card {
  grid-column: span 1;
}

.break {
  word-break: break-word;
}

.expansion-panel {
  padding: 32px;
}

.idea-card {
  font-size: 14px;
  font-weight: 600;
  color: #6b2a2b;
  background: #fffaf6;
}

.faq-block {
  padding: 0 0 40px;
}

.contact-section {
  padding: 0 0 64px;
}

.contact-panel {
  padding: 32px;
  border: 1px solid rgba(220, 191, 151, 0.6);
  border-radius: 32px;
  background: linear-gradient(90deg, #6b2a2b, #7a3230, #b4874c);
  color: white;
  box-shadow: 0 24px 50px rgba(126, 87, 48, 0.2);
}

.contact-panel h2,
.contact-panel p {
  color: white;
}

.contact-eyebrow {
  color: #f3dec2;
}

.contact-card {
  padding: 24px;
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(10px);
}

.contact-list {
  display: grid;
  gap: 16px;
  font-size: 14px;
}

.contact-item svg {
  flex-shrink: 0;
  margin-top: 2px;
}

@media (min-width: 768px) {
  .topbar {
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }

  .stats-grid,
  .four-up {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }

  .two-up {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .three-up {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .founder-info-grid .wide-card {
    grid-column: span 2;
  }

  .contact-panel {
    grid-template-columns: 1fr auto;
    align-items: center;
  }
}

@media (min-width: 980px) {
  .hero-grid {
    grid-template-columns: 1.05fr 0.95fr;
  }

  .two-col {
    grid-template-columns: 1fr 1fr;
  }

  .founder-grid {
    grid-template-columns: 0.85fr 1.15fr;
  }

  .three-up {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
```

---

## 7) Add images to `public/`

Create a `public` folder and place these files inside:

- `logo.jpg`
- `founder.jpg`
- `app-showcase.jpg`
- `app-poster.jpg`

Use your actual StaffLink images and rename them exactly like this.

---

## 8) Final folder structure

```text
stafflink-website/
├─ public/
│  ├─ app-poster.jpg
│  ├─ app-showcase.jpg
│  ├─ founder.jpg
│  └─ logo.jpg
├─ src/
│  ├─ App.jsx
│  ├─ main.jsx
│  └─ styles.css
├─ index.html
├─ package.json
└─ vite.config.js
```

---

## 9) Run locally

```bash
npm install
npm run dev
```

---

## 10) Build for production

```bash
npm run build
```

---

## 11) Deploy to Vercel

After testing locally:

```bash
git init
git add .
git commit -m "Initial StaffLink website"
```

Push to GitHub, then import that repo into Vercel.

---

## 12) Quick improvements you can ask me for next

- WhatsApp floating button
- working contact form
- Arabic + English bilingual version
- dedicated investor page
- separate routed pages
- real app store / download section
- testimonials and partner logos

