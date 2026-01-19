# 📧 Spam Mail Detection (Machine Learning)

A beginner-friendly Machine Learning project that classifies messages as **Spam** or **Ham (Not Spam)** using **Logistic Regression**.  
Made in **Google Colab / Jupyter Notebook** with simple text preprocessing + model training.

---

## 🚀 What this project does
- ✅ Takes a message/email text as input  
- ✅ Learns patterns from labeled data  
- ✅ Predicts: **Spam** or **Ham**

---

## 🧠 Tech Stack
- **Python**
- **NumPy**
- **Pandas**
- **Scikit-learn**

---

## 📂 Project Files
```
.
├── New_Spam_Detection.ipynb     # Main notebook (training + testing)
├── mail_data.csv                # Dataset (add this file)
├── README.md                    # Project documentation
├── requirements.txt             # Python dependencies
└── .gitignore                   # Ignore useless files
```

---

## ⚙️ Run in Google Colab (easy)
1. Open `New_Spam_Detection.ipynb` in Colab  
2. Upload `mail_data.csv` (left sidebar → **Files** → **Upload**)  
3. Click **Runtime → Run all**

---

## 💻 Run on Laptop (optional)
1. Clone repo:
```bash
git clone https://github.com/LearnerAbhinav/<repo-name>.git
cd <repo-name>
```

2. Install requirements:
```bash
pip install -r requirements.txt
```

3. Open notebook:
- VS Code (with Jupyter extension) OR
- Jupyter Notebook

---

## 📊 Dataset
Use `mail_data.csv` (must contain message text + label: spam/ham).

> If your dataset filename/path is different, update it inside the notebook where the CSV is loaded.

---

## 🔍 Model
- **Logistic Regression** (good baseline for text classification)

---

## ✅ Output
Model predicts one of:
- **Spam**
- **Ham**

---

## 👤 Author
**Abhinav**  
GitHub: https://github.com/LearnerAbhinav
