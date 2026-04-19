# Climate Risk Prediction System

A Python web application that predicts migration risks and climate vulnerabilities by analyzing climate data and human factors using machine learning.

## Features

- **Climate Data Collection**: Temperature, rainfall, floods, and droughts monitoring
- **Human Factors Integration**: Population, income, agriculture dependence analysis
- **ML-Powered Predictions**: Identifies patterns and predicts migration trends
- **Risk Assessment**: Generates risk scores (0-100) for decision-making
- **Visual Insights**: REST API for frontend visualization and reporting
- **Regional Analysis**: Detailed risk assessment for multiple geographic regions

## Project Structure

```
climate-project/
├── app/
│   ├── __init__.py              # Flask app factory
│   ├── models/
│   │   ├── __init__.py
│   │   └── climate_model.py     # Data models
│   ├── ml/
│   │   ├── __init__.py
│   │   └── pipeline.py          # ML prediction pipeline
│   ├── routes/
│   │   ├── __init__.py
│   │   └── api.py               # API endpoints
│   └── static/
│       ├── css/
│       └── js/
├── data/                         # Climate and human factors data
├── tests/                        # Unit tests
├── config.py                     # Configuration settings
├── run.py                        # Application entry point
├── requirements.txt              # Python dependencies
├── .env.example                  # Environment variables template
└── README.md                     # This file
```

## Installation

### Prerequisites
- Python 3.8+
- pip or conda

### Setup

1. **Clone or navigate to the project directory**:
   ```bash
   cd climate-project
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

## Usage

### Running the Development Server

```bash
python run.py
```

The API will be available at `http://localhost:5000/api/v1/`

### API Endpoints

#### Health Check
```
GET /api/v1/health
```

#### Predict Risk
```
POST /api/v1/predict-risk
Content-Type: application/json

{
  "region_id": "region_1",
  "temperature": 28,
  "rainfall": 650,
  "floods": 3,
  "droughts": 2,
  "population": 2000000,
  "income": 6500,
  "agriculture_dependence": 0.55
}
```

Response:
```json
{
  "region_id": "region_1",
  "risk_score": 72.5,
  "migration_trend": "high",
  "high_risk_factors": ["high_temperature", "low_rainfall", "frequent_droughts", "high_agriculture_dependence"]
}
```

#### Get All Regions
```
GET /api/v1/regions
```

#### Get Region Details
```
GET /api/v1/regions/<region_id>
```

## Machine Learning Model

The system uses scikit-learn's RandomForestRegressor to predict:
1. **Risk Score**: Overall climate vulnerability (0-100 scale)
2. **Migration Risk**: Likelihood of population migration
3. **High-Risk Factors**: Contributing factors to migration risk

### Model Inputs
- Temperature (°C)
- Rainfall (mm/year)
- Flood frequency
- Drought frequency
- Population size
- Income level (USD/capita)
- Agriculture dependence (0-1 scale)

### Training

To train the model with your data:

```python
from app.ml.pipeline import ClimateRiskPredictor
import pandas as pd

# Load your training data
X_train = pd.read_csv('data/features.csv')
y_train = pd.read_csv('data/targets.csv')

# Train model
predictor = ClimateRiskPredictor()
predictor.train(X_train.values, y_train.values)
```

## Configuration

### Environment Variables (.env)
- `FLASK_ENV`: development, testing, or production
- `FLASK_DEBUG`: Enable Flask debug mode (development only)
- `API_HOST`: Host to bind the server to
- `API_PORT`: Port to run the server on
- `LOG_LEVEL`: Logging verbosity (INFO, DEBUG, ERROR)

### Config File (config.py)
Edit `config.py` to adjust:
- Secret key for sessions
- Cookie settings
- API response settings

## Dependencies

- **Flask**: Web framework
- **Flask-CORS**: Cross-origin request handling
- **scikit-learn**: Machine learning algorithms
- **pandas**: Data processing
- **numpy**: Numerical computations
- **python-dotenv**: Environment variable management

## Development

### Running Tests
```bash
python -m pytest tests/
```

### Code Structure Tips
- Add data files to `data/` directory
- Put API endpoints in `app/routes/api.py`
- Implement ML logic in `app/ml/pipeline.py`
- Define data models in `app/models/climate_model.py`

## Future Enhancements

- [ ] Database integration (PostgreSQL/MongoDB)
- [ ] Advanced deep learning models
- [ ] Real-time data streaming from climate APIs
- [ ] Interactive dashboard UI
- [ ] User authentication and authorization
- [ ] Data export (CSV, PDF reports)
- [ ] Docker containerization

## License

This project is open source and available for climate risk assessment and migration analysis.

## Support

For questions or issues, please create an issue in the project repository.
# Climate-predictor
