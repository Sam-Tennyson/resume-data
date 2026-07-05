# Portfolio Data

A JSON-based portfolio data structure containing personal information, skills, and project details for **Saurabh Shukla**, a Full-Stack Developer.

## Overview

This repository contains structured portfolio data in JSON format that can be consumed by various portfolio websites, mobile applications, or other presentation layers.

## Structure

The `portfolio.json` file contains the following main sections:

### 🏠 Home Section
- Personal greeting and introduction
- Name and professional description
- Profile image URL

### 👨‍💻 About Section
- Brief professional summary
- Core competencies overview

### 🛠 Skills Section
An array of technical skills including:
- **Frontend**: HTML, CSS, JavaScript, React, Next.js, TypeScript, Tailwind CSS
- **Backend**: Node.js
- **Database**: MongoDB
- **Mobile**: Expo, React Native
- **Frameworks**: Nuxt 3, Vue 3
- **Tools**: Git, GitHub

### 🚀 Projects Section
Featured projects showcase:

1. **Zapcash** - Digital personal loan platform
2. **EauctionDekho** - Online auction platform
3. **Easy Budget Tracker** - Budget management app with React/Node.js/MongoDB
4. **Snake Game** - Classic JavaScript game
5. **Shopping Website** - React eCommerce with Razorpay integration
6. **Gossip Chat** - Real-time chat platform with React and Firebase

## Usage

### Reading the Data
```javascript
// Node.js
const portfolio = require('./portfolio.json');
console.log(portfolio.home.name); // "Saurabh Shukla"

// ES6 Modules
import portfolio from './portfolio.json';
```

### Example Integration
```javascript
// Display skills
portfolio.skills.forEach(skill => {
  console.log(`${skill.name} - Icon: ${skill.icon}`);
});

// Display projects
portfolio.projects.forEach(project => {
  console.log(`${project.title}: ${project.description}`);
  console.log(`Live Demo: ${project.link}`);
});
```

## Data Schema

### Home Object
```typescript
{
  greeting: string;
  name: string;
  description: string;
  imageUrl: string;
}
```

### Skill Object
```typescript
{
  name: string;
  icon: string;
}
```

### Project Object
```typescript
{
  title: string;
  description: string;
  imageUrl: string;
  link: string;
}
```

## Technologies Represented

- **Frontend Frameworks**: React, Vue 3, Next.js, Nuxt 3
- **Mobile Development**: React Native, Expo
- **Backend**: Node.js
- **Database**: MongoDB, Firebase
- **Styling**: CSS, Tailwind CSS
- **Payment Integration**: Razorpay
- **Version Control**: Git, GitHub
- **Languages**: JavaScript, TypeScript, HTML

## Live Projects

All projects in the portfolio are live and accessible:
- 🔗 [Zapcash](https://zapcash.in/)
- 🔗 [EauctionDekho](https://www.eauctiondekho.com/)
- 🔗 [Easy Budget Tracker](https://easy-budget-tracker.netlify.app/landing-page)
- 🔗 [Snake Game](https://snake-game-self.vercel.app/)
- 🔗 [Shopping Website](https://best-shopping-website.netlify.app/)
- 🔗 [Gossip Chat](https://gossip-chats.netlify.app/login)

## File Structure

```
resume-data/
├── portfolio.json          # Main portfolio data file
└── README.md              # This documentation file
```

## Contributing

To update portfolio information:

1. Edit the `portfolio.json` file
2. Ensure JSON structure remains valid
3. Update image URLs if adding new project images
4. Test links to ensure they remain active

## Contact

**Saurabh Shukla**  
Full-Stack Developer  
Specializing in React, React Native, Next.js, Vue 3, and Expo

---

*This portfolio data is designed to be flexible and can be integrated into various presentation formats including web portfolios, mobile apps, and resume generators.*