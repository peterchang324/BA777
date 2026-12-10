# BA777: Public College Tuition and Local Wages

This project compares published tuition and required fees at public colleges with local wages. It covers 50 states and Washington, DC, from 2020–21 to 2025–26.

The analysis looks at two-year and four-year colleges. Two-year tuition uses the in-district price. Four-year tuition uses the in-state price. The wage data comes from the U.S. Bureau of Labor Statistics.

## View the project

- [Open the interactive project website](https://ba777-a03-website.vercel.app/?state=MA)
- [Open the Tableau Public workbook](https://public.tableau.com/app/profile/fang.han.chang/viz/A03-Public-Tuition-and-Wages/PublicCollegeTuitionandLocalWages?publish=yes)
- [View the website source code](https://github.com/peterchang324/ba777-a03-website)

The images below are static previews. Use the website or Tableau links for interactive views.

## Project files

| File | What it is |
|---|---|
| `A03-Public-Tuition-and-Wages.ipynb` | Colab notebook with the data cleaning steps, data checks, SQL, and findings. Running the BigQuery cells requires Google sign-in and access to the project. |
| `A03-Public-Tuition-and-Wages.twbx` | Packaged Tableau workbook with the project worksheets and dashboards. Open it with Tableau. |
| `images/` | Four PNG previews of the main Tableau dashboards. See the notes below. |
| `README.md` | Project overview and file guide. |

## Dashboard previews

### 1. Trends and growth

This dashboard shows how two-year and four-year tuition changed over time. It also compares tuition growth with wage growth by place.

![Trends and growth dashboard](images/01-trends-and-growth.png)

### 2. Volatility and price range

This dashboard compares how much tuition and wages changed from year to year. It also shows how wide tuition prices were across places in 2025–26.

![Volatility and price range dashboard](images/02-volatility-and-price-range.png)

### 3. Tuition relative to pay

This dashboard compares four-year tuition with local pay. It shows tuition as a share of median pay and how tuition relates to mean pay.

![Tuition relative to pay dashboard](images/03-tuition-relative-to-pay.png)

### 4. Planning a first-year budget

This dashboard compares first-year tuition savings from starting at a two-year college. It also shows whether 450 hours of work at the local mean hourly wage could cover tuition.

![Planning a first-year budget dashboard](images/04-planning-a-first-year-budget.png)

## Data and limits

- Tuition source: College Board, *Trends in College Pricing 2026*, Table CP-5.
- Wage source: U.S. Bureau of Labor Statistics, Occupational Employment and Wage Statistics, May 2020–2025.
- The analysis compares published tuition and fees. It does not include financial aid, housing, food, or other living costs.
- Dollar amounts are nominal and are not adjusted for inflation. Places receive equal weight in geography averages.
- Two-year tuition data is not available for Alaska and Washington, DC in this source.

## Team

- Fang Han Chang (Peter)
- Ateh Nji-Tanji
- Jingjia Hao (Sally)
- Chao Tsun Hsu (Sonic)
