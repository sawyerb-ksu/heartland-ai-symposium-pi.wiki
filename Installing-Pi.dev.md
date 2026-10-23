## Installation
[Pi Documentation](pi.dev/docs/latest)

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

##### Library GPT
1. Open models.json in
C:\Users\username\.pi\agent
(create it if Pi didn't)
2. Paste in the JSON on the right
3. Go to gpt.lib.k-state.edu
4. Settings › Profile › Account › API keys › Show
5. Copy your key into "apiKey"

```json
{
  "providers": {
    "librarygpt": {
      "api": "openai-completions",
      "apiKey": "YourAPIKeyWithTheQuotationMarks",
      "baseUrl": "https://gpt.lib.k-state.edu/api",
      "models": [
        {
          "_launch": true,
          "contextWindow": 393216,
          "id": "qwen3.8:27b-q8_0",
          "input": ["text", "image"],
          "reasoning": true
        }
      ]
    }
  }
}
```
##### Ollama LLM
1. Download Ollama for Windows, or install it with PowerShell:
```powershell
irm https://ollama.com/install.ps1 | iex
```
2. Once Ollama is installed, install a model:
```powershell
ollama pull gemma4:e2b-it-qat
```
3. With the model installed, launch Pi on it:
```powershell
ollama launch pi --model gemma4:e2b-it-qat
```

```json
{
  "providers": {
    "ollama": {
      "api": "openai-completions",
      "apiKey": "ollama",
      "baseUrl": "https//127.9.9.1:11434/v1",
      "models": [
        {
          "_launch": true,
          "contextWindow": 131072,
          "id": "gemma4:e2b-it-qat",
          "input": [
            "text",
            "image"
            ],
          "reasoning": true
        }
      ]
    }
  }
}
```