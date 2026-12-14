# 🍕 PizzaHub – Online Pizza Ordering Website

PizzaHub is a React-based online pizza ordering website designed to provide a simple, interactive, and user-friendly food ordering experience. Users can explore pizza varieties, view product details, manage their cart, place orders, and submit product reviews.

The application features a unified login system with role-based authentication, allowing both customers and administrators to access their respective interfaces through a single login page.

## 🚀 Features

### 🔐 Authentication Features

- Single login page for both customers and administrators.
- Role-based authentication.
- Automatic role identification based on login credentials.
- Role-based navigation after successful login.
- Invalid credentials validation.
- Separate access permissions for customers and administrators.
- Logout functionality.

### 👤 Customer Features

- Login using customer credentials.
- Browse available pizzas.
- Explore pizzas by categories.
- View pizza details, prices, and descriptions.
- Add products to the shopping cart.
- Manage wishlist items.
- Place and manage orders.
- View order history and delivery status.
- Submit individual product reviews for delivered orders.
- Provide star ratings and written feedback.

### 👨‍💼 Admin Features

- Login through the common login page using admin credentials.
- Access the dedicated admin dashboard.
- Add new menu items.
- Edit existing product details.
- Manage product descriptions, names, and prices.
- Manage the available menu items.

## 🔄 Authentication Workflow

PizzaHub uses a unified login system that automatically identifies the account role based on the entered credentials.

1. The customer or administrator opens the common login page.
2. The user enters their email and password.
3. The application validates the entered credentials.
4. The application identifies the account role.
5. Customers are redirected to the shopping interface.
6. Administrators are redirected to the admin dashboard.
7. Invalid credentials result in an error message.

### Login Flow Diagram

```mermaid
flowchart TD
    A[Common Login Page] --> B[Enter Email and Password]
    B --> C{Validate Credentials}
    C -->|Valid| D{Identify Account Role}
    C -->|Invalid| E[Display Error Message]
    E --> A
    D -->|Customer| F[Customer Home Page]
    D -->|Admin| G[Admin Dashboard]
    F --> H[Browse Products and Place Orders]
    G --> I[Manage Menu and Products]
    H --> J[Logout]
    I --> J
    J --> A
```

## 🛒 Customer Ordering Workflow

```mermaid
flowchart TD
    A[Customer Login] --> B[Browse Pizza Menu]
    B --> C[Select Pizza]
    C --> D[Add to Cart]
    D --> E[Review Cart]
    E --> F[Place Order]
    F --> G[Track Order Status]
    G --> H[Order Delivered]
    H --> I[Submit Product Review]
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Building interactive user interfaces |
| JavaScript | Application logic and functionality |
| HTML5 | Website structure |
| CSS3 | Styling, animations, and responsive design |
| Vite | Development server and build tool |
| React Router DOM | Page navigation and routing |
| Axios | HTTP requests |

## 📁 Project Structure

```
PizzaHub/
│
├── public/
│   └── favicon.svg
│
├── src/
│   ├── assets/
│   │   ├── pizza-making.gif
│   │   └── pizza-ready.webp
│   │
│   ├── App.jsx
│   ├── data.js
│   ├── main.jsx
│   └── style.css
│
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run PizzaHub locally.

### Prerequisites

- Node.js
- npm
- Git
- Visual Studio Code or any preferred code editor

### 1. Clone the repository

```bash
git clone https://github.com/Sai-Tharun2004/PizzaHub.git
```

### 2. Navigate to the project folder

```bash
cd PizzaHub
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

### 5. Open in your browser

Visit the local URL displayed in your terminal, usually:

```
http://localhost:5173
```

## 🌐 Live Website

Experience PizzaHub through the live deployment:

🔗 [Visit PizzaHub](https://pizzahub-neon.vercel.app/)

## 💡 Key Highlights

- Unified customer and administrator login system.
- Automatic role-based navigation.
- Interactive and responsive user interface.
- Category-based pizza browsing.
- Shopping cart and wishlist management.
- Order placement and order status tracking.
- Product-specific customer reviews.
- Dedicated admin dashboard.
- Animated pizza-making visuals.
- React-based component architecture.

## 🎯 Project Objective

The objective of PizzaHub is to develop an interactive and responsive online food ordering interface while gaining practical experience with React components, state management, routing, conditional rendering, role-based authentication, and frontend development.

The project also demonstrates how a unified login system can provide different application interfaces based on account roles while maintaining a simple and user-friendly experience.

## 📚 Learning Outcomes

Through the development of PizzaHub, the following concepts were explored:

- React component-based architecture.
- React state management.
- React Router DOM and navigation.
- Role-based authentication and conditional rendering.
- Form handling and input validation.
- JavaScript array methods and event handling.
- Shopping cart and wishlist functionality.
- Order management and product reviews.
- Responsive web design using CSS.
- Version control using Git and GitHub.
- Website deployment using Vercel.

## 🔮 Future Enhancements

- Backend integration using REST APIs.
- Database integration for persistent data storage.
- Secure server-side authentication and authorization.
- Online payment gateway integration.
- Real-time order tracking.
- Email and SMS order notifications.
- Advanced admin analytics and reporting.
- Personalized pizza recommendations.

## 👨‍💻 Developer

**Sai Tharun Darisi**

- GitHub: [Sai-Tharun2004](https://github.com/Sai-Tharun2004)
- Project Repository: [PizzaHub](https://github.com/Sai-Tharun2004/PizzaHub)
- Live Website: [PizzaHub](https://pizzahub-neon.vercel.app/)

---

⭐ If you like this project, consider giving the repository a star!

**Made with React and a passion for pizza. 🍕**
