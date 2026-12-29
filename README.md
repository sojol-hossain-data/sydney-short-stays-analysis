# Sydney Short Stays: Where Should a Property Company Look First?

**Capstone Case Study 3, Google Data Analytics Professional Certificate on Coursera** | Python, pandas, Power BI, DAX | Md Sojol Hossain

A fictional property company wants to offer short stays in Sydney. It asked one question: **which areas and home sizes should we look at first?** I used real Airbnb listing data to find out.

**In short:** start with 2-bedroom homes in **North Sydney** and **Sutherland Shire**, and 1-bedroom homes in **Manly** for now. Check occupancy and costs before spending any money.

![Dashboard page comparing 25 Sydney areas on a map, with price, reviews and ratings](images/dashboard_2_compare_areas.png)

## What I recommend

| Look at first | Median price a night | Median reviews a year | Why |
|---|---|---|---|
| North Sydney, 2 bed | $446 | 15 | $121 more than 1 bed, with similar reviews (15 against 13) |
| Sutherland Shire, 2 bed | $356 | 15.5 | $99 more than 1 bed, and about half as many rival homes as Manly |
| Manly, 1 bed for now | $366 | 14 | 2 bed charges $554 but gets 10 reviews, so I need cost data before choosing it |

## What I found

**Bigger homes charge more, but smaller homes get more reviews.** A 4-bedroom home has a median price of $748 a night and 7 reviews a year. A studio charges $263 and gets 18.

![Median price and reviews by home size](images/02_property_size.png)

**Price alone would have missed a good option.** Manly homes charge 28% more than similar-sized Sydney homes, the highest of the 25 areas I compared. Sutherland Shire is 10% below, but it does well on reviews, ratings and competition.

**The result held when I tested it.** The scoring weights are my own choice, so I tried four versions. Only Manly, North Sydney and Sutherland Shire stayed in the top five every time.

![Position of each area under four sets of weights](images/04_weight_test.png)

**January to March is the busiest time for reviews**, with about 28% of the year's total.

## How I did it

1. **Prepare:** loaded 20,833 Sydney listings and checked for duplicates and missing values.
2. **Process:** kept listings with a price, a minimum stay of 28 nights or less and a review in the last 12 months. That left 13,310 listings, and 10,325 of them are entire homes with 0 to 4 bedrooms.
3. **Analyse:** compared each home with Sydney homes of the same size, then ranked the areas on price, reviews, ratings and competition.
4. **Share:** built a three-page Power BI dashboard and a short presentation.
5. **Act:** turned the results into three options and a list of checks.

I used the median for prices because a few very expensive listings pull the average up. Across the 13,310 cleaned listings, the average is $436 and the median is $340.

## Dashboard

Download [`Sydney_Short_Stays.pbix`](dashboard/Sydney_Short_Stays.pbix) and open it in Power BI Desktop. Click an area on the map to read its story, or filter by home size.

| Market overview | Recommendations |
|---|---|
| ![Market overview page](images/dashboard_1_market_overview.png) | ![Recommendations page](images/dashboard_3_recommendations.png) |

## What this data can't show

- **Profit.** It has no rent, purchase, cleaning or fee costs.
- **Bookings.** Reviews are only a guide to demand, because not every guest leaves one.
- **Price changes.** Each price is one quote from September 2026.
- **Rules.** In Greater Sydney, short stays where the host isn't staying are capped at 180 days a year. Check the current rules with NSW Planning.

With more time, I'd build a profit model for the three options and repeat the price check in summer and winter.

## Files

| File | What it is |
|---|---|
| [`sydney_short_stays_analysis.ipynb`](sydney_short_stays_analysis.ipynb) | Full analysis with code, charts and results |
| [`dashboard/`](dashboard) | Power BI dashboard |
| [`presentation/`](presentation) | 12-slide story with speaker notes |
| [`clean_data/`](clean_data) | Cleaned homes and summary tables |
| [`images/`](images) | Charts and dashboard pages |

## Run it yourself

1. Download the Sydney files `listings.csv.gz`, `reviews.csv` and `neighbourhoods.geojson` from [Inside Airbnb](https://insideairbnb.com/get-the-data/). I used the 16 September 2026 snapshot.
2. Put them in a folder called `raw_data`, next to the notebook.
3. Run `pip install -r requirements.txt`, then run every cell.

## Data credit

Data from [Inside Airbnb](https://insideairbnb.com), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I filtered it and added calculated columns.

## About me

I'm Md Sojol Hossain, an IT graduate in Sydney, starting a Master of Data Science at Macquarie University in February 2027. [LinkedIn](https://www.linkedin.com/in/sojol-hossain-data/) | [GitHub](https://github.com/sojol-hossain-data)
