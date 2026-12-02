# 🍹 Mix-Master

Mix-Master is a cocktail discovery application built with **React** and modern frontend technologies. It allows users to explore a variety of cocktails, search for their favorite drinks, and view detailed information including ingredients, images, and preparation instructions.

The application integrates with an external API to fetch cocktail data and uses React Query to manage server state and asynchronous requests.

## ✨ Features

- 🔍 **Cocktail Search** – Search for cocktails by name.
- 🍸 **Cocktail Collection** – Browse a collection of available drinks.
- 📋 **Cocktail Details** – View detailed information about each cocktail, including ingredients and preparation instructions.
- 🌐 **External API Integration** – Fetch real cocktail data from an external API using Axios.
- ⚡ **Efficient Data Fetching** – Manage server state and API requests with TanStack React Query.
- 🧭 **Client-Side Routing** – Navigate between pages using React Router.
- 📱 **Responsive Design** – Enjoy a user-friendly interface across different screen sizes.
- ℹ️ **About Page** – Learn more about the application.
- 📩 **Newsletter Form** – Subscribe through the newsletter section.
- ⚠️ **Loading & Error Handling** – Handle loading states and errors during API requests.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React | UI Development |
| React Router DOM | Client-Side Routing |
| JavaScript | Application Logic |
| Axios | HTTP Requests |
| TanStack React Query | Server State Management |
| CSS | Styling |
| Vite | Development & Build Tool |

## 📂 Project Structure

```text
Mix-Master/
├── public/
├── src/
│   ├── components/
│   │   ├── About.jsx
│   │   ├── CocktailCard.jsx
│   │   ├── CocktailList.jsx
│   │   ├── ErrorElement.jsx
│   │   ├── Error.jsx
│   │   ├── Hero.jsx
│   │   ├── Landing.jsx
│   │   ├── Loading.jsx
│   │   ├── Navbar.jsx
│   │   ├── Newsletter.jsx
│   │   ├── SearchForm.jsx
│   │   └── index.js
│   ├── pages/
│   │   ├── About.jsx
│   │   ├── Cocktail.jsx
│   │   ├── Error.jsx
│   │   ├── Landing.jsx
│   │   └── Newsletter.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── vite.config.js
```

## ⚙️ Getting Started

Follow these steps to run Mix-Master locally.

**1. Clone the repository**

```bash
git clone https://github.com/ElyarDev/Mix-Master.git
```

**2. Navigate to the project directory**

```bash
cd Mix-Master
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## 📌 Application Pages

- **Landing Page:** Explore cocktails and search for drinks.
- **Cocktail Details:** Discover ingredients and preparation instructions.
- **About Page:** Learn about the application.
- **Newsletter Page:** Access the newsletter subscription form.
- **Error Pages:** Handle invalid routes and application errors.

## 👨‍💻 Author

**Elyar**

- GitHub: [@ElyarDev](https://github.com/ElyarDev)

---

⭐ If you find this project interesting, consider giving it a star!