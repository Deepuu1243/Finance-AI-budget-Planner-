# 💰 Inobites Finance - AI-Powered Personal Finance Manager

A modern, Neo-Brutalism styled web application for managing personal finances with AI-powered insights, built with React, Firebase, and Gemini AI.

![Neo-Brutalism Design](https://img.shields.io/badge/Design-Neo--Brutalism-FF006E?style=for-the-badge)
![React](https://img.shields.io/badge/React-18.3-0066FF?style=for-the-badge&logo=react)
![Firebase](https://img.shields.io/badge/Firebase-10.8-FFD600?style=for-the-badge&logo=firebase)
![Gemini AI](https://img.shields.io/badge/Gemini-AI-00FF88?style=for-the-badge)

## ✨ Features

### 🔐 Authentication
- Email/Password registration and login
- Google Sign-In integration
- Secure user data storage in Firebase Firestore

### 💳 Transaction Management
- Add, edit, and delete income/expense transactions
- Categorize transactions with vibrant color-coded badges
- Filter by type, category, and search
- Real-time transaction updates

### 💰 Smart Budgeting
- Set monthly budgets for expense categories
- Visual progress bars with status indicators
- Budget alerts (Good/Warning/Exceeded)
- Track spending vs budget in real-time

### 📊 Financial Reports
- Interactive Chart.js visualizations
- Monthly/Yearly/All-time period filtering
- Category-wise spending breakdown
- Income vs Expense analysis
- AI-powered financial insights using Gemini

### 🎯 Financial Goals
- Create and track savings goals
- Progress visualization with completion celebrations
- Add contributions to goals
- Target date tracking

### 🤖 AI Chatbot
- Floating chatbot powered by Gemini AI
- Get personalized financial advice
- Context-aware responses
- Financial tips and recommendations

### 🎨 Neo-Brutalism Design
- Bold 4-6px borders
- Vibrant color palette (Electric Blue, Hot Pink, Lime Green, Sunshine Yellow)
- Strong offset shadows (8px 8px 0px black)
- Light theme with high contrast
- Smooth animations and micro-interactions

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Firebase account
- Google Gemini API key

### Installation

1. **Clone the repository**
```bash
cd Inobites_Project
```

2. **Install dependencies**
```bash
npm install
```

3. **Firebase Configuration**
The Firebase configuration is already set up in `src/config/firebase.js` with the provided credentials:
- Project ID: `inobite`
- Auth Domain: `inobite.firebaseapp.com`

4. **Gemini AI Configuration**
The Gemini API key is already configured in `src/config/gemini.js`

5. **Start the development server**
```bash
npm run dev
```

The application will open at `http://localhost:5173`

## 📁 Project Structure

```
Inobites_Project/
├── src/
│   ├── components/          # Reusable components
│   │   ├── Card.jsx
│   │   ├── ChatBot.jsx
│   │   ├── Modal.jsx
│   │   ├── Navbar.jsx
│   │   └── Notification.jsx
│   ├── config/             # Configuration files
│   │   ├── firebase.js
│   │   └── gemini.js
│   ├── contexts/           # React contexts
│   │   ├── AuthContext.jsx
│   │   └── NotificationContext.jsx
│   ├── pages/              # Page components
│   │   ├── LandingPage.jsx
│   │   ├── AuthPage.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Transactions.jsx
│   │   ├── Budget.jsx
│   │   ├── Reports.jsx
│   │   └── Goals.jsx
│   ├── services/           # API services
│   │   ├── authService.js
│   │   ├── firestoreService.js
│   │   └── geminiService.js
│   ├── utils/              # Utility functions
│   │   ├── categories.js
│   │   ├── formatters.js
│   │   └── validators.js
│   ├── App.jsx             # Main app component
│   ├── main.jsx            # Entry point
│   └── index.css           # Global styles
├── index.html
├── package.json
└── vite.config.js
```

## 🎯 Usage Guide

### 1. **Sign Up / Login**
- Visit the landing page
- Click "Get Started" or "Login"
- Register with email/password or use Google Sign-In

### 2. **Add Transactions**
- Navigate to "Transactions" page
- Click "+ Add Transaction"
- Select type (Income/Expense)
- Enter amount, category, description, and date
- Submit to save

### 3. **Set Budgets**
- Go to "Budget" page
- Enter budget amount for each category
- Monitor spending with visual progress bars
- Get alerts when approaching or exceeding limits

### 4. **View Reports**
- Access "Reports" page
- Select period (Month/Year/All Time)
- View interactive charts
- Click "Get AI Insights" for personalized advice

### 5. **Create Goals**
- Navigate to "Goals" page
- Click "+ Create Goal"
- Set goal name, target amount, and deadline
- Add contributions as you save
- Celebrate when you achieve your goal! 🎉

### 6. **Chat with AI**
- Click the floating chatbot button (💬)
- Ask questions about budgeting, saving, or money management
- Get instant AI-powered financial advice

## 🛠️ Technologies Used

- **Frontend**: React 18, React Router
- **Styling**: Vanilla CSS with Neo-Brutalism design system
- **Backend**: Firebase (Authentication, Firestore)
- **AI**: Google Gemini AI (gemini-pro model)
- **Charts**: Chart.js, react-chartjs-2
- **Build Tool**: Vite
- **Date Handling**: date-fns

## 🎨 Design System

### Colors
- **Primary**: #0066FF (Electric Blue)
- **Secondary**: #FF006E (Hot Pink)
- **Success**: #00FF88 (Lime Green)
- **Warning**: #FFD600 (Sunshine Yellow)
- **Danger**: #FF3333 (Bright Red)
- **Purple**: #9D4EDD
- **Orange**: #FF6B35
- **Cyan**: #00D9FF

### Typography
- **Headings**: Space Grotesk (Bold, 700)
- **Monospace**: IBM Plex Mono
- **Body**: Space Grotesk

### Borders & Shadows
- **Border Width**: 4-6px solid black
- **Shadow**: 8px 8px 0px black (offset)

## 🔒 Security

- Firebase Authentication for secure user management
- Firestore security rules protect user data
- Environment variables for sensitive keys (in production)
- Client-side validation for all forms

## 📱 Responsive Design

The application is fully responsive and works seamlessly on:
- Desktop (1920px+)
- Tablet (768px - 1024px)
- Mobile (375px - 768px)

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

### Deploy to Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

## 📝 License

This project is built for educational purposes as part of the Inobites project.

## 🙏 Acknowledgments

- **Firebase** for authentication and database
- **Google Gemini AI** for intelligent financial insights
- **Chart.js** for beautiful data visualizations
- **Vite** for blazing-fast development experience

## 💡 Future Enhancements

- [ ] Receipt upload with OCR
- [ ] Recurring transactions automation
- [ ] Data export to CSV/PDF
- [ ] Multi-currency support
- [ ] Dark mode toggle
- [ ] Mobile app (React Native)
- [ ] Bank account integration

---

**Built with ❤️ using React, Firebase & Gemini AI**

🌟 **Star this repo if you find it helpful!**
