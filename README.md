**Insight AI Stocks**

A full-stack stock and crypto analysis web app built with React, Node.js, and PostgreSQL. Users can create accounts, track watchlists, run paper trades, and simulate 12-month ROI projections across major equities and cryptocurrencies.

• Live App: https://insight-ai-stocks.vercel.app/

• Video Walkthrough: https://www.loom.com/share/2ab43121de1844aaa8f52b5d6c66e3d1

**Features:**

• AI Forecasting & ROI Simulation: Projects 12-month future value and estimated profit based on unit quantity, alongside technical metrics like RSI, support/resistance levels, and risk probability.

• Paper Trading & Portfolio Tracking: Lets users execute simulated buy orders across stocks (AAPL, NFLX, MSFT, META, etc.) and track live holdings, average cost, and P&L.

• Interactive Charting: Built with TradingView Lightweight Charts for responsive price history and forecast overlays.

• Market Feed & Community Insights: Aggregates market news with sentiment tags and allows authenticated users to post analysis comments.

• Authentication & UI: Encrypted user sign-up/login flow with persistent session storage and dark/light mode support.



**Tech Stack & Architecture Notes:**

• Frontend: React 18, TypeScript, Tailwind CSS, TradingView Lightweight Charts

• Backend: Node.js, Express, REST APIs

• Database: PostgreSQL (initially prototyped with MongoDB, then migrated to PostgreSQL to resolve deployment and relational data consistency issues on Vercel)

• Deployment: Vercel


**Local Setup:**

**Prerequisites**

• Node.js 18+
• PostgreSQL

**Installation:**

1. Clone the repository and install dependencies:
bash
git clone https://github.com/Muheshkanna/AI-Powered-Stock-Price-Predictor.git
cd AI-Powered-Stock-Price-Predictor
npm install
Use code with caution.
2. Create a .env file in the root directory:
env
DATABASE_URL=postgresql://user:password@localhost:5432/insight_stocks
JWT_SECRET=your_jwt_secret
Use code with caution.
3. Start the development server:
bash
npm run dev
Use code with caution.

Disclaimer

This project is a simulation built for educational and portfolio demonstration purposes. All forecasts and paper trades are for practice only and are not financial advice.
