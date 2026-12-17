# TechFiesta's AgriAI Assistant

A professional agricultural risk advisor that provides personalized advisory for farmers based on real-time weather data and agriculture news.

## Project Structure

```text
Weather_News_Integration/
├── src/
│   ├── agri_pro/           # Core logic package
│   │   ├── agent.py        # AgriAgent implementation
│   │   ├── clients.py      # API Clients (Weather, News)
│   │   └── utils.py        # Utility functions
│   └── app.py              # Streamlit Web Interface
├── .env                    # Local environment variables (not committed)
├── .env.example            # Template for env variables
├── requirements.txt        # Project dependencies
└── README.md               # Project documentation
```

## Setup Instructions

1.  **Clone the repository**:
    ```powershell
    git clone https://github.com/Shambhavi500/Weather_News_Integration.git
    cd Weather_News_Integration
    ```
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
    - Set `OLLAMA_MODEL` to the model you pulled (e.g. `llama3.2:1b`).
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

## Features

- **Personalized Advisory**: Tailored to crop type, soil, and location.
- **Real-time Weather**: Integrated with WeatherAPI for precise local conditions.
- **Agriculture News**: Curated insights via GNews API.
- **Optimized for LLM**: Efficient data preprocessing to prevent token overflow.
- **Local AI**: Powered by Ollama for privacy and offline capability.
