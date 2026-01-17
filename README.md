# 🏨 Hotel Management System

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-blue)

> A luxurious and responsive hotel booking platform that simplifies room reservation and management. Designed in Figma and engineered with React, Redux, and Firebase.

## 📖 About The Project

This project is a fully functional **Hotel Management System** designed to provide a seamless booking experience for users. It allows guests to browse rooms, filter by specific criteria, and manage their bookings securely.

I personally **designed the entire UI/UX in Figma**, focusing on a clean, modern aesthetic before implementing it with code. This application demonstrates advanced state management using **Redux** and real-time data handling with **Firebase**, moving beyond static mock data to a dynamic, serverless architecture.

### 🌟 Key Features

* **Clean & Responsive Design:** A pixel-perfect, mobile-first interface designed in Figma.
* **Room Exploration:** Detailed room lists with "Featured Rooms" highlighting top options.
* **Advanced Filtration:** Filter rooms by price, size, capacity, and amenities.
* **Authentication:** Secure login/signup via **Firebase Authentication**.
* **Private Routes:** Protected booking routes ensuring only authenticated users can reserve rooms.
* **Booking System:** Complete booking flow with a specific user account.
* **Booking Tracking:** A dedicated dashboard for users to track their booking history and status.
* **Validation:** Robust form validation to prevent errors during the booking process.

---

## 🛠️ Technology Stack

**Frontend**
* ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
* ![Redux](https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white)
* ![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)

**Backend (Serverless)**
* ![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=Firebase&logoColor=white) (Realtime Database & Auth)

**Design & Tools**
* **Design:** Figma
* **Routing:** React Router
* **UI Library:** React-Bootstrap

---


## 🚀 Getting Started

Follow these steps to set up the project locally on your machine.

### Prerequisites

* Node.js (v14 or higher)
* npm or yarn

### Installation

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/rifatskr/Hotel-Management-System.git](https://github.com/rifatskr/Hotel-Management-System.git)
    cd Hotel-Management-System
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Firebase Configuration**
    * Create a project on [Firebase Console](https://console.firebase.google.com/).
    * Create a `.env` file in the root directory.
    * Add your Firebase config keys:
        ```env
        REACT_APP_FIREBASE_API_KEY=your_api_key
        REACT_APP_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
        REACT_APP_FIREBASE_DATABASE_URL=your_database_url
        REACT_APP_FIREBASE_PROJECT_ID=your_project_id
        ```

4.  **Start the Application**
    ```bash
    npm start
    ```

5.  **View the project**
    Open your browser and navigate to `http://localhost:3000`.

---

## 🧠 Lessons Learned

Building this project was a deep dive into full-stack concepts using serverless technologies:
* **State Management:** utilizing **Redux** to manage complex global states like user sessions and room data.
* **Firebase Integration:** Understanding NoSQL data structures (Realtime Database) and implementing secure Authentication.
* **Figma-to-React:** The process of translating a high-fidelity design into responsive React-Bootstrap components.
* **Protected Logic:** Implementing Private Routes to secure specific parts of the application.

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---

## 📬 Contact

**Md. Rifat Sarkar**
* GitHub: [@rifatskr](https://github.com/rifatskr)
* LinkedIn: [Md. Rifat Sarkar](https://linkedin.com/in/rifatskr)
* Email: mdrifatsarkar@gmail.com

Project Link: [https://github.com/rifatskr/Hotel-Management-System](https://github.com/rifatskr/Hotel-Management-System)

---

<p align="center">
  Built with ❤️ and React by Md. Rifat Sarkar
</p>
