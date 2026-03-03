Speech to Text System using Python

A simple and efficient Speech-to-Text (STT) system built using Python that converts spoken voice input into text and saves it to a file.

This project uses Google Speech Recognition API through the SpeechRecognition library.

🚀 Features

🎤 Real-time voice input through microphone

📝 Converts speech to text

💾 Saves recognized text into a file

🔄 Continuous listening mode

🛑 Exit command ("exit" to stop)

⚙️ Error handling for noise & connection issues

🛠️ Technologies Used

Python 3.x

SpeechRecognition

PyAudio

Google Speech Recognition API

📦 Installation
1️⃣ Clone the Repository
git clone https://github.com/your-username/speech-to-text.git
cd speech-to-text
2️⃣ Install Required Libraries
pip install -r requirements.txt

If installing manually:

pip install SpeechRecognition pyaudio
⚠️ PyAudio Installation Issue (Windows)

If you get this error:

Microsoft Visual C++ 14.0 is required

Download the precompiled wheel from:

https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio

Then install:

pip install PyAudio-0.2.14-cp39-cp39-win_amd64.whl
▶️ How to Run
python main.py

The system will:

Start listening through microphone

Convert your speech to text

Display it on screen

Save it to output.txt

Stop when you say "exit"

📁 Project Structure
speech-to-text/
│
├── main.py
├── output.txt
├── requirements.txt
└── README.md
🧠 How It Works

Microphone captures voice input

Audio is converted into digital format

Google Speech Recognition API processes audio

Text output is returned

Text is saved with timestamp

📌 Example Output
🎤 Listening...
📝 You said: hello this is my speech to text project
🔒 Limitations

Requires internet connection (uses Google API)

Background noise may reduce accuracy

Works best in quiet environment

🚀 Future Improvements

Add GUI using tkinter

Add multilingual support

Add offline speech recognition

Add real-time subtitles

Integrate AI chatbot

Convert to .exe file

👨‍💻 Author

Developed as a Python Mini Project for learning Speech Recognition.
