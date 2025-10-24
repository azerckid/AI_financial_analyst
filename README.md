# Financial Analyst AI Agent

A sophisticated AI-powered financial advisor that provides comprehensive stock analysis and investment recommendations using multiple specialized sub-agents.

## 🚀 Features

- **Multi-Agent Architecture**: Three specialized AI agents working together
- **Comprehensive Analysis**: Data, financial, and news analysis
- **Real-time Data**: Current market data and financial statements
- **Web Intelligence**: Latest news and market sentiment analysis
- **Investment Recommendations**: Clear BUY/SELL/HOLD recommendations with rationale
- **Report Generation**: Detailed investment reports with executive summaries

## 🏗️ Architecture

### Main Agent: Financial Advisor
The orchestrator that coordinates three specialized sub-agents:

1. **Data Analyst** - Gathers market data and company information
2. **Financial Analyst** - Performs deep financial statement analysis  
3. **News Analyst** - Searches and analyzes current market news

## 🛠️ Sub-Agents

### Data Analyst
- **Company Information**: Name, sector, industry classification
- **Stock Pricing**: Current price and historical data
- **Financial Metrics**: P/E ratio, market cap, dividend yield, beta

### Financial Analyst  
- **Income Statement Analysis**: Revenue, profitability, margins
- **Balance Sheet Analysis**: Assets, liabilities, financial position
- **Cash Flow Analysis**: Operating cash flow, free cash flow, capital allocation

### News Analyst
- **Web Search**: Real-time news and market sentiment
- **Content Analysis**: Current events affecting stock performance
- **Market Intelligence**: Industry trends and company developments

## 📋 Prerequisites

- Python 3.13 or higher
- OpenAI API key
- Firecrawl API key

## 🚀 Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd FINANCIAL-ANALYST
```

2. **Install dependencies**
```bash
pip install -e .
```

3. **Set up environment variables**
Create a `.env` file in the project root:
```bash
# Copy the example file
cp .env.example .env

# Edit the .env file with your actual API keys
OPENAI_API_KEY=your_actual_openai_api_key_here
FIRECRAWL_API_KEY=your_actual_firecrawl_api_key_here
```

**🔒 Security Note**: Never commit your `.env` file to version control. The `.gitignore` file is configured to exclude environment files automatically.

## 🎯 Usage

### Basic Usage
```python
from financial_advisor.agent import financial_advisor

# Initialize the agent
agent = financial_advisor

# Get investment advice for a stock
result = await agent.run("Analyze AAPL and provide investment recommendation")
```

### Command Line
```bash
python main.py
```

## 📊 Analysis Capabilities

### Quantitative Analysis
- Historical price data and trends
- Financial ratios and metrics
- Valuation analysis (P/E, P/B, etc.)
- Cash flow and profitability metrics

### Qualitative Analysis  
- Company fundamentals and business model
- Industry position and competitive advantage
- Management quality and corporate governance
- Market sentiment and news impact

### Risk Assessment
- Volatility analysis (beta coefficient)
- Financial stability metrics
- Market risk factors
- Sector and macroeconomic risks

## 📈 Investment Recommendations

The agent provides three types of recommendations:

- **BUY**: Strong positive outlook with specific price targets
- **SELL**: Negative outlook with clear exit reasons  
- **HOLD**: Neutral position with future action conditions

Each recommendation includes:
- Executive summary with clear rationale
- Supporting data and metrics
- Risk assessment tailored to user profile
- Price targets and timeline
- Entry/exit strategies

## 🔧 Configuration

### Model Configuration
The system uses OpenAI's GPT-4o model by default. You can modify the model in:
- `financial_advisor/agent.py` (main agent)
- `financial_advisor/sub_agents/*.py` (sub-agents)

### API Keys Required
- **OpenAI API**: For LLM processing
- **Firecrawl API**: For web search and content scraping

## 📁 Project Structure

```
FINANCIAL-ANALYST/
├── financial_advisor/
│   ├── agent.py              # Main financial advisor agent
│   ├── prompt.py             # Agent instructions and prompts
│   ├── sub_agents/
│   │   ├── data_analyst.py   # Market data gathering
│   │   ├── financial_analyst.py # Financial statement analysis
│   │   └── news_analyst.py   # News and sentiment analysis
│   └── __init__.py
├── tools.py                  # Web search and utility functions
├── main.py                   # Entry point
├── pyproject.toml           # Project configuration
└── README.md
```

## 🛡️ Risk Disclaimer

**Important**: This AI agent provides financial analysis for educational and informational purposes only. It does not constitute financial advice, investment recommendations, or trading advice. Always consult with qualified financial professionals before making investment decisions. Past performance does not guarantee future results.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🔗 Dependencies

- `google-adk[cli]>=1.11.0` - Google Agent Development Kit
- `google-genai>=1.31.0` - Google Generative AI
- `litellm>=1.75.8` - LLM abstraction layer
- `yfinance>=0.2.65` - Yahoo Finance data
- `firecrawl-py==2.16.3` - Web scraping and search
- `python-dotenv>=1.1.1` - Environment variable management

## 🔒 Security

### Environment Variables
- **Never commit `.env` files** to version control
- Use `.env.example` as a template for required environment variables
- All sensitive data is properly excluded via `.gitignore`

### API Key Management
- Store API keys in environment variables only
- Use strong, unique API keys for each service
- Rotate API keys regularly
- Monitor API usage for unusual activity

### Best Practices
- Keep your `.env` file local and secure
- Use different API keys for development and production
- Consider using secret management services for production deployments
- Regularly audit your API key permissions

## 📞 Support

For questions, issues, or contributions, please open an issue on the GitHub repository.
