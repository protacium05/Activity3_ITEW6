# 🇵🇭 Philippines Gold Jewelry Calculator

A Vue.js web application for calculating gold jewelry prices in the Philippines, including making charges and 12% VAT tax.

## Features

- **User Authentication**: Registration and login system with localStorage persistence
- **Live Gold Rates**: Current Philippines gold rates for different karat purities (10K, 14K, 18K, 21K, 22K, 24K)
- **Price Calculation**: 
  - Gold value calculation based on purity and weight
  - Flexible making charge options (Fixed, Per Gram, or Percentage)
  - Automatic 12% VAT calculation
  - Detailed price breakdown
- **Green & Gold Theme**: Beautiful color scheme matching the gold theme
- **Responsive Design**: Works on desktop and mobile devices

## Current Gold Rates (PHP per gram)

- **24K Gold**: ₱9,349
- **22K Gold**: ₱8,570
- **21K Gold**: ₱8,180
- **18K Gold**: ₱7,012
- **14K Gold**: ₱5,469
- **10K Gold**: ₱3,898

## Tech Stack

- Vue 3 (Composition API)
- Vite
- JavaScript
- HTML/CSS

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd gold-calculator
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Build for production:
```bash
npm run build
```

## Usage

1. **Register**: Create a new account with your name, email, and password
2. **Login**: Log in with your registered credentials
3. **Calculate**: 
   - Select gold purity (karat)
   - Enter weight in grams
   - Choose making charge type and amount
   - Click "Calculate Final Price" to see the breakdown
4. **Logout**: Click the logout button to return to the login screen

## Project Structure

```
gold-calculator/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── GoldCalculator.vue
│   │   ├── Login.vue
│   │   └── Registration.vue
│   ├── App.vue
│   └── main.js
├── package.json
├── vite.config.js
└── README.md
```

## License

MIT
