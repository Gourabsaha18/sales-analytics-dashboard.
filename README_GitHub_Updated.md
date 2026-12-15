# 📊 Sales Analytics Dashboard & AI Assistant | Excel Business Intelligence Project

An interactive **Excel-based Sales Analytics and Business Intelligence project** built to explore revenue, profitability, customer segments, product categories, regional performance and discount effectiveness across a two-year synthetic sales dataset (2024–2025).

The workbook combines traditional Excel analytics—PivotTables, PivotCharts, KPI reporting and slicers—with a **Gemini-powered AI Sales Assistant** integrated through VBA.

## 🖥️ Project Screenshots

### 1. Main Sales Analytics Dashboard
![Main Sales Analytics Dashboard](assets/sales-analytics-dashboard.jpg)

### 2. Discount Analysis & Business Recommendations
![Discount Analysis Dashboard](assets/discount-analysis-dashboard.jpg)

### 3. AI Sales Assistant (Gemini + Excel VBA)
Ask business questions directly inside Excel and view the generated response in the dedicated **AI Sales Assistant** worksheet.

![AI Sales Assistant in Excel](assets/sales-ai-assistant.png)

*The screenshot shows an example response to “Top performing category?” based on the workbook context supplied to the assistant.*

## 🎯 Project Objectives

- Monitor revenue, profit, order volume, average order value and profit margin.
- Compare performance across regions, states, product categories and sales channels.
- Understand customer-segment contribution and monthly sales trends.
- Evaluate discounting and its association with profit margin.
- Convert analytical findings into practical business recommendations.
- Provide a conversational interface for asking questions about sales performance from within Excel.

## ✨ AI Sales Assistant

The workbook includes a separate **AI Sales Assistant** worksheet designed to make business analysis more conversational.

**Key features**
- Gemini API integration using Excel VBA.
- Dedicated question input and AI response areas.
- Suggested business questions, such as top-performing category, profit-margin comparison, regional sales and discount recommendations.
- Response formatting designed to fit the Excel dashboard interface.
- Workbook context can be supplied to Gemini so responses can be grounded in the available sales analysis.

**Technology flow**

```text
User enters a question in Excel
             ↓
       Excel VBA macro
             ↓
     Gemini API request
             ↓
    AI-generated response
             ↓
Response displayed in the Excel sheet
```

### AI Assistant Setup Guide (Windows + Excel Desktop)

Follow these steps to configure the Gemini-powered assistant on your own computer. You need the macro-enabled workbook (`.xlsm`), desktop Microsoft Excel, an internet connection and your own Gemini API key.

#### 1. Get a Gemini API key

