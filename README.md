# Root Cure Dental — Web Application

A modern, responsive web application built for **Dr. Ankita's Root Cure Multi-speciality Dental Clinic** (*Mira Road East, Thane, Mumbai Metropolitan Region*). Designed to deliver a calm, patient-first digital experience, the site showcases the clinic's treatments, technology, doctor credentials, and provides seamless appointment booking.

---

## How This Project Helps

- **Frictionless Appointment Booking:** Patients can reserve a consultation through the interactive `BookingModal` or connect directly with the clinic desk via one-click WhatsApp links across service cards, modals, and navigation.
- **Clear Treatment Discovery:** Presents specialized dental services—including 3D Digital Checkups, Ultrasonic Teeth Cleaning, Painless Single-Sitting Root Canals, Clear Aligners, Porcelain Veneers, and Pediatric Dentistry—with estimated durations and clinical highlights.
- **Interactive Service Exploration:** Features GSAP-powered 3D flipping cards (`SignatureServices`) and detailed treatment modals (`ServiceModal`) so patients understand each procedure before visiting.
- **Doctor & Clinic Transparency:** Dedicated **About Dr. Ankita** (`StudioView`) section highlighting Dr. Ankita Sarigaonkar's credentials (`B.D.S.`, Maharashtra Dental Council Regd. No. `A-39477`), clinic hours, patient ratings, and contact details.
- **Polished User Experience:** Hash-synced multi-view navigation (`#home`, `#treatments`, `#studio`) paired with a smooth GSAP curtain transition and Lenis smooth scrolling.

---

## Tech Stack (What Is Used)

| Category | Technology | Version |
| :--- | :--- | :--- |
| **UI Library** | React | `^19.2.4` |
| **Build Tool** | Vite | `^8.0.4` |
| **Styling** | Tailwind CSS (`@tailwindcss/vite`) | `^4.3.3` |
| **Animations** | GSAP | `^3.15.0` |
| **Smooth Scroll** | Lenis | `^1.3.26` |
| **Icons** | Lucide React | `^1.55.0` |
| **Typography** | Google Fonts (`Playfair Display`, `Plus Jakarta Sans`) | — |
| **Linting** | ESLint | `^9.39.4` |

---

## Project Structure

```text
rootcure/
├── index.html                  # Entry HTML with Google Fonts & SEO metadata
├── package.json                # Project dependencies and npm scripts
├── vite.config.js              # Vite configuration
├── eslint.config.js            # ESLint configuration
├── public/
│   └── images/                 # Clinic, doctor, and treatment imagery
└── src/
    ├── main.jsx                # React root mount
    ├── App.jsx                 # Hash-based view routing, Lenis & GSAP page transitions
    ├── index.css               # Global styles and Tailwind CSS entry
    ├── data/
    │   ├── clinicInfo.js       # Clinic details, hours, stats, and navigation links
    │   ├── doctors.js          # Doctor profile, credentials, and bio
    │   └── services.js         # Hero treatments, signature services, and treatment catalog
    └── components/
        ├── common/
        │   ├── Navbar.jsx      # Sticky header navigation
        │   ├── Footer.jsx      # Global footer with clinic info & links
        │   ├── BookingModal.jsx# Consultation booking modal with WhatsApp redirect
        │   └── ServiceModal.jsx# Detailed treatment protocol modal
        ├── home/
        │   ├── HomeHero.jsx    # Hero section with quick treatment selector
        │   ├── SignatureServices.jsx # GSAP 3D flip cards for core services
        │   └── ExcellenceAbout.jsx   # Clinic philosophy & stats overview
        ├── treatments/
        │   └── TreatmentsView.jsx    # Full treatments catalog view
        └── studio/
            └── StudioView.jsx        # Doctor & clinic showcase view
```

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (LTS recommended)
- `npm`

### Installation & Development

```bash
# Install dependencies
npm install

# Start the local development server
npm run dev
```

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite development server with HMR |
| `npm run build` | Builds the production bundle into `dist/` |
| `npm run preview` | Locally previews the production build |
| `npm run lint` | Runs ESLint across the codebase |
