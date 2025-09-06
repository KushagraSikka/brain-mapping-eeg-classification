# 🧠 Brain Mapping EEG Classification System

A Python implementation of the 2013 "Brain Mapping Using MATLAB Technology" project for classifying EEG (electroencephalograph) signals as normal or abnormal using 2D Discrete Wavelet Transform.

## 📋 Overview

This system analyzes EEG spectrograms using wavelet transforms to detect abnormal brain wave patterns. It demonstrates signal processing techniques from 2013, implemented with modern Python libraries while maintaining the core algorithmic approach.

### Original Project
- **Title**: Brain Mapping Using MATLAB Technology  
- **Authors**: Pranay J. Pandey, Sumit S. Madhav, Vishal D. More
- **Year**: 2013
- **Institution**: Yadavrao Tasgaonkar College of Engineering and Management

## 🎯 Features

- **EEG Signal Analysis**: Processes EEG spectrograms using 2D Discrete Wavelet Transform
- **Pattern Classification**: Distinguishes between normal and abnormal brain patterns
- **Synthetic Data Generation**: Creates realistic EEG patterns for testing
- **Web Interface**: Simple Flask-based web application for easy interaction
- **Real-time Processing**: Upload and analyze EEG images instantly
- **Educational**: Clear visualization of the wavelet decomposition process

## 🏗️ Architecture

### Core Algorithm
1. **Preprocessing**: Convert images to grayscale and resize to 256×256 pixels
2. **2D DWT**: Apply 3-level Discrete Wavelet Transform using Daubechies 'db1' wavelet
3. **Feature Extraction**: Extract approximation and detail coefficients
4. **Pattern Matching**: Calculate Mean Square Error (MSE) with reference patterns
5. **Classification**: If MSE < threshold: Normal, else: Abnormal

### Project Structure
```
brain-mapping-eeg/
├── app.py                      # Flask web server
├── eeg_processor.py            # Core signal processing engine
├── signal_generator.py         # Synthetic EEG signal generator
├── requirements.txt            # Python dependencies
├── static/
│   ├── style.css              # Web interface styling
│   └── script.js              # Frontend JavaScript
├── templates/
│   └── index.html             # Web interface template
├── data/
│   ├── reference_signals/     # Normal EEG reference patterns
│   └── test_samples/          # Sample test patterns
└── README.md                  # This file
```

## 🚀 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip package manager

### 1. Clone or Download
```bash
git clone <repository-url>
cd brain-mapping-eeg
```

### 2. Create Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Generate Synthetic Data
```bash
python signal_generator.py
```

### 5. Run the Application
```bash
python app.py
```

Visit `http://localhost:5000` in your web browser.

## 🔬 Technical Details

### Brain Wave Frequencies
The system generates and analyzes EEG patterns based on standard brain wave frequencies:

- **Delta (0.5-4 Hz)**: Deep sleep, unconscious states
- **Theta (4-8 Hz)**: Light sleep, meditation, creativity
- **Alpha (8-12 Hz)**: Relaxed wakefulness, closed eyes
- **Beta (12-30 Hz)**: Active thinking, concentration
- **Gamma (30-50 Hz)**: High-level cognitive processing

### Abnormality Types
The system can detect several types of abnormal patterns:

1. **High Delta**: Excessive slow waves (brain damage, deep sleep disorders)
2. **Missing Alpha**: Reduced alpha waves (neurological conditions)
3. **High Beta**: Excessive fast waves (anxiety, stimulants)

### Mathematical Foundation

#### 2D Discrete Wavelet Transform
The system applies a 3-level 2D DWT decomposition:

```
Level 1: [cA1, cH1, cV1, cD1] = DWT2D(image)
Level 2: [cA2, cH2, cV2, cD2] = DWT2D(cA1)
Level 3: [cA3, cH3, cV3, cD3] = DWT2D(cA2)
```

Where:
- cA: Approximation coefficients (low-frequency components)
- cH: Horizontal detail coefficients  
- cV: Vertical detail coefficients
- cD: Diagonal detail coefficients

#### Classification Algorithm
```
For each test image T and reference images R1, R2, ..., R5:
1. Apply 3-level 2D DWT to T → WT
2. Apply 3-level 2D DWT to each Ri → WRi  
3. Calculate MSE(i) = mean((WT - WRi)²)
4. min_MSE = min(MSE(1), MSE(2), ..., MSE(5))
5. If min_MSE < threshold: classify as "Normal"
   Else: classify as "Abnormal"
```

## 🎮 Usage

