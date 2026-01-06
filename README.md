# 🎬 Netflix Content Strategy Analysis & Recommendation Engine

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Library-Pandas%20%7C%20Scikit--Learn-orange)
![Focus](https://img.shields.io/badge/Focus-Strategy%20%26%20NLP-green)

## 📌 Project Overview
This project leverages **Exploratory Data Analysis (EDA)** and **Natural Language Processing (NLP)** to derive actionable business insights from Netflix's global catalog of 8,800+ titles. 

The goal was twofold:
1.  **Strategic Analysis:** Identify high-growth markets and content gaps to inform acquisition strategies.
2.  **Product Solution:** Build a content-based recommendation system to improve user retention by surfacing relevant titles.

---

## 📊 Key Business Insights
Through statistical analysis of the dataset, three key strategic pillars were identified:

* **Global Expansion Hubs:** **India** and **South Korea** emerged as the primary drivers of international content growth. To maximize acquisition in these populous markets, a strategy focused on regional language investment is recommended.
* **The "Nostalgia Gap":** The current catalog is heavily skewed toward modern releases (post-2015). There is a significant opportunity to license **Classic/Cult films** to engage older demographics and drive "comfort viewing" retention.
* **Edutainment Growth:** **Documentaries** rank among the top 5 genres. Expanding this category allows Netflix to position itself as a destination for learning, not just entertainment.

---

## 🤖 The Recommendation Engine
To operationalize the insights, I built a **Content-Based Filtering System** using **Scikit-Learn**.

### How it Works:
1.  **Data Preprocessing:** Created a "metadata soup" by combining *Director*, *Cast*, *Country*, *Genre*, and *Plot Description*.
2.  **Vectorization:** Used **TF-IDF (Term Frequency-Inverse Document Frequency)** to convert text data into numerical vectors, emphasizing unique keywords over common words.
3.  **Similarity Calculation:** Applied **Cosine Similarity** to measure the angular distance between vectors, effectively finding the "mathematical neighbors" of any given movie.

### Features:
* **"Because you watched..."**: Returns titles conceptually similar to a user's favorite.
* **"Deep Dive" Search:** A menu-driven interface allowing users to filter by specific Directors, Actors, or Genres.
* **Discovery Shuffle:** Implemented a randomization algorithm to prevent the "echo chamber" effect and surface hidden gems within specific genres.

---

## 🛠️ Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Seaborn, Matplotlib
* **Machine Learning:** Scikit-Learn (TfidfVectorizer, linear_kernel)
* **Environment:** Jupyter Notebook

---

## 💻 How to Run This Project

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/payalmundra/netflix-content-strategy.git](https://github.com/payalmundra/netflix-content-strategy.git)
    ```
2.  **Install dependencies**
    ```bash
    pip install pandas numpy seaborn scikit-learn matplotlib
    ```
3.  **Run the Notebook**
    Open `netflix_case_study.ipynb` in Jupyter Notebook or Google Colab.
4.  **Launch the App**
    Scroll to the final code cell to run the interactive **Netflix Assistant** CLI tool.

---

## 📷 Preview
*(The Recommendation System in action)*

> **User Input:** "Stranger Things"  
> **System Output:** > ▶️ Dark (A missing child sets four families on a frantic hunt for answers...)  
> ▶️ The OA (Seven years after vanishing from her home, a young woman returns...)

---

## 👤 Author
**Payal Mundra** 
