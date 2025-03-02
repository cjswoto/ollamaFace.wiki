SLACKER IT OllamaFace
Welcome to the OllamaFace application Wiki! OllamaFace is a container/parent application that integrates multiple sub‑applications for local AI interaction. It bundles a setup and configuration wizard (renamed as "Home Config") and an interactive chat interface (OllamaGUI) in one dynamic, responsive window. The application features a splash screen on startup, dynamic resizing, and comprehensive logging of all major steps to a log file.

Table of Contents
[Overview](https://github.com/cjswoto/ollamaFace/wiki/_new#overview)
[Features](https://github.com/cjswoto/ollamaFace/wiki/_new#features)
[Requirements](https://github.com/cjswoto/ollamaFace/wiki/_new#requirements)
[Installation](https://github.com/cjswoto/ollamaFace/wiki/_new#installation)
[Usage](https://github.com/cjswoto/ollamaFace/wiki/_new#usage)
[Configuration](https://github.com/cjswoto/ollamaFace/wiki/_new#configuration)
[Troubleshooting](https://github.com/cjswoto/ollamaFace/wiki/_new#troubleshooting)
[Contributing](https://github.com/cjswoto/ollamaFace/wiki/_new#contributing)
[License](https://github.com/cjswoto/ollamaFace/wiki/_new#license)
Overview
OllamaFace is designed to serve as a central hub for local language model interactions. It provides:

Splash Screen and Branding: A splash screen that displays company logos (using two images) during application startup.
Tabbed Interface: A Notebook interface with two primary tabs:
Home Config: This tab (formerly the setup wizard) provides a step‑by‑step configuration process that automatically displays system prerequisites and installation status.
OllamaGUI: An interactive chat interface for communicating with local language models.
Dynamic Resizing: The entire application window is dynamically resizable, ensuring that content such as model lists, installation status, and chat logs are fully visible.
Logging: All key steps are logged to a file (ollamaface_main.log), so you can audit actions and diagnose issues without relying on console output.
Features
Integrated Setup Wizard ("Home Config")

Displays system information (OS, CPU architecture, available RAM, and disk space).
Checks prerequisites and verifies the installation of Ollama.
Provides installation and service startup actions if needed.
Automatically shows installation status and required actions without extra clicks.
OllamaGUI Chat Interface

Enables local LLM interaction using Ollama.
Supports web search integration (via DuckDuckGo and Google) to augment user queries.
Manages conversation history and session export/import.
Splash Screen & Application Icon

Shows a branded splash screen on launch.
Uses an icon image for the main application window.
Responsive Design

Uses ttkbootstrap to provide a modern look and feel.
Dynamic layout ensures that UI elements resize and adjust to the window size.
Comprehensive Logging

Logs every major step to ollamaface_main.log for easy troubleshooting and auditing.
Requirements
Before running OllamaFace, ensure your system has the following:

Python 3.6+
The following Python packages:
ttkbootstrap
Pillow
requests
duckduckgo_search (optional, for web search functionality)
Use the following pip commands to install these dependencies:

bash
Copy
pip install ttkbootstrap
pip install Pillow
pip install requests
pip install duckduckgo_search
Installation
Clone the Repository:

bash
Copy
git clone https://github.com/your_username/your_repo.git
cd your_repo
Set Up a Virtual Environment (Optional but Recommended):

bash
Copy
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
Install the Dependencies:

bash
Copy
pip install -r requirements.txt
Alternatively, install them one by one using the commands listed in the [Requirements](https://github.com/cjswoto/ollamaFace/wiki/_new#requirements) section.

Organize Resources:

Ensure that your image files (e.g. Icon.png and slackITPro.png) are placed in a folder named resources at the same level as main.py.

Usage
To launch the application:

Run the main.py script:

bash
Copy
python main.py
Splash Screen:
When the application starts, a splash screen will appear for a few seconds (default is 5 seconds, adjustable in the code).

Tabbed Interface:
After the splash screen, the main window will display two tabs:

Home Config: Shows system prerequisites and installation status automatically. If installation or startup is required, appropriate buttons will be displayed.
OllamaGUI: Provides an interactive chat interface with local LLM capabilities.
Dynamic Resizing:
The window and its contents are dynamically resizable. All model lists, logs, and installation statuses will adjust as you resize the window.

Logging:
All major application steps are logged to ollamaface_main.log for troubleshooting.

Configuration
Splash Screen Duration:
Adjust the duration by changing the splash_duration_ms variable in the show_splash_screen() method.

Window Icon:
The application icon is loaded from resources/Icon.png. To change it, replace this image with your preferred icon or update the file path.

Sub-Application Behavior:

The Home Config tab is based on the OllamaSetupWizard class (renamed in the tab as "Home Config").
The OllamaGUI tab is based on the OllamaGUI class.
If you need to change behavior, modify the corresponding Python files.
Troubleshooting
Splash Screen Issues:
If the splash screen does not appear or the images do not load:

Check the file paths in the code.
Verify that the images exist in the resources folder.
Review ollamaface_main.log for any error messages regarding image loading.
Icon Not Loading:
If you see an error like "Could not load icon":

Ensure the icon file exists at the specified path.
Confirm that the file format is supported by Tkinter (typically PNG on most systems).
Dynamic Resizing:
If UI elements do not resize as expected:

Ensure that widgets are packed with fill="both" and expand=True.
Verify that your sub-application modules also use dynamic layout techniques.
Logging:
Check the ollamaface_main.log file in the repository root for detailed logs.

Contributing
Contributions are welcome! If you have suggestions, bug fixes, or improvements:

Fork the repository.
Create a new branch for your feature or bugfix.
Submit a pull request describing your changes.
Please adhere to the repository's coding standards and include tests if applicable.

License
This project is licensed under the [MIT License](https://github.com/cjswoto/ollamaFace/wiki/LICENSE).