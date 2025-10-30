# Time Weaver's Thread - LIS Algorithm Visualizer

An interactive visualization of the Longest Increasing Subsequence (LIS) algorithm with creative police-chase themed animations.

## 🎯 Features

- **Interactive Visualization**: Step-by-step animation of the O(n log n) LIS algorithm using binary search
- **Police Chase Theme**: Elements act as police cars chasing through the sequence
- **Lockup Animation**: Captured LIS elements are displayed in a visual "lockup"
- **Real-time Metrics**: Track comparisons, binary search operations, and complexity
- **Dark/Light Mode**: Toggle between beautiful color schemes
- **Code Display**: View the complete C++ implementation
- **Playback Controls**: Play, pause, step forward/backward through the algorithm

## 🚀 Live Demo

Visit the live demo: [Your Vercel URL will be here]

## 🛠️ Tech Stack

- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Framer Motion** - Animations
- **Shadcn/ui** - UI components
- **Lucide React** - Icons

## 💻 Local Development

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd lis-visualizer

# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

The app will be available at `http://localhost:5173`

## 📦 Project Structure

```
├── client/
│   ├── index.html
│   └── src/
│       ├── components/      # React components
│       ├── pages/           # Page components
│       ├── lib/             # Utilities
│       └── index.css        # Global styles
├── package.json
├── vite.config.ts
├── tailwind.config.ts
└── tsconfig.json
```

## 🎨 Algorithm Explanation

The visualizer demonstrates the **Longest Increasing Subsequence (LIS)** algorithm using:

1. **Tail Array**: Maintains the smallest tail element for all increasing subsequences
2. **Binary Search**: Uses `lower_bound` to find insertion positions efficiently
3. **Time Complexity**: O(n log n) - optimal solution
4. **Space Complexity**: O(n)

## 🎮 How to Use

1. **Enter a sequence** of space-separated integers (e.g., `10 9 2 5 3 7`)
2. **Click "Weave Thread"** to start the visualization
3. **Watch the animation** as the algorithm processes each element
4. **Use controls** to play, pause, or step through the algorithm
5. **View the result** showing the LIS length and captured elements

## 📝 Example Input/Output

**Input:**
```
6
10 9 2 5 3 7
```

**Output:**
```
3
CHRONO THREADS WOVEN
```

The LIS is: `[2, 5, 7]` with length 3

## 🎨 Color Themes

The visualizer features vibrant color combinations:
- **Light Mode**: Purple/lavender background with cyan and pink accents
- **Dark Mode**: Deep purple with enhanced vibrancy
- **Golden Thread**: Bright golden effect for captured elements
- **Police Blue**: Vibrant blue for active elements

## 🔧 Configuration

The project uses:
- **Vite** for fast builds and HMR
- **Tailwind CSS** for utility-first styling
- **Custom animations** for police chase effects
- **Responsive design** for mobile and desktop

## 📄 License

MIT License - feel free to use this for educational purposes

## 🏆 Contest Submission

This project was created for a DSA problem-solving contest featuring:
- ✅ Creative visualization of algorithm steps
- ✅ Efficient O(n log n) implementation
- ✅ Clean, documented C++ code
- ✅ Polished web application UX
- ✅ Professional GitHub repository

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

Made with ❤️ for the DSA Contest
