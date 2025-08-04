### Core Modules

#### 1. main.py - FastAPI Application
**Purpose**: Main application entry point and API endpoint definitions

**Key Functions**:
- `read_root()`: Health check endpoint
- `recommend()`: Crop recommendation endpoint
- `chat()`: Chatbot interaction endpoint

**Dependencies**:
- FastAPI for web framework
- Query parameters for input validation

#### 2. recommender.py - Recommendation Engine
**Purpose**: Core algorithm for matching environmental conditions to suitable crops

**Key Functions**:
- `load_crops()`: Loads crop data from JSON database
- `recommend_crops(temp, rain, ph, soil_type)`: Main recommendation algorithm

**Algorithm Logic**:
1. Load all crops from database
2. Filter crops based on environmental parameters:
   - Temperature within crop's optimal range
   - Rainfall within crop's requirements
   - Soil pH within acceptable range
   - Soil type matches crop preferences
3. Return matching crops with cultivation tips

#### 3. chatbot.py - Natural Language Processing
**Purpose**: Handles conversational queries about crops and agricultural practices

**Key Functions**:
- `get_crop_names()`: Extracts crop names for query matching
- `handle_question(message)`: Main NLP processing function

**Query Types Supported**:
- Seasonal queries: "What crops can I grow in summer?"
- Crop-specific queries: "What soil is best for tomatoes?"
- Soil-type queries: "What grows well in clay soil?"

**NLP Approach**:
- Pattern matching using regular expressions
- Keyword extraction and matching
- Context-aware response generation

#### 4. models.py - Data Models
**Purpose**: Pydantic models for type safety and data validation

**Crop Model Schema**:
```python
class Crop(BaseModel):
    name: str                           # Crop name
    temperature_range: Tuple[float, float]  # Min/max temperature (°C)
    rainfall_range: Tuple[float, float]     # Min/max rainfall (mm)
    soil_ph_range: Tuple[float, float]      # Min/max soil pH
    soil_types: List[str]                   # Compatible soil types
    season: str                             # Growing season
    tips: str                               # Cultivation advice
```

### Database Structure

#### crops.json Schema
The crop database follows this structure for each entry:

```json
{
  "name": "Crop Name",
  "temperature_range": [min_temp, max_temp],
  "rainfall_range": [min_rainfall, max_rainfall],
  "soil_ph_range": [min_ph, max_ph],
  "soil_types": ["soil_type1", "soil_type2"],
  "season": "growing_season",
  "tips": "Cultivation advice and best practices"
}
```

#### Supported Soil Types
- `loamy`: Well-draining, nutrient-rich soil
- `sandy`: Fast-draining, warm soil
- `clay`: Water-retentive, nutrient-dense soil
- `sandy loam`: Balanced drainage and nutrition
- `clay loam`: Good water retention with adequate drainage

#### Seasonal Categories
- **Spring**: March-May planting
- **Summer**: June-August growing season
- **Autumn**: September-November harvest
- **Winter**: December-February protected growing
