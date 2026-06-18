# Employment Management System

A full-stack employment management system built with React, Vite, and Tailwind CSS.

## Project Structure

```
├── client/           # React frontend application
│   ├── src/         # Source code
│   ├── public/      # Static assets
│   ├── package.json # Client dependencies
│   └── vite.config.js # Vite configuration
└── .gitignore       # Git ignore rules
```

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   cd client
   npm install
   ```

3. Create `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```

### Development

Run the development server:
```bash
cd client
npm run dev
```

The application will be available at `http://localhost:5173`

### Build for Production

```bash
cd client
npm run build
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Technologies

- **Frontend Framework**: React 19
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Routing**: React Router DOM
- **Notifications**: React Hot Toast

## License

MIT
