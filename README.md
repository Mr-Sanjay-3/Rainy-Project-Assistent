# 🧠 Mobile Hybrid AI Agent System

A sophisticated on-device AI agent system that combines LLM-based planning with tool execution for mobile devices running Android/Termux.

## 🎯 System Overview

This is **not** a chatbot, voice assistant, or single-purpose app. It's a **distributed intelligent system with modular agents** that can:

- 🧠 **Think** - Understand user intent using LLM reasoning
- 🧭 **Plan** - Generate structured execution plans dynamically  
- 🔧 **Execute** - Use tools to perform real device actions
- 📦 **Learn** - Store preferences and improve over time

## ⚙️ Architecture

```
User Input
   ↓
🧠 LLM Brain (llama.cpp)
   ↓
🧭 Agent Planner (Neuro System)
   ↓
🔧 Tool Router (hybrid tools)
   ↓
📦 Execution Layer (Android/Termux)
   ↓
📤 Response + Memory update
```

### Core Components

1. **LLM Brain** (`brain/llm.py`) - Uses llama.cpp for on-device inference
2. **Neuro System** (`neuro/`) - Planning and execution coordination
3. **Tool Registry** (`tools/`) - Modular tool system with schemas
4. **Memory System** (`memory/`) - Persistent learning and preferences
5. **Main Agent** (`main.py`) - System coordinator

## 🚀 Quick Start

### Prerequisites

- Android device with Termux installed
- Python 3.8+ 
- llama.cpp (optional, for full AI capabilities)

### Installation

1. **Clone and setup:**
```bash
git clone <repository>
cd Assistent
pip install -r requirements.txt
```

2. **Install llama.cpp (optional but recommended):**
```bash
pkg install git cmake make clang
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make
```

3. **Download a model (optional):**
```bash
# Create models directory
mkdir -p ~/models
# Download a compatible model (example URL)
wget -O ~/models/llama-3.2-3b-instruct.gguf <model-url>
```

### Usage

#### Interactive Mode (Recommended)
```bash
python main.py --interactive
```

#### Single Request
```bash
python main.py --request "install good music app and play calm songs"
```

#### With Custom Model
```bash
python main.py --model /path/to/model.gguf --interactive
```

## 🛠️ Available Tools

### 🔍 Search Tool
Search web, apps, or local files
```python
# Example usage
"search for weather apps"
"find local music files"
```

### 📱 Apps Tool
Install, launch, manage Android apps
```python
# Example usage  
"install spotify"
"launch camera app"
"list installed apps"
```

### 🎵 Music Tool
Control music playback and playlists
```python
# Example usage
"play calm music"
"pause music"
"next track"
```

### ⚙️ System Tool
Execute system commands and settings
```python
# Example usage
"set brightness to 150"
"turn on wifi"
"show system information"
```

### 💬 Chat Tool
Handle conversational responses
```python
# Example usage
"tell me about the weather"
```

## 📋 Example Interactions

### Complex Multi-Step Request
```
User: "install good music app and play calm songs"

AI Plan:
1. Search for best music apps
2. Install top-rated music app  
3. Launch music app
4. Play calm playlist

Execution: ✅ All steps completed successfully
Result: Music app installed with calm music playing
```

### System Control
```
User: "set brightness to 150 and turn off wifi"

AI Plan:
1. Set system brightness to 150
2. Disable WiFi

Execution: ✅ All steps completed successfully  
Result: Brightness set to 150, WiFi disabled
```

## 🧠 Memory & Learning

The system learns from your interactions:

- **Preferences** - Stores your preferred settings
- **App Usage** - Tracks which apps you use most
- **Action History** - Remembers past requests and results
- **Feedback Learning** - Improves from your feedback

### Memory Commands
```bash
memory  # Show memory statistics
status  # Show system status including memory
```

## 🔧 Configuration

### Model Configuration
The system automatically looks for models in:
- `~/models/llama-3.2-3b-instruct.gguf`
- `./models/llama-3.2-3b-instruct.gguf`  
- `/sdcard/models/llama-3.2-3b-instruct.gguf`

### Database Location
Memory database stored at: `~/.agent_memory.db`

## 🛡️ Security

- **Command filtering** - Blocks dangerous system commands
- **Parameter validation** - Validates all tool inputs
- **Sandboxed execution** - Limited permissions for tools
- **Memory encryption** - Secure storage of preferences

## 📱 Android Integration

### Required Permissions
Ensure Termux has these permissions:
- Storage access (for file operations)
- Network access (for web search)
- System settings (for device control)

### Termux Packages
```bash
pkg update && pkg upgrade
pkg install python curl git wget termux-api
```

## 🔄 Development

### Adding New Tools

1. Create tool class inheriting from `BaseTool`
2. Define schema and capabilities
3. Implement `execute()` method
4. Register in `tools/__init__.py`

Example:
```python
class MyTool(BaseTool):
    def _define_schema(self) -> ToolSchema:
        return ToolSchema(
            name="mytool",
            description="My custom tool",
            parameters={...},
            capabilities=[...]
        )
    
    def execute(self, parameters):
        # Implementation here
        return {"success": True, "result": "..."}
```

### Testing
```bash
python main.py --request "test system information"
```

## 🐛 Troubleshooting

### Common Issues

**LLM not working:**
- Install llama.cpp
- Download compatible model
- Check model path

**Tools failing:**
- Check Termux permissions
- Install required packages: `pkg install termux-api`
- Verify Android system access

**Memory issues:**
- Check database permissions
- Ensure sufficient storage space

### Debug Mode
```bash
python main.py --request "debug info" --interactive
```

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Make your changes
4. Test thoroughly
5. Submit pull request

## 📞 Support

For issues and questions:
- Check troubleshooting section
- Review example interactions  
- Test with simple requests first

---

**Built with ❤️ for on-device AI intelligence**
# Rainy-Project-Assistent
# Rainy-Project-Assistent
