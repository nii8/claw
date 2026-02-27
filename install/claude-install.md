# Claude 安装步骤

```bash
npm install -g @anthropic-ai/claude-code
vim ~/.claude-code-router/config.json
'''
{
  "LOG": true,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "deepseek",
      "api_base_url": "https://api.deepseek.com/chat/completions",
      "api_key": "sk-***",
      "models": ["deepseek-chat"],
      "transformer": {
        "use": ["deepseek"],
        "deepseek-chat": {
          "use": ["tooluse"]
        }
      }
    }
  ],
  "Router": {
    "default": "deepseek,deepseek-chat",
    "think": "deepseek,deepseek-chat"
  }
}


'''
npm install -g @musistudio/claude-code-router

claude plugin marketplace add anthropics/knowledge-work-plugins
/plugin install {plugin-name}@claude-plugin-directory
```

11个插件分别安装
