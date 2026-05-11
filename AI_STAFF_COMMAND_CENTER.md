# AI Staff Command Center

A network-powered AI company lab management system using unlimited mobile data, cloud AI tools, and local orchestration.

## Mission
Build a mobile-data AI homelab using OpenWrt, old laptops, rooted Android, and cloud AI tools - sharing every setup, mistake, and result.

## Virtual Staff Structure

### 1. CEO / Strategy Officer
- **Tool**: ChatGPT Plus
- **Role**: Decide what to build, what to post, what to sell
- **Tasks**: Turn ideas into project plans, break large projects into daily tasks
- **Output**: Weekly plans, project specs, priority lists

### 2. Research Analyst
- **Tool**: Perplexity Pro
- **Role**: Fast research with sources
- **Tasks**: Find market gaps, research competitors, trending topics
- **Output**: Research briefs, source links, competitor notes

### 3. Technical Architect
- **Tool**: Gemini Pro
- **Role**: Long-context technical planning
- **Tasks**: Compare architectures, analyze docs, create implementation plans
- **Output**: Network diagrams, technical designs, architecture docs

### 4. Coding Assistant
- **Tools**: Qwen Studio, DeepSeek, JetBrains IDEs
- **Role**: Build and edit projects
- **Tasks**: Generate code, debug scripts, build tools, write APIs
- **Output**: Working scripts, web apps, automation tools

### 5. Content Strategist
- **Tools**: Grok, ChatGPT, Perplexity
- **Role**: Turn builds into X content
- **Tasks**: Write posts, generate hooks, analyze engagement
- **Output**: Daily posts, thread outlines, build-in-public updates

### 6. Network Engineer
- **Tools**: OpenWrt, Dell server, Tailscale, Cloudflare Tunnel
- **Role**: Keep infrastructure stable and secure
- **Tasks**: Manage tunnels, firewall, DNS, monitoring
- **Output**: Stable tunnels, private network, public demos

### 7. Memory Keeper
- **Tool**: Pieces OS, local notes, Git repo
- **Role**: Save prompts, decisions, code snippets, lessons
- **Output**: Personal company knowledge base

## Hardware Roles

### Dell Latitude 5400 (Main Server)
- i7 8th gen, 32GB RAM, 256GB SSD
- Role: AI operations backend, automation server, dashboard host
- OS: Ubuntu Server/Desktop
- Services: Docker, Tailscale, Cloudflare Tunnel, Git, Database

### HP Pavilion Gaming (Workstation)
- i5 8th gen, 32GB RAM, GTX 1050 Ti, 256GB SSD + 1TB HDD
- Role: Development, content creation, GPU experiments
- OS: Windows + WSL2 or dual-boot Linux
- Tools: JetBrains IDEs, video editing, demos

### Nothing Phone 1 (Mobile Gateway)
- Rooted Android 15, 256GB
- Role: USB tethering, mobile testing, backup internet, field recording
- Warning: Do not use for sensitive accounts (banking, crypto)

### D-Link OpenWrt Router (Network Brain)
- Role: Routing, firewall, DNS, WireGuard, traffic separation
- Firmware: OpenWrt

### RG500L-EU Router (Cellular Modem)
- Role: Primary 4G/5G WAN from e& unlimited plan
- Features: External antenna support, modem stats

## Network Architecture

```
e& Unlimited Mobile Data (5G/4G, uncapped)
        ↓
RG500L Router or Phone USB Tether
        ↓
OpenWrt D-Link Router
        ↓
Local LAN
 ┌─────────────────┬──────────────────┐
 │ Dell Server     │ HP Workstation   │
 │ Automation      │ Coding/Content   │
 │ Dashboards      │ GPU Experiments  │
 └─────────────────┴──────────────────┘
        ↓
Cloud AI Services
(ChatGPT, Perplexity, Gemini, Grok, Qwen, DeepSeek, Claude, Copilot)
        ↓
X/Twitter / Websites / Clients / Products
```

## Infrastructure Stack

### Private Access
- **Tailscale**: Private network access from anywhere
- Use for: SSH, admin panels, private dashboards

### Public Demos
- **Cloudflare Tunnel**: Expose local web apps without static IP
- Use for: Portfolio, demo apps, landing pages

### Production Hosting (Later)
- **VPS + WireGuard**: Real static IP for serious services
- Cost: $4-8/month
- Providers: Hetzner, DigitalOcean, Vultr, Oracle Free Tier

### Local Services
- Docker & Docker Compose
- Caddy or Nginx (reverse proxy)
- SQLite → PostgreSQL (database)
- Git (version control)

## First Projects to Build

### 1. AI Staff Dashboard (Priority #1)
Track virtual employees, tasks, prompts, results, and X posts
- Fields: Staff name, role, tool, task, prompt, output, status
- Tech: Next.js/Flask + SQLite
- Purpose: Productivity system + content series + future product

