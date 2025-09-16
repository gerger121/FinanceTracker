# Personal Finance Tracker 💰

A modern, responsive Personal Finance Tracker built with React, JavaScript, and Tailwind CSS. This application helps users track their income and expenses with a clean, intuitive interface and persistent data storage.

![Personal Finance Tracker](https://img.shields.io/badge/React-18+-blue.svg)
![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.0+-green.svg)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow.svg)
![License](https://img.shields.io/badge/License-MIT-red.svg)

## 🚀 Live Demo

[View Live Demo](https://your-netlify-url.netlify.app) *(Deploy to see your live version)*

## ✨ Features

### Core Functionality
- **💸 Transaction Management**: Add income and expense transactions with descriptions, amounts, and categories
- **📊 Real-time Balance**: Automatic calculation and display of current balance, total income, and total expenses
- **🗂️ Categorization**: Predefined categories for both income and expenses with easy selection
- **📅 Transaction History**: Chronological list of all transactions with date stamps
- **🗑️ Delete Transactions**: Remove unwanted transactions with a single click
- **💾 Data Persistence**: All data automatically saved to browser's localStorage

### User Experience
- **📱 Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **🎨 Modern UI**: Clean, professional interface with gradient backgrounds and smooth animations
- **⚡ Real-time Updates**: Instant balance calculations and UI updates
- **🔍 Input Validation**: Comprehensive form validation with helpful error messages
- **🎯 Intuitive Navigation**: Easy-to-use toggle between income and expense modes

### Technical Features
- **⚛️ React Components**: Modular, reusable component architecture
- **🎨 Tailwind CSS**: Utility-first CSS framework for rapid styling
- **💾 localStorage**: Client-side data persistence across browser sessions
- **📱 Mobile-First**: Responsive design principles with mobile optimization
- **🔧 Error Handling**: Robust error handling for edge cases and invalid inputs

## 🛠️ Technologies Used

- **Frontend Framework**: React 18+ (via CDN)
- **Styling**: Tailwind CSS 3.0+
- **JavaScript**: ES6+ with modern features
- **Icons**: Font Awesome 6.4+
- **Build Tool**: Babel (for JSX transpilation)
- **Data Storage**: Browser localStorage API

## 📦 Installation & Setup

### Option 1: Direct Usage (Recommended)
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/personal-finance-tracker.git
   cd personal-finance-tracker
   ```

2. Open `index.html` in your browser or serve it using a local server:
   ```bash
   # Using Python
   python -m http.server 3000
   
   # Using Node.js (if you have http-server installed)
   npx http-server . -p 3000 -o
   
   # Using Live Server extension in VS Code
   Right-click index.html → "Open with Live Server"
   ```

3. Navigate to `http://localhost:3000` in your browser

### Option 2: Development Setup
1. Install dependencies (optional, for development tools):
   ```bash
   npm install
   ```

2. Start development server:
   ```bash
   npm start
   ```

## 🎯 Usage Guide

### Adding Transactions
1. **Select Transaction Type**: Choose between "Income" or "Expense" using the toggle buttons
2. **Enter Description**: Provide a clear description of the transaction
3. **Set Amount**: Enter the transaction amount (must be greater than 0)
4. **Choose Category**: Select from predefined categories or use "Other"
5. **Submit**: Click the "Add Income/Expense" button to save the transaction

### Managing Transactions
- **View Balance**: Your current balance, total income, and expenses are displayed at the top
- **Transaction History**: All transactions are listed chronologically (newest first)
- **Delete Transactions**: Click the trash icon next to any transaction to remove it
- **Persistent Data**: All data is automatically saved and will persist between browser sessions

### Categories Available

**Income Categories:**
- Income (General)
- Salary
- Freelance
- Investment
- Gift
- Other Income

**Expense Categories:**
- Food
- Bills
- Transportation
- Entertainment
- Healthcare
- Shopping
- Other Expense

## 🏗️ Project Structure

```
personal-finance-tracker/
├── index.html              # Main application file with React components
├── package.json            # Project configuration and scripts
├── README.md              # Project documentation
└── .gitignore             # Git ignore rules (if using Git)
```

## 🧩 Component Architecture

### Main Components
- **`App`**: Root component managing global state and localStorage integration
- **`BalanceDisplay`**: Shows financial overview with balance, income, and expenses
- **`TransactionForm`**: Form for adding new transactions with validation
- **`TransactionList`**: Displays transaction history with delete functionality

### Key Features Implementation
- **State Management**: React hooks (`useState`, `useEffect`) for component state
- **Data Persistence**: localStorage integration with error handling
- **Form Validation**: Client-side validation with user-friendly error messages
- **Responsive Design**: Tailwind CSS utilities for mobile-first design

## 🎨 Design Philosophy

This application follows modern web design principles:
- **Mobile-First**: Responsive design that works on all screen sizes
- **Clean UI**: Minimalist interface with clear visual hierarchy
- **Accessibility**: Proper color contrast and semantic HTML structure
- **User Experience**: Intuitive interactions with immediate feedback
- **Performance**: Lightweight implementation with CDN-based dependencies

## 🚀 Deployment

### Deploy to Netlify
1. Connect your GitHub repository to Netlify
2. Set build settings:
   - Build command: `echo "Static site - no build needed"`
   - Publish directory: `.` (root directory)
3. Deploy automatically on every push to main branch

### Deploy to Vercel
1. Import your GitHub repository to Vercel
2. No build configuration needed (static site)
3. Deploy with zero configuration

### Deploy to GitHub Pages
1. Enable GitHub Pages in repository settings
2. Select source branch (usually `main`)
3. Your app will be available at `https://yourusername.github.io/personal-finance-tracker`

## 🔧 Customization

### Adding New Categories
Edit the `categories` object in the `TransactionForm` component:
```javascript
const categories = {
    income: ['Income', 'Salary', 'Your New Category'],
    expense: ['Food', 'Bills', 'Your New Category']
};
```

### Styling Modifications
- Modify Tailwind classes in component JSX
- Update the Tailwind config in the `<script>` tag for custom colors
- Add custom CSS in a `<style>` tag if needed

### Currency Customization
Update the `formatCurrency` function to change currency format:
```javascript
const formatCurrency = (amount) => {
    return new Intl.NumberFormat('en-GB', {
        style: 'currency',
        currency: 'GBP'  // Change to your preferred currency
    }).format(amount);
};
```

## 📊 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit your changes: `git commit -am 'Add new feature'`
4. Push to the branch: `git push origin feature/new-feature`
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎯 Portfolio Highlights

This project demonstrates:
- **Modern React Development**: Functional components with hooks
- **Responsive Web Design**: Mobile-first approach with Tailwind CSS
- **State Management**: Effective use of React state and effects
- **Data Persistence**: localStorage integration with error handling
- **User Experience**: Form validation, loading states, and intuitive UI
- **Code Quality**: Clean, commented, and maintainable code structure
- **Professional UI**: Portfolio-ready design with modern aesthetics

## 📞 Contact

**Your Name**  
📧 Email: your.email@example.com  
🔗 LinkedIn: [Your LinkedIn Profile](https://linkedin.com/in/yourprofile)  
🐙 GitHub: [Your GitHub Profile](https://github.com/yourusername)  

---

⭐ **Star this repository if you found it helpful!**

*Built with ❤️ for learning and portfolio demonstration*
