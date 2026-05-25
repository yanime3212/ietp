# Fabrication QA & Prototype Showcase

A secure, local-first industrial fabrication QA and prototype showcase application. Built with React, TypeScript, Express, and Tailwind CSS. Runs 100% locally on CPU without external APIs.

## 🎯 Features

### Public Showcase (Default View)
- **Hardware Visualization**: 3D-like injection molding machine display
- **Material Specifications**: HDPE (180°C) and PP (220°C) profiles
- **Feature Highlights**: System capabilities overview
- **Admin Portal Button**: Secure gateway to protected workspace

### Protected Admin Dashboard
**Password**: `admin123`

- **Live Telemetry**: Real-time temperature monitoring with progress bars
- **Modular Mold Registry**: Quick-swap mold selection (4 pre-configured molds)
- **Material Scanner**: Upload images for automatic material classification
- **Safety Lockout**: Dramatic alerts for unknown materials
- **Production Log**: Complete event history with color-coded status
- **Engineering Copilot**: Knowledge base sidebar with query validation

## 🚀 Quick Start

### Local Development

```bash
# Install dependencies
npm install

# Terminal 1: Frontend dev server (port 5173)
npm run dev

# Terminal 2: Backend API server (port 7860)
npm run server
```

Visit: http://localhost:5173

### Production Build

```bash
npm run build
npm start
```

Runs on port 7860

## 📦 Deployment to Hugging Face Spaces

### Step 1: Push to GitHub

```bash
git add .
git commit -m "feat: Complete Fabrication QA & Prototype Showcase"
git push origin main
```

### Step 2: Create HF Space

1. Go to https://huggingface.co/spaces
2. Click **"Create new Space"**
3. Fill in:
   - **Owner**: Your account
   - **Space name**: `fabrication-qa-space`
   - **License**: MIT
   - **Space SDK**: Docker
4. Click **"Create Space"**

### Step 3: Deploy

```bash
git remote add hf https://huggingface.co/spaces/YOUR_USERNAME/fabrication-qa-space
git push hf main
```

Hugging Face Spaces will automatically:
- Build the Docker image
- Deploy on port 7860
- Host at: `https://huggingface.co/spaces/YOUR_USERNAME/fabrication-qa-space`

## 🏗️ Project Structure

```
/
├── package.json                 # Dependencies & scripts
├── vite.config.ts              # Vite configuration
├── tsconfig.json               # TypeScript config
├── tailwind.config.js          # Tailwind theme
├── Dockerfile                  # HF Spaces deployment
├── knowledge_base.txt          # Material specifications
│
├── src/
│   ├── main.tsx               # React entry point
│   ├── index.css              # Tailwind + custom styles
│   └── App.tsx                # Main React component (2200+ lines)
│
├── server/
│   ├── ai_engine.ts           # Knowledge base & classification
│   ├── database.ts            # JSON file storage
│   └── server.ts              # Express API (port 7860)
│
└── datasets/                   # Auto-generated
    ├── production_logs.json
    └── molds_registry.json
```

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Authenticate admin (password: admin123) |
| GET | `/api/molds` | Get all molds and active mold |
| POST | `/api/molds/select` | Select active mold |
| GET | `/api/logs` | Get production logs |
| POST | `/api/logs/reset` | Clear all logs |
| POST | `/api/classify` | Classify material from image |
| POST | `/api/chat` | Query knowledge base |

## 🛠️ Technology Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS, Lucide Icons
- **Backend**: Express, Node.js, Multer
- **Build**: Vite, TypeScript
- **Deployment**: Docker, Hugging Face Spaces

## 📋 Material Calibration

### HDPE (High-Density Polyethylene)
- **Target Temp**: 180°C
- **Cooling Cycle**: 45 seconds
- **Max Shot Mass**: 150g

### PP (Polypropylene)
- **Target Temp**: 220°C
- **Cooling Cycle**: 60 seconds
- **Max Shot Mass**: 150g
- **Hopper Feed**: Reduced (higher flow velocity)

## 🔐 Security Features

- **Password Protection**: Admin portal secured with `admin123`
- **Material Validation**: SAFETY_LOCKOUT for unknown materials
- **Local-First**: 100% CPU-based, no cloud APIs
- **File Upload**: Safe handling with 10MB limit

## 📝 Material Classification

Upload images with filenames containing:
- **`hdpe`** → 180°C target ✅
- **`pp`** → 220°C target ✅
- **Unknown** → SAFETY_LOCKOUT 🔴

## 🤖 Engineering Copilot

Query the knowledge base for:
- HDPE specifications & profiles
- PP processing parameters
- Tooling & mold calibration
- Thermal management

Invalid queries return: `NULL ERROR: Query does not match specifications`

## 📊 Production Logs

Track every material scan:
- Timestamp
- Material classification
- Target temperature
- Active mold block
- Shot mass
- Status (SUCCESS/SAFETY_LOCKOUT)

Delete with "Wipe Records" button.

## 🎨 Design Features

- **Industrial Dark Theme**: Custom color palette for manufacturing environments
- **Responsive Design**: Mobile-friendly with collapsible sidebar
- **Real-time Updates**: Live telemetry displays
- **Animated Elements**: Pulsing glows, smooth transitions
- **Professional Styling**: Production-grade UI with Tailwind CSS

## 📞 Support

For issues or questions:
1. Check the Copilot Chat in the admin dashboard
2. Review knowledge_base.txt for specifications
3. Check logs for error details
4. Ensure Docker/Node.js are properly installed

## 📄 License

MIT
