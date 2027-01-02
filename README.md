# README.md

# 🧄 Drip & Garlic

A modern, animated restaurant landing page built with Next.js 15, GSAP, and Framer Motion. Features a stunning 3D menu book with scroll-triggered animations, floating food cards, and smooth page transitions.

![Drip & Garlic Preview](https://images.unsplash.com/photo-1561758033-d89a9ad46330?w=800&q=80)

## ✨ Features

- **3D Animated Menu Book** - Scroll-triggered book that opens with page-turning animations
- **Floating Food Cards** - Menu items fly out in 3D space with parallax effects
- **Smooth Loading Animation** - Staggered letter animation with spring physics
- **Interactive Hero Section** - Dynamic dripping sauce animations
- **Location Section** - Embedded map with business hours
- **Fully Responsive** - Optimized for mobile and desktop
- **Dark Theme** - Elegant dark UI with orange accents

## 🛠️ Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) (App Router)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **Animations**: [GSAP](https://greensock.com/gsap/) + [ScrollTrigger](https://greensock.com/scrolltrigger/)
- **Transitions**: [Framer Motion](https://www.framer.com/motion/)
- **Language**: TypeScript
- **Font**: Geist Sans & Geist Mono

## 📁 Project Structure
```
drip-and-garlic/
├── app/
│ ├── globals.css # Global styles & Tailwind imports
│ ├── layout.tsx # Root layout with fonts
│ └── page.tsx # Main landing page
├── components/
│ └── ui/
│ ├── drip-hero.tsx # Hero section with drip animations
│ ├── menu-book-3d.tsx # 3D animated menu book
│ ├── item-showcase.tsx # Featured items display
│ ├── drip-location.tsx # Location & hours section
│ ├── drip-landing.tsx # Main landing wrapper
│ ├── location-map.tsx # Map component
│ └── loader.tsx # Loading screen animation
├── lib/
│ └── utils.ts # Utility functions (cn)
├── public/ # Static assets
├── .gitignore
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── tailwind.config.ts
└── tsconfig.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm, yarn, or pnpm

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/rehan-devs/drip-and-garlic.git
   cd drip-and-garlic
Install dependencies

```bash

npm install
# or
yarn install
# or
pnpm install

Run the development server

npm run dev
# or
yarn dev
# or
pnpm dev
```
---
Open in browser
Navigate to http://localhost:3000
---

### 📦 Dependencies
- JSON
```bash
{
  "dependencies": {
    "next": "15.x",
    "react": "19.x",
    "react-dom": "19.x",
    "gsap": "^3.12.x",
    "motion": "^12.x",
    "clsx": "^2.x",
    "tailwind-merge": "^2.x"
  }
}
```
---

### 🎨 Customization
- Colors

The theme uses a warm color palette defined throughout the components:
```bash
Primary Orange: #E88D2A
Light Orange: #F5A623
Dark Orange: #C76D1A
Background: #0A0A0A
Text Light: #FFF5E6
Text Muted: #A8A29E
Menu Items
Edit the defaultCategories array in components/ui/menu-book-3d.tsx to customize menu items:
```
---

### TypeScript
---
```bash
const defaultCategories: MenuCategory[] = [
  {
    title: "Your Category",
    emoji: "🍕",
    items: [
      {
        name: "Item Name",
        description: "Item description",
        price: "$10",
        badge: "🔥 POPULAR",
        image: "https://your-image-url.com"
      }
    ]
  }
];
Business Info

Update the DripLocation component props for your business details:
```
### React
```bash
<DripLocation
  heading="Find us"
  address="Your Address Here"
  phone="(555) 123-4567"
  instagram="@yourbusiness"
  hours={[
    { days: "Mon-Fri", time: "9AM - 9PM" },
    { days: "Sat-Sun", time: "10AM - 10PM" }
  ]}
/>

```

### 🔧 Scripts
```bash
Command	Description
npm run dev	Start development server
npm run build	Build for production
npm run start	Start production server
npm run lint	Run ESLint

```

### 📱 Responsive Breakpoints
```bash
Mobile: < 768px (simplified animations)
Desktop: ≥ 768px (full 3D effects)
⚡ Performance
GSAP animations use will-change for GPU acceleration
Images use loading="lazy" for deferred loading
ScrollTrigger is only registered on client-side
Loader component prevents layout shift on initial load

```

### 🌐 Deployment
```bash
Vercel (Recommended)
Deploy with Vercel

Push to GitHub
Import project in Vercel
Deploy automatically
Other Platforms
Bash

npm run build
npm run start

```
---
### 📄 License
MIT License - feel free to use this for your own projects!

---

### 🙏 Credits
Food images from Unsplash
Icons and emojis from native system fonts
Animation inspiration from modern restaurant websites
<!-- gitpulse:contribution index="1" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="2" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="3" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="4" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="5" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="6" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="7" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="8" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="9" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="10" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="11" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="12" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="13" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="14" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="15" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="16" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="17" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="18" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="19" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="20" timestamp="2026-05-15" -->
<!-- gitpulse:contribution index="21" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="22" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="23" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="24" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="25" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="26" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="27" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="28" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="29" timestamp="2026-06-04" -->
<!-- gitpulse:contribution index="30" timestamp="2026-06-04" --><!-- gitpulse:contribution index="1788143301" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788191487" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788211106" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788226752" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788268002" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788289961" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788310147" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788352451" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788376404" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788397049" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788439019" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788462375" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788482820" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788525055" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788547746" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788568651" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788608343" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788630904" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788654889" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788695900" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788717682" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788741700" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788789527" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788809760" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788828864" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788871081" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788894929" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788915773" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788957879" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788980703" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1789001468" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789044178" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789066622" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789087789" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789130234" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789153133" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789174495" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789214297" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789236364" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789259850" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789304806" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789324368" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789346683" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789397057" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789416565" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789434623" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789477738" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789500712" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789520793" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789564169" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789586557" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789607120" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789650195" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789673616" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789693359" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789735415" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789757560" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789779523" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789820258" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789842318" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789864779" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789908714" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789928962" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789951836" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790002273" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790021762" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790040365" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790082412" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790105659" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790126129" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790169715" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790191592" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790211935" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790255625" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790279272" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790298520" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790342140" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790365814" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790385106" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790426431" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790449278" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790471117" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790515930" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790537560" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790558664" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790612882" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790648933" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790692657" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790713629" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790733020" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790779061" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790800383" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790819299" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790867179" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790887686" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790906449" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790951258" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790972510" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790991807" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791032552" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791054026" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791080683" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791121311" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791141106" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791164220" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791218911" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791254503" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791297904" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791319662" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791338763" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791385531" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791406811" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791426703" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791472415" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791493330" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791514050" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791557926" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791578001" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791597934" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791641646" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791661590" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791682417" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791729555" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791748499" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791770643" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791825809" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791861672" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791905734" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791925167" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791941754" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1791983934" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792007919" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792026763" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792069474" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792093317" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792112399" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792155673" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792178359" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792199030" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792238309" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792260590" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792283961" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792326416" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792348059" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792370954" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792423041" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792443169" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792460129" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792502458" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792525787" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792545471" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792589215" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792612519" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792631622" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792675683" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792698284" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792717978" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792760699" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792784819" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792804934" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792844839" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792866923" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792889420" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792933060" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792953829" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792976317" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793026302" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793048019" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793065750" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793109523" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793132794" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793152881" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793199106" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793220402" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793239580" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793285818" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793307154" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793327070" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793371823" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793391866" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793412091" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793456275" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793475839" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793497888" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793544309" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793563910" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793585217" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793641809" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793677804" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793720985" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793741390" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793760892" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793807847" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793828761" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793848228" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793894989" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793934666" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793979588" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793999795" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1794018735" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794062437" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794081183" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794103398" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794149169" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794168734" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794190959" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794248472" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794284952" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794364320" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794412315" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794436131" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794454624" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794501310" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794539320" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794585317" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794606521" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794624869" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794667574" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794687947" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794709437" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794756127" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794775780" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794796460" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794851844" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794891433" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794936181" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794974496" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795021023" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795060698" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795107817" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795146704" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795192946" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795232692" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795276467" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795296420" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795315771" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795362945" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795383271" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795404631" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795463473" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795502766" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795548012" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795583608" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795631155" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795668123" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795716479" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795754837" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795801858" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795840297" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795883882" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795922922" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1795970618" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1796010998" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796071800" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796124595" timestamp="2026-12-01" -->
<!-- gitpulse:contribution index="1796218492" timestamp="2026-12-02" -->
<!-- gitpulse:contribution index="1796320273" timestamp="2026-12-03" -->
<!-- gitpulse:contribution index="1796383567" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796425148" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796443926" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796489367" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796528479" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796575742" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796615984" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796678744" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796716857" timestamp="2026-12-08" -->
<!-- gitpulse:contribution index="1796780373" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796857536" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796951243" timestamp="2026-12-11" -->
<!-- gitpulse:contribution index="1797037822" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797118938" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797204572" timestamp="2026-12-13" -->
<!-- gitpulse:contribution index="1797309050" timestamp="2026-12-15" -->
<!-- gitpulse:contribution index="1797391726" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797446356" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797476449" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797519134" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797538662" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797558998" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797604866" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797625140" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797645244" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797688309" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797708624" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797730825" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797775477" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797796033" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797817746" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797874527" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797910855" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797953647" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797974056" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797995089" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798039829" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798059857" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798081212" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798125966" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798146049" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798167236" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798212513" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798232817" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798253167" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798296045" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798314949" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798337747" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798383863" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798402918" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798425594" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798482838" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798518804" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798560822" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798600487" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798645949" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798667296" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798687511" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798732745" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798753675" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798774276" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798820540" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798859080" timestamp="2027-01-02" -->
