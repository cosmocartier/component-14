# Phantom-Inspired Draggable Infinite Gallery

A sophisticated, interactive gallery built with Three.js and WebGL shaders that creates an infinite grid of project images with advanced visual effects. Inspired by the Phantom aesthetic, this gallery features smooth drag navigation, barrel distortion effects, and immersive hover interactions.

![Gallery Preview](https://via.placeholder.com/800x400/000000/FFFFFF?text=Phantom+Gallery+Preview)

## ✨ Features

### 🎨 Visual Effects
- **Barrel Distortion**: Creates a lens-like distortion effect for immersive viewing
- **Infinite Grid**: Seamless, endless navigation through project images
- **Vignette Overlay**: Adds depth and focus to the center of the viewport
- **Smooth Hover States**: Interactive highlighting of nearby cells
- **Dynamic Typography**: IBM Plex Mono font for consistent branding

### 🖱️ Interactions
- **Drag Navigation**: Smooth panning through the infinite gallery
- **Hover Effects**: Visual feedback when hovering over project cells
- **Click Navigation**: Navigate to individual project pages
- **Responsive Design**: Adapts to different screen sizes and orientations
- **Touch Support**: Full mobile and tablet compatibility

### 🛠️ Technical Features
- **WebGL Shaders**: Custom GLSL shaders for advanced visual effects
- **Texture Atlas**: Efficient texture management for images and text
- **Smooth Animations**: Lerp interpolation for fluid motion
- **Performance Optimized**: Efficient rendering with Three.js

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-14
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` (or the URL shown in your terminal)

## 📁 Project Structure

```
component-14/
├── index.html              # Main HTML entry point
├── package.json            # Dependencies and scripts
├── README.md              # This file
├── data.js                # Project data (titles, images, years)
├── script.js              # Main application logic
├── shaders.js             # WebGL vertex and fragment shaders
├── styles.css             # Global styles and typography
├── sample-project.html    # Example project page
└── public/                # Static assets
    ├── img1.jpeg         # Project images (25 total)
    ├── img2.jpeg
    └── ...               # img3.jpeg through img25.jpeg
```

## 🎯 Core Components

### Main Application (`script.js`)
- **Three.js Scene Setup**: WebGL renderer, camera, and scene configuration
- **Texture Management**: Dynamic atlas generation for images and text
- **Interaction Handling**: Mouse/touch events for navigation
- **Animation Loop**: Smooth interpolation and rendering

### Shaders (`shaders.js`)
- **Vertex Shader**: Basic position and UV coordinate handling
- **Fragment Shader**: Advanced visual effects including:
  - Barrel distortion
  - Grid rendering
  - Hover effects
  - Image and text compositing
  - Vignette overlay

### Data Management (`data.js`)
- **Project Array**: 25 projects with titles, years, and image paths
- **Structured Data**: Consistent format for easy content updates

## ⚙️ Configuration

The application uses a central configuration object in `script.js`:

```javascript
const config = {
  cellSize: 0.75,                    // Size of each grid cell
  zoomLevel: 1.25,                   // Initial zoom level
  lerpFactor: 0.075,                 // Animation smoothness
  borderColor: "rgba(255, 255, 255, 0.15)",  // Grid border color
  backgroundColor: "rgba(0, 0, 0, 1)",       // Background color
  textColor: "rgba(128, 128, 128, 1)",       // Text color
  hoverColor: "rgba(255, 255, 255, 0)",      // Hover effect color
};
```

## 🎨 Customization

### Adding New Projects
1. Add your project image to the `public/` directory
2. Update the `projects` array in `data.js`:
   ```javascript
   {
     title: "Your Project Title",
     image: "/your-image.jpg",
     year: 2024,
     href: "/your-project-page",
   }
   ```

### Modifying Visual Effects
- **Distortion**: Adjust the `0.08` value in the fragment shader
- **Grid Size**: Modify `cellSize` in the config object
- **Colors**: Update color values in the config object
- **Typography**: Change font settings in `createTextTexture()`

### Styling Changes
- **Global Styles**: Modify `styles.css` for layout and typography
- **Vignette Effect**: Adjust the radial gradient in `.vignette-overlay`
- **Cursor Styles**: Customize grab/grabbing cursors

## 🚀 Deployment

### Static Hosting (Recommended)

#### Netlify
1. **Connect your repository** to Netlify
2. **Build settings**:
   - Build command: `npm run build`
   - Publish directory: `dist`
3. **Deploy automatically** on git push

#### Vercel
1. **Import your repository** to Vercel
2. **Framework preset**: Vite
3. **Build settings** will be auto-detected
4. **Deploy** with automatic previews

#### GitHub Pages
1. **Build the project**:
   ```bash
   npm run build
   ```
2. **Deploy the `dist` folder** to GitHub Pages
3. **Configure base path** in `vite.config.js` if needed

### Traditional Web Server

1. **Build for production**:
   ```bash
   npm run build
   ```

2. **Upload contents** of the `dist` folder to your web server

3. **Configure server** to serve `index.html` for all routes (SPA routing)

### Docker Deployment

Create a `Dockerfile`:
```dockerfile
FROM node:18-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=0 /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Create `nginx.conf`:
```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

## 📦 Dependencies

### Production Dependencies
- **Three.js** (`^0.177.0`): 3D graphics library for WebGL rendering
- **GSAP** (`^3.13.0`): Animation library for smooth transitions
- **Vite** (`^6.3.5`): Build tool and development server

### Development Dependencies
- **Vite**: Development server, hot reload, and build optimization

## 🔧 Development

### Available Scripts
- `npm run dev`: Start development server with hot reload
- `npm run build`: Build for production
- `npm run preview`: Preview production build locally

### Development Tips
- **Hot Reload**: Changes to JS, CSS, and HTML files will reload automatically
- **Shader Development**: Modify shaders in `shaders.js` for visual effects
- **Performance**: Use browser dev tools to monitor FPS and memory usage
- **Mobile Testing**: Test touch interactions on mobile devices

## 🐛 Troubleshooting

### Common Issues

**Gallery not loading**
- Check browser console for errors
- Ensure all image files exist in `public/` directory
- Verify Three.js and WebGL support in browser

**Performance issues**
- Reduce image sizes in `public/` directory
- Lower `lerpFactor` for smoother animations
- Check for memory leaks in browser dev tools

**Touch not working on mobile**
- Ensure viewport meta tag is present
- Test with different mobile browsers
- Check touch event handling in `script.js`

### Browser Support
- **Modern browsers** with WebGL support
- **Chrome/Edge**: Full support
- **Firefox**: Full support
- **Safari**: Full support
- **Mobile browsers**: Full support with touch events

## 📄 License

This project is licensed under the ISC License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the troubleshooting section above
- Review the code comments for implementation details

---

**Built with ❤️ using Three.js, WebGL, and modern web technologies**
