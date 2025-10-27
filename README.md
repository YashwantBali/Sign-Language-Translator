# Sign Language to Text and Speech Conversion

A deep learning-based application that recognizes sign language gestures from webcam images and converts them to text and speech. The system also integrates with an AI chatbot for interactive conversations.

---

## Features

- Real-time sign language recognition using webcam and CNN model
- Converts recognized signs to both text and speech
- AI chatbot integration for natural language interaction
- User-friendly GUI with Tkinter

---

## Technologies Used

- Python
- OpenCV
- Keras
- cvzone
- Tkinter
- AssemblyAI API (for speech-to-text)
- pyttsx3 (for text-to-speech)
- Groq LLM API (for chatbot)

---

## Getting Started

### Prerequisites

- Python 3.8+
- Webcam

### Installation

1. Clone the repository:
    ```sh
    git clone https://github.com/your-repo-link.git
    cd Sign-Language-To-Text-and-Speech-Conversion-master
    ```

2. Install dependencies:
    ```sh
    pip install -r requirements.txt
    ```

3. Download or train the CNN model and place it in the project directory.

---

## Usage

1. Run the main application:
    ```sh
    python final_pred.py
    ```

2. Use your webcam to show sign language gestures. The recognized letter will appear in the GUI and be spoken aloud.

3. Use the speech-to-text button to input voice, which will be transcribed and sent to the chatbot.

---

## Example

```python
from keras.models import load_model
import cv2
import numpy as np

model = load_model('cnn8grps_rad1_model.h5')
img = cv2.imread('your_hand_image.jpg')
img = cv2.resize(img, (400, 400))
img = img.reshape(1, 400, 400, 3)
pred = model.predict(img)
predicted_class = np.argmax(pred, axis=1)
print("Predicted class:", predicted_class)
```

---

## Limitations

- Only recognizes single alphabet gestures (not full sentences)
- Performance may vary with lighting, background, and hand position

---

## License

Apache-2.0

---

## Contact

For questions or support, contact [Harshanth R, harshanthravichandiran@gmail.com]