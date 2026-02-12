# TechFiesta's AgriAI Assistant

A professional agricultural risk advisor that provides personalized advisory for farmers based on real-time weather data and agriculture news.

## Project Structure

```text
TechFiesta's API/
├── src/
│   ├── agri_pro/           # Core logic package
│   │   ├── agent.py        # AgriAgent implementation
│   │   ├── clients.py      # API Clients (Weather, News)
│   │   └── utils.py        # Utility functions
│   └── app.py              # Streamlit Web Interface
├── tests/                  # Verification and test scripts
│   └── verify_refinement.py # Test data processing
├── .env                    # Local environment variables
├── .env.example            # Template for env variables
├── requirements.txt        # Project dependencies
└── README.md               # Project documentation
```

## Setup Instructions

1.  **Clone the repository**.
2.  **Create a virtual environment**:
    ```powershell
    python -m venv venv
    .\venv\Scripts\activate
    ```
3.  **Install dependencies**:
    ```powershell
    pip install -r requirements.txt
    ```
4.  **Configure Environment Variables**:
    - Copy `.env.example` to `.env`.
    - Add your `WEATHER_API_KEY` and `GNEWS_API_KEY`.
    - Ensure `OLLAMA_HOST` is set correctly (default: `http://127.0.0.1:11434`).
5.  **Run Ollama**:
    - Ensure Ollama is running and you have pulled the model:
      ```powershell
      ollama pull llama3.2:1b
      ```

## Usage

### Run the Web Interface
```powershell
python -m streamlit run src/app.py
```

### Run Verification Tests
```powershell
python tests/verify_refinement.py
```

## Features

- **Personalized Advisory**: Tailored to crop type, soil, and location.
- **Real-time Weather**: Integrated with WeatherAPI for precise local conditions.
- **Agriculture News**: Curated insights via GNews API.
- **Optimized for LLM**: Efficient data preprocessing to prevent token overflow.
- **Local AI**: Powered by Ollama for privacy and offline capability.