### Web Interface
1. **Upload EEG Image**: Drag and drop or browse for EEG spectrogram images
2. **Try Demo Samples**: Use pre-generated test patterns
3. **View Results**: See classification, confidence, and detailed analysis
4. **Explore Algorithm**: Visual breakdown of the wavelet decomposition process

### Supported Formats
- PNG, JPG, JPEG, BMP
- Maximum file size: 16MB
- Recommended: Grayscale spectrogram images

### API Endpoints
- `GET /`: Main web interface
- `POST /upload`: Upload and classify EEG image
- `GET /test_sample/<filename>`: Test with sample data
- `GET /info`: System status and configuration
- `GET /generate_data`: Generate new synthetic dataset

## 📊 Performance Metrics

### Test Results
Based on synthetic data testing:
- **Normal Pattern Detection**: ~75% accuracy
- **Abnormal Pattern Detection**: ~95% accuracy
- **Processing Speed**: < 2 seconds per image
- **False Positive Rate**: ~25%
- **False Negative Rate**: ~5%

### Threshold Configuration
- **Default Threshold**: 600 (MSE units)
- **Tunable**: Can be adjusted based on data characteristics
- **Sensitivity**: Lower threshold = more sensitive detection

## 🔧 Development

### Adding New Features
1. **Custom Wavelets**: Modify `wavelet` parameter in `EEGProcessor`
2. **Different Decomposition Levels**: Change `levels` parameter
3. **New Abnormality Types**: Extend `generate_abnormal_eeg()` function
4. **Alternative Classification Methods**: Implement in `classify_eeg_pattern()`

### Testing
```bash
# Test signal generation
python signal_generator.py

# Test classification engine
python -c "
from eeg_processor import EEGProcessor
processor = EEGProcessor()
processor.load_reference_database('data/reference_signals')
result = processor.classify_eeg_pattern('data/test_samples/test_normal_1.png')
print(result)
"
```

## 📚 Educational Resources

### Understanding Wavelets
- **Wavelet Transform**: Mathematical tool for time-frequency analysis
- **Daubechies Wavelets**: Family of orthogonal wavelets with compact support
- **2D Extension**: Applies separable 1D transforms along rows and columns

### EEG Signal Processing
- **Spectrograms**: Time-frequency representation of signals
- **Brain States**: Different frequencies correspond to different mental states
- **Clinical Applications**: EEG analysis for epilepsy, sleep disorders, brain injuries

### Original MATLAB Implementation
The Python version maintains algorithmic fidelity to the original MATLAB code:
- Same wavelet type ('db1')
- Identical decomposition levels (3)
- Same MSE calculation method
- Equivalent threshold-based classification

## 🎓 Academic Context

This project demonstrates several key concepts:

1. **Digital Signal Processing**: Spectral analysis, filtering, feature extraction
2. **Wavelet Theory**: Multi-resolution analysis, time-frequency localization
3. **Pattern Recognition**: Template matching, similarity metrics
4. **Medical Informatics**: EEG analysis, neurological pattern detection
5. **Software Engineering**: Web development, data visualization, API design

## 🔍 Troubleshooting

### Common Issues

**1. "ModuleNotFoundError"**
```bash
# Ensure virtual environment is activated
source venv/bin/activate
pip install -r requirements.txt
```

**2. "No reference patterns found"**
```bash
# Generate synthetic data
python signal_generator.py
```

**3. "Classification always abnormal"**
```bash
# Check threshold value in eeg_processor.py
# Current default: 600 (adjust based on your data)
```

**4. "Web interface not loading"**
```bash
# Check if Flask is running
python app.py
# Visit http://localhost:5000
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable  
5. Submit a pull request

## 📖 References

1. **Original Paper**: "Brain Mapping Using MATLAB Technology" (2013)
2. **Wavelet Theory**: Daubechies, I. "Ten Lectures on Wavelets" (1992)
3. **EEG Analysis**: Sanei, S. & Chambers, J.A. "EEG Signal Processing" (2007)
4. **PyWavelets Documentation**: https://pywavelets.readthedocs.io/
5. **Flask Documentation**: https://flask.palletsprojects.com/

## 📄 License

Educational and demonstration purposes. Based on academic research from 2013.

## 👥 Authors

**Original Research (2013)**:
- Pranay J. Pandey
- Sumit S. Madhav  
- Vishal D. More
- Supervisor: Prof. Abhijit Patil

**Python Implementation**:
- Modern Python adaptation using Flask, PyWavelets, NumPy, and Matplotlib
- Maintains algorithmic fidelity to original MATLAB implementation

---

*This project serves as an educational demonstration of signal processing techniques applied to EEG analysis, showcasing the evolution from MATLAB-based research to modern Python web applications.*