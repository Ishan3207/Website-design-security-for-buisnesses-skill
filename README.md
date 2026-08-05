# Modern Business Web Design Mastery Skill

A comprehensive AI agent skill and design framework for building high-converting, aesthetically modern, SEO-optimized, highly secure, and AI-search visible websites for local businesses.

## Why This Skill Is Useful

Designing websites for small and medium-sized local businesses requires a unique balance between high-end visual design, clear conversion paths, technical SEO, Generative Engine Optimization (GEO), and strong web security. Generic web design prompts often produce bland template designs or assume enterprise-level content volumes that small businesses simply do not have.

This skill solves these challenges by providing AI coding assistants and web developers with a structured, production-ready specification:

1. 2025 Visual Design Trends: Integrates modern design techniques including storytelling-driven non-grid layouts, bold color choices, dual-font hierarchy with opacity control, subtle depth through noise and glassmorphism, 3D elements, and human-centric organic assets.
2. Sparse Content Handling: Handles local businesses with limited content gracefully. It offers fallbacks such as single-page scrolling navigation, lead-focused call-to-actions, staff expertise highlights, and clean removal of empty newsletter or social blocks.
3. Complete Architecture & Layout Strategy: Details structure for homepages, service pages, location-specific pages, contact forms with anti-spam features, and content-boosting blog layouts.
4. Technical SEO and Performance: Built-in standards for ccTLD domain structure, LocalBusiness schema markup, cross-browser compatibility, mobile responsiveness, and browser caching.
5. Keyword Strategy & AI Search Optimization (SEO + GEO): Guides primary keyword placement, LSI/voice search terms, direct Q&A formatting for LLM summary cards, entity fact-anchoring, and rich multi-schema markup so websites rank higher on Google search results and show up prominently in AI research/recommendations (ChatGPT, Perplexity, Gemini, Claude, Google AI Overviews).
6. Cloudflare Security Best Practices: Implements a 10-step website security checklist covering TLS/SSL encryption, WAF rules, DDoS mitigation, origin IP masking, DNSSEC, and secure cookie handling.

---

## Installation Guide for AI Platforms

This skill file (`skills/modern-business-web-design/SKILL.md`) can be installed across various AI development environments and platforms.

### 1. Antigravity IDE / Gemini Agent

Global Installation:
Copy the skill folder to your global configuration directory:
`~/.gemini/config/skills/modern-business-web-design/SKILL.md`

Workspace-Specific Installation:
Copy the skill folder to your workspace configuration directory:
`.agents/skills/modern-business-web-design/SKILL.md`

The agent will automatically discover and load the skill when assisting with web design tasks.

### 2. Cursor IDE

Option A - Project Rule:
Create a rule file at `.cursor/rules/modern-business-web-design.mdc` and paste the contents of `SKILL.md`. Set the description and target file patterns (e.g., `*.html, *.jsx, *.tsx, *.vue, *.css`).

Option B - Cursor System Prompt:
Copy the text from `SKILL.md` into Settings > Cursor Settings > System Prompt.

### 3. Claude Desktop / Anthropic Claude

Option A - Claude Projects:
1. Create a new Project in Claude.
2. Under Project Knowledge, upload or paste the content of `SKILL.md`.
3. Set the Project Instructions to: "Follow the Modern Business Web Design Mastery framework in Project Knowledge whenever building or auditing websites."

Option B - Custom Instructions:
Paste the body of `SKILL.md` into your Custom Instructions field.

### 4. ChatGPT / Custom GPTs

Option A - Custom GPT Knowledge:
1. Open GPT Builder and create a new GPT (e.g., "Web Design Expert").
2. Upload `SKILL.md` to the Knowledge section.
3. In Instructions, add: "Always consult modern-business-web-design in Knowledge when creating or reviewing web code."

Option B - User Custom Instructions:
Paste the contents of `SKILL.md` under "How would you like ChatGPT to respond?".

### 5. Windsurf / Cascade

Add the instructions from `SKILL.md` into your workspace `.windsurfrules` file or global Cascade memory settings.

---

## Directory Structure

```
.
├── LICENSE
├── README.md
└── skills
    └── modern-business-web-design
        └── SKILL.md
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
