# Interactive Prototype Kit 🚀

A production-ready, fully-featured interactive prototype toolkit for testing app designs. Build clickable, animated prototypes with user testing capabilities.

## ✨ Features

- **Interactive Prototypes** - Build clickable wireframes and full designs
- **Smooth Animations** - Built-in animations and transitions using Framer Motion
- **Navigation Flows** - Multi-screen navigation with routing
- **User Testing Panel** - Collect feedback and test interactions
- **Component Library** - Pre-built components for rapid prototyping
- **Gesture Support** - Touch gestures for mobile testing
- **Analytics Dashboard** - Track user interactions and feedback
- **Export Reports** - Generate testing reports in JSON/CSV

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ 
- npm or yarn

### Installation

```bash
git clone <your-repo-url>
cd interactive-prototype-kit
npm install
npm run dev
```

Open http://localhost:5173 in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

## 📁 Project Structure

```
interactive-prototype-kit/
├── src/
│   ├── App.jsx                 # Main app component
│   ├── main.jsx                # Entry point
│   ├── index.css               # Global styles
│   ├── pages/
│   │   ├── OnboardingFlow.jsx  # Example prototype
│   │   ├── DashboardFlow.jsx   # Dashboard prototype
│   │   └── CheckoutFlow.jsx    # E-commerce prototype
│   ├── components/
│   │   ├── Prototype.jsx       # Prototype wrapper
│   │   ├── Screen.jsx          # Individual screen
│   │   ├── Button.jsx          # Interactive button
│   │   ├── Card.jsx            # Card component
│   │   ├── Modal.jsx           # Modal dialog
│   │   ├── Navigation.jsx      # Navigation bar
│   │   └── TestingPanel.jsx    # User testing panel
│   ├── hooks/
│   │   ├── usePrototype.js     # Prototype state hook
│   │   ├── useAnalytics.js     # Analytics hook
│   │   └── useFeedback.js      # Feedback collection
│   ├── store/
│   │   ├── prototypeStore.js   # Zustand store
│   │   └── analyticsStore.js   # Analytics store
│   ├── utils/
│   │   ├── animations.js       # Animation utilities
│   │   ├── exportData.js       # Export functionality
│   │   └── helpers.js          # Helper functions
│   └── assets/
│       └── fonts/              # Custom fonts
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── index.html
└── README.md
```

## 🎨 Creating Your First Prototype

### 1. Create a New Prototype Page

**src/pages/MyPrototype.jsx**

```jsx
import React from 'react';
import { Prototype, Screen, Button, Card } from '../components';
import { usePrototype } from '../hooks/usePrototype';

export default function MyPrototype() {
  const { currentScreen, goToScreen, trackInteraction } = usePrototype();

  return (
    <Prototype name="My App" version="1.0">
      {/* Welcome Screen */}
      {currentScreen === 'welcome' && (
        <Screen title="Welcome" id="welcome">
          <div className="flex flex-col items-center justify-center h-full gap-8 p-8">
            <h1 className="text-4xl font-bold">Welcome</h1>
            <p className="text-gray-600 text-lg">Experience our new design</p>
            <Button 
              onClick={() => {
                trackInteraction('clicked_get_started');
                goToScreen('features');
              }}
            >
              Get Started →
            </Button>
          </div>
        </Screen>
      )}

      {/* Features Screen */}
      {currentScreen === 'features' && (
        <Screen title="Features" id="features">
          <div className="p-8 space-y-6">
            <Card>
              <h3 className="font-bold text-xl">Feature 1</h3>
              <p className="text-gray-600">Description here</p>
            </Card>
            <Button onClick={() => goToScreen('welcome')}>
              ← Back
            </Button>
          </div>
        </Screen>
      )}
    </Prototype>
  );
}
```

### 2. Add to App Router

**src/App.jsx**

```jsx
import MyPrototype from './pages/MyPrototype';

function App() {
  return (
    <div>
      <MyPrototype />
    </div>
  );
}
```

## 🎬 Using Animations

The kit comes with pre-built animations:

