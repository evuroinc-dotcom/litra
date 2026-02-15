# litra™ - The Intellectual Companion Platform

> *Where luxury hardware meets cutting-edge AI for the modern bibliophile.*

litra™ is a premium ecosystem designed for deep thinkers, classic literature enthusiasts, and those who demand the finest audio experience. It merges bespoke hardware, philosophical AI, and personalized content into a cohesive intellectual companion platform.

## 🎯 Platform Vision

litra™ reimagines how we engage with literature and ideas through:

- **Luxury Hardware**: Literature-themed earbuds with bespoke sound signatures inspired by classics like *The Great Gatsby* and *Moby Dick*
- **The Roundtable**: AI-powered philosophical debates with history's greatest minds (Marcus Aurelius, Virginia Woolf, etc.)
- **Creator Studio**: Turn physical book pages into instant, high-quality audio narrations using Vision AI and TTS
- **Personalized Ecosystem**: From conversational CRM to sound-signature recommendations
- **Creator Portals**: Specialized ecosystems for authors (Maximus Vault) and narrators (Narrator's Guild)

## 🏗️ Architecture

### Core Stack
- **Framework**: Next.js 15 (App Router) - High-performance server-side rendering
- **Styling**: Tailwind CSS + Shadcn UI - Customized "Mahogany and Amber" theme
- **AI Engine**: Google Genkit - Complex flows (OCR, TTS, multi-agent reasoning)
- **Database & Auth**: Firebase Firestore + Firebase Auth
- **3D Visuals**: Three.js - Interactive earbud previews
- **Language**: TypeScript - Type-safe development

### Project Structure

```
litra/
├── app/                          # Next.js App Router
│   ├── layout.tsx               # Root layout
│   ├── page.tsx                 # Home page
│   ├── globals.css              # Global styles
│   ├── (auth)/                  # Auth routes
│   ├── (main)/                  # Main app routes
│   └── api/                     # API routes
├── components/
│   ├── ui/                      # Shadcn components
│   ├── common/                  # Reusable components
│   ├── earbud/                  # 3D earbud preview
│   ├── roundtable/              # AI conversation UI
│   └── creator-studio/          # OCR & TTS components
├── lib/
│   ├── firebase/                # Firebase configuration
│   ├── genkit/                  # Genkit flows
│   ├── ai/                      # AI utilities
│   ├── hooks/                   # Custom hooks
│   ├── utils/                   # Utility functions
│   └── types/                   # TypeScript types
├── public/                      # Static assets
└── styles/                      # Global styles
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn
- Firebase project
- Google Cloud project with Genkit enabled

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/evuroinc-dotcom/litra.git
   cd litra
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Fill in your Firebase and Google Genkit credentials.

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📦 Key Features (In Development)

- [ ] User authentication & profiles
- [ ] The Roundtable (AI philosopher conversations)
- [ ] Creator Studio (OCR + TTS)
- [ ] 3D earbud customizer
- [ ] Personalized sound signature recommendations
- [ ] Maximus Vault (author portal)
- [ ] Narrator's Guild (voice talent portal)
- [ ] Social features & community discussions

## 🎨 Design System

The platform uses a carefully curated "Mahogany and Amber" color palette to evoke an intellectual, cozy atmosphere:

- **Mahogany**: Primary brand color (#8b6f3c, #563f27)
- **Amber**: Accent color (#f59e0b, #d97706)
- **Typography**: Dm Sans (sans-serif), Playfair Display (serif)

## 🔐 Security & Privacy

- Firebase Auth for secure user management
- Firestore security rules for data protection
- Environment variables for sensitive configuration
- Server-side operations via Next.js API routes

## 📚 Documentation

- [Firebase Setup Guide](./docs/firebase-setup.md)
- [Genkit Integration](./docs/genkit-setup.md)
- [Component Library](./docs/components.md)
- [API Reference](./docs/api.md)

## 🤝 Contributing

We welcome contributions! Please read our [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## 📄 License

MIT License - See [LICENSE](./LICENSE) for details

## 🙏 Acknowledgments

litra™ is inspired by:
- The timeless wisdom of classic literature
- The philosophy of premium craftsmanship
- The future of AI-powered personalization

---

*litra™ - Because great minds deserve great audio.*