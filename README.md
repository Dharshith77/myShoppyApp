# myShoppy

A mobile e-commerce application built with **React Native, Expo, and TypeScript**. It demonstrates product discovery, REST API integration, shared cart state, and a complete shopping flow.

## Features

- Browse products and featured categories
- Search products and filter by category
- View product details
- Add products to the cart
- Update quantities and remove cart items
- View cart totals and proceed through checkout
- Validate checkout form fields
- Display an order confirmation screen
- Handle loading, empty, and responsive UI states

## Tech Stack

| Technology | Purpose |
|---|---|
| React Native + Expo | Cross-platform mobile application |
| TypeScript | Typed application code |
| React Navigation | Screen navigation |
| Context API | Shared shopping-cart state |
| Axios | HTTP requests |
| DummyJSON | Product and category data |

## Architecture

The application separates screens, reusable UI, navigation, API services, shared state, types, and utility code.

```text
src/
├── components/   # Reusable UI components
├── context/      # Shared application state
├── data/         # Static or supporting data
├── navigation/   # Navigation configuration
├── screens/      # Application screens
├── services/     # API integration
├── styles/       # Shared styles
├── types/        # TypeScript types
└── utils/        # Helper functions
```

## Getting Started

### Prerequisites

- Node.js and npm
- Expo Go for device testing, or an Android development environment for a native build

### Install and run

```bash
git clone https://github.com/Dharshith77/myShoppyApp.git
cd myShoppyApp
npm install
npx expo start
```

Follow the Expo CLI instructions to open the app on a device or emulator.

## API

Product data is retrieved from the [DummyJSON API](https://dummyjson.com/). The app uses product, category, and search endpoints to populate the shopping experience.

## Application Flow

```text
Home → Browse / Search → Product Details
     → Add to Cart → Cart → Checkout → Order Success
```

## What This Project Demonstrates

- Integrating REST APIs into a React Native application
- Managing shared state with React Context
- Passing typed data between screens
- Building reusable components and organizing a modular codebase
- Implementing a multi-screen shopping flow

## Author

**Dharshith Erra**

[GitHub](https://github.com/Dharshith77) · [LinkedIn](https://www.linkedin.com/in/dharshith-erra/) · [Portfolio](https://dharshith--portfolio.vercel.app)
