# 4-Way URL Tracker Comparison

An interactive visualization comparing four different data structures for URL tracking in web crawlers: **Hash Map**, **Bloom Filter**, **Cuckoo Filter**, and **Count-Min Sketch**. Built with **React**, **Vite**, and **Tailwind CSS**.


**Authors:** Sanskar Sharma (106124109) • Anshul Marathe (106124019) • Sarvesh (106124111)

---

##  Features

-  **Real-Time Comparison** - Live performance metrics for all four data structures
-  **Interactive Visualization** - Dynamic charts showing memory usage, insertion times, and false positive rates
-  **Configurable Parameters** - Adjust Bloom Filter size, Cuckoo Filter capacity, and Count-Min Sketch dimensions
-  **False Positive Testing** - Run tests with 5,000 unseen URLs to measure actual FPR
-  **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
-  **Beautiful UI** - Modern gradient-based design with smooth animations

---

##  Prerequisites

Ensure you have the following installed on your system:

- **Node.js** v18.0 or later ([Download](https://nodejs.org/))
- **npm** v9.0 or later (included with Node.js)
- **Git** for version control
- Basic knowledge of React and modern JavaScript

---

##  Quick Start

### Option 1: Using the Existing Repository

Clone and run the project in minutes:
```bash
# Clone the repository
git clone https://github.com/sekhar9454/Web-Crawler.git

# Navigate to project directory
cd Web-Crawler

# Install dependencies
npm install

# Start development server
npm run dev
```

The application will be available at `http://localhost:5173`

### Option 2: Creating from Scratch

Build your own version from the ground up:
```bash
# 1. Create new Vite project with React template
npm create vite@latest web-crawler -- --template react

# 2. Navigate to project directory
cd web-crawler

# 3. Install base dependencies
npm install

# 4. Install Tailwind CSS
npm install -D tailwindcss @tailwindcss/vite

# 5. Create Vite configuration
cat > vite.config.js << 'EOF'
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss()],
})
EOF

# 6. Update CSS file with Tailwind directives
echo '@import "tailwindcss";' > src/index.css

# 7. Start development server
npm run dev
```

---

##  Project Structure
```
Web-Crawler/
├── public/                      # Static assets
│   └── vite.svg
├── src/
│   ├── components/              # UI components
│   │   ├── ComparisonGrid.jsx   # Main metrics display
│   │   ├── ConfigModal.jsx      # Parameter configuration
│   │   ├── ControlPanel.jsx     # Playback controls
│   │   ├── FalsePositiveTesting.jsx
│   │   ├── KeyInsights.jsx
│   │   ├── ProsAndCons.jsx
│   │   └── UseCaseRecommendations.jsx
│   ├── data-structures/         # Core algorithms
│   │   ├── BloomFilter.js       # Bloom Filter implementation
│   │   ├── CuckooFilter.js      # Cuckoo Filter implementation
│   │   └── CountMinSketch.js    # Count-Min Sketch implementation
│   ├── App.jsx                  # Main application
│   ├── main.jsx                 # Entry point
│   └── index.css                # Tailwind styles
├── eslint.config.js             # ESLint configuration
├── index.html                   # HTML template
├── package.json                 # Dependencies
├── vite.config.js               # Vite configuration
└── README.md
```

---

##  Available Scripts

| Command              | Description                                    |
| -------------------- | ---------------------------------------------- |
| `npm run dev`        | Start development server with hot reload       |
| `npm run build`      | Build optimized production bundle              |
| `npm run preview`    | Preview production build locally               |
| `npm run lint`       | Run ESLint to check code quality               |

---

##  Customization Guide

### Understanding Data Structures

Each data structure has unique characteristics:

**Hash Map**
- Exact matching with 100% accuracy
- High memory usage (~100 bytes per URL)
- Best for small datasets (<1M URLs)

**Bloom Filter**
- Probabilistic with tunable false positive rate
- Very memory efficient
- Cannot delete items
- Configurable via:
```javascript
  new BloomFilter(bitArraySize, numHashFunctions)
```

**Cuckoo Filter**
- Supports deletion (unlike Bloom Filter)
- Better false positive rate at high loads
- May fail insertions when full
- Configurable via:
```javascript
  new CuckooFilter(capacity, bucketSize)
```

**Count-Min Sketch**
- Tracks frequency counts for URLs
- Useful for prioritizing popular pages
- Overestimates counts (never underestimates)
- Configurable via:
```javascript
  new CountMinSketch(width, depth)
```

### Adjusting Parameters

Use the configuration modal to adjust:
- **Bloom Filter**: Bit array size (m) and hash functions (k)
- **Cuckoo Filter**: Capacity and bucket size
- **Count-Min Sketch**: Width and depth

Or use preset configurations:
- **High Performance**: Maximum accuracy, higher memory
- **Balanced**: Good tradeoff between accuracy and memory
- **Low Memory**: Minimal memory, higher false positive rate

---

##  Technical Deep Dive

### Hash Functions

All probabilistic structures use polynomial rolling hash:
```javascript
hash = (hash * 31 + charCode) & hash
```

### Bloom Filter Implementation
- Uses bit array for space efficiency
- k independent hash functions
- Theoretical FPR: `(1 - e^(-kn/m))^k`

### Cuckoo Filter Implementation
- 8-bit fingerprints for compact storage
- Two-choice hashing with cuckoo eviction
- Supports deletion via fingerprint removal
- Load factor tracking for performance monitoring

### Count-Min Sketch Implementation
- 2D array (width × depth)
- Multiple hash functions per row
- Min estimation across all rows
- Collision probability: `(1 - e^(-n/w))^d`

---

##  Performance Metrics

The application tracks:
- **Memory Usage**: RAM consumed by each structure
- **Insertion Time**: Time to add each URL
- **False Positive Rate**: Measured vs theoretical
- **Load Factor**: For Cuckoo Filter capacity monitoring
- **Total Counts**: For Count-Min Sketch frequency tracking

---

##  Use Case Recommendations

| Scenario | Recommended Structure |
|----------|----------------------|
| Small dataset (<1M URLs) | Hash Map |
| Billions of URLs, no deletion | Bloom Filter |
| Need deletion support | Cuckoo Filter |
| Frequency counting | Count-Min Sketch |
| Production crawler | Cuckoo Filter + Count-Min Sketch |

---

##  Contributing

Contributions are welcome! Follow these steps:

1. **Fork** the repository
2. **Create** a feature branch
```bash
   git checkout -b feature/amazing-feature
```
3. **Commit** your changes
```bash
   git commit -m "Add: amazing new feature"
```
4. **Push** to your branch
```bash
   git push origin feature/amazing-feature
```
5. **Open** a Pull Request

### Contribution Guidelines

- Follow the existing code style
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed

---

##  License

This project is open source and available under the [MIT License](LICENSE).

---

##  Contact

**Sekhar**

- GitHub: [@sekhar9454](https://github.com/sekhar9454)
- Issues: [Report a bug](https://github.com/sekhar9454/Web-Crawler/issues)

---

##  Acknowledgments

Built with modern web technologies:

- [React](https://reactjs.org/) - UI library
- [Vite](https://vitejs.dev/) - Build tool
- [Tailwind CSS](https://tailwindcss.com/) - Styling framework
- [Lucide React](https://lucide.dev/) - Icon library

---

** Star this repo if you find it helpful!**
