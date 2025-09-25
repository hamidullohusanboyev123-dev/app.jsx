// app.jsx
import React from "react";
import Navbar from "./Navbar";

function App() {
  return (
    <div>
      <Navbar />
      <h1 className="p-4 text-2xl">Salom, React!</h1>
    </div>
  );
}

export default App;

// index.css
body {
  margin: 0;
  font-family: Arial, sans-serif;
}

nav {
  background-color: #2563eb; /* ko‘k rang */
  color: white;
  padding: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

nav ul {
  list-style: none;
  display: flex;
  gap: 20px;
  margin: 0;
  padding: 0;
}

nav a {
  color: white;
  text-decoration: none;
  font-weight: bold;
}

nav a:hover {
  text-decoration: underline;
}

// navbar jsx
import React from "react";

function Navbar() {
  return (
    <nav className="bg-blue-600 p-4 text-white flex justify-between items-center">
      <div className="text-xl font-bold">MyLogo</div>
      <ul className="flex space-x-6">
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Services</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  );
}



export default Navbar;
