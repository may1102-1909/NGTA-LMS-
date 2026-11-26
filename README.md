# NGTA LMS — NextGen Testing Academy

> **An end-to-end, high-performance creator & technical learning management system built for NextGen Testing Academy.**

NGTA LMS is an enterprise-grade online education, live coaching, and community platform engineered with Next.js 14, TypeScript, Tailwind CSS (Swiss Design System), Prisma ORM, and Supabase.

---

## 🌟 Key Features

### 🎓 Comprehensive Learning Experience
- **Hierarchical Curriculum:** Multi-format learning with Courses, Modules, Chapters, and Lessons (Video, Audio, PDF, Text, and Downloadable Resources).
- **Interactive Course Player:** Fast video streaming, progress tracking, resume-where-you-left-off playback, and lesson completion checkoffs.
- **Verifiable Digital Certificates:** Tamper-proof certificate generation with unique credential IDs and public `/verify/[id]` verification routes.

### 🏆 Gamification & Engagement
- **30-Day Challenges:** Daily actionable learning challenges with tracking and automated milestone unlocks.
- **Leaderboards & Badges:** XP points, streak counters, and reward badges to boost student retention.
- **Interactive 3D Elements:** Immersive visual design with Three.js interactive avatars and reward trophies.

### 💬 Community & Networking
- **Community Feed:** Discussion channels, social posts, comments, likes, and cohort networking.
- **Mentorship & Live Sessions:** 1-on-1 consultation scheduling, calendar integration, and live workshop hubs.

### 💳 Commerce & Subscriptions
- **Indian Payment Rails:** Native integration with Razorpay supporting UPI, NetBanking, Credit/Debit cards, and Wallets.
- **Tiered Memberships:** Multi-tier subscriptions (`FREE`, `BASIC`, `PRO`, `PREMIUM`) with automated role-based content gating.

### 🔔 Real-time Notifications & Settings
- **Web Push Notifications:** Browser-native push notification engine via VAPID and Service Workers (`sw.js`).
- **Profile & Preference Hub:** Customizable user settings, avatar selection, notification toggles, and security settings.

---

## 🎨 Design Philosophy: Swiss Style

The platform strictly adheres to the **International Typographic Style (Swiss Style)**:
- **Mathematical Grid:** Rigid, structured asymmetric layouts for rational visual balance.
- **Typography-First Hierarchy:** High-contrast sans-serif type scales (`Inter` / `Helvetica Neue`).
- **Functional Contrast:** Clean monochrome palette (`#09090B` / `#FAFAFA`) accented with high-impact spot colors like **International Klein Blue** (`#0038FF`).
- **Content-First Minimalism:** Intentional use of whitespace and zero frivolous visual noise.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | [Next.js 14](https://nextjs.org/) (App Router, Server Actions) |
| **Language** | [TypeScript](https://www.typescriptlang.org/) |
| **UI & Styling** | [Tailwind CSS](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), [Lucide React](https://lucide.dev/) |
| **Database & ORM** | [PostgreSQL](https://www.postgresql.org/) (via [Supabase](https://supabase.com/)), [Prisma ORM](https://www.prisma.io/) |
| **Authentication** | [Supabase Auth](https://supabase.com/auth) & JWT RBAC |
| **Payments** | [Razorpay](https://razorpay.com/) (UPI / Cards / NetBanking) |
| **3D Graphics** | [Three.js](https://threejs.org/) |
| **Push Notifications** | [Web-Push](https://www.npmjs.com/package/web-push) (VAPID) |

---

## 📂 Project Structure

```text
ngta-lms/
├── prisma/
│   └── schema.prisma         # Multi-schema Prisma database definition
├── public/
│   ├── avatars/              # 2D & 3D avatar assets
│   ├── sw.js                 # Service Worker for push notifications
│   └── ...                   # Static graphics and icons
├── src/
│   ├── app/                  # Next.js 14 App Router routes
│   │   ├── (public)/         # Landing, courses catalog, legal pages
│   │   ├── 1-on-1-mentorship # Mentorship booking flow
│   │   ├── 30-day-challenge  # Daily challenge tracking & tasks
│   │   ├── auth/             # Login, signup, reset password, callback
│   │   ├── certificate/      # Certificate preview & generation
│   │   ├── community/        # Feed, channels, and social posts
│   │   ├── courses/          # Course listing and detail pages
│   │   ├── dashboard/        # Learner & admin overview
│   │   ├── leaderboard/      # Student rankings & points
│   │   ├── learn/            # Course learning player
│   │   ├── memberships/      # Pricing & subscription tiers
│   │   ├── settings/         # Profile, notifications, preferences
│   │   └── verify/           # Public certificate verification
│   ├── components/           # Reusable UI & feature components
│   ├── lib/                  # Database client, auth, utilities, push services
│   └── types/                # TypeScript type definitions
├── .env.example              # Template for environment configuration
├── package.json              # Project metadata and dependencies
└── tailwind.config.ts        # Tailwind Swiss Design tokens
```

---

## 🚀 Getting Started

### 1. Prerequisites
Ensure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (v18.17.0 or higher recommended)
- [npm](https://www.npmjs.com/) or [pnpm](https://pnpm.io/)
- A [Supabase](https://supabase.com/) project (PostgreSQL)

### 2. Clone the Repository
```bash
git clone <repository-url>
cd "NGTA LMS"
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```
Fill in the required credentials:
```env
# Supabase PostgreSQL Database Connection (Prisma)
DATABASE_URL="postgresql://postgres:[PASSWORD]@db.[PROJECT_REF].supabase.co:5432/postgres"
DIRECT_URL="postgresql://postgres:[PASSWORD]@db.[PROJECT_REF].supabase.co:5432/postgres"

# Supabase API Credentials
NEXT_PUBLIC_SUPABASE_URL=https://[PROJECT_REF].supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Web Push Notifications (VAPID)
NEXT_PUBLIC_VAPID_PUBLIC_KEY=your_public_vapid_key
VAPID_PRIVATE_KEY=your_private_vapid_key
VAPID_SUBJECT="mailto:admin@ngtalms.com"

# Razorpay Payment Gateway (Live / Test)
NEXT_PUBLIC_RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

### 5. Generate Prisma Client
```bash
npx prisma generate
```

### 6. Run the Development Server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

## 📜 Available Scripts

| Command | Action |
| :--- | :--- |
| `npm run dev` | Starts local Next.js development server on port 3000 |
| `npm run build` | Generates Prisma client and creates production build |
| `npm run start` | Boots the optimized production server |
| `npm run lint` | Runs ESLint analysis across codebase |

---

## 📄 License & Ownership
Copyright © NextGen Testing Academy (NGTA). All rights reserved.
