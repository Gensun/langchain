# LangChain Weather Agent Example

This project demonstrates how to create an intelligent agent using LangChain that can automatically check weather conditions and provide clothing suggestions.

## Features

- **Weather Checking**: Automatically queries weather information using OpenWeatherMap API
- **Clothing Suggestions**: Provides intelligent clothing recommendations based on weather conditions
- **Search Capability**: Uses SerpAPI for additional search functionality

## Prerequisites

- Python 3.8 or higher
- API keys for:
  - DeepSeek (required)
  - OpenWeatherMap (required)
  - SerpAPI (optional, for search functionality)

## Installation

1. Clone or download this repository

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Configuration

### Option 1: Environment Variables (Recommended)

Set the following environment variables:

```bash
export DEEPSEEK_API_KEY="your-deepseek-api-key"
export OPENWEATHERMAP_API_KEY="your-openweathermap-api-key"
export SERPAPI_API_KEY="your-serpapi-key"  # Optional
```

### Option 2: Use .env File

Create a `.env` file in the project root:

```bash
DEEPSEEK_API_KEY=your-deepseek-api-key
OPENWEATHERMAP_API_KEY=your-openweathermap-api-key
SERPAPI_API_KEY=your-serpapi-key
```

The script will automatically load variables from `.env` if `python-dotenv` is installed.

### Option 3: Modify Code

Edit `weather_agent_example.py` and replace the placeholder API keys in the `setup_environment()` function.

## Usage

Run the example:

```bash
python weather_agent_example.py
```

The agent will:
1. Check the current weather in Beijing
2. Provide clothing suggestions based on the weather conditions

### Custom Queries

You can modify the query in the `main()` function to ask about different cities or questions:

```python
query = "What's the weather in Shanghai? What should I wear?"
```

## Project Structure

```
LangChain/
├── weather_agent_example.py  # Main example script
├── requirements.txt           # Python dependencies
└── README.md                 # This file
```

## How It Works

1. **Agent Initialization**: Creates a LangChain agent with access to weather and search tools
2. **Tool Loading**: Loads SerpAPI (for search) and OpenWeatherMap API (for weather data)
3. **Query Processing**: The agent processes natural language queries and decides which tools to use
4. **Response Generation**: Combines weather data with reasoning to provide clothing suggestions

## Notes

- The agent uses `zero-shot-react-description` agent type, which is suitable for straightforward Q&A tasks
- `temperature=0` ensures more deterministic responses
- `verbose=True` enables detailed logging of the agent's decision-making process
- This example uses LangChain 1.0+ API with `langchain-community` and `langchain-classic` packages for compatibility
- The script includes comprehensive error handling for common API issues (quota limits, authentication errors, etc.)
- SerpAPI is optional - the script will work with just OpenWeatherMap API if SerpAPI is not configured
- This example uses DeepSeek API, which is compatible with OpenAI's API format

## API Key Setup

### DeepSeek
1. Sign up at [DeepSeek](https://platform.deepseek.com/)
2. Create an API key in your account settings
3. Set it as `DEEPSEEK_API_KEY` environment variable
4. DeepSeek uses OpenAI-compatible API, so we use `ChatOpenAI` with `base_url="https://api.deepseek.com"` and `model="deepseek-chat"`

### OpenWeatherMap
1. Sign up at [OpenWeatherMap](https://openweathermap.org/api)
2. Get your free API key
3. Set it as `OPENWEATHERMAP_API_KEY` environment variable

### SerpAPI (Optional)
1. Sign up at [SerpAPI](https://serpapi.com/)
2. Get your API key
3. Set it as `SERPAPI_API_KEY` environment variable

## Troubleshooting

### Common Errors

**DeepSeek API Quota Error (429)**
- Your API key has exceeded its quota or rate limit
- Check your DeepSeek account usage and billing
- Ensure your account has sufficient credits
- Wait a moment and try again if you hit rate limits

**API Authentication Error (401)**
- Your API key is invalid or expired
- Verify your API key is correct
- Check if your API key has expired
- Ensure your API key has necessary permissions

**Missing API Keys**
- The script will check for required API keys before running
- Make sure `DEEPSEEK_API_KEY` and `OPENWEATHERMAP_API_KEY` are set
- `SERPAPI_API_KEY` is optional but recommended for full functionality

## License

This is an example project for educational purposes.