1. Open [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your Google account and open the API key section.
3. Create an API key for your project and copy it.
4. Keep the key private. Do not paste it into this README, upload it to GitHub, share it in screenshots, or send it to anyone.

#### 2. Add the API key to Windows

The VBA project reads the key from a Windows user environment variable named `GEMINI_API_KEY`.

1. Open the Windows Start menu and search for **Environment Variables**.
2. Select **Edit environment variables for your account**.
3. Under **User variables**, click **New** (or select the existing `GEMINI_API_KEY` variable and click **Edit**).
4. Set **Variable name** to `GEMINI_API_KEY`.
5. Set **Variable value** to your own Gemini API key, then click **OK** on all dialogs.
6. Close Excel completely and reopen it so VBA can read the new environment variable.

Do not put the key directly in the VBA source code. The macro should read it using `Environ$("GEMINI_API_KEY")`.

#### 3. Open and prepare the Excel workbook

1. Open `data/Sales_Analytics_Portfolio_Project.xlsm` in **desktop Microsoft Excel**. The AI macro will not run in Excel for the web or Google Sheets.
2. If Windows shows a security warning, only enable macros if you trust the workbook and have checked its VBA code.
3. Confirm that the workbook contains the **AI Sales Assistant** worksheet and the `AskGemini` macro.
4. If you are setting up the project from source rather than using the supplied workbook, import or add the project's VBA module and verify that the configured Gemini model name is currently supported by the Gemini API. The model name in the VBA URL must match a model available to your API key.
5. Save the workbook as an **Excel Macro-Enabled Workbook (`.xlsm`)**.

#### 4. Test the AI assistant

1. Open the **AI Sales Assistant** worksheet.
2. Enter a question in the question input area, or choose one of the suggested questions.
3. Click the Ask button to run the `AskGemini` macro.
4. Wait for the response to appear in the AI response area. Keep the internet connection active while the request runs.
5. Compare important numbers in the response with the Dashboard and relevant PivotTables before using them in a report.

#### 5. Troubleshooting

| Message / issue | What to check |
|---|---|
| API key not found | Confirm the Windows variable is named exactly `GEMINI_API_KEY`, then close and reopen Excel. |
| HTTP 400 | Check the request format and JSON construction in the VBA module. |
| HTTP 401 or 403 | Check that the API key is correct, active and permitted to use the selected Gemini API/model. Never share the key. |
| HTTP 404 | Check that the model identifier in the VBA `MODEL_NAME` setting is valid and available through the Gemini API. A model's display name in a playground may differ from its API model ID. |
| HTTP 429 | The API quota or rate limit may have been reached. Wait and try again, or check the current limits for your Google AI Studio project. |
| No response / connection error | Check your internet connection and retry. |

**Security and usage notes:** The AI feature requires an internet connection and a valid Gemini API key. Google controls model availability, quotas and free-tier limits, which may change. Never commit your API key, passwords or other credentials to this repository. The assistant can only analyze workbook information that the VBA code actually sends in its request; verify important figures against Excel.

## 📁 Repository Structure

```text
Sales_Analytics_GitHub/
├── README.md
├── assets/
│   ├── sales-analytics-dashboard.jpg
│   ├── discount-analysis-dashboard.jpg
│   └── sales-ai-assistant.png
├── data/
│   └── Sales_Analytics_Portfolio_Project.xlsm
└── reports/
    ├── Sales_Analytics_Project_Report.pdf
    └── Sales_Analytics_Project_Report.docx
```

> Keep the screenshot files in the `assets/` folder and preserve the filenames used in the Markdown links above. Add the macro-enabled workbook to `data/` if you intend to share it. Never include your API key or other credentials.

## 📌 Dataset Overview

| Attribute | Description |
|---|---|
| Period | 1 January 2024 – 30 December 2025 |
| Records | 5,000 |
| Unique customers | 798 |
| Currency | Indian Rupees (₹) |
| Prepared data sheet | `Working_data` |
| Raw data sheet | `Raw_Sales_Data` |

**Data note:** This is a synthetic practice dataset for portfolio and analytical learning, not verified company financial information.

## 📈 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | ₹181,014,663.83 |
| Total Profit | ₹49,222,334.10 |
| Total Orders | 5,000 |
| Average Order Value | ₹36,202.93 |
| Overall Profit Margin | 27.19% |
| Units Sold | 15,534 |
| Unique Customers | 798 |
| Average Discount Rate | 1.81% |

## 🔍 Analysis Included

- Overall sales, profit, order count, average order value and profit margin.
- Regional sales and profit comparison across Central, East, North, South and West.
- State-wise sales distribution.
- Category performance across Accessories, Electronics, Furniture, Office Supplies and Storage.
- Customer-segment contribution.
- Monthly sales trends and year-over-year comparison.
- Profit contribution by salesperson.
- Discounted versus non-discounted order count, average discount rate and average profit margin.

## 💡 Selected Business Insights

- Total sales are approximately **₹18.10 crore**, with total profit of approximately **₹4.92 crore**.
- The **South region** is the largest revenue contributor at approximately **25.0%** of total sales.
- **Electronics** contributes approximately **72.0%** of revenue, with an approximate category profit margin of **24.8%**.
- **Accessories** has an approximate profit margin of **44.4%**.
- **Office Supplies** has an approximate profit margin of **58.0%**, but contributes only around **0.3%** of revenue.
- There are **2,237 discounted orders** and **2,763 non-discounted orders**.
- Average profit margin is approximately **33.4% for discounted orders** and **39.4% for non-discounted orders**.

## 🏷️ Discount Strategy & Business Recommendations

The comparison shows a higher average profit margin for non-discounted orders. This is an association in this dataset; it does not prove that discounts alone caused the difference.

1. **Promote Accessories:** Test targeted promotional offers and product bundles to increase sales while monitoring its approximately 44.4% margin.
2. **Expand Office Supplies:** Run limited, measurable promotions to grow this high-margin category, which currently contributes only around 0.3% of revenue.
3. **Storage:** Use selective discounts and complementary product bundles rather than broad price cuts.
4. **Furniture:** Focus on complementary bundles and add-on offers instead of blanket price reductions.
5. **Electronics:** Protect profitability by avoiding unnecessary discounts on this high-revenue category, which contributes around 72.0% of sales but has a lower margin of approximately 24.8%.

**Overall recommendation:** Prioritize controlled promotional experiments in Accessories and Office Supplies, use selective offers for Storage and Furniture, and protect Electronics margins. Measure campaign success using incremental sales and profit—not revenue alone. Validate promotions through controlled tests before scaling them.

## 🧰 Tools & Technologies

- Microsoft Excel (desktop)
- Excel formulas and KPI calculations
- PivotTables and PivotCharts
- Slicers and interactive filtering
- Data cleaning and preparation
- Conditional formatting and dashboard design
- Excel VBA (macros and automation)
- Google Gemini API (AI-generated business responses)

## 🚀 How to Use

1. Download or clone this repository.
2. Open the macro-enabled workbook in `data/` using desktop Microsoft Excel.
3. If using the AI assistant, configure the `GEMINI_API_KEY` Windows environment variable with your own Gemini API key. Do not use a key shared by someone else.
4. Reopen Excel after setting the environment variable so the VBA code can read it.
5. Enable macros only if you trust the workbook and have reviewed its VBA code.
6. Open the **Dashboard** sheet and use the available slicers to explore the data.
7. Open **AI Sales Assistant** to enter a business question and view the response.
8. Visit **Analytical Insights** and the discount-analysis sheet for supporting analysis.
9. Read the detailed PDF report in `reports/`.

## 📚 Project Report

- `reports/Sales_Analytics_Project_Report.pdf`
- `reports/Sales_Analytics_Project_Report.docx`

## ⚠️ Notes & Limitations

- The dataset is synthetic and intended for educational and portfolio demonstration.
- The analysis describes patterns in the supplied records; it does not establish causation.
- Discount recommendations should be validated through controlled business experiments.
- Gemini responses depend on the workbook context sent by the VBA code, API availability and model output. Verify important figures against the Excel analysis.
- Do not commit API keys, passwords or personal credentials to the repository.
- Some Excel interactive features may behave differently in spreadsheet applications other than desktop Microsoft Excel.

## 👨‍💻 Author

**Sales Analytics Portfolio Project**  
Created to demonstrate practical Excel-based data analysis, dashboard development, KPI reporting, VBA automation and AI-assisted business insights.
