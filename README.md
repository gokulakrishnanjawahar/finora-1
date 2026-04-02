# Finora — AI-Powered Expense Tracker

## Quick Start

### 1. Supabase Setup
- Create a project at https://supabase.com
- Run the SQL schema from the setup guide
- Copy your project URL and keys

### 2. Server
```bash
cd server
cp .env.example .env   # fill in your keys
npm install
npm run dev            # starts on :5000
```

### 3. Client
```bash
cd client
cp .env.example .env   # fill in your keys
npm install
npm run dev            # starts on :3000
```

## Directory Structure
```
Finora-main/
├── client/          # React + Vite frontend
│   └── src/
│       ├── components/
│       ├── context/
│       ├── hooks/
│       ├── pages/
│       ├── services/
│       └── utils/
└── server/          # Node.js + Express backend
    └── src/
        ├── config/
        ├── controllers/
        ├── middleware/
        ├── models/
        ├── routes/
        ├── services/
        └── utils/
```
# finora-1
