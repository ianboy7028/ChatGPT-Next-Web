# CLAUDE.md - AI Assistant Guide for ChatGPT Next Web

**Last Updated**: 2025-11-14
**Project Version**: 1.9.3
**Framework**: Next.js 13+ (App Router)

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Architecture](#codebase-architecture)
3. [Directory Structure](#directory-structure)
4. [State Management](#state-management)
5. [API Architecture](#api-architecture)
6. [Component Guidelines](#component-guidelines)
7. [Styling Conventions](#styling-conventions)
8. [Development Workflow](#development-workflow)
9. [Common Tasks](#common-tasks)
10. [Deployment](#deployment)
11. [Important Conventions](#important-conventions)
12. [Key Files Reference](#key-files-reference)

---

## Project Overview

ChatGPT Next Web is a privacy-first, cross-platform ChatGPT web UI built with Next.js. It's designed for one-click deployment with all user data stored locally in the browser.

### Key Features
- Privacy-first: All chat data stored in browser localStorage (no server-side storage)
- Markdown support: LaTeX, Mermaid diagrams, syntax highlighting
- Mask system: Pre-configured chat personas/templates
- Streaming responses with SSE (Server-Sent Events)
- Automatic chat history compression to save tokens
- Multi-language support (13 languages)
- PWA support with offline capabilities
- Multiple deployment options: Vercel, Docker, static export

### Technology Stack
- **Framework**: Next.js 13+ with App Router
- **UI**: React 18 with TypeScript
- **State Management**: Zustand with localStorage persistence
- **Routing**: React Router DOM (HashRouter for client-side navigation)
- **Styling**: SCSS Modules + CSS Custom Properties
- **Markdown**: react-markdown with remark/rehype plugins
- **API**: Next.js Edge Runtime API Routes

---

## Codebase Architecture

### Next.js App Router Pattern
The project uses Next.js 13+ App Router with the following structure:

```
app/
├── layout.tsx              # Root layout (metadata, PWA config)
├── page.tsx                # Main entry point
├── components/             # React components
├── store/                  # Zustand state stores
├── api/                    # Next.js API routes (Edge Runtime)
├── client/                 # API client implementations
├── locales/                # i18n translation files
├── styles/                 # Global SCSS stylesheets
├── config/                 # Configuration (client, server, build)
├── utils/                  # Utility functions
├── masks/                  # Built-in chat personas
└── icons/                  # SVG icon components
```

### Key Design Patterns

1. **Privacy-First Storage**: All user data stored in browser localStorage, no server-side persistence
2. **Client-Side Routing**: Uses HashRouter for compatibility with static hosting
3. **Edge Runtime**: API routes run on Edge Runtime for fast global performance
4. **Dynamic Imports**: Components lazy-loaded with `next/dynamic` for optimal bundle size
5. **Streaming Architecture**: SSE-based streaming with AbortController for cancellation
6. **Proxy Pattern**: Server-side API proxy to OpenAI with authentication middleware

---

## Directory Structure

### Root Directory
```
/home/user/ChatGPT-Next-Web/
├── app/                    # Main application source code
├── public/                 # Static assets (prompts, icons, PWA files)
├── scripts/                # Build and deployment scripts
├── docs/                   # Documentation and images
├── .github/                # GitHub workflows (Docker, sync)
├── src-tauri/              # Tauri desktop app configuration (Rust)
├── .husky/                 # Git hooks (pre-commit linting)
├── package.json            # Dependencies and scripts
├── next.config.mjs         # Next.js configuration
├── tsconfig.json           # TypeScript configuration
├── .env.template           # Environment variables template
└── Dockerfile              # Docker build configuration
```

### App Directory (Main Source)
```
/home/user/ChatGPT-Next-Web/app/
├── components/
│   ├── home.tsx            # Main container with routing
│   ├── chat.tsx            # Chat interface and message handling
│   ├── settings.tsx        # Settings panel
│   ├── sidebar.tsx         # Session list sidebar
│   ├── mask.tsx            # Persona/template editor
│   ├── auth.tsx            # Access code authentication
│   ├── markdown.tsx        # Markdown renderer
│   ├── exporter.tsx        # Export to PNG/markdown/ShareGPT
│   ├── ui-lib.tsx          # UI component library
│   └── *.module.scss       # Component-scoped styles
├── store/
│   ├── chat.ts             # Chat sessions and messages
│   ├── config.ts           # App configuration
│   ├── access.ts           # API keys and access control
│   ├── mask.ts             # Chat personas/templates
│   ├── prompt.ts           # Prompt templates
│   └── update.ts           # Version tracking
├── api/
│   ├── openai/[...path]/route.ts  # OpenAI API proxy
│   ├── config/route.ts     # Server config endpoint
│   ├── auth.ts             # Authentication middleware
│   └── common.ts           # Shared API utilities
├── client/
│   ├── api.ts              # API client interface
│   ├── platforms/openai.ts # OpenAI implementation
│   └── controller.ts       # AbortController pool
├── locales/
│   ├── index.ts            # Locale registry and hooks
│   ├── en.ts               # English (base language)
│   ├── cn.ts               # Simplified Chinese
│   └── [lang].ts           # Other languages
├── styles/
│   ├── globals.scss        # Global styles and CSS variables
│   ├── markdown.scss       # Markdown content styles
│   ├── highlight.scss      # Code syntax highlighting
│   └── animation.scss      # CSS animations
├── config/
│   ├── server.ts           # Server-side config (env vars)
│   ├── client.ts           # Client-side config retrieval
│   └── build.ts            # Build-time constants
└── utils/
    ├── merge.ts            # Deep object merging
    └── [various].ts        # Utility functions
```

---

## State Management

The project uses **Zustand** with localStorage persistence. All stores follow a consistent pattern:

### Store Pattern
```typescript
import { create } from "zustand";
import { persist } from "zustand/middleware";

export const useStore = create<State>()(
  persist(
    (set, get) => ({
      // State
      data: initialData,

      // Actions
      updateData: (newData) => set({ data: newData }),
    }),
    {
      name: StoreKey.StoreName, // localStorage key
      version: 1,
    }
  )
);
```

### Store Files and Their Purposes

#### 1. Chat Store (`app/store/chat.ts`)
**Storage Key**: `chat-next-web-store`

**State**:
- `sessions[]`: Array of chat sessions
- `currentSessionIndex`: Active session index
- `globalId`: Counter for generating session IDs

**Key Methods**:
- `newSession()`: Create a new chat session
- `selectSession(index)`: Switch to a session
- `moveSession(from, to)`: Reorder sessions
- `deleteSession(index)`: Remove a session
- `onUserInput(content)`: Handle user messages
- `onNewMessage(message)`: Add assistant messages during streaming
- `updateCurrentSession(updater)`: Modify active session
- `updateMessage(sessionIndex, messageIndex, updater)`: Edit a message
- `summarizeSession()`: Compress chat history to save tokens
- `getMessagesWithMemory()`: Get messages with context for API

**Important**: This is the core store for chat functionality.

#### 2. Config Store (`app/store/config.ts`)
**Storage Key**: `app-config`

**State**:
- `theme`: UI theme ("auto" | "light" | "dark")
- `fontSize`: Chat message font size (12-18)
- `sendPreviewBubble`: Show message preview before sending
- `submitKey`: Keyboard shortcut ("Enter" | "Ctrl+Enter" | "Shift+Enter" | "Alt+Enter")
- `modelConfig`: LLM parameters (model, temperature, max_tokens, etc.)

**Key Methods**:
- `update(updater)`: Update configuration
- `resetConfig()`: Reset to defaults

#### 3. Access Store (`app/store/access.ts`)
**Storage Key**: `access-control`

**State**:
- `accessCode`: User-provided access code
- `token`: OpenAI API key
- `openaiUrl`: Custom OpenAI API endpoint
- `needCode`: Whether access control is enabled (server config)
- `hideUserApiKey`: Whether to hide API key input (server config)

**Key Methods**:
- `isAuthorized()`: Check if user has valid credentials
- `fetch()`: Fetch server configuration
- `updateToken(token)`: Update API key
- `updateCode(code)`: Update access code

#### 4. Mask Store (`app/store/mask.ts`)
**Storage Key**: `mask-store`

**Purpose**: Manages chat personas/templates with pre-configured contexts

**State**:
- `masks[]`: Array of mask objects with name, avatar, context, modelConfig

**Key Methods**:
- `create(mask)`: Create new mask
- `update(id, updater)`: Modify existing mask
- `delete(id)`: Remove mask
- `search(text)`: Search masks by name/context
- `get(id)`: Get single mask
- `getAll()`: Get all masks (built-in + user-created)

#### 5. Prompt Store (`app/store/prompt.ts`)
**Storage Key**: `prompt-store`

**Purpose**: Manages reusable prompt templates with fuzzy search

**State**:
- `prompts[]`: Array of prompt objects {title, content}
- `counter`: Counter for generating prompt IDs

**Key Methods**:
- `add(prompt)`: Create new prompt
- `update(id, updater)`: Modify prompt
- `remove(id)`: Delete prompt
- `search(text)`: Fuzzy search using Fuse.js
- `updatePrompts(updater)`: Bulk update

#### 6. Update Store (`app/store/update.ts`)
**Storage Key**: `chat-update`

**Purpose**: Tracks app version and updates

**State**:
- `version`: Current app version
- `lastUpdate`: Last update check timestamp

---

## API Architecture

### Edge Runtime API Routes

All API routes run on **Next.js Edge Runtime** for global performance.

#### 1. OpenAI Proxy Route
**Path**: `/app/api/openai/[...path]/route.ts`
**Runtime**: Edge
**Methods**: GET, POST

**Flow**:
1. Validates requested path against allowlist (`OpenaiPath` constant)
2. Runs authentication via `auth()` middleware
3. Proxies request to OpenAI via `requestOpenai()`
4. Returns streaming or JSON response

**Allowed Paths**:
- `v1/chat/completions` - Chat completions
- `dashboard/billing/usage` - API usage
- `dashboard/billing/subscription` - Subscription info

**Important**: This route acts as a proxy to protect the server-side API key and enforce access control.

#### 2. Config Route
**Path**: `/app/api/config/route.ts`
**Method**: POST
**Returns**: Server configuration

```typescript
{
  needCode: boolean,        // Is access control enabled?
  hideUserApiKey: boolean,  // Should hide API key input?
  disableGPT4: boolean      // Is GPT-4 disabled?
}
```

#### 3. Authentication Middleware
**Path**: `/app/api/auth.ts`
**Function**: `auth(req: NextRequest)`

**Flow**:
1. Extracts Authorization header
2. Distinguishes between access code (`ak-xxx`) and API key (`sk-xxx`)
3. Validates hashed access code against `CODE` env var
4. Injects system API key if user doesn't provide one
5. Returns modified headers for OpenAI request

**Important**: Access codes are hashed with MD5 before comparison.

#### 4. Common Utilities
**Path**: `/app/api/common.ts`
**Function**: `requestOpenai(req: NextRequest)`

**Features**:
- Builds OpenAI API request with proper headers
- Handles proxy URL configuration (`PROXY_URL` env var)
- Implements GPT-4 filtering if `DISABLE_GPT4=1`
- Sets up streaming with AbortController
- Returns Response object

### Client API Layer

#### API Client Interface
**Path**: `/app/client/api.ts`

**Abstract Class**: `LLMApi`
**Methods**:
- `chat(options: ChatOptions): Promise<void>`
- `usage?(): Promise<LLMUsage>`

**Implementation**: `ChatGPTApi` in `/app/client/platforms/openai.ts`

#### OpenAI Platform Implementation
**Path**: `/app/client/platforms/openai.ts`

**Key Features**:
- Uses `@fortaine/fetch-event-source` for SSE streaming
- Handles Server-Sent Events parsing
- Implements error handling and retry logic
- Manages streaming state with callbacks

**Usage Pattern**:
```typescript
const api = new ClientApi();
await api.llm.chat({
  messages,
  config: modelConfig,
  onUpdate: (message, chunk) => {
    // Update UI during streaming
  },
  onFinish: (message) => {
    // Streaming complete
  },
  onError: (error) => {
    // Handle errors
  },
});
```

#### Controller Pool
**Path**: `/app/client/controller.ts`

**Purpose**: Manages AbortControllers for canceling streaming requests

**Methods**:
- `addController(sessionIndex, messageId, controller)`: Register controller
- `stop(sessionIndex, messageId)`: Cancel specific request
- `stopAll()`: Cancel all active requests

---

## Component Guidelines

### Component Organization

All components follow these conventions:

1. **File Naming**: Use PascalCase for component files (`Chat.tsx`) or kebab-case (`ui-lib.tsx`)
2. **Style Files**: Each component has a corresponding `.module.scss` file
3. **Imports**: Use `@/` path alias for absolute imports
4. **Localization**: Import locale via `import Locale from "../locales"`

### Main Components

#### 1. Home Component
**Path**: `/app/components/home.tsx`
**Purpose**: Main container and routing setup

**Key Features**:
- Implements HashRouter for client-side routing
- Manages theme switching via `useSwitchTheme()` hook
- Lazy loads route components with `next/dynamic`
- Handles sidebar resize logic

**Routes**:
- `/` - Chat interface
- `/chat` - Same as home
- `/settings` - Settings panel
- `/masks` - Mask editor
- `/new-chat` - Create new session
- `/auth` - Access code input

#### 2. Chat Component
**Path**: `/app/components/chat.tsx`
**Purpose**: Main chat interface

**Key Features**:
- Message display with streaming support
- Auto-growing textarea input
- Prompt autocomplete (trigger with `/`)
- Message actions: copy, delete, retry, edit
- Session configuration modal
- Export functionality

**Important Hooks**:
- Uses `useChatStore()` for session management
- Uses `useAccessStore()` for API credentials
- Uses `ChatControllerPool` for canceling requests

#### 3. Settings Component
**Path**: `/app/components/settings.tsx`
**Purpose**: Application settings

**Settings Categories**:
- **Access Control**: API key, base URL, access code
- **Model Config**: Model selection, temperature, max tokens, etc.
- **UI Preferences**: Theme, font size, language
- **Chat Settings**: Send key, emoji picker, message count
- **Data Management**: Export/import chat data, clear all data

#### 4. Sidebar Component
**Path**: `/app/components/sidebar.tsx`
**Purpose**: Session list and navigation

**Features**:
- Drag-to-resize functionality
- Session list with delete/edit
- New chat button
- Navigation to Settings and Masks

#### 5. Mask Component
**Path**: `/app/components/mask.tsx`
**Purpose**: Persona/template editor

**Features**:
- Create/edit/delete masks
- Configure mask context (system prompt, few-shot examples)
- Set mask-specific model config
- Search and filter masks

### UI Component Library
**Path**: `/app/components/ui-lib.tsx`

**Components**:
- `Modal`: Dialog modal
- `List`, `ListItem`: Settings list
- `Popover`: Dropdown/popover
- `Card`: Content card
- `Input`, `PasswordInput`: Form inputs
- `IconButton`: Icon-only button
- `Select`, `Selector`: Dropdown select

### Markdown Renderer
**Path**: `/app/components/markdown.tsx`

**Features**:
- LaTeX math rendering (KaTeX)
- Code syntax highlighting
- Mermaid diagram support
- GitHub Flavored Markdown
- Line breaks in paragraphs
- Copy button for code blocks

**Dependencies**:
- react-markdown
- remark-gfm, remark-math, remark-breaks
- rehype-katex, rehype-highlight

---

## Styling Conventions

### SCSS Modules Pattern

All components use CSS Modules for scoped styling:

```tsx
// Component file
import styles from "./component.module.scss";

export function Component() {
  return <div className={styles.container}>...</div>;
}
```

### Global Styles
**Location**: `/app/styles/globals.scss`

**Key Features**:
- CSS Custom Properties (CSS Variables) for theming
- Light/dark theme support via `.light` and `.dark` classes on `<html>`
- Responsive breakpoints: `@media (max-width: 600px)` for mobile
- Font stack: `Noto Sans SC, SF Pro SC, SF Pro Text, SF Pro Icons, ...`

**Theme Variables**:
```scss
// Light theme
--white: white;
--black: rgb(48, 48, 48);
--primary: rgb(29, 147, 171);
--bar-color: rgba(0, 0, 0, 0.1);

// Dark theme
--white: rgb(30, 30, 30);
--black: rgb(187, 187, 187);
--primary: rgb(29, 147, 171);
--bar-color: rgba(255, 255, 255, 0.1);
```

### Style Files
- `globals.scss`: Global styles and CSS variables
- `markdown.scss`: Markdown content styles
- `highlight.scss`: Code syntax highlighting themes
- `animation.scss`: CSS animations and transitions
- `window.scss`: Modal/window styles

### Styling Best Practices

1. **Use CSS Modules**: Always use `.module.scss` for component styles
2. **Use CSS Variables**: Reference theme colors via `var(--color-name)`
3. **Responsive Design**: Mobile-first with `max-width: 600px` breakpoint
4. **Dark Mode**: Test both light and dark themes
5. **Avoid Inline Styles**: Use classes instead of inline styles

---

## Development Workflow

### Prerequisites
- Node.js 18+
- Yarn package manager

### Initial Setup

1. **Clone and Install**:
```bash
git clone https://github.com/Yidadaa/ChatGPT-Next-Web.git
cd ChatGPT-Next-Web
yarn install
```

2. **Configure Environment**:
```bash
cp .env.template .env.local
# Edit .env.local with your API key
```

3. **Start Development Server**:
```bash
yarn dev
# Server runs on http://localhost:3000
```

### NPM Scripts

```json
{
  "dev": "next dev",              // Development server
  "build": "next build",          // Production build
  "start": "next start",          // Start production server
  "lint": "next lint",            // Run ESLint
  "export": "BUILD_MODE=export yarn build",  // Static export
  "prompts": "node ./scripts/fetch-prompts.mjs",  // Fetch prompts
  "prepare": "husky install",     // Setup git hooks
  "proxy-dev": "sh ./scripts/init-proxy.sh && proxychains ..."  // Dev with proxy
}
```

### Code Quality Tools

#### ESLint
**Config**: `.eslintrc.json`
**Run**: `yarn lint`
**Extends**: `next/core-web-vitals`, `prettier`

#### Prettier
**Config**: `.prettierrc.js`
**Settings**:
- 80 character line width
- 2 space indentation
- Semicolons required
- Double quotes

#### Git Hooks (Husky)
**Pre-commit**: Runs `lint-staged` on staged files
**Lint-Staged**: ESLint + Prettier on `app/**/*.{ts,tsx}`

### Build Modes

#### 1. Standalone (Default)
**Command**: `yarn build`
**Output**: Optimized for server/Docker deployment
**Features**: Full Next.js server with API routes

#### 2. Static Export
**Command**: `yarn export` (or `BUILD_MODE=export yarn build`)
**Output**: Static HTML/CSS/JS for CDN/static hosting
**Limitations**: No API routes, client-side only

**Configuration**: Set in `next.config.mjs`:
```javascript
const mode = process.env.BUILD_MODE ?? "standalone";
const config = {
  output: mode === "export" ? "export" : undefined,
  ...
};
```

### Environment Variables

**Required**:
- `OPENAI_API_KEY`: Your OpenAI API key

**Optional**:
- `CODE`: Access password(s), comma-separated
- `BASE_URL`: Custom OpenAI API endpoint (default: `https://api.openai.com`)
- `PROXY_URL`: HTTP proxy URL
- `OPENAI_ORG_ID`: OpenAI organization ID
- `HIDE_USER_API_KEY`: Set to `1` to hide API key input
- `DISABLE_GPT4`: Set to `1` to disable GPT-4

**Build-time**:
- `BUILD_MODE`: `standalone` or `export`

---

## Common Tasks

### Adding a New Feature

1. **Identify the appropriate store** or create a new one in `app/store/`
2. **Create/modify components** in `app/components/`
3. **Add styles** in corresponding `.module.scss` files
4. **Update locales** in `app/locales/[lang].ts` for all supported languages
5. **Test both themes** (light and dark)
6. **Test mobile view** (< 600px width)

### Adding a New Language

1. **Create locale file**: `app/locales/[code].ts`
2. **Copy structure from** `app/locales/en.ts`
3. **Translate all strings**
4. **Register in** `app/locales/index.ts`:
   ```typescript
   export const AllLangs = [..., "newlang"];
   ```
5. **Add to language selector** in Settings component

### Modifying API Behavior

1. **Server-side changes**: Edit `app/api/openai/[...path]/route.ts`
2. **Authentication changes**: Edit `app/api/auth.ts`
3. **Client-side changes**: Edit `app/client/platforms/openai.ts`
4. **Add new endpoints**: Create new routes in `app/api/`

### Adding a New Model Provider

1. **Create platform implementation** in `app/client/platforms/[provider].ts`
2. **Implement `LLMApi` interface** from `app/client/api.ts`
3. **Add API route** in `app/api/[provider]/`
4. **Update config store** to support new provider
5. **Add to settings UI**

### Modifying Mask System

1. **Built-in masks**: Edit `app/masks/[lang].ts`
2. **Mask UI**: Edit `app/components/mask.tsx`
3. **Mask store logic**: Edit `app/store/mask.ts`

### Exporting Data

Users can export chat data in multiple formats:
- **JSON**: Full chat history
- **Markdown**: Text-only export
- **PNG**: Visual snapshot
- **ShareGPT**: Shareable link

**Implementation**: See `app/components/exporter.tsx`

### Testing Changes

**No automated tests** exist in this project. Testing is manual:

1. **Run dev server**: `yarn dev`
2. **Test all routes**: Home, Chat, Settings, Masks, Auth
3. **Test both themes**: Toggle in Settings
4. **Test mobile view**: Browser dev tools responsive mode
5. **Test streaming**: Send messages and observe real-time updates
6. **Test persistence**: Reload page and verify localStorage

---

## Deployment

### Option 1: Vercel (Recommended)

**Steps**:
1. Fork this repository
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your forked repository
5. Add environment variables:
   - `OPENAI_API_KEY` (required)
   - `CODE` (optional)
6. Deploy

**Auto-updates**: Enable GitHub Actions in your fork for automatic upstream syncing.

### Option 2: Docker

**Quick Start**:
```bash
docker pull yidadaa/chatgpt-next-web

docker run -d -p 3000:3000 \
  -e OPENAI_API_KEY="sk-xxxx" \
  -e CODE="your-password" \
  yidadaa/chatgpt-next-web
```

**With Proxy**:
```bash
docker run -d -p 3000:3000 \
  -e OPENAI_API_KEY="sk-xxxx" \
  -e CODE="your-password" \
  -e PROXY_URL="http://localhost:7890" \
  yidadaa/chatgpt-next-web
```

**Docker Compose**:
```bash
docker-compose up -d
```

**Build Custom Image**:
```bash
docker build -t chatgpt-next-web .
```

### Option 3: Static Hosting

**Build**:
```bash
BUILD_MODE=export yarn build
```

**Output**: `out/` directory contains static files

**Hosts**: GitHub Pages, Netlify, Cloudflare Pages, etc.

**Limitations**: No API routes (users must provide their own API keys)

### Option 4: Node.js Server

**Build**:
```bash
yarn build
```

**Start**:
```bash
yarn start
# Or: node .next/standalone/server.js
```

**Port**: 3000 (default)

### Option 5: Tauri Desktop App

**Note**: Tauri support is in development (see roadmap in README)

**Config**: `src-tauri/tauri.conf.json`

**Build** (not yet complete):
```bash
yarn tauri build
```

---

## Important Conventions

### Do's and Don'ts

#### DO:
- ✅ Store all user data in localStorage (privacy-first)
- ✅ Use Zustand stores for state management
- ✅ Follow CSS Modules pattern for styling
- ✅ Use CSS variables for theme colors
- ✅ Implement responsive design (mobile < 600px)
- ✅ Support both light and dark themes
- ✅ Update all locale files when adding UI text
- ✅ Use HashRouter for client-side navigation
- ✅ Lazy load components with `next/dynamic`
- ✅ Run authentication through API proxy
- ✅ Use Edge Runtime for API routes
- ✅ Handle streaming with AbortController
- ✅ Validate API paths against allowlist

#### DON'T:
- ❌ Store sensitive data on the server
- ❌ Expose API keys in client code
- ❌ Use inline styles (use CSS Modules)
- ❌ Hardcode text (use locale files)
- ❌ Bypass API proxy authentication
- ❌ Allow arbitrary API paths in proxy
- ❌ Add server-side session management (against design principles)
- ❌ Add user login/accounts (explicitly not in roadmap)
- ❌ Customize UI text programmatically (use locale files)

### Code Style

1. **TypeScript**: Use strict mode, avoid `any` types
2. **Components**: Functional components with hooks
3. **Naming**:
   - Components: PascalCase (`ChatComponent`)
   - Files: kebab-case or PascalCase
   - CSS classes: kebab-case
   - Variables: camelCase
4. **Imports**: Use `@/` alias for absolute imports
5. **Comments**: Use JSDoc for functions, inline comments sparingly

### Security Considerations

1. **API Key Protection**: Never expose `OPENAI_API_KEY` to client
2. **Access Control**: Validate access codes via MD5 hash
3. **Path Validation**: Allowlist API paths in proxy
4. **CORS**: Configure in `next.config.mjs` for API routes
5. **XSS Prevention**: React handles most escaping, be careful with `dangerouslySetInnerHTML`
6. **Environment Variables**: Use `.env.local` for secrets (gitignored)

### Performance Considerations

1. **Lazy Loading**: Use `next/dynamic` for route components
2. **Bundle Size**: Keep first-load JS under 100KB
3. **Streaming**: Use SSE for real-time message updates
4. **Debouncing**: Debounce search/input with `use-debounce`
5. **Message Compression**: Automatically summarize long chats
6. **localStorage Limits**: Be aware of ~5-10MB limit per domain

---

## Key Files Reference

### Critical Files for AI Assistants

#### Configuration
- `/app/constant.ts` - Constants (paths, keys, URLs)
- `/app/config/server.ts` - Server-side config
- `/app/config/client.ts` - Client-side config
- `/app/config/build.ts` - Build-time config
- `/next.config.mjs` - Next.js configuration
- `/tsconfig.json` - TypeScript configuration

#### State Management
- `/app/store/chat.ts` - Chat sessions and messages
- `/app/store/config.ts` - App settings
- `/app/store/access.ts` - API keys and access control
- `/app/store/mask.ts` - Chat personas
- `/app/store/prompt.ts` - Prompt templates
- `/app/store/update.ts` - Version tracking

#### API Layer
- `/app/api/openai/[...path]/route.ts` - OpenAI proxy
- `/app/api/config/route.ts` - Server config endpoint
- `/app/api/auth.ts` - Authentication middleware
- `/app/api/common.ts` - Shared API utilities
- `/app/client/api.ts` - Client API interface
- `/app/client/platforms/openai.ts` - OpenAI implementation
- `/app/client/controller.ts` - Request cancellation

#### UI Components
- `/app/components/home.tsx` - Main container
- `/app/components/chat.tsx` - Chat interface
- `/app/components/settings.tsx` - Settings panel
- `/app/components/sidebar.tsx` - Session list
- `/app/components/mask.tsx` - Mask editor
- `/app/components/markdown.tsx` - Markdown renderer
- `/app/components/ui-lib.tsx` - UI components

#### Styles
- `/app/styles/globals.scss` - Global styles
- `/app/styles/markdown.scss` - Markdown styles
- `/app/styles/highlight.scss` - Code highlighting
- `/app/components/*.module.scss` - Component styles

#### Internationalization
- `/app/locales/index.ts` - Locale registry
- `/app/locales/en.ts` - English (base)
- `/app/locales/cn.ts` - Chinese
- `/app/locales/[lang].ts` - Other languages

#### Entry Points
- `/app/layout.tsx` - Root layout
- `/app/page.tsx` - Main page
- `/public/prompts.json` - Built-in prompts
- `/app/masks/cn.ts`, `/app/masks/en.ts` - Built-in masks

---

## Architecture Diagrams

### Request Flow (User Message → OpenAI API)

```
User Input (Chat Component)
  ↓
ChatStore.onUserInput()
  ↓
ClientApi.chat()
  ↓
ChatGPTApi.chat() (client/platforms/openai.ts)
  ↓
fetch("/api/openai/v1/chat/completions")
  ↓
API Route (app/api/openai/[...path]/route.ts)
  ↓
auth(req) - Authentication Middleware
  ↓
requestOpenai(req) - Proxy to OpenAI
  ↓
OpenAI API (api.openai.com)
  ↓
SSE Streaming Response
  ↓
onUpdate() callback in ChatGPTApi
  ↓
ChatStore.onNewMessage()
  ↓
UI Update (Chat Component re-renders)
```

### State Flow (Zustand Store → UI)

```
User Action
  ↓
Store Action (e.g., chatStore.newSession())
  ↓
Zustand Updates State
  ↓
localStorage Persistence (automatic)
  ↓
React Re-render (via useStore() hook)
  ↓
UI Update
```

### Theme Switching Flow

```
User Toggles Theme in Settings
  ↓
configStore.update({ theme: "dark" })
  ↓
useSwitchTheme() hook in Home component
  ↓
document.documentElement.classList.toggle("dark")
  ↓
CSS Variables Switch (globals.scss)
  ↓
UI Re-renders with New Colors
```

---

## Troubleshooting

### Common Issues

#### Issue: "Updates Available" constantly showing on Vercel
**Solution**: Fork the repository instead of cloning, then enable GitHub Actions for automatic syncing.

#### Issue: API requests failing with 401
**Solution**: Check that `OPENAI_API_KEY` is set correctly in environment variables. For user-provided keys, ensure access store has valid token.

#### Issue: GPT-4 not available
**Solution**: Check `DISABLE_GPT4` environment variable. If set to `1`, GPT-4 is disabled.

#### Issue: Access code not working
**Solution**: Access codes are hashed with MD5. Ensure the `CODE` environment variable is set correctly. Debug in `app/api/auth.ts`.

#### Issue: Streaming not working
**Solution**: Check that API route is using Edge Runtime (`export const runtime = "edge"`). Verify AbortController is properly registered in `ChatControllerPool`.

#### Issue: Locale not loading
**Solution**: Ensure all locale files follow the same structure. Check that language code is registered in `app/locales/index.ts` → `AllLangs` array.

#### Issue: Build failing
**Solution**: Run `yarn lint` to check for errors. Ensure all TypeScript errors are resolved. Check Next.js version compatibility.

---

## Additional Resources

- **Project Repository**: https://github.com/Yidadaa/ChatGPT-Next-Web
- **Issues**: https://github.com/Yidadaa/ChatGPT-Next-Web/issues
- **Documentation**: README.md, README_CN.md
- **Next.js Docs**: https://nextjs.org/docs
- **Zustand Docs**: https://docs.pmnd.rs/zustand/getting-started/introduction

---

## Version History

- **v1.9.3** (Current): Latest stable release
- **v2.7**: Added ShareGPT integration and image export
- **v2.0**: Introduced Mask system for chat personas

---

## Contributing Guidelines

When contributing to this project:

1. **Follow existing patterns**: Study similar components/features before implementing
2. **Update all locales**: Add translations for all 13 supported languages
3. **Test thoroughly**: Check light/dark themes, mobile view, and all routes
4. **Maintain privacy-first design**: Never add server-side data storage
5. **Document your changes**: Update this file if architecture changes
6. **Run lint**: `yarn lint` before committing
7. **Follow git hooks**: Pre-commit checks will run automatically

---

**End of CLAUDE.md**

This document should be updated whenever significant architectural changes are made to the codebase.
