<div align="center">

<h1>✦ Narrative AI</h1>

<p><strong>AI-Powered Creative Writing Assistant for Android</strong></p>

<p>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-Groq%20LLaMA%203.3%2070B-FF6B35?style=flat-square" />
  <img src="https://img.shields.io/badge/RAG-TF--IDF%20Retrieval-7C3AED?style=flat-square" />
  <img src="https://img.shields.io/badge/Min%20SDK-API%2026-06090F?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" />
</p>

<p>Generate compelling stories, poems, and scripts in seconds.<br/>7 genres · 7 languages · 6 writing modes · 100% free forever.</p>

</div>

---

## 📱 Screenshots

| Home | Create | Output | Library |
|------|--------|--------|---------|
| Hero prompt, quick genre chips, stats | Genre grid, tone, length, language | Story with RAG source chips | Search, filter, manage creations |

---

## ✨ Features

### 🧠 RAG-Powered Generation
Narrative AI doesn't just send your prompt to an LLM — it first **retrieves** the most relevant writing craft knowledge from a curated 14-document knowledge base using **TF-IDF cosine similarity**, then injects that context into the prompt before calling **Groq's LLaMA 3.3 70B**. This mirrors the LangChain + FAISS pipeline from the original Streamlit prototype — rebuilt entirely in Kotlin with zero external ML dependencies.

```
User Prompt + Genre + Tone
        ↓
TF-IDF Retriever  →  Top-4 Knowledge Docs
        ↓
Prompt Template  →  [Context + Request]
        ↓
Groq API  →  llama-3.3-70b-versatile
        ↓
Generated Story  +  RAG Source Chips
```

### 🎭 7 Genres
| Genre | Description |
|-------|-------------|
| 🏰 Fantasy | World-building, magic systems, Sanderson's First Law |
| 👻 Horror | Psychological dread, folklore, atmosphere over jump scares |
| 💫 Sci-Fi | Hard/soft sci-fi, ethical tech questions, world-building |
| ❤️ Romance | Emotional arcs, meet-cute beats, tension and longing |
| 🌊 Adventure | Action, stakes, kinetic pacing |
| ☪️ Islamic | Spiritual journeys, Andalusia/Baghdad settings, moral clarity |
| 🎭 Drama | Character-driven conflict, subtext, authentic dialogue |

### ✍️ 6 Writing Modes
- **📖 Story** — Short, medium, or long narrative fiction
- **🎵 Poem / Haiku** — Free verse, haiku, ghazal, sonnet
- **🎬 Script** — Screenplay or YouTube script format
- **✦ Continue Story** — Extends any saved story seamlessly
- **🌀 Playlist Style** — Writing style matched to music mood *(UI ready, coming soon)*

### 🌐 7 Languages
English · Urdu · Arabic · French · German · Spanish · Hindi

### 🎨 Writing Tones
🌙 Emotional · ⚡ Dramatic · 😄 Funny · 📚 Educational · 🎬 Cinematic

### 📚 Story Library
- Save all generations to local Room database
- Filter by **All / Stories / Poems / Scripts / Drafts**
- Full-text search across titles and content
- Share any creation via Android share sheet
- Word count + estimated reading time per story

### 🛡️ Safe Mode
Built-in content safety filter — toggle on/off in Settings. All outputs are family-friendly by default.

---

## 🏗️ Architecture

```
app/
├── rag/
│   ├── KnowledgeBase.kt          # 14 curated writing craft documents
│   ├── RagRetriever.kt           # TF-IDF cosine similarity engine (replaces FAISS)
│   └── NarrativeRagEngine.kt     # Retrieval + prompt building + Groq orchestration
│
├── network/
│   └── GroqApiService.kt         # OkHttp client → llama-3.3-70b-versatile
│
├── data/
│   ├── model/Story.kt            # Room @Entity (Serializable)
│   ├── db/StoryDao.kt            # CRUD + search queries
│   ├── db/AppDatabase.kt         # Room singleton
│   └── repository/StoryRepository.kt
│
├── ui/
│   ├── MainActivity.kt           # Fragment host + bottom navigation
│   ├── home/HomeFragment.kt      # Screen 01 — Hero + quick-start
│   ├── dashboard/                # Screen 02 — Mode grid + recent stories
│   ├── create/                   # Screen 03 — Full story setup + ViewModel
│   ├── output/                   # Screen 04 — Story display + RAG chips
│   ├── library/                  # Screen 05 — Library + RecyclerView adapter
│   ├── style/                    # Screen 06 — Playlist style (coming soon)
│   └── settings/                 # Screen 07 — Safe mode, app info
│
└── NarrativeApp.kt               # Application class — DI root
```

