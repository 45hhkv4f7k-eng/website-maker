# website-maker

adspark-ai/
├── app/
│   ├── api/
│   │   └── generate/
│   │       └── route.ts
│   ├── generator/
│   │   └── page.tsx
│   ├── pricing/
│   │   └── page.tsx
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── .env.example
├── next-env.d.ts
├── next.config.mjs
├── package.json
├── postcss.config.js
├── tailwind.config.ts
└── tsconfig.json

// FILE: package.json
{
  "name": "adspark-ai",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "14.2.5",
    "react": "18.3.1",
    "react-dom": "18.3.1",
    "openai": "^4.56.0"
  },
  "devDependencies": {
    "typescript": "^5.5.4",
    "@types/node": "^22.5.4",
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "tailwindcss": "^3.4.10",
    "postcss": "^8.4.45",
    "autoprefixer": "^10.4.20"
  }
}

// FILE: tsconfig.json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }]
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}

// FILE: next-env.d.ts
/// <reference types="next" />
/// <reference types="next/image-types/global" />

// NOTE: This file should not be edited

// FILE: next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {};

export default nextConfig;

// FILE: postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};

// FILE: tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  content: ['./app/**/*.{ts,tsx}', './components/**/*.{ts,tsx}'],
  theme: {
    extend: {},
  },
  plugins: [],
};

export default config;

// FILE: .env.example
OPENAI_API_KEY=your_key_here

// FILE: app/globals.css
@tailwind base;
@tailwind components;
@tailwind utilities;

html,
body {
  margin: 0;
  padding: 0;
  background: #020617;
  color: white;
  font-family: Arial, Helvetica, sans-serif;
}

input,
select,
button {
  font: inherit;
}

// FILE: app/layout.tsx
import './globals.css';

export const metadata = {
  title: 'AdSpark AI',
  description: 'Free AI ad generator for businesses',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}

// FILE: app/page.tsx
import Link from 'next/link';

export default function Home() {
  return (
    <main className="min-h-screen bg-slate-950 text-white">
      <section className="mx-auto max-w-6xl px-6 py-20">
        <div className="max-w-3xl">
          <p className="mb-4 inline-block rounded-full bg-cyan-500/10 px-4 py-2 text-sm text-cyan-300">
            Free AI ad maker for businesses
          </p>

          <h1 className="text-5xl font-bold tracking-tight md:text-7xl">
            Generate ads for your business in seconds.
          </h1>

          <p className="mt-6 text-lg text-slate-300 md:text-xl">
            Enter your offer, choose your platform, and get ad copy variations
            for Facebook, Google, TikTok, and more.
          </p>

          <div className="mt-8 flex flex-wrap gap-4">
            <Link
              href="/generator"
              className="rounded-xl bg-cyan-400 px-6 py-3 font-semibold text-slate-950"
            >
              Start Free
            </Link>

            <Link
              href="/pricing"
              className="rounded-xl border border-white/20 px-6 py-3 font-semibold"
            >
              See Pricing
            </Link>
          </div>

          <div className="mt-10 grid gap-4 md:grid-cols-3">
            {['Free to try', 'No credit card', 'Fast ad variations'].map(
              (item) => (
                <div
                  key={item}
                  className="rounded-2xl border border-white/10 bg-white/5 p-5"
                >
                  <p className="font-medium">{item}</p>
                </div>
              )
            )}
          </div>
        </div>
      </section>
    </main>
  );
}

// FILE: app/pricing/page.tsx
export default function PricingPage() {
  return (
    <main className="min-h-screen bg-slate-950 px-6 py-16 text-white">
      <div className="mx-auto max-w-5xl">
        <h1 className="text-4xl font-bold">Pricing</h1>
        <p className="mt-3 text-slate-300">
          Start free, upgrade when you need more volume.
        </p>

        <div className="mt-10 grid gap-6 md:grid-cols-3">
          {[
            ['Free', '$0/mo', '3 generations/day, copy-only, basic templates'],
            ['Pro', '$19/mo', 'Unlimited generations, saved history, better outputs'],
            ['Business', '$49/mo', 'Brand kit, team access, priority generation'],
          ].map(([name, price, features]) => (
            <div
              key={name}
              className="rounded-3xl border border-white/10 bg-white/5 p-6"
            >
              <h2 className="text-2xl font-semibold">{name}</h2>
              <p className="mt-2 text-3xl font-bold text-cyan-300">{price}</p>
              <p className="mt-4 text-slate-300">{features}</p>
            </div>
          ))}
        </div>
      </div>
    </main>
  );
}

// FILE: app/generator/page.tsx
'use client';

import { useState } from 'react';

