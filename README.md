# TaskDecomposer

TaskDecomposer takes any complex goal and breaks it into an actionable task tree with dependencies, time estimates, and priority scores. Powered by Xiaomi MiMo V2.5 Pro for intelligent task analysis and planning.

## Features

- **Goal Decomposition**
- **Dependency Mapping**
- **Time Estimation**
- **Priority Scoring**
- **Task Tree Export**

## Tech Stack

- **Backend**: Python 3 + Flask
- **AI Model**: Xiaomi MiMo V2.5 Pro
- **Frontend**: Tailwind CSS
- **Deployment**: Vercel

## Local Development

```bash
pip install -r requirements.txt
python api/index.py
```

## API

```
POST /api/generate
Content-Type: application/json

{
  "input": "Your message here"
}
```

## Environment Variables

```
MIMO_API_KEY=your_key
MIMO_BASE_URL=https://llm.tbuglabs.com/v1
MIMO_MODEL=mimo/mimo-v2.5
```

## License

MIT