```jsx
import { motion } from 'framer-motion';
import { fadeIn, slideUp, scaleIn } from './utils/animations';

<motion.div
  initial="hidden"
  animate="visible"
  variants={fadeIn}
>
  Animated content
</motion.div>
```

### Available Animations
- `fadeIn` - Fade in effect
- `slideUp` - Slide up from bottom
- `slideDown` - Slide down from top
- `slideLeft` - Slide from left
- `slideRight` - Slide from right
- `scaleIn` - Scale up effect
- `bounce` - Bouncy entry
- `rotate` - Rotation effect
- `staggerContainer` - Stagger children

## 🧪 User Testing Features

### Enable Testing Panel

```jsx
<Prototype name="App" showTestingPanel={true}>
  {/* Your screens */}
</Prototype>
```

### Collect Feedback

```jsx
const { recordFeedback } = useFeedback();

recordFeedback({
  type: 'issue',
  message: 'Button is hard to find',
  screen: 'dashboard',
  timestamp: new Date()
});
```

### View Analytics

- Track clicks, taps, and interactions
- Monitor time spent on each screen
- Collect user feedback and pain points
- Generate test reports

## 📊 Export Results

```jsx
import { exportToJSON, exportToCSV } from './utils/exportData';

// Export all analytics
exportToJSON(analyticsData, 'test-results.json');
exportToCSV(feedbackData, 'user-feedback.csv');
```

## 🎯 Best Practices

### 1. **Organize Flows**
- Group related screens together
- Use clear naming conventions
- Document flow logic

### 2. **Performance**
- Use lazy loading for complex screens
- Optimize animations (use transforms, opacity)
- Minimize re-renders with proper state management

### 3. **Accessibility**
- Include ARIA labels
- Ensure keyboard navigation
- Maintain color contrast

### 4. **Testing**
- Test on multiple devices
- Collect diverse feedback
- Iterate based on insights
- Document changes

### 5. **Mobile Considerations**
- Test touch interactions
- Responsive layouts
- Gesture support
- Mobile-friendly animations

## 📱 Responsive Design

The kit uses Tailwind CSS for responsive design:

```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {/* Content adapts to screen size */}
</div>
```

## 🔧 Customization

### Colors & Theming

Edit `tailwind.config.js`:

```js
module.exports = {
  theme: {
    colors: {
      primary: '#3B82F6',
      secondary: '#10B981',
      // Your colors
    }
  }
}
```

### Fonts

Add custom fonts to `src/index.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=Your+Font');

body {
  font-family: 'Your Font', sans-serif;
}
```

## 🚀 Deployment

### Vercel
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm install -g netlify-cli
netlify deploy --prod --dir=dist
```

### GitHub Pages
```bash
npm run build
# Push dist/ to gh-pages branch
```

## 📚 Examples Included

1. **Onboarding Flow** - User signup and onboarding sequence
2. **Dashboard Flow** - Complex dashboard with multiple sections
3. **Checkout Flow** - E-commerce purchase flow

Check the `src/pages/` directory for examples.

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🆘 Troubleshooting

### Port 5173 already in use
```bash
npm run dev -- --port 3000
```

### Tailwind styles not loading
```bash
rm -rf node_modules
npm install
npm run dev
```

### Build errors
```bash
npm run build -- --force
```

## 💡 Tips for Great Prototypes

1. **Focus on flows** - Design complete user journeys
2. **Use real content** - Avoid lorem ipsum when possible
3. **Test early** - Get feedback as soon as possible
4. **Iterate quickly** - Make changes and retest
5. **Document decisions** - Note why design choices were made
6. **Gather metrics** - Use analytics to support decisions

## 📖 Resources

- [Framer Motion Docs](https://www.framer.com/motion/)
- [Tailwind CSS](https://tailwindcss.com/)
- [React Router](https://reactrouter.com/)
- [Zustand](https://github.com/pmndrs/zustand)

## 🎉 Next Steps

1. Install dependencies: `npm install`
2. Start dev server: `npm run dev`
3. Create your prototype in `src/pages/`
4. Test with users using the testing panel
5. Export results and iterate

Happy prototyping! 🎨