export default function GeneratorPage() {
  const [form, setForm] = useState({
    business: '',
    offer: '',
    audience: '',
    platform: 'Facebook',
    tone: 'Friendly',
  });

  const [loading, setLoading] = useState(false);
  const [ads, setAds] = useState<string[]>([]);
  const [error, setError] = useState('');
  const [remaining, setRemaining] = useState<number | null>(null);

  const submit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError('');
    setAds([]);

    try {
      const res = await fetch('/api/generate', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(form),
      });

      const data = await res.json();
      if (!res.ok) throw new Error(data.error || 'Failed to generate ads');

      setAds(data.ads || []);
      if (typeof data.remaining === 'number') setRemaining(data.remaining);
    } catch (err: any) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <main className="min-h-screen bg-slate-950 px-6 py-12 text-white">
      <div className="mx-auto grid max-w-6xl gap-10 md:grid-cols-2">
        <form
          onSubmit={submit}
          className="rounded-3xl border border-white/10 bg-white/5 p-6"
        >
          <h1 className="text-3xl font-bold">AI Ad Generator</h1>
          <p className="mt-2 text-slate-300">
            Free users get 3 generations per day.
          </p>
          {remaining !== null && (
            <p className="mt-2 text-sm text-cyan-300">
              Free generations remaining today: {remaining}
            </p>
          )}

          {[
            ['business', 'Business name'],
            ['offer', 'Offer or product'],
            ['audience', 'Target audience'],
          ].map(([key, label]) => (
            <label key={key} className="mt-5 block">
              <span className="mb-2 block text-sm text-slate-300">{label}</span>
              <input
                className="w-full rounded-xl border border-white/10 bg-slate-900 px-4 py-3 outline-none"
                value={(form as any)[key]}
                onChange={(e) =>
                  setForm({ ...form, [key]: e.target.value })
                }
                required
              />
            </label>
          ))}

          <label className="mt-5 block">
            <span className="mb-2 block text-sm text-slate-300">Platform</span>
            <select
              className="w-full rounded-xl border border-white/10 bg-slate-900 px-4 py-3 outline-none"
              value={form.platform}
              onChange={(e) =>
                setForm({ ...form, platform: e.target.value })
              }
            >
              {['Facebook', 'Google', 'TikTok', 'Instagram', 'LinkedIn'].map(
                (p) => (
                  <option key={p}>{p}</option>
                )
              )}
            </select>
          </label>

          <label className="mt-5 block">
            <span className="mb-2 block text-sm text-slate-300">Tone</span>
            <select
              className="w-full rounded-xl border border-white/10 bg-slate-900 px-4 py-3 outline-none"
              value={form.tone}
              onChange={(e) => setForm({ ...form, tone: e.target.value })}
            >
              {['Friendly', 'Professional', 'Urgent', 'Luxury', 'Bold'].map(
                (t) => (
                  <option key={t}>{t}</option>
                )
              )}
            </select>
          </label>

          <button
            disabled={loading}
            className="mt-6 w-full rounded-xl bg-cyan-400 px-4 py-3 font-semibold text-slate-950 disabled:opacity-50"
          >
            {loading ? 'Generating...' : 'Generate Ads'}
          </button>

          {error && <p className="mt-4 text-red-400">{error}</p>}
        </form>

        <div className="rounded-3xl border border-white/10 bg-white/5 p-6">
          <h2 className="text-2xl font-semibold">Results</h2>
          <div className="mt-4 space-y-4">
            {ads.length > 0 ? (
              ads.map((ad, i) => (
                <div
                  key={i}
                  className="rounded-2xl border border-white/10 bg-slate-900 p-4"
                >
                  <p className="whitespace-pre-wrap text-slate-200">{ad}</p>
                </div>
              ))
            ) : (
              <p className="text-slate-400">
                Your generated ads will appear here.
              </p>
            )}
          </div>
        </div>
      </div>
    </main>
  );
}

// FILE: app/api/generate/route.ts
import { NextResponse } from 'next/server';
import OpenAI from 'openai';

const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const FREE_LIMIT = 3;
const freeUsage = new Map<string, { count: number; day: string }>();

function getIp(req: Request) {
  return req.headers.get('x-forwarded-for')?.split(',')[0]?.trim() || 'anonymous';
}

export async function POST(req: Request) {
  try {
    const { business, offer, audience, platform, tone } = await req.json();

    if (!business || !offer || !audience) {
      return NextResponse.json({ error: 'Missing required fields' }, { status: 400 });
    }

    const ip = getIp(req);
    const today = new Date().toISOString().slice(0, 10);
    const record = freeUsage.get(ip);

    if (!record || record.day !== today) {
      freeUsage.set(ip, { count: 0, day: today });
    }

    const current = freeUsage.get(ip)!;
    if (current.count >= FREE_LIMIT) {
      return NextResponse.json(
        { error: 'Free limit reached. Upgrade to Pro for unlimited generations.' },
        { status: 429 }
      );
    }

    const prompt = `
Write 3 short ad variations for ${platform}.
Business: ${business}
Offer: ${offer}
Audience: ${audience}
Tone: ${tone}

Return only valid JSON in this exact format:
{"ads":["ad 1","ad 2","ad 3"]}
`;

    const completion = await client.chat.completions.create({
      model: 'gpt-4o-mini',
      messages: [{ role: 'user', content: prompt }],
      temperature: 0.9,
    });

    const text = completion.choices[0]?.message?.content || '{"ads":[]}';
    const parsed = JSON.parse(text);

    current.count += 1;
    freeUsage.set(ip, current);

    return NextResponse.json({
      ads: parsed.ads || [],
      remaining: Math.max(FREE_LIMIT - current.count, 0),
    });
  } catch {
    return NextResponse.json(
      { error: 'Unable to generate ads right now.' },
      { status: 500 }
    );
  }
}
