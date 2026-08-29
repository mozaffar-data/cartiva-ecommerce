# ShopLuxe - Premium E-Commerce Application

ShopLuxe is a highly polished, visually striking front-end e-commerce application built with React and Vite. It emphasizes a premium user experience utilizing the **60-30-10 color rule**, sophisticated typography, and fluid **Framer Motion** animations.

## ✨ Features

- **Premium UI/UX:** Adheres to a "Liquid Glass" minimalist design pattern, utilizing generous whitespace and the 60-30-10 color harmony rule.
- **Fluid Animations:** Comprehensive scroll, layout, and interaction animations powered by `framer-motion`.
- **Dynamic Routing:** Seamless navigation using `react-router-dom`.
- **State Management:** Fast and lightweight global state handling (Cart, Preferences) utilizing `zustand`.
- **Theme Toggling:** Supports both Light and Dark mode for an accessible, premium experience across preferences.
- **API Integration:** Dynamically fetches product data using the FakeStoreAPI.

## 🛠️ Technology Stack

- **Framework:** React 18
- **Build Tool:** Vite
- **Routing:** React Router v6
- **State Management:** Zustand
- **Animations:** Framer Motion
- **Styling:** Vanilla CSS (CSS Modules)
- **Icons:** Lucide React

## 🚀 Getting Started

### Prerequisites


- Node.js (v16+ recommended)
- npm or yarn

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Sriram1576/Fullstack-project.git
   cd Fullstack-project
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Open in browser:**
   Navigate to `http://localhost:5173/` in your preferred web browser.

## 🎨 Design System

- **Typography:** *Bodoni Moda* (Headings) and *Jost* (Body).
- **Color Strategy (60-30-10):**
  - **60% Primary:** Pure White (Light Mode) / Slate 900 (Dark Mode)
  - **30% Secondary:** Slate 100 (Light Mode) / Slate 800 (Dark Mode)
  - **10% Highlight:** Indigo 600 (Interactive CTAs and Badges)

## 📁 Project Structure

```
├── src/
│   ├── assets/       # Static assets (images, logos)
│   ├── components/   # Reusable UI components (Navbar, ProductCard)
│   ├── context/      # React Context providers (ThemeContext)
│   ├── hooks/        # Custom React Hooks (useFetchProducts)
│   ├── pages/        # Application routes (Home, Cart, Checkout, ProductDetails)
│   ├── store/        # Zustand state stores (useCartStore)
│   ├── App.jsx       # Main App Component
│   ├── index.css     # Global CSS (Tokens, Design System)
│   └── main.jsx      # React Entry Point
```

---
*Developed with a focus on modern web aesthetics and performance.*
