# 📊 EDA Dashboard — Streamlit Data Analysis App

An interactive **Exploratory Data Analysis (EDA)** web application built with **Streamlit**, allowing users to upload any CSV dataset and instantly generate insightful visualizations — no coding required.

---

## 🚀 Features

- 📁 **CSV Upload** — Upload any dataset directly from the browser
- 📈 **Univariate Analysis** — Histogram, Countplot, Pie Chart, Boxplot
- 🔗 **Bivariate Analysis** — Line Plot, Scatter Plot, Bar Plot, Grouped Boxplot
- 🌐 **Multivariate Analysis** — Pairplot and Correlation Heatmap
- 🎛️ **Dynamic Column Selection** — Choose which columns to visualize interactively
- ✅ Auto-detects numeric and categorical columns

---

## 🖥️ Demo

| Page | Description |
|------|-------------|
| Welcome | Introduction and navigation guide |
| Univariate Analysis | Explore individual variable distributions |
| Bivariate Analysis | Discover relationships between two variables |
| Multivariate Analysis | Correlation heatmap and pairplot across all numeric features |

---

## 🛠️ Tech Stack

| Library | Purpose |
|--------|---------|
| `Streamlit` | Web app framework |
| `Pandas` | Data loading and manipulation |
| `Seaborn` | Statistical visualizations |
| `Matplotlib` | Plot rendering |
| `NumPy` | Numerical support |

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/eda-dashboard.git
cd eda-dashboard
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the app

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

---

## 📂 Project Structure

```
EDA Dashboard/
├── app.py               # Main Streamlit application
├── requirements.txt     # Python dependencies
├── README.md            # Project documentation
└── LICENSE              # License file
```

---

## 📋 Requirements

```
streamlit
numpy
pandas
seaborn
matplotlib
```

---

## 📌 Usage

1. Run the app using `streamlit run app.py`
2. Use the **sidebar** to navigate between pages
3. Upload your **CSV file** from the sidebar
4. Select columns from the dropdowns to generate plots

---

## 📄 License

This project is licensed under the terms of the [LICENSE](LICENSE) file.

---

## 🙌 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

> Built with ❤️ using [Streamlit](https://streamlit.io/)
