# 🧠 FileBrain
**AI-Powered Second Brain — Built with OpenAI SDK**


🌐 **[View Live Application](https://openai-file-brain-web.vercel.app/)**

> **Transform your documents into an intelligent, searchable knowledge base. Ask questions in natural language, get answers with context, and explore your knowledge like never before.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991.svg)](https://openai.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6.svg)](https://www.typescriptlang.org/)

---

## ✨ What It Does

FileBrain is an intelligent document companion powered by **OpenAI's GPT-4.1-mini** that:

1. **Answers Questions** — Get comprehensive, well-structured responses to any question
2. **Analyzes Documents** — Upload files and extract insights, summaries, and key information
3. **Remembers Context** — Maintains conversation history for coherent multi-turn dialogues
4. **Streams Responses** — Watch AI responses appear in real-time, just like ChatGPT
5. **Exports Knowledge** — Download conversations as Markdown, JSON, or plain text

All in a beautiful, single-page interface with smooth animations and no page reloads.

---

## 🎯 Core Features

### 🤖 **AI-Powered Intelligence**
- **OpenAI GPT-4.1-mini** — Latest model for fast, intelligent responses
- **Streaming Responses** — Real-time text generation with SSE
- **Conversation Memory** — AI remembers your last 6 messages for context
- **Document Analysis** — Upload and analyze text files instantly

### 🎨 **Modern User Experience**
- **Single-Page Architecture** — Smooth state-driven transitions
- **Dark/Light Mode** — Beautiful theming with system preference support
- **Mobile-First Design** — Responsive with 44px+ touch targets
- **Voice Input** — Speak your questions (Web Speech API)
- **Keyboard Shortcuts** — Power-user productivity (Ctrl+K, Ctrl+M)

### 📊 **Dashboard & History**
- **Message History** — View all past conversations
- **Search & Filter** — Find messages by content or role
- **Export Options** — Markdown, JSON, or plain text
- **Multi-Project Support** — Organize knowledge by project

### 📱 **Full Feature Set**
| Feature | Description |
|---------|-------------|
| 🎯 **Streaming AI** | Real-time response generation |
| 📝 **Markdown Rendering** | Rich text formatting in responses |
| 🗣️ **Voice Input** | Speak questions using your microphone |
| ⌨️ **Keyboard Shortcuts** | Ctrl+K (focus), Ctrl+M (voice), ? (help) |
| 📋 **Copy Responses** | One-click clipboard copy |
| 📤 **Share Responses** | Native Web Share API integration |
| 📁 **Document Upload** | Analyze text files and documents |
| 💾 **Export Conversations** | Download as MD, JSON, or TXT |
| 🔄 **Multi-Project** | Organize chats by project |
| 🔍 **Search History** | Filter messages by content |
| 🌿 **Conversation Branching** | Fork conversations from any point |
| 🎯 **Follow-up Suggestions** | Smart question recommendations |
| 💡 **Typing Indicator** | Visual feedback during AI thinking |
| 📈 **Rate Limit Display** | API usage transparency |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **next-themes** | Dark/light mode support |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **OpenAI SDK** | GPT-4.1-mini integration |
| **Pydantic v2** | Data validation |
| **SSE Streaming** | Real-time response delivery |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence |
| **Upstash Redis** | Job queue & rate limiting |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                      USER INPUT                             │
│            Question + Document Context (optional)           │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                    FASTAPI BACKEND                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Rate       │  │   Context    │  │   OpenAI     │      │
│  │   Limiter    │──│   Builder    │──│   GPT-4.1    │      │
│  │  (Redis)     │  │  (Memory)    │  │  (Streaming) │      │
│  └──────────────┘  └──────────────┘  └──────┬───────┘      │
│                                             │               │
│                                    ┌────────▼────────┐      │
│                                    │   Response      │      │
│                                    │   Streamer      │      │
│                                    │   (SSE)         │      │
│                                    └────────┬────────┘      │
└─────────────────────────────────────────────┼───────────────┘
                                              │
                                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        OUTPUT                               │
│  • Real-time streaming response                             │
│  • Markdown-formatted answer                                │
│  • Conversation saved to Supabase                           │
│  • Follow-up suggestions generated                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Ask a Question** — Type or speak your question in the playground
2. **Watch the Magic** — See the AI's response stream in real-time
3. **Continue the Conversation** — AI remembers context from previous messages
4. **Upload Documents** — Add text files for document-aware responses
5. **Export Results** — Download conversations in your preferred format

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + K` | Focus input field |
| `Ctrl + M` | Toggle voice input |
| `Enter` | Send message |
| `Shift + Enter` | New line |
| `Escape` | Clear input |

### Pro Tips

- **Use voice input** for longer questions — it's faster than typing
- **Upload documents** to get context-aware answers about your files
- **Branch conversations** to explore different directions without losing history
- **Export as Markdown** for beautiful formatted notes
- **Use follow-up suggestions** to dive deeper into topics

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| First Response | < 500ms |
| Streaming Latency | ~50ms/chunk |
| Frontend Bundle | < 100 kB |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Yes |

---

## 🛡️ Security

- ✅ API rate limiting (20 requests/minute per project)
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Input sanitization and validation
- ✅ Service role key for database (no public exposure)

---

## 🎨 Design Philosophy

FileBrain is built with these principles:

1. **Simplicity First** — Clean interface that gets out of your way
2. **Performance Matters** — Streaming responses and optimized bundles
3. **Mobile Excellence** — Touch-optimized with safe area support
4. **Accessibility** — 44px touch targets, keyboard navigation, ARIA labels
5. **Delightful Details** — Smooth animations and thoughtful micro-interactions

---

## 👨‍💻 Creator

**Derril Filemon**

This project showcases expertise in:

- 🤖 **AI Integration** — OpenAI SDK, prompt engineering, streaming responses
- ⚛️ **Modern React** — Next.js 16, React 19.2, Server Components, App Router
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic, SSE streaming
- 🎨 **UI/UX Design** — Responsive design, animations, dark/light theming
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel
- 📱 **Mobile Development** — PWA-ready, touch-optimized, safe areas
- 🔧 **DevOps** — CI/CD, monorepo management, environment configuration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/derril-filemon-a31715319)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat&logo=github)](https://github.com/derril-tech)

---

## 🙏 Acknowledgments

- **[OpenAI](https://openai.com/)** — GPT-4.1 API powering intelligent responses
- **[Supabase](https://supabase.com/)** — PostgreSQL database and real-time subscriptions
- **[Upstash](https://upstash.com/)** — Serverless Redis for caching and rate limiting
- **[Railway](https://railway.app/)** — Backend deployment platform
- **[Vercel](https://vercel.com/)** — Frontend hosting with edge functions
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful, accessible components
- **[next-themes](https://github.com/pacocoursey/next-themes)** — Dark mode made easy

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">


[Live Demo](https://openai-file-brain-web.vercel.app/) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