**Pattern:** MVVM + Repository + single-activity Fragment navigation

**Key libraries:**
| Library | Purpose |
|---------|---------|
| Room 2.6 | Local story persistence |
| OkHttp 4.12 | Groq API HTTP client |
| Gson 2.10 | JSON serialization |
| LiveData + ViewModel | Reactive UI state |
| Kotlin Coroutines | Async generation on `Dispatchers.IO` |
| RecyclerView | Library list with DiffUtil |
| Material3 Dark | Base theme |

---

## 🚀 Getting Started

### Prerequisites
- Android Studio **Hedgehog (2023.1.1)** or newer
- JDK **17** or **21**
- Android SDK **34**
- Device or emulator running **Android 8.0+ (API 26)**

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/your-username/NarrativeAI-Android.git

# 2. Open in Android Studio
File → Open → select the NarrativeAi/ folder

# 3. Sync Gradle (Android Studio will prompt automatically)
# 4. Run on device or emulator
```

> **The Groq API key is pre-configured** in `app/src/main/res/values/strings.xml`.  
> No `.env` file, no secrets setup — just build and run.

### Build from CLI

```bash
./gradlew assembleDebug
# APK output: app/build/outputs/apk/debug/app-debug.apk
```

---

## 🔧 RAG Knowledge Base

The retrieval corpus lives in [`KnowledgeBase.kt`](app/src/main/java/com/emotionstream/narrativeai/rag/KnowledgeBase.kt) — 14 documents covering:

| Topic | Source |
|-------|--------|
| Story Structure (Three-Act Framework) | Narrative Craft |
| Show Don't Tell | Narrative Craft |
| Point of View (POV) | Narrative Craft |
| Dialogue Writing Mastery | Narrative Craft |
| Fantasy Genre Guide | Genre Guides |
| Horror Genre Guide | Genre Guides |
| Romance Genre Guide | Genre Guides |
| Sci-Fi Genre Guide | Genre Guides |
| Islamic Stories Guide | Genre Guides |
| Poetry Forms (Haiku, Ghazal, Sonnet) | Creative Forms |
| Screenwriting Fundamentals | Creative Forms |
| Playlist Style Matching | Narrative AI Features |
| Writing Tones Explained | Narrative AI App |
| App Feature Overview | Narrative AI App |

To extend the knowledge base, simply add a new `Document(topic, source, content)` to the list in `KnowledgeBase.kt` — no retraining, no vector store rebuild required.

---

## ⚙️ Configuration

| File | What to change |
|------|---------------|
| `res/values/strings.xml` | `groq_api_key` — replace with your own key |
| `NarrativeRagEngine.kt` | `temperature`, `MAX_TOKENS`, model name |
| `KnowledgeBase.kt` | Add / edit knowledge documents |
| `RagRetriever.kt` | `topK` — number of docs retrieved per query (default: 4) |

---

## 🗺️ Roadmap

- [ ] Playlist style analysis via Spotify / YouTube API
- [ ] Export stories to PDF or DOCX
- [ ] Dark/light theme toggle
- [ ] Continue story with context window management
- [ ] Play Store release
- [ ] Offline mode with on-device LLM (llama.cpp)
- [ ] Story sharing via deep link

---

## 🤝 Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

```bash
# Fork the repo, then:
git checkout -b feature/your-feature-name
git commit -m "feat: describe your change"
git push origin feature/your-feature-name
# Open a PR
```

---

## 📄 License

```
MIT License — free to use, modify, and distribute.
See LICENSE file for full terms.
```

---

<div align="center">

**Built with** Kotlin · Groq · Room · OkHttp · Material3

*✦ Narrative AI — Your story, starts here.*

</div>
