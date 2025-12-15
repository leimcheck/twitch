# Twitch Guard - Chat Analytics Bot Dashboard (v2.0)

## Overview

Twitch Guard is a real-time Twitch chat analytics and bot detection dashboard. The application monitors multiple Twitch channels (drosi9 and QUDDIX by default) to identify suspicious accounts, detect bot activity, and analyze chat patterns. The bot operates in observation-only mode - it does NOT ban, timeout, or post suspicions in chat. All analysis is displayed exclusively in the owner's dashboard console.

### Key Capabilities (v2.0)
- Real-time chat monitoring via WebSocket
- Bot and fake account detection using behavioral analysis
- Wave entry detection (mass joins within short time windows)
- Message similarity analysis across users
- Account registration date correlation
- **5-tier suspicion scoring**: REAL → SUSPICIOUS → POSSIBLE_BOT → HIGH_PROBABILITY_BOT → CRITICAL_BOT
- **5-level risk assessment**: NONE → LOW → MEDIUM → HIGH → CRITICAL

### New Features (v2.0)
- **Extended Analytics**: User activity dynamics, text repetition detection, behavior clustering
- **User Clustering**: Automatic grouping of users with similar behavior patterns
- **Activity Wave Detection**: Detection of coordinated message bursts
- **Behavior Metrics**: Per-user metrics including repeat ratio, unique words, message length, emoji/caps ratio
- **Session Management**: Track and save session history with statistics
- **Suspicious User Memory**: Persistent history of flagged users across sessions
- **Repeat Offender Detection**: Automatic flagging of users seen in multiple suspicious sessions
- **Auto-Summaries**: Periodic status reports every 5 minutes
- **Extended Commands**: 15+ commands for detailed analysis and reporting
- **Data Export**: Export to JSON/CSV format
- **Configurable Settings**: Runtime configuration via commands

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript
- **Routing**: Wouter (lightweight router)
- **State Management**: TanStack React Query for server state, React hooks for local state
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom dark theme optimized for monitoring dashboards
- **Real-time Communication**: Native WebSocket hook for live data streaming

**Design Pattern**: Component-based architecture with custom hooks for data fetching and WebSocket management. The dashboard follows a sidebar + main content layout pattern inspired by Discord and Datadog.

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript with ES modules
- **Build Tool**: esbuild for server bundling, Vite for client
- **Real-time**: WebSocket server (ws library) for pushing live updates

**Key Server Components**:
- `twitchBot.ts` - Core Twitch chat analyzer using tmi.js library
- `routes.ts` - WebSocket and HTTP route registration
- `storage.ts` - In-memory storage interface (can be extended to database)

### Data Flow
1. Twitch bot connects to channels via tmi.js
2. Chat messages are analyzed for suspicious patterns
3. Analysis results are broadcast to connected dashboard clients via WebSocket
4. Dashboard displays real-time stats, alerts, user lists, and chat feed

### Database Schema
- Uses Drizzle ORM with PostgreSQL dialect
- Schema defined in `shared/schema.ts` using Zod for validation
- Current implementation uses in-memory storage with database-ready schema

### Key Data Types
- `TwitchUser` - Tracked user with suspicion score, message history, behavior metrics, and activity patterns
- `ChatMessage` - Individual chat messages with user status
- `Alert` - System alerts for detected suspicious activity (9 alert types)
- `Stats` - Extended aggregate statistics including risk level, clusters, repeat offenders
- `UserCluster` - Group of users with similar behavior patterns (NEW)
- `StreamSession` - Session history with metrics and risk assessment (NEW)
- `SuspiciousUserHistory` - Persistent history of flagged users (NEW)
- `AutoSummary` - Periodic and session-end summaries (NEW)

### Available Commands
**Basic Commands:**
- `!check <user>` - Quick user check
- `!chatcheck` - List suspicious users
- `!nakrutka` - Bot activity analysis
- `!why <user>` - Suspicion reasons

**Extended Commands (NEW):**
- `!usercheck <user>` - Detailed user analysis with metrics
- `!chatreport` - Full chat report with statistics
- `!streamstatus` - Quick stream status one-liner
- `!suspiciouslist [limit]` - Full suspicious users list
- `!groups` - View user clusters
- `!history [user]` - Suspicious user history
- `!sessions` - Session history
- `!exportjson` - Export data to JSON
- `!exportcsv` - Export data to CSV
- `!config [setting] [value]` - View/modify configuration
- `!clear` - Clear bot memory
- `!help` - Show all commands

### Data Storage
- `./data/suspicious_history.json` - Persistent suspicious user history
- `./data/sessions_history.json` - Session history (last 100 sessions)
- `./data/config.json` - Bot configuration

## External Dependencies

### Third-Party Services
- **Twitch API**: Uses tmi.js for IRC-based chat connection (requires TWITCH_BOT_TOKEN env variable)
- **Twitch Channels**: Configured via TWITCH_CHANNELS environment variable (comma-separated)

### Database
- **PostgreSQL**: Configured via DATABASE_URL environment variable
- **ORM**: Drizzle ORM with drizzle-kit for migrations

### Key NPM Packages
- `tmi.js` - Twitch Messaging Interface for chat connection
- `ws` - WebSocket server implementation
- `drizzle-orm` / `drizzle-zod` - Database ORM and schema validation
- `@tanstack/react-query` - Data fetching and caching
- `@radix-ui/*` - Accessible UI primitives
- `tailwindcss` - Utility-first CSS framework

### Environment Variables Required
- `DATABASE_URL` - PostgreSQL connection string
- `TWITCH_BOT_TOKEN` - Twitch OAuth token for bot authentication
- `TWITCH_CHANNELS` - Comma-separated list of channels to monitor (defaults to "drosi9,QUDDIX")