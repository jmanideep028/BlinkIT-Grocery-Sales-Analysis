# BlinkIT Grocery Sales Analysis
**Student:** Manideep Jammalpur | **Tool used:** Python 3 with pandas, NumPy, Matplotlib, seaborn, SciPy and openpyxl, in Jupyter Notebook

## 1. Project overview
Sapphire IQ's management wants to know which products, categories, outlets and locations bring in BlinkIT's grocery sales, and where sales can grow. I cleaned the sales data, compared products and outlets, tested what really moves sales, and wrote down what management could do about it.

## 2. Dataset
- `data/BlinkIT_Grocery_Data.xlsx`, exactly as I received it: 8,523 rows and 12 columns.
- One row is one product sold at one outlet (I call it a listing). In total there are 1,559 products, 16 item types and 10 outlets.
- There is no date column and no order status, so I could not study a monthly trend or returns.
- The brief has four objectives and 16 tasks (1.1 to 4.4). The notebook in `dashboard/` has one section for each task.

## 3. Data preparation
- Checks done: missing values, duplicates, repeated product and outlet pairs, outliers (IQR rule), spelling of labels, data types.
- Missing weight (1,463 rows): all of it came from two outlets, OUT019 and OUT027. A product has one fixed weight, so I copied it from the same product at other outlets. Four products are sold only at those two outlets, and I gave them the median weight of their item type. The average weight barely moved (12.858 to 12.875).
- Zero visibility (526 rows): a product that sold cannot take up 0% of the shelf, so I treated the zeros as missing and filled them with that product's average visibility elsewhere (0.0705 to 0.0707 on average).
- Duplicates: none, so I removed nothing.
- Fat content had five spellings (Low Fat, low fat, LF, Regular, reg). I made it Low Fat and Regular, and marked cleaners and similar items as Not Applicable.
- Outlet size: OUT010, OUT017 and OUT045 each show Small, Medium and High. A shop has one size and I cannot tell which is right, so I left these three out of the size comparison only.
- Fields I created: Item_Category (Food, Drinks or Non-Consumable, from the product code), Outlet_Age, Outlet_Size_Clean.
- Cancelled and returned orders: the dataset does not have them, so there was nothing to treat.
- The cleaned copy is `data/blinkit_cleaned.csv`. The original file was not touched.

## 4. KPI definitions
- Total Sales = sum of the Sales column = Rs 1,201,681 (Rs 12.02 lakh)
- Average Sales per Listing = Total Sales / number of rows = 1,201,681 / 8,523 = Rs 141
- Sales per Outlet = total sales of a group of outlets / number of outlets in that group
- Sales Share % = sales of an item type / Total Sales x 100
- Average Rating = mean of the Rating column = 3.97 out of 5
- Range Gap (Rs) = for each item type, (listings in an average supermarket - listings in the Grocery Store, not below 0) x average sales per listing of that type. It is a best case, because it assumes new listings sell as well as the old ones.

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

The same page is in `screenshots/dashboard.pdf`, and all 17 charts are in `outputs/figures/`.

## 6. Key findings
1. Four item types make half of all sales: Fruits and Vegetables (14.8%), Snack Foods (14.6%), Household (11.3%) and Frozen Foods (9.9%) add up to 50.6%. They are big because they have the most listings. The average sale per listing is almost the same for every type (Rs 126 to Rs 149).
2. Only the two Grocery Stores are weak. OUT010 and OUT019 sell about Rs 76k each, while a supermarket sells about Rs 131k, which is 42% less. They stock about 540 products against 930 in a supermarket, but sales per listing are nearly equal (Rs 140 and Rs 141). So the gap comes from range, not price.
3. Location and size do not matter once the store format is taken out. Supermarkets make about Rs 131k per outlet in Tier 1, Tier 2 and Tier 3, and Rs 131k to Rs 133k whether they are Small, Medium or High.
4. Visibility, rating and outlet age show no link with sales (correlations of -0.006, 0.011 and 0.001). Weight is statistically significant at 0.026, but that is far too small to use. Also, 39% of ratings are exactly 4.0 in every outlet type, so I do not trust rating much.
5. Better products earn more per listing and are stocked in more outlets. The top quarter of products earns about Rs 208 per listing and sits in 6.6 outlets on average. The bottom quarter earns Rs 72 and sits in 4.7. On top of that, 95 products earn top-quarter sales per listing (Rs 185.6 or more) but are stocked in four or fewer outlets.

## 7. Recommendations
1. Add more products at the two Grocery Stores, starting with Snack Foods, Fruits and Vegetables, Frozen Foods, Household, Canned and Dairy. These six hold about Rs 76k of a possible Rs 1.10 lakh (around 9% of total sales), because of findings 1 and 2. I would try it in one store first and compare it with the other.
2. Move the 95 narrowly stocked, high-earning products into more outlets. They already sell well per listing, and finding 5 shows that better products are in more outlets, so the risk is low.
3. Do not spend on shelf visibility or rating campaigns before testing them, since finding 4 shows no link to sales. If management still wants to try, test in a few outlets first. Also fix how data is recorded (missing weights, wrong sizes, no dates) so the next study can look at trends.

## 8. How to use the dashboard
This project is a notebook, so there are no slicers. To run it yourself you need Python 3.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Git Bash on Windows: source .venv/Scripts/activate
                                   # Windows cmd or PowerShell: .venv\Scripts\activate
pip install -r requirements.txt
python -m nbconvert --to notebook --execute dashboard/BlinkIT_Grocery_Sales_Analysis.ipynb --output-dir .verify_run
```

The last command runs the whole notebook from top to bottom and saves a copy in `.verify_run/`. To read and run it cell by cell, open `dashboard/BlinkIT_Grocery_Sales_Analysis.ipynb` in VS Code, pick the `.venv` interpreter as the kernel, and click Run All.

The notebook reads `data/BlinkIT_Grocery_Data.xlsx`, then rewrites `data/blinkit_cleaned.csv` and the charts in `outputs/figures/`. It finds the data folder whether it is started from the repo folder or from `dashboard/`. No environment variables are needed. Each task from the brief has its own section, with a short note on what I found under it.

## 9. Limitations
- No dates, so no trend or seasonality, and no cancelled or returned orders.
- A row is a product at an outlet, not a customer bill, so I cannot say anything about basket size or number of customers.
- The file does not give the unit of Sales. I show rupees because the brief is about an Indian business.
- There are only 10 outlets, so comparisons by size or tier rest on very few shops.
- The Rs 1.10 lakh gain is a best case, not a forecast.

## Folder structure
```
blinkit-sales-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── BlinkIT_Grocery_Data.xlsx
│   └── blinkit_cleaned.csv
├── dashboard/
│   └── BlinkIT_Grocery_Sales_Analysis.ipynb
├── outputs/figures/
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```
