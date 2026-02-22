# 🏥 Patient Management System (Node.js Backend)

A simple backend application developed using **Node.js and Express** to manage:

- Patient Data Management
- Appointment Management
- Doctor Availability Checking
- Automatic Age Updates
- Appointment Cancellation

This project was developed as part of backend development validation using Postman.

---

## 🚀 Features

### 1️⃣ Patient Management
- Create new patient
- View all patients
- Automatic age calculation
- Yearly automatic age update (using cron job)
- Update patient address

### 2️⃣ Appointment Management
- Create appointment
- Check doctor availability
- Cancel appointment

---

## 🛠 Technologies Used

- Node.js
- Express.js
- UUID
- node-cron
- Body-parser
- Postman (for API testing)

---

## 📂 Project Structure
patient-management-system/
│
├── server.js
├── package.json
├── README.md
└── .gitignore


---

## ⚙️ Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/patient-management-system.git
cd patient-management-system

2️⃣ Install Dependencies
npm install
3️⃣ Run Server
node server.js

Server will start at:

http://localhost:3000
📡 API Endpoints
🧑 Patients
Method	Endpoint	Description
POST	/patients	Create patient
GET	/patients	Get all patients
PUT	/patients/:id/address	Update address
📅 Appointments
Method	Endpoint	Description
POST	/appointments	Create appointment
GET	/appointments/check	Check doctor availability
DELETE	/appointments/:id	Cancel appointment
🔍 Example Request
Create Patient

POST /patients

{
  "name": "John Silva",
  "nic": "200012345678",
  "dob": "2000-05-10",
  "address": "Colombo",
  "history": "Diabetes"
}
⏳ Automatic Age Update

A scheduled cron job runs daily at midnight and recalculates patient age automatically.

🧪 Testing

APIs were validated using Postman.
Screenshots of Postman outputs were submitted as required.

📌 Notes

This project uses an in-memory database (arrays).

Restarting the server will reset data.

For production use, MongoDB or SQL database is recommended.

👨‍💻 Author : Dilmith Ranasinghe

Developed for academic backend development assignment.