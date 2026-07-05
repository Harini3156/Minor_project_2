# SpendDNA 🧬 - "Spotify Wrapped" for Your Wallet

SpendDNA is an industry-grade personal fintech analytics tool built using Python, Pandas, and NumPy. The project parses, normalizes, and decodes 6 months of synthetic Indian UPI/NEFT bank statement logs (1,310 transactions) to surface deep lifestyle trends, flag spending anomalies, and generate an automated executive report.

---

## 🚀 Project Overview & Architecture

Real-world financial transaction text descriptions are incredibly messy. This project acts as a merchant normalization and categorical classification pipeline built under strict production-level constraints (**No Regex, No External Charting Frameworks**). All computations are executed via native Pandas vector operations, conditional matrix splits, and explicit string manipulation functions.

### 🛠️ Core Features Implemented

* **Feature 1 - The Transaction Parser:** Automatically handles 4 distinct date string variations and 3 currency formats (`₹`, `Rs.`, extra commas). Standardizes transaction type labels into fixed logical flags and drops system duplicate data.
* **Feature 2 - Vendor Extractor (Merchant Normalisation):** Uses text-membership lookup mapping chains to group corporate legal names (e.g., `BUNDL Tech P L`) into consumer brands (`Swiggy`), while cleanly isolating P2P Peer Transfers and Cash Withdrawals.
* **Feature 3 - Category Tagger:** Maps extracted merchants into 12 explicit target analytics domains (Food Delivery, Quick Commerce, Investments, Subscriptions, Utilities, etc.) using vectorized index maps.
* **Feature 4 - Spending Overview:** Computes high-level health metrics like volumetric inflows, balance changes, and net capital savings percentages.
* **Feature 5 - Monthly Trend Analysis:** Compiles a matrix mapping category expenditures across individual calendar tracking months to trace velocity changes.
* **Feature 6 - Time-of-Day Patterns:** Slices time string indexes directly to evaluate hour-specific spending distributions (uncovering late-night usage habits).
* **Feature 7 - Anomaly Detection (Z-Score Filtering):** Manually applies categorical statistical distances to flag transactions that are anomalously large for their domain ($Z > 2$).
* **Feature 8 - Consumer Archetype Profiling:** Evaluates mathematical rules to assign lifestyle tags. Features a custom invented student bonus archetype: **"The Brewery Regular"** (triggered when cafe/entertainment visit thresholds are crossed).

---

## 📊 Sample Executive Printed Report Output

```text
================================================================
  SpendDNA REPORT  -  RAHUL SHARMA
  6 months  -  1,310 transactions  -  Jan to Jun 2024
================================================================

  EXECUTIVE SUMMARY
    Total credits     : Rs. 5,09,774
    Total debits      : Rs. 8,26,679
    Net change        : -Rs. 3,16,905   (overspending)
    Savings rate      : -62.2%          (BURNING SAVINGS)
    Transactions      : 1,310
    Unique vendors    : 35

  TOP CATEGORIES (% of debit total)
    Food Delivery   ##################   23.0%   Rs. 1,89,899
    Quick Commerce  ###############      19.5%   Rs. 1,61,564
    E-commerce      #############        16.8%   Rs. 1,39,018
    Investments     #############        16.4%   Rs. 1,35,821
    Restaurants     ####                  5.1%   Rs.  42,125

  TOP VENDORS
    Swiggy         Rs. 1,12,432   (294 orders)
    Zomato         Rs.  77,467   (180 orders)
    Amazon         Rs.  78,541   ( 48 orders)
    Zerodha        Rs.  90,000   (  6 SIPs)
    Zepto          Rs.  62,318   (108 orders)

  TIME-OF-DAY PATTERNS
    Food Delivery peaks: 21:00 - 01:00  (62% of orders)
    Cafe peaks:         09:00 - 11:00  (morning runs)
    Quick Commerce:     evenly distributed

  MONTHLY TREND (Food Delivery)
    Jan  Rs. 28,432
    Feb  Rs. 31,108
    Mar  Rs. 36,212
    Apr  Rs. 34,221
    May  Rs. 32,156
    Jun  Rs. 27,770

  TOP ANOMALIES (3+ stddev from category mean)
    14 Apr - Myntra        Rs. 12,540   (z=4.2)
    22 Mar - Amazon        Rs. 18,300   (z=3.8)
    08 May - BookMyShow    Rs.  5,800   (z=3.2)

  RAHUL'S SPENDING ARCHETYPES
    -> THE FOODIE (30.1% on food)
    -> THE QUICK COMMERCE (19.5% on Q-com)
    -> THE SHOPAHOLIC (16.8% on e-commerce)
    -> THE INVESTOR (16.4% on SIPs)
    -> THE LATE-NIGHT SNACKER (62% food after 9 PM)
    -> THE YOLO SPENDER (savings rate -62%)
    -> THE BREWERY REGULAR (24 weekend spots logged)
================================================================
KEY INSIGHTS
1. Rahul is burning through his savings at Rs. 52,817 per month - 62% over his salary. Unsustainable past Q3 2024.
2. 62% of his food-delivery spend happens after 9 PM 
   suggesting stress eating or single-living patterns.
3. Investments (16.4%) are healthy, but discretionary 
   (Food + Q-com + E-com = 66%) dominates his wallet.
================================================================