### 2. Network Status Dashboard
Prove mobile-data lab stability
- Track: WAN IP, latency, uptime, speed, tunnel status
- Great X content material

### 3. Prompt Router
Decide which AI tool handles each job
- Rules: Facts→Perplexity, Code→Qwen/DeepSeek, Analysis→Gemini, X→Grok

### 4. Build-in-Public Content Generator
Turn project logs into X posts automatically
- Input: What I built, failed, learned
- Output: Short post, technical post, question post

### 5. CGNAT/Mobile Homelab Guide
Teach people to host without fiber/static IP
- Format: Free thread → Blog → PDF → Paid service

## 30-Day X/Twitter Plan

### Week 1: Infrastructure Story
- Post about hardware, unlimited data plan, CGNAT problem
- Show OpenWrt setup, tunnel plans, AI tool stack
- Goal: Make people understand what you're building

### Week 2: Dashboard Story
- Build AI Staff Dashboard v1
- Post screenshots, daily progress, virtual staff roles
- Goal: Show visible progress

### Week 3: Network Story
- Build Network Status Dashboard
- Post uptime, latency, tunnel successes/failures
- Goal: Become known for mobile-data homelab experiments

### Week 4: Offer Story
- Publish free guide, setup checklist, service offer
- Example: "Stuck behind CGNAT? Reply 'server' for help"
- Goal: First conversations, leads, payments

## Daily Workflow

### Morning (Planning)
1. Ask ChatGPT: "Give me today's 3 most important tasks"
2. Ask Perplexity: "Find current homelab/AI agent/CGNAT examples"
3. Ask Grok/ChatGPT: "Turn today's plan into 3 X posts"

### Midday (Building)
Build one small thing:
- Add task list to dashboard
- Connect database
- Test Tailscale access
- Write Cloudflare note
- Make network diagram

### Evening (Content)
Write and post:
- What I built
- What failed
- What I learned
- What's next

Format as: 1 short post + 1 technical post + 1 question post

## Monetization Paths

### Service Offers (Start Here)
1. **CGNAT Setup Help** ($25-200)
   - Check if behind CGNAT
   - Recommend best setup
   - Configure tunnel/VPN

2. **AI Workflow Setup** ($50-300)
   - Organize AI tools into working staff system
   - Custom prompt templates
   - Dashboard setup

3. **OpenWrt Mobile Lab Setup** ($100-400)
   - Full mobile-data homelab configuration
   - Network optimization
   - Security hardening

### Product Ideas (Later)
- AI Staff Dashboard template
- CGNAT workaround guide (PDF/Notion)
- Prompt router system
- Build-in-public automation toolkit

### X Revenue (Long-term)
- Requires: 5M impressions/3mo, 500+ verified followers, Premium subscription
- Better: Use X for lead generation, not ad revenue

## Key Advantages

✅ Unlimited, uncapped mobile data (no fear of heavy cloud usage)
✅ Multiple AI subscriptions (ChatGPT+, Perplexity Pro, Gemini Pro, etc.)
✅ JetBrains Educational Pack (full IDE suite)
✅ OpenWrt expertise potential
✅ Unique story: "Mobile-data AI company lab"
✅ Build-in-public content angle

## What to Avoid

❌ Running slow offline AI models locally (use cloud AI instead)
❌ Trying to force CGNAT port forwarding (use tunnels)
❌ Building huge SaaS before posting on X
❌ Waiting for perfect branding
❌ Depending only on X ad revenue
❌ Using rooted phone for sensitive accounts
❌ Overengineering Kubernetes now

## Getting Started Checklist

- [ ] Install Ubuntu on Dell Latitude (main server)
- [ ] Set up all devices behind OpenWrt router
- [ ] Install Tailscale on all devices
- [ ] Set up Cloudflare Tunnel for public demos
- [ ] Create GitHub repo for AI Staff Command Center
- [ ] Build Dashboard v1 (SQLite + simple UI)
- [ ] Update X profile with new bio
- [ ] Post first thread: "Building mobile-data AI lab"
- [ ] Create daily workflow routine
- [ ] Document CGNAT check process

## Next Steps

1. **Answer these questions:**
   - Public server or private only?
   - Do you own a domain?
   - Willing to pay $5/month for VPS?
   - Which device stays on most (Dell or HP)?
   - Main internet: phone tether or RG500L router?

2. **Choose setup path:**
   - Option A: Free/cheap beginner (Cloudflare + Tailscale)
   - Option B: Professional VPS (WireGuard relay)
   - Option C: Private-only secure (Tailscale only)
   - Option D: Creator-first (focus on X content immediately)

3. **Start building Day 1:**
   - Set up Dell as Ubuntu server
   - Install Docker + Tailscale
   - Create first dashboard prototype
   - Post first X thread

---

**Mission Statement:**
"I am building a network-powered AI company lab using unlimited mobile data, OpenWrt, old laptops, rooted Android, and cloud AI tools. The goal is to turn low-cost hardware and unlimited connectivity into useful software, content, and paid services."
