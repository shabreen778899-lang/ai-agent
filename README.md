If you're doing a fresh Neuro-San + Ollama + Mistral setup on another Windows computer, run these commands in order.

1. Create project folder
PowerShell
mkdir C:\AI
cd C:\AI
 
2. Create virtual environment with Python 3.12
PowerShell
uv venv --python 3.12
3. Activate venv
PowerShell
.\.venv\Scripts\Activate.ps1
4. Install Neuro-San Studio
PowerShell
uv pip install neuro-san-studio
5. Install Ollama support
PowerShell
uv pip install langchain-ollama
6. Verify installation
PowerShell
ns --help
7. Install Ollama

Download and install Ollama from:

Plain Text
https://ollama.com/download
8. Pull Mistral model
PowerShell
ollama pull mistral
9. Test Mistral
PowerShell
ollama run mistral

Type:

Plain Text
hi
10. Create Neuro-San project
PowerShell
mkdir my-ns-project
cd my-ns-project
11. Create configuration folder
PowerShell
mkdir config
12. Create config\llm_config.hocon

Contents:

PowerShell
hocon isn’t fully supported. Syntax highlighting is based on PowerShell.
{
"llm_config": {
"model_name": "mistral"
}
}
13. Run Neuro-San
PowerShell
ns run
14. Open browser
Plain Text
http://localhost:4173
 
15. Test MusicNerd
Plain Text
Which band wrote Yellow Submarine?

If this is a Cognizant laptop or a locked-down machine, tell me:

Windows version
RAM size
Whether Python is already installed


Since you're a beginner, here's the complete step-by-step setup for a fresh Windows PC.

Step 1: Install Python 3.12

Download and install:

Plain Text
https://www.python.org/downloads/

During installation:

✅ Check Add Python to PATH

After installation, open PowerShell and run:

PowerShell
python --version

You should see:

Plain Text
Python 3.12.x
Step 2: Install UV

Run:

PowerShell
pip install uv

Verify:

PowerShell
uv --version
Step 3: Create Project Folder
PowerShell
mkdir C:\neuro-san
cd C:\neuro-san
Step 4: Create Virtual Environment
PowerShell
uv venv --python 3.12
Step 5: Activate Virtual Environment
PowerShell
.\.venv\Scripts\Activate.ps1

You should see:

Plain Text
(.venv)

at the beginning of the prompt.

Step 6: Install Neuro-San Studio
PowerShell
uv pip install neuro-san-studio
Step 7: Install Ollama Support
PowerShell
uv pip install langchain-ollama
Step 8: Install Ollama

Download:

Plain Text
https://ollama.com/download/windows
 

Install it normally.

Step 9: Download Mistral Model

Open PowerShell:

PowerShell
ollama pull mistral

Wait for completion.

Verify:

PowerShell
ollama list

Expected:

Plain Text
mistral:latest
Step 10: Test Mistral
PowerShell
ollama run mistral

Type:

Plain Text
hi

You should get a response.

Exit:

Plain Text
/bye
Step 11: Create Neuro-San Project
PowerShell
mkdir my-ns-project
cd my-ns-project
Step 12: Create Config Folder
PowerShell
mkdir config

Create file:

Plain Text
config\llm_config.hocon

Contents:

Plain Text
hocon isn’t fully supported. Syntax highlighting is based on Plain Text.
{
"llm_config": {
"model_name": "mistral"
}
}
Step 13: Start Neuro-San
PowerShell
ns run

Wait until you see:

Plain Text
Neuro-San server is now running
Step 14: Open Browser

Open:

Plain Text
http://localhost:4173
Step 15: Test MusicNerd

Select:

Plain Text
basic/music_nerd

Ask:

Plain Text
Who wrote Yellow Submarine?
If ns run is not found

Run:

PowerShell
python -m neuro_san_studio run

instead.

This is the full beginner-friendly setup from a clean Windows machine to a working Neuro-San + Ollama + Mistral installation.

and I can adjust the setup accordingly.
