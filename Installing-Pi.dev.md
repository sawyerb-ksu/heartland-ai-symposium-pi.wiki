## Installation
[Pi Documentation](https://pi.dev/)

### PowerShell Installation
1. Open Windows PowerShell and run the installer:
```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```
2. Pi needs Node.js 22.19.0 or newer and npm. If they're missing, the installer asks to install them.
3. Restart the terminal and run pi. Still not found? Update PATH:
```powershell
$env:PATH = "C:\Users\username\AppData\Local\pi-node\current;$env:PATH"
```
4. Pi's config lives in `C:\Users\username\.pi\agent`
> * auth.json
> * models.json
> * settings.json

#### Adding a Provider (LLM)

##### Ollama LLM
[Ollama Documentation](https://docs.ollama.com/quickstart)
1. Download Ollama for Windows, or install it with PowerShell:
```powershell
irm https://ollama.com/install.ps1 | iex
```
2. Once Ollama is installed, install a model:
```powershell
ollama pull lfm3:latest
```
3. With the model installed, launch Pi with the model:

[Pi - Ollama Integration](https://docs.ollama.com/integrations/pi) 
```powershell
ollama launch pi --model lfm3:latest
```

```json
{
  "providers": {
    "ollama": {
      "api": "openai-completions",
      "apiKey": "ollama",
      "baseUrl": "http://localhost:11434/v1",
      "models": [
        {
          "id": "lfm3:latest",
          "input": [
            "text",
            "image"
            ]
        }
      ]
    }
  }
}
```

##### Library GPT
1. Open models.json in
C:\Users\username\.pi\agent
(create it if Pi didn't)
2. Paste in the JSON on the right
3. Go to [gpt.lib.k-state.edu](https://gpt.lib.k-state.edu/) (K-State Affiliated Users will only have access to this Open WebUI interface)
4. Settings › Profile › Account › API keys › Show
5. Copy your key into "apiKey" (Workshop Attendees will be provide with a temporary API Key)

```json
{
  "providers": {
    "librarygpt": {
      "api": "openai-completions",
      "apiKey": "ReplaceYourAPIKeyWithinTheQuotationMarks",
      "baseUrl": "https://gpt.lib.k-state.edu/api",
      "models": [
        {
          "contextWindow": 262144,
          "id": "qwen3.8:27b-q8_0",
          "input": ["text", "image"]
        }
      ]
    }
  }
}
```