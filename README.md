# 🔐 Random Password Generator (Python)

A secure and customizable **Random Password Generator** built in Python.  
This project supports both beginner-level CLI logic and an advanced **Tkinter GUI** interface with clipboard integration and modular architecture.

---

## 📌 Features

✅ Generate strong random passwords  
✅ User-defined password length  
✅ Include/exclude:

- Letters (A–Z, a–z)
- Numbers (0–9)
- Symbols (!@#$...)

✅ Exclude specific characters  
✅ Copy password directly to clipboard  
✅ Clean modular folder structure (Professional Architecture)

---

## 📂 Project Structure

password_generator/
│
├── main.py # Entry point
│
├── app/
│ ├── init.py
│
│ ├── generator/
│ │ ├── init.py
│ │ ├── password_logic.py # Password generation logic
│ │ └── rules.py # Security rules
│
│ ├── ui/
│ │ ├── init.py
│ │ └── gui.py # Tkinter GUI interface
│
│ ├── utils/
│ │ ├── init.py
│ │ ├── validators.py # Input validation
│ │ └── clipboard.py # Clipboard support
│
└── README.md


---

## ⚙️ Requirements

This project uses only Python built-in libraries:

- `tkinter`
- `random`
- `string`
- `re`

No external dependencies required.

---

## 🚀 Setup & Run Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/password_generator.git
cd password_generator
2️⃣ Create Virtual Environment
python3 -m venv venv
3️⃣ Activate Virtual Environment
macOS / Linux
source venv/bin/activate
Windows
venv\Scripts\activate
4️⃣ Install Requirements
pip install -r requirements.txt
(No external packages needed, but included for best practice.)

5️⃣ Run the Application
python -m main
OR

python main.py
🖥️ GUI Preview
The application provides an interactive window where users can:

Select password length

Choose character types

Exclude unwanted characters

Copy generated password instantly

🔒 Password Security Rules (Advanced)
Strong passwords should contain:

At least 8 characters

Uppercase + lowercase letters

Numbers

Symbols

Rules can be extended in:

app/generator/rules.py
🌟 Future Enhancements
🚀 Password strength meter
🚀 Save password history
🚀 Dark mode GUI
🚀 Export passwords to file
🚀 PyQt modern UI version

👨‍💻 Author
Developed by Dhanraj Gadhave
