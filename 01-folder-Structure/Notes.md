# 📘 React Project Basics – Notes

Ye notes explain karte hain ki React project ka folder kaise banta hai, kaunse commands use hote hain, aur har file/folder ka kya use hota hai, beginner-friendly way me.

---

## 🚀 1. React Project Kaise Banate Hain?

React project banane ke liye command:

```bash
npx create-react-app my-react-app
```

Project ke andar jaane ke liye:
```bash
cd my-react-app
```

Development server start karne ke liye:
```bash
npm start
```

---

## 🗑️ 2. Konsi Files/Folder Delete Kar Sakte Hain? (Beginner Level)

React project create hote hi kuch files optional hoti hain:

### ✅ **Safe to Delete**
- `logo.svg`
- `App.test.js`
- `setupTests.js`
- `reportWebVitals.js`
- `README.md` (agar aap apna banate ho)
- `manifest.json` (agar PWA use nahi kar rahe)
- **App.css** (agar aap global styling ya Tailwind use kar rahe ho)
- **App.jsx/ App.js default extra code**  
  Yaani inside App.jsx:
  ```jsx
  function App() {
    return <h1>Hello React</h1>;
  }
  export default App;
  ```
  Ye minimal beginner code rakh sakte ho.

### ❗ **Beginner ke liye special: main.jsx me StrictMode delete kar do**

Default:
```jsx
ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

Beginner-friendly version:
```jsx
ReactDOM.createRoot(document.getElementById('root')).render(
  <App />
);
```

StrictMode delete karne se double rendering ka confusion khatam ho jata hai.

---

## ❌ Do NOT Delete
- `src/` folder  
- `public/index.html`  
- `package.json`  
- `node_modules` (direct delete mat karo)  

---

## 📁 3. React Project Folder Structure (Simple Explanation)

```
my-react-app/
│
├── node_modules/        → All installed dependencies
├── public/
│   ├── index.html       → Main HTML file (React yahi mount hota)
│
├── src/
│   ├── App.jsx          → Main component (customize kar sakte ho)
│   ├── index.js / main.jsx → ReactDOM render file
│   ├── App.css          → Optional (delete safe)
│   └── index.css        → Global CSS
│
├── package.json         → Dependencies + scripts
└── .gitignore           → Git ignore rules
```

---

## 🧠 4. Important Files Ka Use

### **src/main.jsx / index.js**
- React app ko browser me render karta hai  
- StrictMode beginner ke liye hata dene se behavior clear hota hai  

### **src/App.jsx**
- Project ka main component  
- Aap isse minimal rakh sakte ho:
  ```jsx
  function App() {
    return <h1>React Project</h1>;
  }
  export default App;
  ```

### **public/index.html**
- React yahi pe attach hota hai (`root` id se)

### **package.json**
- Dependencies + npm commands yahi hote hain

---

## 🛠️ 5. Useful Commands List

Start development server:
```bash
npm start
```

Add new library:
```bash
npm install library-name
```

Remove library:
```bash
npm uninstall library-name
```

Production build:
```bash
npm run build
```

---

## 📌 Quick Summary
- `create-react-app` se project banta hai  
- `App.css`, extra boilerplate code delete kar sakte ho  
- `main.jsx` me StrictMode beginner ke liye remove kar do  
- `src` me components likhte hain  
- `npm start` se project run hota hai  

