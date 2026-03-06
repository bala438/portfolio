# Personal Portfolio Website

A modern, responsive portfolio website built with React functional components demonstrating core React concepts.

## Features Demonstrated

### React Concepts Used:
- **Functional Components** - All components are written as modern React functional components
- **useState Hook** - State management for forms, navigation, and dynamic content
- **useEffect Hook** - Side effects like timers and API simulations
- **Conditional Rendering** - Dynamic content based on user interactions
- **React Router** - Client-side routing for single-page application
- **Lists & Keys** - Rendering arrays of data with proper keys
- **Forms** - Controlled components with validation and error handling

### Website Sections:
1. **Home** - Hero section with real-time clock and visitor counter
2. **About** - Tabbed interface showing skills, experience, and education
3. **Projects** - Filterable project gallery with search functionality
4. **Contact** - Contact form with validation and submission handling

## How to Run

Since this project uses CDN links for React, no installation is required:

1. Simply open `index.html` in your web browser
2. The website will load and run immediately

## Project Structure

```
Portfolio/
├── index.html          # Main HTML file with React CDN setup
├── app.js             # All React components and logic
├── styles.css         # Complete styling and responsive design
└── README.md          # This file
```

## Key Components

### Navigation Component
- Mobile-responsive hamburger menu
- Active state management with useState
- Smooth scrolling between sections

### Home Component
- Real-time clock using useEffect and setInterval
- Simulated visitor counter with loading state
- Call-to-action buttons with routing

### About Component
- Conditional rendering for detailed information
- Tab-based content switching
- Skills, experience, and education sections

### Projects Component
- List rendering with unique keys
- Search and filter functionality
- Featured project highlighting
- Technology tags for each project

### Contact Component
- Form validation with error states
- Controlled input components
- Submission status feedback
- Navigation after successful submission

## Styling Features

- Modern gradient backgrounds
- Smooth animations and transitions
- Fully responsive design
- Mobile-first approach
- Professional color scheme
- Hover effects and micro-interactions

## Browser Compatibility

This website works on all modern browsers:
- Chrome/Chromium
- Firefox
- Safari
- Edge

## Technologies Used

- React 18 (via CDN)
- React Router DOM 6 (via CDN)
- Babel Standalone (for JSX transformation)
- Vanilla CSS3
- HTML5

## Customization

You can easily customize this portfolio by:

1. **Personal Information**: Update the content in each component
2. **Projects**: Modify the projects array in the Projects component
3. **Styling**: Adjust colors and layouts in styles.css
4. **Contact**: Update contact information and form handling

## Future Enhancements

- Add actual API integration
- Implement local storage for form data
- Add animation libraries
- Include a blog section
- Add dark mode toggle
