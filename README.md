# 🌍 Travel Journal — React Project

A simple Travel Journal built using **React** that dynamically renders travel destinations using **reusable components**, **props**, and **map()**.

This project demonstrates **component-based architecture** and **data-driven UI rendering** in React.

---

## ✨ Features

* 🧩 Reusable React components
* 📦 Data stored in a separate file (`data.js`)
* 🔁 Dynamic rendering using `map()`
* 🎯 Props-based data passing
* 🖼️ Image + text travel cards
* 🔗 Google Maps location links
* 🎨 Clean UI layout

---

## 🧠 What I Learned

* How React components work
* Passing data using **props**
* Rendering lists using **map()**
* Separating **data** from **UI**
* Creating reusable UI components
* Structuring a React project

---

## 🏗️ Project Structure

```
travel-journal/
│
├── components/
│   ├── Header.jsx
│   └── Entry.jsx
│
├── data.js
├── App.jsx
├── index.jsx
├── index.css
└── images/
```

---

## ⚙️ How It Works

1. Travel data is stored in **data.js**
2. `App.jsx` imports the data
3. `map()` loops through each entry
4. Data is passed as **props** to `Entry.jsx`
5. Entry component renders each travel card

Flow:

```
data.js → App.jsx → Entry.jsx → UI
```

---

## 🖼️ UI Preview

Each entry displays:

* Travel Image
* Country Name
* Google Maps Link
* Location Title
* Travel Dates
* Description

---

## 🚀 Technologies Used

* React
* JavaScript (ES6)
* JSX
* CSS
* Vite / Scrimba environment

---

## 📚 Concepts Used

* Functional Components
* Props
* map()
* Dynamic Rendering
* Component Reusability

---

## 💡 Future Improvements

* Add dark mode 🌙
* Add animations ✨
* Add more destinations 🌍
* Responsive mobile layout 📱
* Add search/filter 🔍

---

## 👨‍💻 Author

Made with ❤️ using React

---

## ⭐ If you like this project

Give it a **star** on GitHub!
