# BotVault

BotVault hosts RiveScript-based rule-driven chatbots with zero hallucinations, full auditability, and predictable responses every single time. The explicit anti-ChatGPT for regulated industries.

![botvault-chatbots Architecture](docs/architecture.svg)

<details>
<summary>Technical Architecture &amp; Audit Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Entry["1. Entry & Interface (TypeScript/CSS)"]
        UI["package.json, page.tsx"]
    end
    subgraph Core["2. Audited Code Modules"]
        Logic["useSidebar, SidebarProvider, Sidebar, useChart"]
    end
    subgraph Data["3. State, Assets & Integrations"]
        Store["React, Supabase"]
        Audit["[AUDIT] No CI/CD workflow (.github/workflows)"]
    end
    UI -->|"Invokes / Events"| Logic
    Logic -->|"Reads / Writes"| Store
    Logic -.->|"Audit Finding"| Audit
```

</details>

## Features

- **Zero Hallucinations**: Rule-based responses eliminate AI hallucination risks
- **Full Auditability**: Complete rule trace for every response
- **Compliance-Ready**: Built for regulated industries (healthcare, legal, banking)
- **Predictable Responses**: Identical responses every single time
- **Cost Predictability**: Fixed pricing vs token-based LLM costs
- **Easy Setup**: Low complexity compared to LLM implementations

## How It Works

1. **Upload Your Rules**: Upload RiveScript `.rs` rule files defining exact bot behaviors
2. **Get API Endpoint**: Instantly receive a secure REST API endpoint with conversation logging
3. **Embed Widget**: Add our embeddable chat widget to your site—no coding required

## Comparison: Rule Bots vs LLM Bots

| Feature | BotVault (RiveScript) | LLM Chatbot |
|---------|----------------------|-------------|
| Response consistency | Always identical | Varies every time |
| Auditability | Full rule trace | Black box |
| Hallucination risk | Zero | Always present |
| Compliance-ready | Yes | Requires extensive guardrails |
| Setup complexity | Low | High |
| Cost predictability | Fixed | Token-based, variable |

## Use Cases

### Legal FAQ Bot
- Exact policy responses, zero interpretation of contract terms
- Perfect for law firms and legal departments

### Medical Triage Bot
- Symptom → "consult your doctor", nothing more
- HIPAA-ready with secure data handling

### Bank FAQ Bot
- Regulatory-approved answers only
- Complete audit trail included

### HR Policy Bot
- Consistent responses to employee policy questions
- No surprises, guaranteed compliance

## What is RiveScript?

RiveScript is a simple scripting language designed for chatbots. If you can write `if/then` statements, you can write RiveScript. Thousands of existing rule files are available, and we provide templates for common use cases.

## Tech Stack

- **Framework**: Next.js (`app/`, `next.config.mjs`)
- **Styling**: Tailwind CSS (`styles/`, `postcss.config.mjs`)
- **Components**: Radix UI / shadcn/ui (`components/`, `components.json`)
- **Icons**: Lucide React
- **Chat Engine**: RiveScript
- **Database**: Supabase (`setup.sql`)
- **Deployment**: Vercel (migrating to AWS)

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Configure environment variables by copying [`.env.example`](.env.example) to `.env.local`:

| Variable | Required | Example Value | Description |
| :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes | `https://your-project.supabase.co` | Supabase project URL for visitor tracking and signups |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes | `your_supabase_anon_key` | Supabase anonymous/public API key |

3. Run the development server on port `3002`:

```bash
npm run dev -- --port 3002
```

Open [http://localhost:3002](http://localhost:3002) with your browser to see the result.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Next.js development server (default port `3000`, or pass `-- --port 3002`) |
| `npm run build` | Build Next.js production bundle |
| `npm run start` | Start Next.js production server |
| `npm run lint` | Run ESLint (`eslint .`) |

## Supabase Integration

This project is integrated with Supabase for:
- **Visitor Tracking**: Automatically logs page views to `visitors` / `botvault_visitors`.
- **Early Access Signups**: Captures lead emails in `signups` / `botvault_signups`.
- **Analytics**: Pre-configured views for monitoring enterprise interest.

Run [`setup.sql`](setup.sql) in your Supabase SQL Editor to initialize the required tables and views before starting the app.

## FAQ

- **Do I need to know how to code?** No. RiveScript is rule-based, not programming
- **Is this HIPAA compliant?** BotVault is architected to support HIPAA compliance
- **Where is conversation data stored?** All data stored securely on AWS with encryption
- **Can I migrate an existing chatbot?** Yes, we help convert from other rule engines or reimplement LLM bots

## Contact

- **LinkedIn**: [Abhishek Sinha](https://www.linkedin.com/in/abhisheksinha1506/)
- **Email**: abhisheksinha1594@gmail.com

---

Currently in early access · Hosted on Vercel · Migrating to AWS for full launch
