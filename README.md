<div align="center">

<img src="assets/logo.png" alt="RecSys Intelligence Hub Logo" width="400"/>

# RecSys Intelligence Hub

</div>

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green.svg)](https://pandas.pydata.org)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Where Data Meets Personalized Discovery*

</div>

## 🌟 Overview

**RecSys Intelligence Hub** is a comprehensive data mining project that explores the fascinating world of recommender systems. This repository demonstrates three powerful recommendation approaches through practical implementations using real-world datasets from movies and cell phone reviews.

The project showcases how different algorithmic approaches can understand user preferences and provide personalized recommendations, making it an excellent resource for students, researchers, and practitioners in the field of data science and machine learning.

## 🎯 Project Highlights

- **📊 Three Recommendation Approaches**: Collaborative Filtering, Content-Based Filtering, and Hybrid Methods
- **📱 Real-World Datasets**: Amazon cell phone reviews and MovieLens movie ratings
- **🔬 Complete Analysis Pipeline**: From data preprocessing to recommendation generation
- **📈 Performance Visualization**: Comprehensive charts and statistical analysis
- **🎬 Interactive Results**: HTML-formatted recommendation outputs

## 🚀 Features

### 🤝 Collaborative Filtering
- **User-User Filtering**: Find users with similar preferences using Pearson Correlation
- **Rating Prediction**: Predict user ratings for unseen items based on similar users
- **Scalable Algorithm**: Efficient implementation handling large user-item matrices

### 🎭 Content-Based Filtering
- **Genre Analysis**: Movie recommendation based on content features and genres
- **User Profile Learning**: Build comprehensive user preference profiles
- **Feature Weighting**: Intelligent weighting system for personalized recommendations

### 📱 Cell Phone Recommendations
- **Brand Preference Analysis**: Understanding user brand loyalty patterns
- **Multi-Feature Filtering**: Price, rating, and brand-based recommendations
- **Real Amazon Data**: Authentic customer reviews and product information

## 📂 Project Structure

```
RecSys-Intelligence-Hub/
├── 🎬 Collaborative-Filtering-Movies.ipynb         # User-based movie recommendations
├── 📱 Collaborative-Filtering-CellPhones.ipynb     # Cell phone recommendations
├── 🎭 ContentBased-Filtering-Movies.ipynb          # Content-based movie system
├── 📄 movies.csv                                   # Movie metadata (34K+ movies)
├── 📊 ratings.csv                                  # User ratings (4M+ ratings)
├── 📱 items.csv                                    # Cell phone product data
├── 💬 reviews.csv                                  # Amazon reviews (68K+ reviews)
├── 🎨 result/
│   ├── recommendation.html                         # Generated recommendations
│   └── usersInput.html                             # User input visualization
├── 🖼️ assets/
│   └── logo.png                                    # Project logo
├── 📋 Presentation-RecommenderSystems.pdf          # 42-page comprehensive presentation
├── 📋 Presentation-RecommenderSystems.pptx         # PowerPoint presentation
├── 📖 Report.pdf                                   # 28-page detailed technical report
├── 📸 User_Item.png                               # Recommendation system visualization
└── 📄 LICENSE                                      # MIT License file
```

## 🛠️ Technologies & Libraries

- **🐍 Python 3.8+**: Core programming language
- **📊 Pandas**: Data manipulation and analysis
- **🔢 NumPy**: Numerical computing
- **📈 Matplotlib**: Data visualization
- **📊 SciPy**: Statistical computations (Pearson correlation)
- **📓 Jupyter Notebook**: Interactive development environment

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.8+
Jupyter Notebook
pip (Python package installer)
```

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/erfan-nourbakhsh/RecSys-Intelligence-Hub.git
cd RecSys-Intelligence-Hub
```

2. **Install required packages**
```bash
pip install pandas numpy matplotlib scipy jupyter
```

3. **Launch Jupyter Notebook**
```bash
jupyter notebook
```

4. **Explore the notebooks**
   - Start with `Collaborative-Filtering-Movies.ipynb` for movie recommendations
   - Try `ContentBased-Filtering-Movies.ipynb` for content-based approach
   - Experiment with `Collaborative-Filtering-CellPhones.ipynb` for product recommendations

## 📊 Datasets Information

### 🎬 Movies Dataset
- **Source**: MovieLens
- **Movies**: 34,208 movies with genres and metadata
- **Ratings**: 4,000,000+ user ratings
- **Scale**: 1-5 star rating system
- **Features**: Title, genres, year, user ratings

### 📱 Cell Phones Dataset
- **Source**: Amazon Customer Reviews
- **Products**: Cell phones from 10 major brands (Apple, Samsung, Google, etc.)
- **Reviews**: 68,000+ authentic customer reviews
- **Features**: Brand, price, ratings, verified purchases, detailed reviews
- **Brands**: ASUS, Apple, Google, HUAWEI, Motorola, Nokia, OnePlus, Samsung, Sony, Xiaomi

## 🎯 Use Cases

### 🎬 Movie Recommendation System
```python
# Example: Get movie recommendations for a user profile
userInput = [
    {'title':'Breakfast Club, The', 'rating':5},
    {'title':'Toy Story', 'rating':3.5},
    {'title':'Jumanji', 'rating':2},
    {'title':'Pulp Fiction', 'rating':5},
    {'title':'Akira', 'rating':4.5}
]
# System generates personalized movie recommendations
```

### 📱 Cell Phone Recommendation System
```python
# Example: Cell phone recommendations based on user preferences
userProfile = [
    {'asin':'B079HB518K', 'rating':4.5},  # iPhone
    {'asin':'B07KFNRQ5S', 'rating':5},    # iPhone Pro
    {'asin':'B07V5NSD8N', 'rating':4}     # Samsung Galaxy
]
# System recommends similar phones based on brand preferences and ratings
```

## 📈 Key Algorithms

### 🤝 Collaborative Filtering (User-User)
1. **Similarity Calculation**: Uses Pearson Correlation Coefficient
2. **Neighbor Selection**: Identifies top-K similar users
3. **Rating Prediction**: Weighted average of similar users' ratings
4. **Recommendation Generation**: Ranks items by predicted ratings

### 🎭 Content-Based Filtering
1. **Feature Extraction**: Creates genre vectors using One-Hot Encoding
2. **User Profile Building**: Learns preferences through weighted genre analysis
3. **Item Scoring**: Calculates similarity between user profile and item features
4. **Recommendation Ranking**: Sorts items by content similarity scores

### 📊 Pearson Correlation Formula
The project uses Pearson Correlation to measure user similarity:

```
r = Σ[(xi - x̄)(yi - ȳ)] / √[Σ(xi - x̄)² × Σ(yi - ȳ)²]
```

Where:
- `r` = Pearson correlation coefficient (-1 to 1)
- `xi, yi` = Individual ratings from users X and Y
- `x̄, ȳ` = Mean ratings for users X and Y

## 🎨 Results & Visualizations

The project generates comprehensive outputs including:

- **📊 HTML Reports**: Interactive recommendation tables
- **📈 Similarity Matrices**: User-user similarity visualizations
- **🎯 Recommendation Lists**: Top-N personalized suggestions
- **📋 Performance Metrics**: Accuracy and coverage statistics

## 🧠 Learning Outcomes

After exploring this project, you will understand:

- **🔍 Recommendation Algorithms**: How different approaches solve the recommendation problem
- **📊 Data Preprocessing**: Cleaning and preparing real-world datasets
- **🤖 Machine Learning**: Practical application of similarity measures and user modeling
- **📈 Performance Evaluation**: Measuring recommendation system effectiveness
- **🎯 Business Applications**: Real-world use cases in e-commerce and entertainment

## 📚 Educational Resources

### 📖 Included Documentation
- **Presentation**: 42-page comprehensive slide deck covering theory and implementation
- **Technical Report**: 28-page detailed analysis with mathematical foundations
- **Code Comments**: Thoroughly documented Jupyter notebooks

### 🎯 Recommended Reading
- *Recommender Systems: An Introduction* by Jannach et al.
- *Programming Collective Intelligence* by Toby Segaran
- *Mining of Massive Datasets* by Leskovec, Rajaraman, and Ullman

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **🐛 Bug Reports**: Found an issue? Open a GitHub issue
2. **✨ Feature Requests**: Have an idea? We'd love to hear it
3. **📖 Documentation**: Help improve our documentation
4. **🔧 Code Improvements**: Submit pull requests for enhancements

### Development Guidelines
- Follow PEP 8 style guidelines
- Add comprehensive comments to new code
- Include test cases for new features
- Update documentation for any changes

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **MovieLens**: For providing the comprehensive movie ratings dataset
- **Amazon**: For the rich cell phone reviews dataset
- **Scientific Community**: For the foundational research in recommender systems
- **Open Source Contributors**: For the amazing tools and libraries used

## 📞 Contact

- 👤 Author: Erfan Nourbakhsh
- 🌐 Project Link: https://github.com/erfan-nourbakhsh/RecSys-Intelligence-Hub
- 📝 Issues: Report bugs or request features
- 💼 LinkedIn: [erfan-nourbakhsh](https://www.linkedin.com/in/erfan-nourbakhsh-221540197/)

---

<div align="center">

### 🌟 If you found this project helpful, please give it a star! ⭐

**Built with ❤️ for the Data Science Community**

[⬆ Back to Top](#-recsys-intelligence-hub)

</div>