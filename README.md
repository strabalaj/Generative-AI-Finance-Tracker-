# Generative AI Finance Tracker

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16.0-black?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?style=for-the-badge&logo=tailwind-css)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**A modern, professional expense tracking web application built with Next.js 14, TypeScript, and Tailwind CSS.**

[Features](#features) • [Demo](#demo) • [Installation](#installation) • [Usage](#usage) • [Documentation](#documentation)

</div>

---

## Overview

The **Generative AI Finance Tracker** is a powerful, production-ready web application designed to help you manage your personal finances with ease. Built with modern technologies and best practices, it provides an intuitive interface for tracking expenses, visualizing spending patterns, and gaining insights into your financial habits.

### Why Use This Tracker?

- **No Backend Required**: All data is stored locally in your browser
- **Privacy First**: Your financial data never leaves your device
- **Production Ready**: Built with TypeScript for type safety and reliability
- **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile devices
- **Real-time Analytics**: Instant insights into your spending habits
- **Easy to Customize**: Clean, modular code structure

---

## Features

### 💰 Core Functionality

| Feature | Description |
|---------|-------------|
| **Add Expenses** | Quick expense entry with date, amount, category, and description |
| **Edit Expenses** | Modify existing expenses through a clean modal interface |
| **Delete Expenses** | Remove expenses with confirmation dialogs |
| **Data Persistence** | Automatic localStorage saving - your data persists between sessions |
| **Form Validation** | Real-time validation with helpful error messages |

### 📊 Analytics & Insights

- **Dashboard Overview**: View key metrics at a glance
  - Total spending across all expenses
  - Current month's spending
  - Average expense amount
  - Top spending category

- **Category Breakdown**: Visual charts showing spending distribution
- **Real-time Updates**: All statistics update instantly when you add, edit, or delete expenses

### 🔍 Filtering & Search

- **Date Range Filter**: View expenses within specific time periods
- **Category Filter**: Focus on specific expense categories
- **Search Functionality**: Find expenses by description or category
- **Dynamic Results**: Real-time filtering with result counts
- **Clear Filters**: One-click reset to view all expenses

### 📂 Categories

The app comes with 6 pre-configured categories, each with its own icon and color:

- 🍔 **Food** - Groceries, dining out, coffee shops
- 🚗 **Transportation** - Gas, public transit, rideshares
- 🎬 **Entertainment** - Movies, concerts, subscriptions
- 🛍️ **Shopping** - Clothing, electronics, general purchases
- 📄 **Bills** - Utilities, rent, insurance
- 📌 **Other** - Everything else

### 📥 Data Export

- **CSV Export**: Download your expenses in CSV format
- **Filter-aware**: Export respects active filters
- **Excel Compatible**: Opens perfectly in Excel, Google Sheets, etc.

### 🎨 Design & UX

- Clean, modern interface with professional styling
- Fully responsive design (mobile, tablet, desktop)
- Smooth transitions and hover effects
- Loading states and visual feedback
- Accessible color scheme with high contrast
- Category-specific color coding

---

## Demo

### Dashboard View

The main dashboard displays your expenses, analytics, and filtering options in a clean, organized layout.

### Mobile Responsive

The application adapts perfectly to all screen sizes, ensuring a great experience on any device.

---

## Installation

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** 18.17 or later
- **npm**, **yarn**, **pnpm**, or **bun**

### Clone the Repository

```bash
git clone git@github.com:strabalaj/Generative-AI-Finance-Tracker-.git
cd Generative-AI-Finance-Tracker
```

### Install Dependencies

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

### Build for Production

```bash
npm run build
npm run start
```

---

## Usage

### Adding an Expense

1. **Fill out the form** on the left side of the dashboard:
   - Select the date (defaults to today)
   - Enter the amount in dollars
   - Choose a category from the dropdown
   - Add a description
2. **Click "Add Expense"**
3. Your expense will appear in the list and all analytics will update automatically

### Editing an Expense

1. Find the expense in the list
2. Click the **"Edit"** button
3. Modify the details in the modal that appears
4. Click **"Update Expense"** to save changes

### Deleting an Expense

1. Find the expense in the list
2. Click the **"Delete"** button
3. Confirm the deletion in the dialog

### Filtering Expenses

1. Use the **filters section** to narrow down your expenses:
   - Set a start date and/or end date
   - Select a specific category or choose "All"
   - Type in the search box to find specific expenses
2. Click **"Clear Filters"** to reset all filters

### Exporting Data

1. Apply any filters you want (or leave them clear for all expenses)
2. Click the green **"Export CSV"** button in the header
3. A CSV file will download with your filtered expenses

---

## Project Structure

```
Generative-AI-Finance-Tracker/
├── app/
│   ├── layout.tsx          # Root layout with metadata
│   ├── page.tsx            # Main application page
│   ├── globals.css         # Global styles
│   └── favicon.ico         # Favicon
│
├── components/
│   ├── ExpenseForm.tsx     # Form for adding/editing expenses
│   ├── ExpenseList.tsx     # List container for expenses
│   ├── ExpenseItem.tsx     # Individual expense display card
│   ├── ExpenseFilters.tsx  # Filter controls (date, category, search)
│   ├── SummaryCard.tsx     # Dashboard summary cards
│   ├── CategoryChart.tsx   # Category spending visualization
│   └── Modal.tsx           # Reusable modal component
│
├── lib/
│   ├── storage.ts          # localStorage utilities for data persistence
│   └── utils.ts            # Helper functions (formatting, calculations)
│
├── types/
│   └── expense.ts          # TypeScript type definitions
│
├── public/                 # Static assets
│
├── package.json            # Project dependencies
├── tsconfig.json           # TypeScript configuration
├── tailwind.config.ts      # Tailwind CSS configuration
└── next.config.ts          # Next.js configuration
```

---

## Technologies Used

### Frontend Framework
- **Next.js 14** with App Router
- **React 19** with Hooks (useState, useEffect)
- **TypeScript** for type safety

### Styling
- **Tailwind CSS** for utility-first styling
- Custom color schemes for categories
- Responsive design with mobile-first approach

### Data Management
- **localStorage** for client-side persistence
- Type-safe storage utilities
- Automatic data syncing

### Development Tools
- **ESLint** for code quality
- **PostCSS** for CSS processing
- **Turbopack** for fast builds

---

## Key Features Explained

### Data Persistence

All expense data is stored in your browser's localStorage, which provides:
- ✅ Data persists between sessions
- ✅ No backend or database required
- ✅ Data is private to your browser
- ✅ Works completely offline
- ✅ Fast and instant access

**Note**: Data is stored per browser. If you clear browser data or use a different browser, you'll need to re-enter your expenses.

### Responsive Design

The application is fully responsive with breakpoints for:
- **Mobile devices** (< 768px) - Single column layout
- **Tablets** (768px - 1024px) - Two column layout
- **Desktop** (> 1024px) - Full three column layout with sidebar

### Form Validation

Comprehensive validation ensures data integrity:
- ✅ Date is required
- ✅ Amount must be greater than 0
- ✅ Description is required (cannot be empty)
- ✅ Real-time error messages with visual feedback
- ✅ Submit button only works when all fields are valid

### Calculations & Analytics

The dashboard provides real-time calculations:
- **Total Spending**: Sum of all filtered expenses
- **Monthly Total**: Spending for the current calendar month
- **Average Expense**: Mean expense amount
- **Category Breakdown**: Spending per category with percentages
- **Top Category**: Category with the highest spending

---

## Browser Support

The application works in all modern browsers that support:
- ES6+ JavaScript features
- localStorage API
- CSS Grid and Flexbox

### Recommended Browsers
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)

