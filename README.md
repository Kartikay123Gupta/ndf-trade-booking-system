# Finmate: A Non-Deliverable Forward (NDF) Trade Booking System

##  Project Overview
This project focuses on building a web-based platform to simulate Non-Deliverable Forward (NDF) contracts used in foreign exchange markets. The system allows users to create NDF contracts, track currency rate movements using historical data, calculate cash settlements, and analyze profit or loss without actual currency exchange. The platform aims to help users understand how NDFs work and how currency risk can be managed in restricted currency environments.

---

##  Objectives
- Simulate NDF trade booking and lifecycle.
- Allow users to create and manage NDF contracts.
- Use historical currency exchange rate data for tracking.
- Perform cash settlement calculations based on fixing rates.
- Generate profit/loss reports for analysis.

---

##  Key Features (Planned)
- User Login and Authentication
- NDF Trade Booking Module
- Historical Currency Rate Tracking
- Settlement Calculation Engine
- Profit/Loss (PnL) Calculation
- Dashboard for Trade Monitoring
- Reports and Trade History
- Audit Logs for user activity

---

##  Tech Stack
- **Core Logic:** Python  
- **Backend Framework:** Flask  
- **Database:** Firebase Firestore  
- **Hosting:** Firebase  
- **Frontend:** HTML, CSS, Bootstrap (Flask Templates)

---

##  How NDF Settlement Works
In NDF contracts, no actual currency exchange happens.  
Only the difference between the agreed forward rate and the market fixing rate is settled in cash.

### Settlement Formula:
Settlement Amount = (Fixing Rate - Forward Rate) × Notional Amount

---

##  Project Structure (Planned)
ndf-trade-booking-system/
│── app.py
│── trade_logic.py
│── firebase_config.py
│── requirements.txt
│── README.md
│── .gitignore
│
├── templates/
│ ├── login.html
│ ├── dashboard.html
│ ├── book_trade.html
│ └── view_trades.html
│
└── static/
├── style.css
└── scripts.js


---

## Future Implementation Plan
1. Setup Flask project structure
2. Integrate Firebase Firestore database
3. Implement user authentication
4. Create trade booking module
5. Add historical exchange rate dataset     integration
6. Implement settlement and PnL calculation
7. Build dashboard and reporting module
8. Add audit logs and final deployment

---

## Project Status
 Currently in planning and repository setup phase.  
Development and implementation will be updated soon.

---

##  Project Details

###  Project Title
Finmate

###  College / University
Bharati Vidyapeeth (Deemed to be University) College Of Engineering

###  Department
(IT)

###  Academic Year
2025-2026

###  Project Guide
(Prof. Srikala Deshmukh)

###  Team Members
- Sarthak Joshi
- Amritam Amogh
- Kartikay Gupta

---

## License
This project is for educational and academic purposes.

