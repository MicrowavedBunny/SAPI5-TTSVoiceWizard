# Mike Voice TTS Server (SAPI5 via Balabolka)

## 🎙️ Project Overview

This is a Python-based Flask server designed to provide a legacy Text-to-Speech (TTS) voice—specifically the **AT&T Natural Voices Mike** (or any other SAPI5 voice installed on your system)—via an HTTP API.

This server is configured to work as a **custom TTS server endpoint** for applications like the VRC-TTS-Voice-Wizard. It mimics the required behavior by:

1.  Executing the Balabolka Command Line Utility (`balcon.exe`) to generate the audio.
2.  Saving the resulting audio file locally (`output/output.wav`).
3.  Returning the file's binary content as a **Base64 encoded string** in the HTTP response.

## ⚙️ Prerequisites

This server is designed for use on a **Windows** operating system due to its reliance on the SAPI5 framework and the Balabolka utility.

1.  [**Python 3.x**](https://www.python.org/downloads/)
2.  [**Mike Voice Installation:**](https://archive.org/details/att-natural-mike-american-english-16khz) The AT&T Natural Voices Mike (or similar SAPI5 voice) must be installed on your Windows system.
3.  [**Balabolka Command Line Utility:**](https://www.cross-plus-a.com/bconsole.htm) You must download the standalone `balcon.exe` utility.
    * Place `balcon.exe` in the root directory of this project.

## 🚀 Setup & Installation

### 1. Download and Place Balabolka Command Line Utility (`balcon.exe`)

This is the only external executable required for the server.

1.  **Download:** Download the [**Command Line Utility**](https://www.cross-plus-a.com/bconsole.htm). from the official Balabolka website.
2.  **Extract in Project Path:** Unzip the downloaded file directly into the root directory of this project (the same folder where `SAPI5-TTSVoiceWizard.py` is located). It will contain the executable `balcon.exe`.

*If you follow this step, ensure the `BALCON_PATH` in the script remains set to `BALCON_PATH = "balcon.exe"`.*

### 2. Install Python Dependencies

Create a virtual environment (recommended) and install the necessary packages using the `requirements.txt` file:

```bash
# Create and activate environment (Windows)
python -m venv venv
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Configure the Server

Open the main script (`SAPI5-TTSVoiceWizard.py`) and verify the configuration variables at the top of the file:

```python
BALCON_PATH = "balcon.exe"  # Make sure this path is correct
VOICE_NAME = "Mike 16"      # **CRITICAL:** Must match the exact SAPI5 name
OUTPUT_DIR = "output"
```

If the installed voice name is slightly different (e.g., "Mike (AT&T)"), you must update the VOICE_NAME variable accordingly.

## ▶️ Running the Server

Run the start.bat file or Start the Flask server from your terminal:

```bash
python SAPI5-TTSVoiceWizard.py
```
The server will start and be accessible at: `http://127.0.0.1:8124/.`

**To use with TTS Voice Wizard - Select and use the Locally Hosted TTS Method in TTS Voice Wizard.**

## 💻 API Endpoint Usage

The server exposes a single `GET` endpoint and expects the entire text to be spoken to be the query key.

### Endpoint

| Method | URL Structure | Description |
| :--- | :--- | :--- |
| `GET` | `http://127.0.0.1:8124/synthesize/?Your%20Text%20Here` | Synthesizes the URL-encoded text. |

### Example Request

If you want the server to speak "Hello Mike, this is a test.", the request URL is:

http://127.0.0.1:8124/synthesize/?Hello%20Mike%2C%20this%20is%20a%20test.

### Output

The server response body will contain a long string of **Base64-encoded audio data**.

## 📦 Dependencies

The Python packages required for this project are:

```text
Flask
flask-cors
```

## 🛑 Troubleshooting

| Issue | Possible Cause | Solution |
| :--- | :--- | :--- |
| **`FileNotFoundError: balcon.exe`** | The utility is not in the correct location. | Place `balcon.exe` in the root directory or update `BALCON_PATH` in the script. |
| **`Balabolka synthesis failed`** | Voice name is incorrect or Mike is not installed. | Check your system's SAPI5 settings. Verify the `VOICE_NAME` in the script matches the exact name Balabolka uses. |
| **Connection Refused** | The server is not running or the port is blocked. | Ensure the script is running without errors and no other application is using port `8124`. |