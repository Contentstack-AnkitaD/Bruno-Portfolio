# Bruno Portfolio Project

A responsive portfolio website built with vanilla HTML, CSS, and Node.js. This project demonstrates modern web development practices with a custom server implementation.

## 📋 Project Overview

This is a static website project that showcases a portfolio layout with multiple sections including hero, gallery, content sections, and footer. The project uses a custom Node.js server for local development and serves static files with proper MIME type handling.

## 🚀 Quick Start

### Prerequisites
- Node.js (v12 or higher)
- npm (comes with Node.js)

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Bruno-Portfolio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   # or
   node server.js
   ```

4. **Open your browser**
   Navigate to `http://localhost:3018`

## 📁 Project Structure

```
Bruno-Portfolio/
├── index.html          # Main HTML document
├── styles.css          # CSS styles and responsive design
├── server.js           # Custom Node.js server
├── package.json        # Project configuration and scripts
├── .gitignore          # Git ignore rules
├── .git-info.md        # Comprehensive Git documentation
├── server.log          # Server runtime logs (ignored by git)
└── README.md           # Project documentation
```

## 🛠️ Technical Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js with built-in HTTP module
- **Styling**: Custom CSS with Flexbox and Grid
- **Icons**: Font Awesome 6.0.0
- **Fonts**: Google Fonts (Poppins)
- **Images**: Unsplash API for placeholder images

## 🔧 Server Configuration

The project includes a custom Node.js server (`server.js`) with the following features:

- **Port**: 3018 (configurable)
- **MIME Type Support**: Automatic content-type detection
- **Error Handling**: Custom 404 and 500 error pages
- **Static File Serving**: Serves HTML, CSS, JS, and image files
- **Logging**: Request logging with timestamps
- **Graceful Shutdown**: SIGINT handling

### Server Features
- Automatic MIME type detection for various file extensions
- Custom 404 error page with dog-themed styling
- Request logging with ISO timestamps
- Graceful server shutdown handling
- No-cache headers for development

## 📱 Responsive Design

The website is built with a mobile-first approach:

- **Breakpoints**: Responsive design for mobile, tablet, and desktop
- **Layout**: CSS Grid and Flexbox for modern layouts
- **Typography**: Scalable font sizes using rem units
- **Images**: Responsive images with proper aspect ratios

## 🎨 CSS Architecture

- **Methodology**: Component-based CSS organization
- **Naming**: BEM-inspired class naming convention
- **Variables**: CSS custom properties for consistent theming
- **Animations**: CSS transitions and keyframe animations
- **Layout**: Modern CSS Grid and Flexbox layouts

## 📦 Package Configuration

```json
{
  "name": "bruno-portfolio",
  "version": "1.0.0",
  "description": "Bruno the Golden Retriever's Portfolio Website",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node server.js"
  },
  "keywords": ["portfolio", "dog", "golden-retriever", "bruno"],
  "author": "Bruno's Family",
  "license": "MIT"
}
```

## 🔍 Development

### Available Scripts
- `npm start` - Start the production server
- `npm run dev` - Start the development server (same as start)

### File Organization
- **HTML**: Semantic markup with accessibility considerations
- **CSS**: Modular stylesheet with component-based organization
- **Server**: Single-file Node.js server with comprehensive error handling

## 📝 Git & Version Control

> **📚 For comprehensive Git documentation, see [.git-info.md](.git-info.md)**

### Initializing Git Repository

```bash
# Initialize a new Git repository
git init

# Add all files to staging
git add .

# Create initial commit
git commit -m "Initial commit: Bruno Portfolio project setup"

# Add remote repository (replace with your repository URL)
git remote add origin <your-repository-url>

# Push to remote repository
git push -u origin main
```

### Git Workflow

```bash
# Check repository status
git status

# Add specific files
git add index.html styles.css

# Commit changes
git commit -m "Update portfolio styling and layout"

# Push changes to remote
git push origin main

# Pull latest changes
git pull origin main
```

### Git Ignore Rules

The project includes a comprehensive `.gitignore` file that excludes:

- **Dependencies**: `node_modules/`, package manager logs
- **Logs**: `*.log`, `server.log`, runtime logs
- **Environment**: `.env*` files, local configuration
- **Build outputs**: `dist/`, `build/`, compiled files
- **IDE files**: `.vscode/`, `.idea/`, editor configurations
- **OS files**: `.DS_Store`, `Thumbs.db`, system files
- **Temporary files**: `tmp/`, `temp/`, backup files

### Branching Strategy

```bash
# Create and switch to feature branch
git checkout -b feature/new-section

# Make changes and commit
git add .
git commit -m "Add new portfolio section"

# Switch back to main
git checkout main

# Merge feature branch
git merge feature/new-section

# Delete feature branch
git branch -d feature/new-section
```

## 🌐 Deployment

This project can be deployed to any Node.js hosting platform:

- **Heroku**: Add a `Procfile` with `web: node server.js`
- **DigitalOcean**: Deploy as a Node.js app
- **AWS**: Use Elastic Beanstalk or EC2
- **Vercel**: Deploy as a serverless function
- **Netlify**: Use Netlify Functions

## 📊 Performance Features

- **Optimized Images**: Responsive image loading
- **Minimal Dependencies**: No heavy frameworks
- **Fast Loading**: Optimized CSS and minimal JavaScript
- **Caching**: Proper cache headers for static assets

## 🐛 Troubleshooting

### Common Issues

1. **Port already in use**
   ```bash
   # Kill process on port 3018
   lsof -ti:3018 | xargs kill -9
   ```

2. **Module not found errors**
   ```bash
   # Clear npm cache and reinstall
   npm cache clean --force
   npm install
   ```

3. **Server won't start**
   - Check Node.js version: `node --version`
   - Ensure port 3018 is available
   - Check server.log for error details

## 📄 License

This project is licensed under the MIT License - see the package.json file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For issues and questions:
- Check the server logs in `server.log`
- Review the console output for error messages
- Ensure all dependencies are installed correctly
