# 🍕 Saucy Slice — Bill Calculator

> **Disclaimer:**  
> This project is a front-end demo built for educational and portfolio purposes only.  
> No real orders or payments are processed — all interactions are simulated within the browser.

A lightweight, responsive **restaurant billing web app** built with pure **HTML, CSS, and JavaScript**.  
It allows users to browse menu items, add them to a cart, and view a live bill summary with taxes — all within a single-page interface.

---

## 🚀 Features

- **Interactive Menu:**  
  Browse items by category (Burgers, Pizzas, Drinks, Cakes, etc.)

- **Dynamic Cart:**  
  Add, remove, and update item quantities in real-time.

- **Automatic Calculations:**  
  Subtotal, tax (5%), and total are computed instantly.

- **Persistent Storage:**  
  Cart data is saved in `localStorage` to preserve state on refresh.

- **Responsive Design:**  
  Adapts neatly to mobile and desktop layouts.

- **Checkout Simulation:**  
  Includes a modal confirmation and printable receipt.

---

## 🧩 Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)  
- **Storage:** Browser `localStorage`  
- **Dependencies:** None (fully self-contained)

---

## 📁 Project Structure

```
📦 saucy-slice-bill-calculator
├── index.html        # Main web app
└── images/           # Menu and logo images
```

---

## 💡 How to Run

1. Clone or download the repository:  
   ```bash
   git clone https://github.com/gayatri012shelar/saucy-slice-bill-calculator.git
   ```  
2. Navigate into the project directory:  
   ```bash
   cd saucy-slice-bill-calculator
   ```  
3. Open `index.html` in your web browser:  
   ```bash
   open index.html
   ```  
   or simply double-click the file.  

---

## 🧾 Usage

1. Select a menu category using the top tabs.  
2. Add or remove items using the `+` and `−` buttons.  
3. Review your cart on the right-hand panel.  
4. Click **Checkout** to see the confirmation modal.  
5. Optionally, click **Print Receipt** to simulate a printed bill.

---

## 🧠 Code Highlights

- Uses modular JavaScript functions for rendering menu and cart.  
- Stores cart data locally using JSON in `localStorage`.  
- Dynamically updates DOM elements without any external frameworks.  
- Smooth micro animations and responsive UI.  

---

## ⚙️ Customization

- Change tax rate by modifying the `TAX_RATE` constant:  
  ```js
  const TAX_RATE = 0.05;
  ```  
- Add or remove menu items in the `MENU.All` array within the script.  

---

## 👩‍💻 Author

**Gayatri Shelar**  
B.Sc. IT (2022 - 2026), NM College, Mumbai
