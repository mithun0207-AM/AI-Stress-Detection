# 🧠 StressSync
### Hybrid AI-Based Stress Detection & Management System

StressSync is a web-based stress analysis and wellness application built with **Python, Flask, and AI-based facial emotion analysis**. It combines biometric inputs, lifestyle factors, and facial emotion estimates to calculate a stress score and provide personalised wellness recommendations.

> **Note:** StressSync is an educational wellness project. Its scores and facial emotion estimates are not medical diagnoses or clinically validated stress measurements.

---

## ✨ Key Features

- **Hybrid Stress Scoring:** Calculates a stress percentage using six biometric and lifestyle factors.
- **Facial Emotion Analysis:** Uses DeepFace to estimate facial emotions from an image.
- **Automatic Mood Mapping:** Converts detected facial emotions into a mood score.
- **Live Data Simulation:** Generates sample biometric and lifestyle values for testing.
- **Stress Sub-score Breakdown:** Displays individual factor contributions.
- **Personalised Recommendations:** Provides suggestions based on the calculated stress level.
- **Relaxation Tips:** Generates stress-management tips based on the result.
- **Session Interface:** Interactive web dashboard with a responsive design.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| DeepFace | Facial emotion analysis |
| TensorFlow | Deep learning dependency |
| NumPy | Numerical processing |
| Pillow | Image processing |
| HTML | Web page structure |
| CSS | User interface styling |
| JavaScript | Frontend interactions |

## 📂 Project Structure

```text
stress-detection-v2/
│
├── app.py
├── requirements.txt
├── README.md
│
├── templates/
│   └── index.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └── js/
        └── app.js
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/mithun0207-AM/stress-detection-v2-face.git
```

### 2. Open the project directory

```bash
cd stress-detection-v2-face
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app.py
```

### 6. Open in your browser

```text
http://127.0.0.1:5000
```

**Important:** DeepFace and TensorFlow may require additional installation time and compatible Python and system versions.

## 🧬 Stress Scoring Algorithm

The application calculates a weighted stress score using six factors.

| Factor | Weight |
|---|---:|
| Heart Rate | 20% |
| Heart Rate Variability (HRV) | 25% |
| Sleep Hours | 15% |
| Mood | 20% |
| Work Hours | 10% |
| Physical Activity | 10% |
| **Total** | **100%** |

Each factor is converted into a normalised score. The weighted scores are combined to produce a final stress percentage between 0 and 100.

### Stress Classification

| Score | Classification |
|---|---|
| Below 30% | Low |
| 30–54% | Moderate |
| 55–74% | High |
| 75–100% | Critical |

## 📷 Facial Emotion Analysis

StressSync includes an optional facial emotion analysis feature.

1. The user provides an image through the application.
2. The image is processed using DeepFace when the required dependencies are available.
3. The system estimates a dominant facial emotion.
4. The emotion is mapped to a mood score.
5. The mood score can contribute to the overall stress analysis.

If DeepFace is unavailable, the application uses a randomised fallback simulation. This fallback is for demonstration only and does not analyse the actual facial expression.

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Loads the main application |
| POST | `/analyze` | Calculates the stress score |
| POST | `/face` | Performs facial emotion analysis |
| GET | `/simulate` | Generates sample biometric data |
| GET | `/face_status` | Checks DeepFace availability |

### Example Stress Analysis Request

**Endpoint:** `POST /analyze`

```json
{
  "heart_rate": 85,
  "hrv": 35,
  "sleep_hours": 6,
  "mood": 4,
  "work_hours": 10,
  "activity_minutes": 15
}
```

The API returns a stress score, classification, factor-wise scores, recommendations, and timestamp.

## 🔮 Future Enhancements

- Integration with wearable health devices.
- Real-time biometric data collection.
- Improved machine learning-based prediction.
- User authentication and personal dashboards.
- Historical stress trend visualisation.
- Database integration for persistent session history.
- More personalised wellness recommendations.

## 🔐 Privacy and Responsible Use

- Facial images should only be processed with the user's consent.
- Avoid uploading sensitive personal images.
- Facial emotion recognition can be inaccurate and should not be treated as a reliable measure of mental health.
- Do not use the application's output for medical decisions.

## 📜 License

This project is released under the MIT License.

## 👨‍💻 Developer

**MITHUN BM**

GitHub: [@mithun0207-AM](https://github.com/mithun0207-AM)

---

*StressSync: Combining AI, lifestyle insights, and technology to support everyday wellness.*