### Minimum Requirements
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## Development

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

### Environment

No environment variables are required for this application as it uses client-side storage only.

### Code Quality

The project uses:
- **TypeScript** for type safety
- **ESLint** for code linting
- **Prettier** compatibility for code formatting
- Strict TypeScript configuration

---

## Deployment

### Deploy to Vercel

The easiest way to deploy is using [Vercel](https://vercel.com):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/strabalaj/Generative-AI-Finance-Tracker-)

### Deploy to Netlify

You can also deploy to [Netlify](https://www.netlify.com):

```bash
npm run build
# Deploy the .next folder
```

### Deploy to Any Static Host

Since this is a Next.js application, you can deploy to any platform that supports Next.js:
- AWS Amplify
- Cloudflare Pages
- GitHub Pages (with static export)
- Railway
- Render

---

## Future Enhancements

Potential features for future versions:

### Near-term
- [ ] Dark mode support
- [ ] Multiple currency support
- [ ] Recurring expenses
- [ ] Budget setting and tracking

### Medium-term
- [ ] Income tracking
- [ ] Advanced charts (line graphs, pie charts, trends)
- [ ] Import from CSV
- [ ] Receipt photo upload

### Long-term
- [ ] Cloud sync with authentication
- [ ] Multi-user support
- [ ] AI-powered expense categorization
- [ ] Predictive analytics
- [ ] Mobile app (React Native)
- [ ] Browser extension

---

## Contributing

Contributions are welcome! If you'd like to improve the Generative AI Finance Tracker:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Support

If you encounter any issues or have questions:

1. Check that you're using a modern browser
2. Clear your browser cache and localStorage
3. Ensure JavaScript is enabled
4. Try the application in incognito/private mode
5. Open an issue on GitHub with details about your problem

---

## Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)
- Icons and emojis for visual elements
- Inspired by modern finance tracking applications

---

## Contact

**Project Maintainer**: Jeffrey Strabala
**GitHub**: [@strabalaj](https://github.com/strabalaj)
**Repository**: [Generative-AI-Finance-Tracker](https://github.com/strabalaj/Generative-AI-Finance-Tracker-)

---

<div align="center">

**Built with ❤️ using Next.js 14, TypeScript, and Tailwind CSS**

⭐ Star this repo if you find it helpful!

</div>
