# 📊 Excel Analytics Platform

A powerful **Excel Analytics Platform** built with the **MERN Stack** (MongoDB, Express.js, React, Node.js) that allows users to upload, process, and analyze Excel files effortlessly.  
Developed as part of my internship at **Zidio Development**.

---

## 🚀 Features

- 📂 **Excel File Upload** – Upload `.xlsx` or `.csv` files with ease.
- 📊 **Data Visualization** – Interactive charts & graphs for better insights.
- 🧮 **Real-Time Analytics** – Automatic calculations & summary statistics.
- 🔍 **Search & Filter** – Find specific data points instantly.
- 💾 **Data Storage** – Save processed data in MongoDB for later use.
- 🌐 **Responsive UI** – Optimized for desktop and mobile.

---

## 🛠 Tech Stack

**Frontend:**  
- React.js (Vite)
- Tailwind CSS / CSS Modules
- Chart.js / Recharts (for data visualization)

**Backend:**  
- Node.js
- Express.js
- MongoDB (Mongoose ODM)

**Other Tools:**  
- Multer (for file uploads)
- XLSX (SheetJS) for Excel parsing
- dotenv for environment variables

---

## 📂 Folder Structure

EXCEL-ANALYTICS-PLATFORM/
│
├── .github/
├── node_modules/
├── public/
│
├── server/
│   ├── models/
│   ├── node_modules/
│   ├── routes/
│   ├── utils/
│   ├── .env
│   ├── index.js
│   ├── package-lock.json
│   ├── package.json
│   ├── test-keep-alive.js
│   └── test-payload.json
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── config/
│   ├── data/
│   ├── pages/
│   ├── styles/
│   ├── utils/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── .env.local
├── .gitignore
├── build.sh
├── eslint.config.js
├── index.html
├── netlify.toml
├── package-lock.json
├── package.json
├── pnpm-lock.yaml
├── README.md
├── render.yaml
└── vite.config.js


## ⚙️ Installation & Setup

1. **Clone the repository**
```bash
git clone https://github.com/your-username/excel-analytics-platform.git
cd excel-analytics-platform



Install backend dependencies
cd server
npm install



Install frontend dependencies
cd ..
npm install 

Configure environment variables
Create a .env file in the server folder:

PORT=5000
MONGO_URI=your_mongodb_connection_string

Configure environment variables client
Create a .env.local file in the root folder:

VITE_AUTH0_DOMAIN=your_auth0_domain_key
VITE_AUTH0_CLIENT_ID=your_auth0_client_idA
PORT=5173



Run the application
# Start backend
cd server
npm run dev

# Start frontend (in another terminal)
cd ..
npm run dev



📅 Project Timeline
Start Date: 1 July 2025

End Date: 11 August 2025

Developed during internship at Zidio Development



🙌 Author
Shivam
Intern @ Zidio Development
📧 Email: homishsingh19@gmail.com
🔗 GitHub: https://github.com/Prohomish123
🔗 Linkedin: https://www.linkedin.com/in/homish-singh-b22713275/
