# README

# Profitable App Profiles for the App Store and Google Play Markets

## Project Overview
This project analyzes mobile app data from both the Apple App Store and Google Play Store to identify profitable app profiles for a company that builds **free-to-download, ad-supported** iOS and Android apps. Because revenue depends directly on user volume and engagement, the goal of this analysis is to determine which app genres attract the highest numbers of active users across both platforms.

## Datasets
The analysis uses two public datasets collected in 2018 (via Kaggle / Dataquest):
* **`googleplaystore.csv`**: Contains data on ~10,841 Android apps from Google Play across 13 attributes (including category, rating, reviews, installs, price, and genre).
* **`AppleStore.csv`**: Contains data on ~7,197 iOS apps from the Apple App Store across 16 attributes (including track name, price, total user ratings, user rating, and primary genre).

## Data Cleaning Pipeline
Before analyzing genre popularity, both datasets were cleaned and filtered to match the company's target market (free, English-language apps):
1. **Removing Corrupted Records:** Removed row `10472` from the Google Play dataset due to a missing category shift error (leaving 10,840 rows).
2. **Deduplicating Entries:** Identified 1,181 duplicate app entries in the Google Play dataset (such as Instagram and Box). Retained only the single record with the highest number of user reviews per app, reducing the dataset to **9,659** unique apps.
3. **Filtering Non-English Apps:** Built an ASCII-based character filter (`is_english()`) allowing up to three non-ASCII characters (to preserve apps with emojis or symbols like `™`), leaving **9,614** Android apps and **6,183** iOS apps.
4. **Isolating Free Apps:** Filtered out paid applications (`price == '0'` for Android and `'0.0'` for iOS), resulting in final analysis sets of **8,864** Google Play apps and **3,222** App Store apps.

## Key Findings

### 1. App Supply by Genre
* **App Store:** Heavily dominated by entertainment and "for-fun" apps—**Games** alone account for **58.16%** of free English apps, followed by **Entertainment** (7.88%) and **Photo & Video** (4.97%). Practical utilities and reference apps represent a much smaller share.
* **Google Play:** Displays a more balanced distribution between entertainment and practical tools, led by **Family** (18.91%, mostly kids' games), **Game** (9.72%), **Tools** (8.46%), **Business** (4.59%), **Lifestyle** (3.90%), and **Productivity** (3.89%).

### 2. User Demand (Installs & Ratings)
* **App Store:** Using `rating_count_tot` as a proxy for installs, **Navigation** (86,090 avg. ratings), **Reference** (74,942), and **Social Networking** (71,548) lead in average user engagement. However, averages in Navigation and Social Networking are heavily skewed by tech giants (Waze, Google Maps, Facebook). In **Reference**, outliers like the *Bible* and *Dictionary.com* drive high averages, leaving a strong niche opportunity for interactive book/reference apps.
* **Google Play:** **Communication** (38.46M avg. installs) and **Video Players** (24.73M) lead overall, though they are dominated by billion-install incumbents (WhatsApp, Chrome, YouTube). **Books & Reference** averages **8.77M installs**, showing strong mid-tier traction (1M–50M installs) alongside a manageable number of dominant players.

## Product Recommendation
**Build an interactive, feature-rich app centered around a popular (or recently trending) book.**

* **Why it works across both stores:** The Books & Reference niche demonstrates high user engagement on both iOS and Android without requiring expensive third-party data APIs (like Weather), physical fulfillment (like Food & Drink), or heavy regulatory/domain infrastructure (like Finance).
* **How to differentiate:** Because both stores already contain many standard e-readers and public-domain libraries, the app should add interactive value around a single popular title—such as **daily quotes, built-in dictionary lookups, audio narration, quizzes, and a community discussion forum**—to maximize in-app session time and ad impressions.

## Repository Structure
```text
├── app_analysis.ipynb    # Main Jupyter Notebook containing data cleaning, exploration, and analysis
└── README.md             # Project documentation, methodology, and findings