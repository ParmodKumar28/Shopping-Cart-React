# Shopping Cart React

A simple shopping cart built with React and the Context API. Add or remove items and the total price and item count update straight away.

![Shopping cart home page](docs/screenshots/home.png)

## Features

- Add and remove items from the product cards
- Total price and item count always visible at the top
- Cart window showing each item, its quantity and its cost
- Clear the cart from the window, or use Reset on the main page
- Shared cart state with the Context API and a custom `useValue` hook

## Cart

![Cart window](docs/screenshots/cart.png)

## Tech Stack

| Part | Technology |
| --- | --- |
| UI | React 18 (Create React App) |
| State | Context API, `useState` |
| Styling | CSS Modules |

## Getting Started

You need [Node.js](https://nodejs.org) installed.

```bash
git clone https://github.com/ParmodKumar28/Shopping-Cart-React.git
cd Shopping-Cart-React
npm install
npm start
```

Open `http://localhost:3000` in your browser.

To change the products, edit `src/data/itemData.js`.

## Project Structure

```
src/
├── components/       # Navbar, Items, ItemCard, CartModal
├── data/itemData.js  # Sample products
├── styles/           # CSS Modules
├── itemContext.js    # Cart state and the useValue hook
└── App.js
```

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
