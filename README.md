# Stock Price Volatility Attribution: A Case Study on NVIDIA

This project analyzes recent significant price movements in NVIDIA (NVDA) stock and uses an AI model to attribute these movements to specific news events. The pipeline is built in three stages using Python and Jupyter Notebooks.

## Project Structure

- `1_price_data_retrieval.ipynb`: Fetches historical price data and identifies high-volatility days.
- `2_news_retrieval.ipynb`: Collects and scores relevant news articles for the identified volatility dates.
- `3_news_attribution_analysis.ipynb`: Uses the DeepSeek AI model to analyze the news and attribute the cause of the stock price movement.
- `config/.env.example`: An example file for configuring API keys.
- `data/`: Directory for storing raw and processed data.
- `outputs/`: Directory for the final CSV report.
- `requirements.txt`: A list of all Python dependencies.

## Setup and Execution

### 1. Prerequisites
- Python 3.9+
- An active virtual environment (recommended)

### 2. Clone the repository
```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure API keys
- Navigate to the `config/` directory.
- Rename `.env.example` to `.env`.
- Open the `.env` file and add your API keys. The LiteLLM keys are for the university proxy provided in the assignment.

```bash
# For News Retrieval (Notebook 2)
POLYGON_API_KEY="YOUR_POLYGON_KEY"
FINNHUB_API_KEY="YOUR_FINNHUB_KEY"

# For AI Analysis (Notebook 3) - University Proxy
LITELLM_API_KEY="<key>"
LITELLM_BASE_URL="https://lightllm.nuscri.org:8443"
LITELLM_MODEL="deepseek-r1:8b"
```

### 5. Run the notebooks
Execute the Jupyter notebooks sequentially:

1. `1_price_data_retrieval.ipynb`
2. `2_news_retrieval.ipynb`
3. `3_news_attribution_analysis.ipynb`

The final report will be generated at `outputs/nvidia_volatility_attribution.csv`.

## Methodology and Pipeline Logic

This project follows a three-stage data processing pipeline.

### Part 1: Price Data Retrieval & Volatility Detection

- **Objective**: Isolate specific days with unusually high stock price movement.
- **Data Source**: Fetches 90 days of historical daily stock data for NVDA from the `yfinance` library. A sample of the raw data structure is below:

```text
Date        Open        High         Low       Close      Volume
0  2025-05-16  136.210545  136.340541  133.450742  135.390594   226542500
1  2025-05-19  132.380806  135.860560  132.380806  135.560593   193154600
```

- **Volatility Threshold**: A "significant" event is defined as a day where the absolute daily price change is greater than 3.5%.
- **Reasoning**: This threshold was chosen as a balance between capturing genuinely impactful market events while filtering out routine daily noise. It proved effective at identifying the most notable trading days in the recent period.
- **Visualization**: An interactive Plotly chart is generated to visually confirm the identified volatility events against the price history.
- **Output**: The process outputs a clean `data/processed/volatility_events.csv` file, containing only the dates and key metrics for the high-volatility days.

### Part 2: News Retrieval and Relevance Scoring

- **Objective**: Gather a high-quality, relevant set of news articles that could have influenced the stock on the identified dates.
- **Data Sources**: News is fetched from both Polygon.io and Finnhub.io to ensure comprehensive coverage. The APIs return data in different formats, which are standardized into a common structure.

Polygon.io sample response item:
```json
{
  "title": "Nvidia CEO Jensen Huang Is Selling Nvidia Stock!",
  "description": "Nvidia CEO Jensen Huang has been selling...",
  "published_utc": "2025-06-26T10:30:00Z",
  "tickers": ["NVDA"]
}
```

Finnhub.io sample response item:
```json
{
  "headline": "Nvidia CEO sells $15M worth of stock...",
  "summary": "The sale was disclosed in a filing...",
  "datetime": 1751049600
}
```

- **Time Window**: For each volatility event, a ±2 day window is used for the news search to capture catalysts, the event itself, and market reactions.
- **Relevance Scoring**: A custom function, `calculate_relevance_score`, was developed to filter and rank the combined news articles.
- **Reasoning**: To avoid sending irrelevant articles to the AI model, this function scores articles based on the presence of highly specific keywords. It prioritizes articles that explicitly mention NVIDIA or NVDA, its CEO Jensen Huang, or key product lines like H100. This pre-processing step is critical for the quality and efficiency of the pipeline.
- **Output**: A structured JSON file, `data/processed/all_event_news.json`, is created, mapping each event date to a sorted list of relevant news articles.

### Part 3: AI-Powered Attribution Analysis

- **Objective**: Use an LLM to generate a causal explanation for each stock price movement based on the most relevant news.
- **AI Model & Connection**: The `deepseek-r1:8b` model is accessed via the provided university's LiteLLM proxy.
- **Logic**: Significant debugging via direct API testing with PowerShell revealed the server acts as an OpenAI-compatible endpoint. The final Python solution uses `litellm` by passing `custom_llm_provider="openai"` (to format the request correctly) and the `api_key` parameter (to generate the correct `Authorization: Bearer` token).
- **Prompt Engineering**: The prompt sent to the AI was engineered to be concise and direct, structured as a command (CONTEXT, TASK, JSON FORMAT).
- **Reasoning**: Initial testing showed the model produced verbose, conversational output. The final, command-style prompt forces the model to focus solely on returning the required structured JSON, dramatically improving reliability and preventing the response from being cut off.
- **Analysis Loop**: For each volatility event, the pipeline sends the top 3 most relevant news articles to the AI. It compares the `attribution_score` returned for each and selects the article with the highest score as the most probable cause.
- **Final Output**: The pipeline concludes by generating `outputs/nvidia_volatility_attribution.csv`, a clean, human-readable report containing the date of the price move, the percentage change, the headline of the most likely causal news article, and the AI's concise reasoning.
