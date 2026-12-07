# Algerian Forest Fire FWI Prediction App 🔥

An end-to-end Machine Learning web application that predicts
 the **Fire Weather Index (FWI)** based on meteorological observations from two regions in
 Algeria (**Bejaia** and **Sidi-Bel Abbes**). 
Built with **Scikit-Learn** and deployed using **Flask**.

---

## 📌 Project Overview

Forest fires pose a major environmental and economic threat. 
Using the **Algerian Forest Fires Dataset**, this project performs data cleaning, exploratory data analysis (EDA), multicollinearity-based feature selection, 
feature standardization, and regression modeling to predict the **Fire Weather Index (FWI)**.

---

## 🛠️ Tech Stack

- **Programming Language:** Python 3
- **Data Analysis & Visualization:** Pandas, NumPy, Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (`Ridge Regression`, `StandardScaler`)
- **Web Framework:** Flask
- **Frontend:** HTML5, CSS3 (Jinja2 Templates)

---

## 📊 Input Features Used

After removing highly correlated features (threshold > `0.85`), the model uses the following **9 features** to predict **FWI**:

1. **Temperature:** Noon temperature in Celsius (`22°C` to `42°C`)
2. **RH:** Relative Humidity in `%` (`21%` to `90%`)
3. **Ws:** Wind Speed in `km/h` (`6` to `29`)
4. **Rain:** Total rainfall in `mm` (`0.0` to `16.8`)
5. **FFMC:** Fine Fuel Moisture Code index (`28.6` to `92.5`)
6. **DMC:** Duff Moisture Code index (`1.1` to `65.9`)
7. **ISI:** Initial Spread Index (`0.0` to `18.5`)
8. **Classes:** Fire occurrence (`0` = Not Fire, `1` = Fire)
9. **Region:** Geographic region (`0` = Bejaia, `1` = Sidi-Bel Abbes)

---

## 📂 Project Structure

```text
Algerian-Forest-Fire-Prediction/
├── templates/
│   ├── index.html                           # Landing page
│   └── home.html                            # FWI prediction form & result display
├── Algerian_Forest_Fires_cleaned_dataset.csv # Preprocessed dataset
├── Projects1.py                             # Flask application & prediction routes
├── ridge.pkl                                # Trained Ridge Regression model
├── scaler.pkl                               # Fitted StandardScaler object
└── README.md                                # Project documentation
```

---

## 🚀 How to Run Locally

1. **Clone the repository:**

   ```bash
   git clone https://github.com
   cd Algerian-Forest-Fire-Prediction
   ```

2. **Install required libraries:**

   ```bash
   pip install flask numpy pandas scikit-learn
   ```

3. **Run the Flask application:**

   ```bash
   python Projects1.py
   ```

4. **Open in your browser:**
   - Home Page: `http://127.0.0`
   - Prediction Form: `http://127.0.0`

---

## 👨‍💻 Author

- **Siddharth Gautam** — [siddharth-gautam90](https://github.com)
