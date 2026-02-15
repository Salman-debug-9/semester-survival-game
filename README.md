# 🎓 Semester Survival Game

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)](https://www.framer.com/motion/)

> **Survive 8 Semesters of Academic Warfare!**

Semester Survival is a premium, turn-based "battle" game where you take on the role of a student fighting through 8 challenging semesters. Battle against tough teachers, manage your stress, and keep your energy high to graduate with a stellar GPA.

---

## ✨ Key Features

-   **🎮 Turn-Based Combat**: Engaging gameplay mechanics inspired by classic RPGs, adapted for the classroom.
-   **👨‍🏫 Unique Teacher Personalities**: Face off against 8 different teachers, each with their own "Andar Ki Baat" (hidden traits) and difficulty levels.
-   **🎭 Academic Themes**: Fight back against "Pop Quizzes", "Midterm Exams", and "Group Projects" using "Smart Questions" and "Extra Credit".
-   **⚡ Resource Management**: Balances **Energy** and **Stress** levels to stay in the game.
-   **📈 Dynamic GPA System**: Your performance in each "battle" directly affects your semester and cumulative GPA.
-   **🎨 Retro-Modern Aesthetics**: 16-bit pixel art style blended with smooth modern animations (Framer Motion).
-   **🎶 Immersive Soundscape**: Unique sound effects for every action, from pencil tosses to grading pen strikes.
-   **🔐 Full Auth System**: Secure User Registration and Login with progress saving.
-   **🏆 Competitive Leaderboard**: See where you rank among other survivors.

---

## 🕹️ Gameplay Mechanics

### Student Actions
| Action | Type | Effect |
| :--- | :--- | :--- |
| **On Time** | Attack | Standard damage to Teacher's Patience. |
| **Smart Question** | Attack | High damage, consumes more energy. |
| **Extra Credit** | Attack | Critical damage to Teacher's Patience. |
| **Take Notes** | Defense | Reduces Stress levels. |
| **Power Nap** | Heal | Restores Energy. |

### Teacher Attacks
Teachers will challenge you with various academic hurdles:
-   **Assignment**: Low damage.
-   **Class Participation**: Moderate damage.
-   **Pop Quiz**: Sudden energy drain.
-   **Midterm Exam**: High damage/Stress.
-   **Group Project**: Heavy impact on multiple stats.

### Victory & GPA
-   **Patience (HP)**: Lower the teacher's patience to 0 to pass the semester.
-   **GPA Calculation**: Based on the number of actions taken. Fewer actions = Higher GPA (4.0 Max).
-   **Survival**: If your Energy hits 0% or Stress hits 100%, you are disqualified!

---

## 🛠️ Tech Stack

### Frontend
-   **Framework**: React 19 (Vite)
-   **State Management**: Redux Toolkit
-   **Animations**: Framer Motion
-   **Styling**: Bootstrap 5 & Custom CSS (Glassmorphism)
-   **Icons**: Lucide React

### Backend & Database
-   **Server**: Node.js & Express
-   **Database**: MongoDB (Mongoose ODM)
-   **Authentication**: JSON Web Tokens (JWT) & Bcryptjs
-   **API**: RESTful architecture

---

## 🚀 Getting Started

### Prerequisites
-   Node.js (v18+)
-   MongoDB Atlas account or local MongoDB instance

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/semester-survival-game.git
cd semester-survival-game
```

### 2. Backend Setup
```bash
cd server
npm install
```
Create a `.env` file in the `server` directory:
```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_key
```
Start the server:
```bash
npm run dev
```

### 3. Frontend Setup
```bash
cd ../client
npm install
```
Start the development server:
```bash
npm run dev
```

---

## 📂 Project Structure

```text
semester-survival-game/
├── client/              # React frontend (Vite)
│   ├── src/
│   │   ├── components/  # BattleArena, Dashboard, Auth...
│   │   ├── store/       # Redux slices
│   │   ├── sounds/      # Game audio assets
│   │   └── styles/      # Custom CSS
├── server/              # Node.js backend
│   ├── models/          # Mongoose schemas
│   ├── routes/          # Express API endpoints
│   └── middleware/      # Auth & logic
└── README.md
```

## 🤝 Contributing
Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
