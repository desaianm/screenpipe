# Screenpipe OCR Video Analysis Pipe

A comprehensive Screenpipe pipe that extracts OCR text from video chunks and provides AI-powered analysis for memory systems and agent categorization.

## Features

- **Advanced OCR**: Support for Tesseract, Apple Vision, and Google Vision
- **AI Analysis**: Integration with OpenAI, Anthropic, and Gemini models
- **Video Chunking**: Intelligent video segmentation for processing
- **Memory Integration**: Perfect for agent-mem paper testing
- **Category Classification**: Automatic activity categorization
- **Connection Analysis**: Identifies relationships between activities
- **Multiple Outputs**: JSON, Markdown, and SQLite export options

## Installation

### 1. Prerequisites

```bash
# Install system dependencies
# On macOS:
brew install ffmpeg tesseract

# On Ubuntu/Debian:
sudo apt-get install ffmpeg tesseract-ocr

# On Windows:
# Download and install FFmpeg and Tesseract manually
```

### 2. Clone and Setup

```bash
# Create pipe directory
mkdir screenpipe-ocr-analysis
cd screenpipe-ocr-analysis

# Copy the pipe files (package.json, tsconfig.json, src/)
# Install dependencies
npm install

# Build the pipe
npm run build
```

### 3. Environment Variables

Create a `.env` file:

```bash
# API Keys (choose one or more)
OPENAI_API_KEY=your_openai_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here  
GOOGLE_API_KEY=your_google_key_here

# Screenpipe configuration
SCREENPIPE_DIR=/path/to/screenpipe/data
SCREENPIPE_API_URL=http://localhost:3030
```

### 4. Pipe Configuration

Create `pipe.config.json`:

```json
{
  "videoChunkDuration": 30,
  "ocrEngine": "tesseract",
  "analysisModel": "gemini",
  "confidenceThreshold": 0.7,
  "maxTokensPerChunk": 8000,
  "outputFormat": "markdown",
  "saveFrames": false,
  "frameInterval": 5,
  "enableSemanticSearch": true
}
```

## Usage

### 1. Install in Screenpipe

```bash
# Add pipe to Screenpipe
screenpipe pipe add /path/to/screenpipe-ocr-analysis

# Or via URL (if hosted)
screenpipe pipe add https://github.com/your-repo/screenpipe-ocr-analysis
```

### 2. Run Standalone (for testing)

```bash
# Development mode
npm run dev

# Production mode
npm start

# Test specific video file
node dist/index.js --video /path/to/video.mp4 --config pipe.config.json
```

### 3. Integration with Agent-Mem System

```typescript
import { OCRAnalysisPipe } from './src/ocr-analysis-pipe';

// Initialize pipe with your config
const pipe = new OCRAnalysisPipe({
  videoChunkDuration: 30,
  analysisModel: 'gemini',
  outputFormat: 'json'
});

// Process recent data
const results = await pipe.processScreenpipeData({
  start: new Date(Date.now() - 3600000), // 1 hour ago
  end: new Date()
});

// Test category classification
const categories = results.map(r => r.categories).flat();
console.log('Detected categories:', [...new Set(categories)]);

// Test connection analysis
const connections = await analyzeConnections(results);
console.log('Found connections:', connections.length);
```

## TypeScript Configuration

`tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": [
    "src/**/*"
  ],
  "exclude": [
    "node_modules",
    "dist",
    "temp"
  ]
}
```

## File Structure

```
screenpipe-ocr-analysis/
├── package.json                 # Pipe configuration
├── tsconfig.json               # TypeScript config
├── .env                        # Environment variables
├── pipe.config.json           # Runtime configuration
├── src/
│   ├── index.ts               # Main entry point
│   ├── ocr-analysis-pipe.ts   # Core pipe implementation
│   ├── types.ts               # Type definitions
│   └── utils/
│       ├── video-processor.ts
│       ├── ocr-engine.ts
│       ├── chunk-analyzer.ts
│       └── results-manager.ts
├── dist/                      # Compiled JavaScript
├── temp/                      # Temporary processing files
├── logs/                      # Pipe logs
└── ocr_analysis_results/      # Output results
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `videoChunkDuration` | number | 30 | Seconds per video chunk |
| `ocrEngine` | enum | "tesseract" | OCR engine to use |
| `analysisModel` | enum | "gemini" | AI model for analysis |
| `confidenceThreshold` | number | 0.7 | Min OCR confidence |
| `maxTokensPerChunk` | number | 8000 | Max tokens for AI analysis |
| `outputFormat` | enum | "json" | Output format |
| `saveFrames` | boolean | false | Save extracted frames |
| `frameInterval` | number | 5 | Seconds between frames |

## Output Examples

### JSON Output
```json
{
  "chunkId": "chunk_0_1719344533286",
  "summary": "User editing Python code in VS Code, implementing OCR functionality",
  "keyActivities": ["coding", "debugging", "file_editing"],
  "detectedApplications": ["VS Code", "Terminal", "Browser"],
  "codeChanges": [
    {
      "file": "ocr_engine.py",
      "changeType": "modified",
      "language": "python",
      "linesChanged": 15,
      "description": "Added Tesseract OCR integration"
    }
  ],
  "categories": ["coding", "development"],
  "confidence": 0.89
}
```

### Markdown Output
```markdown
# OCR Video Analysis Results

## Chunk 1: chunk_0_1719344533286

**Summary:** User editing Python code in VS Code, implementing OCR functionality

**Categories:** coding, development

**Confidence:** 0.89

**Key Activities:**
- coding
- debugging  
- file_editing

**Code Changes:**
- ocr_engine.py (modified): Added Tesseract OCR integration
```

## Testing with Agent-Mem Categories

Use this pipe to test your agent-mem paper categories:

```typescript
// Test category accuracy
const testResults = await pipe.processScreenpipeData(timeRange);
const categoryAccuracy = evaluateCategoryAccuracy(testResults, groundTruth);

// Test connection speed (local advantage)
const startTime = Date.now();
const connections = await findConnections(testResults);
const connectionSpeed = Date.now() - startTime;

console.log(`Category accuracy: ${categoryAccuracy}%`);
console.log(`Connection analysis: ${connectionSpeed}ms for ${connections.length} connections`);
```

## Troubleshooting

### OCR Issues
- Ensure Tesseract is properly installed and in PATH
- Check video quality and resolution
- Adjust `confidenceThreshold` if getting too many/few results

### Analysis Issues  
- Verify API keys are set correctly
- Check token limits for your chosen model
- Monitor rate limits for API calls

### Performance Issues
- Reduce `frameInterval` for faster processing
- Increase `videoChunkDuration` for fewer chunks
- Use local models when possible

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Submit a pull request

## License

MIT License - see LICENSE file for details.
