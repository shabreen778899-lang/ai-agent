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

and I can adjust the setup accordingly.
