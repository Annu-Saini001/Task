
# ==========================================
# Task 1: Data Cleaning - Netflix (CSV File)
# ==========================================

import pandas as pd

# 1️⃣ Load CSV file
df = pd.read_csv("Netflix_movies_and_tv_shows_clustering.csv")

print("Initial Shape:", df.shape)
print("\nMissing Values Before Cleaning:\n")
print(df.isnull().sum())

# 2️⃣ Remove Duplicates
df = df.drop_duplicates()

# 3️⃣ Clean Column Names
df.columns = df.columns.str.strip().str.lower().str.replace(" ", "_")

# 4️⃣ Handle Missing Values
df['director'] = df['director'].fillna("Unknown")
df['cast'] = df['cast'].fillna("Unknown")
df['country'] = df['country'].fillna("Unknown")
df['rating'] = df['rating'].fillna(df['rating'].mode()[0])

# Drop rows where date_added is missing
df = df.dropna(subset=['date_added'])

# 5️⃣ Convert Date Format
df['date_added'] = pd.to_datetime(df['date_added'], errors='coerce')
df = df.dropna(subset=['date_added'])

# 6️⃣ Fix Data Types
df['release_year'] = df['release_year'].astype(int)

print("\nMissing Values After Cleaning:\n")
print(df.isnull().sum())

print("\nFinal Shape:", df.shape)

# 7️⃣ Save Cleaned File
df.to_csv("netflix_cleaned.csv", index=False)

print("\nCleaning Complete ✅ File saved as netflix_cleaned.csv")

