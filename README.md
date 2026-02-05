# 🤖 AI Tools Directory

> A modern, production-ready AI tools directory built with React and Tailwind CSS. Browse, search, and discover 100+ best AI tools for every task — completely free and open source.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/react-18-blue.svg)
![Tailwind](https://img.shields.io/badge/tailwind-3-blue.svg)
![Cost](https://img.shields.io/badge/cost-$0/month-green.svg)

## ✨ Features

- 🎨 **Modern Design** - Glassmorphism effects, gradient backgrounds, smooth animations
- 🔍 **Real-time Search** - Search across tool names, descriptions, and use cases
- 🏷️ **Smart Filtering** - Filter by "Most Used" and category (Video, Audio, etc.)
- 📱 **Fully Responsive** - Perfect on mobile, tablet, and desktop
- ⚡ **No Build Process** - Everything runs from a single HTML file via CDN
- 🚀 **Zero Dependencies** - No Node.js or database required to run
- 🎭 **100% Free** - Zero monthly costs, open source

## 🚀 Quick Start

### 1. Clone or Download
```bash
git clone https://github.com/yourusername/ai-tools-directory.git
cd ai-tools-directory
```

### 2. Run Locally
```bash
# Option 1: Python (easiest)
python -m http.server 8000

# Option 2: Live Server (VS Code)
# Right-click index.html -> "Open with Live Server"

# Option 3: Just open the file!
# Double click index.html (some icons/features might run better on a server)
```

### 3. Open in Browser
Navigate to `http://localhost:8000` to browse 100+ AI tools!

## 🛠️ Tech Stack

| Technology | Purpose | Cost |
|------------|---------|------|
| **React 18** (CDN) | Frontend framework | Free |
| **Tailwind CSS** (CDN) | Styling | Free |
| **Lucide Icons** (CDN) | Icon library | Free |
| **Space Grotesk** | Google Font | Free |
| **Total** | | **$0/month** |

## 🎯 What's Included

- ✅ **100+ Pre-loaded Tools** (ChatGPT, Midjourney, Nano Banana, OpenClaw, etc.)
- ✅ **"Most Used"** Filter for top apps
- ✅ Direct links to websites
- ✅ Detailed modal views
- ✅ Stats dashboard (Users, Ratings)
- ✅ Animated UI

## 🔧 Customization

### Change Colors
Edit the Tailwind config in `index.html`:
```javascript
colors: {
    primary: { /* your purple shades */ },
    accent: { /* your pink shades */ }
}
```

### Add New Tools
Simply add to the `TOOLS_DATA` array in `index.html`:
```javascript
const TOOLS_DATA = [
    { 
        id: 999, 
        name: 'My New Tool', 
        logo: '🚀', 
        category: 'Productivity', 
        website: '...', 
        description: '...' 
    },
    // ...
];
```

## 🚀 Deployment

You can deploy this to GitHub Pages, Vercel, or Netlify instantly. Since it's just an HTML file, it works anywhere!

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Add new AI tools to the list
- Improve the design
- Fix bugs

## 📝 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🙏 Acknowledgments

- Built with [React](https://react.dev/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)
- Icons by [Lucide](https://lucide.dev/)
