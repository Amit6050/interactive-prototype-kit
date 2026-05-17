# Quick Start Guide

Get your interactive prototype running in 3 minutes!

## Prerequisites

- Node.js 16.0 or higher ([Download](https://nodejs.org/))
- npm or yarn package manager
- Git (for cloning the repository)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/interactive-prototype-kit.git
cd interactive-prototype-kit
```

Or [download as ZIP](https://github.com/yourusername/interactive-prototype-kit/archive/refs/heads/main.zip) and extract.

### 2. Install Dependencies

```bash
npm install
```

This installs all required packages (React, Framer Motion, Tailwind CSS, etc).

### 3. Start Development Server

```bash
npm run dev
```

Your prototype will automatically open at **http://localhost:5173**

That's it! 🎉

## What's Next?

### Explore Examples

1. Click on any prototype in the menu:
   - **Onboarding Flow** - User signup sequence
   - **Dashboard Flow** - Analytics dashboard
   - **Checkout Flow** - E-commerce checkout

2. Use the **Testing Panel** (bottom-right):
   - Submit feedback and bug reports
   - View analytics and interaction tracking
   - Export session data

### Create Your First Prototype

1. Open `src/pages/MyPrototype.jsx`
2. Copy this starter template:

```jsx
import React from 'react'
import { Prototype, Screen, Button, Card } from '../components'
import { usePrototype } from '../hooks/usePrototype'

export function MyPrototype() {
  const { currentScreen, goToScreen, trackInteraction } = usePrototype()

  return (
    <Prototype name="My App" version="1.0">
      {/* Screen 1 */}
      {!currentScreen && (
        <Screen id="home" title="Welcome">
          <div className="p-8 space-y-6">
            <h1 className="text-4xl font-bold">My Prototype</h1>
            <Button 
              onClick={() => {
                trackInteraction('button_clicked')
                goToScreen('screen2')
              }}
            >
              Go to Next Screen →
            </Button>
          </div>
        </Screen>
      )}

      {/* Screen 2 */}
      {currentScreen === 'screen2' && (
        <Screen id="screen2" title="Screen 2">
          <div className="p-8">
            <h2 className="text-3xl font-bold mb-4">This is Screen 2</h2>
            <Button onClick={() => goToScreen(null)}>
              ← Back Home
            </Button>
          </div>
        </Screen>
      )}
    </Prototype>
  )
}
```

3. Add to `src/App.jsx`:

```jsx
import MyPrototype from './pages/MyPrototype'

// In the prototypes array:
{
  id: 'my-prototype',
  name: 'My Prototype',
  description: 'My custom prototype',
  icon: '✨',
  component: MyPrototype
}
```

4. Refresh your browser - your prototype appears in the menu!

## Key Features to Use

### Animations

```jsx
import { motion } from 'framer-motion'
import { fadeIn, slideUp } from '../utils/animations'

<motion.div
  initial="hidden"
  animate="visible"
  variants={fadeIn}
>
  Animated content
</motion.div>
```

### Form Inputs

```jsx
import { Input, Button, Toggle } from '../components'

<Input 
  label="Your Name"
  placeholder="Enter name"
  value={value}
  onChange={(e) => setValue(e.target.value)}
/>
```

### Tracking Interactions

```jsx
import { usePrototype } from '../hooks/usePrototype'

const { trackInteraction } = usePrototype()

<Button onClick={() => {
  trackInteraction('signup_clicked', { email: 'user@example.com' })
}}>
  Sign Up
</Button>
```

### Collecting Feedback

```jsx
import { useFeedback } from '../hooks/useFeedback'

const { recordFeedback } = useFeedback()

recordFeedback({
  type: 'bug',
  message: 'Button not working',
  rating: 2,
  screen: 'checkout'
})
```

## Useful Commands

```bash
# Start development
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

## Customization

### Change Colors

Edit `tailwind.config.js`:

```js
theme: {
  colors: {
    primary: '#your-color',
    // ...
  }
}
```

### Add Custom Fonts

Edit `src/index.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=YourFont');

body {
  font-family: 'YourFont', sans-serif;
}
```

## Deployment

### Deploy to Vercel (Recommended)

```bash
npm install -g vercel
vercel
```

### Deploy to Netlify

1. Push code to GitHub
2. Connect repo to Netlify
3. Set build command: `npm run build`
4. Set publish directory: `dist`

### Deploy to GitHub Pages

```bash
npm run build
# Push dist/ to gh-pages branch
```

## Troubleshooting

### Port 5173 already in use?

```bash
npm run dev -- --port 3000
```

### Styles not loading?

```bash
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Build errors?

```bash
npm run build -- --force
```

## Project Structure

```
src/
├── App.jsx              # Main app
├── main.jsx             # Entry point
├── index.css            # Global styles
├── components/          # Reusable components
├── hooks/               # Custom React hooks
├── pages/               # Prototype pages
├── utils/               # Helper functions
└── assets/              # Images, fonts
```

## Learning Resources

- [Framer Motion](https://www.framer.com/motion/) - Animations
- [Tailwind CSS](https://tailwindcss.com/) - Styling
- [React Router](https://reactrouter.com/) - Navigation
- [React Hooks](https://react.dev/reference/react) - State management

## Need Help?

- Check [README.md](./README.md) for detailed documentation
- Review example prototypes in `src/pages/`
- Visit [GitHub Discussions](https://github.com/yourusername/interactive-prototype-kit/discussions)
- Submit issues on [GitHub Issues](https://github.com/yourusername/interactive-prototype-kit/issues)

## Next Steps

✅ Installation complete!

1. Explore the example prototypes
2. Create your first prototype
3. Use the testing panel to gather feedback
4. Export and analyze results
5. Iterate and improve

Happy prototyping! 🚀
