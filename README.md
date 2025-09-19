import pandas as pd

# Load the uploaded CSV file
file_path = "/mnt/data/BigBasket.csv"
df = pd.read_csv(file_path)

# Display first few rows to understand structure
df.head()
Result
     ProductName   Brand   Price  DiscountPrice  \
0  Onion (Loose)  Fresho   69.75           52.0   
1          Onion  Fresho  174.35          130.0   
2  Onion (Loose)  Fresho   34.87           26.0   
3          Onion  Fresho   69.74           52.0   
4  Onion (Loose)  Fresho  174.37          129.0   
🛒 BigBasket Product Dataset

📊 This dataset contains product information scraped from BigBasket, one of India’s largest online grocery stores. It includes details such as product names, brands, prices, discounts, categories, and links to product images.

📂 Dataset Overview

Total Columns: 9

Key Features:

🏷️ ProductName → Name of the product

🏢 Brand → Brand name (e.g., Fresho, Tata)

💰 Price → Original price of the product

🔖 DiscountPrice → Price after discount

📦 Quantity → Quantity/weight (e.g., 1 kg, 5 kg)

🥦 Category → Main category (e.g., Fruits & Vegetables)

🍅 SubCategory → Subcategory (e.g., Potato, Onion & Tomato)

🖼️ Image_Url → Product image link

🔗 Absolute_Url → Product detail page link

🎯 Example Entries
🏷️ ProductName	🏢 Brand	💰 Price	🔖 DiscountPrice	📦 Quantity	🥦 Category	🍅 SubCategory
Onion (Loose)	Fresho	69.75	52.0	2 kg	Fruits & Vegetables	Potato, Onion & Tomato
Onion	Fresho	174.35	130.0	5 kg	Fruits & Vegetables	Potato, Onion & Tomato
🚀 Possible Use Cases

🧮 Price comparison & discount analysis

📈 Trend analysis of grocery items

🛍️ Market basket analysis

🖼️ Building an online catalog using images & links

📌 Notes

Prices are in INR (₹).

Discounts vary based on weight and packaging.

Data may change as BigBasket updates its listings.


