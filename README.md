🚀 Overview
SpendSmart is a modern, single-page application (SPA) built with AngularJS 1.8.2 featuring a stunning 
glassmorphism design with animated backgrounds, floating orbs, and smooth transitions. 
Track your income, expenses, and financial health with an intuitive interface that feels premium and professional.

✨ Features

  📊 Financial Dashboard - Real-time balance, income, expense tracking with spend ratio progress bars.    
  📈 Transaction History - Sortable, filterable, searchable transaction table.    
  ➕ Add Transactions - Quick income/expense logging with category presets and validation.    
  ⚙️ Settings - Data management with reset functionality.    
  🎨 Glassmorphism UI - Modern frosted glass panels with backdrop blur effects.    
  🌌 Animated Background - Dynamic gradient animations and floating ambient orbs.    
  📱 Responsive Design - Optimized for desktop viewing.    
  ⚡ Smooth Animations - Page transitions and hover effects with Angular Animate.    
  💾 Persistent State - In-memory data storage with mock transactions.    

🎨 Design Highlights    
    Dark Theme with animated gradient backgrounds    
    CSS Custom Properties for consistent theming    
    Glassmorphism Effects with backdrop-filter blur    
    Gradient Buttons and hover animations    
    Custom Progress Bars with glow effects    
    Floating Navigation sidebar with active states    
    Google Fonts (Outfit) and FontAwesome 6 icons    
    
🛠️ Tech Stack    
  AngularJS 1.8.2 - Core SPA framework    
  Angular Route 1.8.2 - Client-side routing    
  Angular Animate 1.8.2 - View transitions    
  HTML5/CSS3/JavaScript ES5 - Modern styling and logic    

🚀 Quick Start    
  Save the code as index.html    
  Open in any modern browser (Chrome, Firefox, Safari, Edge)    
  No setup required - All dependencies loaded via CDN    
  Start tracking immediately with pre-loaded sample data    
  
📱 Demo Routes    
/ - Dashboard - Financial overview & recent activity    
/transactions - History - Complete transaction management    
/add - Add Record - New income/expense entry    
/settings - Settings - Data management    
  
💾 Data Management    
In-memory storage using Angular factory service    
Mock data pre-loaded for immediate use    
CRUD operations fully implemented    
Auto-sorting by date (newest first)    
Persistent across page navigation    

🎯 Key Components      
Controllers:      
MainController - Navigation state    
DashboardCtrl - Summary calculations & recent transactions    
TransactionCtrl - Filtering, sorting, deletion    
AddTxnCtrl - Form validation & transaction creation    
SettingsCtrl - Data reset functionality    

Services:    
BudgetService - Centralized data management with CRUD operations    

📱 Responsive Features    
Fixed sidebar navigation (260px width)    
Flexible main content area    
Mobile-optimized form controls    
Scrollable tables for transaction history    

🔧 Development Notes    
Browser Support: Chrome 76+, Firefox 76+, Safari 13.1+, Edge 79+    
Performance: CDN-hosted dependencies, efficient Angular digest cycles    
Validation: HTML5 + Angular ng-* directives with real-time feedback    

🚀 Production Deployment    
Static Hosting - Netlify, Vercel, GitHub Pages    
No Build Step - Single HTML file deployment    
CDN Optimized - All external resources cached globally    

📈 Sample Data    
Income: $4,550.00 | Expenses: $1,633.49 | Balance: $2,916.51    
6 sample transactions pre-loaded for immediate use    

🤝 Contributing    
Fork the project    
Create feature branch (git checkout -b feature/AmazingFeature)    
Commit changes (git commit -m 'Add some AmazingFeature')      
Push & open Pull Request    
