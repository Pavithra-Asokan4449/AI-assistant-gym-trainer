## 🚀 How to Run the Project Locally

Follow these steps to run the AI Assistant Gym Trainer on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Pavithra-Asokan4449/AI-assistant-gym-trainer.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-assistant-gym-trainer
```

### 3. Create a Virtual Environment

Make sure Python 3.11 is installed.

**Windows:**

```bash
py -3.11 -m venv .venv
```

Activate the environment:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory and add your Groq API key if you are using the AI coaching features.

```env
GROQ_API_KEY=your_groq_api_key
```

Replace `your_groq_api_key` with your actual API key.

**Note:** Never upload your API key or `.env` file to GitHub.

### 6. Run the Application

Start the Streamlit application:

```bash
python -m streamlit run main.py
```

### 7. Open the Application

Once the application starts, open the following URL in your browser:

```text
http://localhost:8501
```

Allow camera access when prompted to use the real-time exercise detection and posture analysis features.
