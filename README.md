# Spring Boot ChatBot Application

A Spring Boot application that integrates with OpenAI's GPT API to provide chat functionality.

## 🚀 Features

- **RESTful API**: Simple POST endpoint for chat interactions
- **OpenAI Integration**: Uses Spring AI framework for seamless OpenAI integration
- **Spring Boot 3.3.0**: Built with the latest Spring Boot version
- **Java 17**: Modern Java features and performance

## 📋 Prerequisites

- **Java 17** or higher
- **Maven 3.6** or higher
- **OpenAI API Key** (for real AI responses)

## 🛠️ Installation & Setup

### 1. Clone/Download the Project
```bash
git clone <repository-url>
cd chatBot
```

### 2. Configure OpenAI API Key

#### Option A: Environment Variable (Recommended)
```bash
# Windows PowerShell
$env:OPENAI_API_KEY="your-openai-api-key-here"

# Windows Command Prompt
set OPENAI_API_KEY=your-openai-api-key-here

# Linux/Mac
export OPENAI_API_KEY="your-openai-api-key-here"
```

#### Option B: Application Properties
Edit `src/main/resources/application.properties`:
```properties
spring.ai.openai.api-key=your-actual-openai-api-key-here
```

### 3. Build and Run
```bash
# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

Or run directly from your IDE using the green play button next to `ChatBotApplication.java`.

## 📡 API Endpoints

### Main Chat Endpoint
```http
POST http://localhost:8080/api/chat
Content-Type: text/plain

Hello, how are you?
```

**Response** (with valid API key):
```json
"Hello! I'm doing well, thank you for asking. How can I assist you today?"
```

## 🔧 Configuration

### Application Properties (`application.properties`)
```properties
# Server Configuration
server.port=8080

# OpenAI Configuration
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.options.model=gpt-3.5-turbo
spring.ai.openai.chat.options.temperature=0.7

# Logging
logging.level.org.springframework.ai=DEBUG
logging.level.com.siddardha=DEBUG
```

## 🏗️ Project Structure

```
src/main/java/com/siddardha/chatBot/
├── ChatBotApplication.java          # Main application class
├── ChatController.java              # REST controller for chat endpoints
├── config/
    └── ChatConfig.java             # ChatClient bean configuration


src/main/resources/
└── application.properties           # Application configuration
```

## 🧪 Testing the Application

### Using curl
```bash
# Test with real OpenAI (requires API key)
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: text/plain" \
  -d "Hello, tell me a joke"

# Test with mock service (always works)
curl -X POST http://localhost:8080/api/chat/mock \
  -H "Content-Type: text/plain" \
  -d "What's the weather like?"
```

### Using Postman
1. Create a new POST request
2. URL: `http://localhost:8080/api/chat`
3. Headers: `Content-Type: text/plain`
4. Body: Select "raw" and enter your message

## 🔍 Troubleshooting


### Application Won't Start
1. **Check Java Version**: Ensure you're using Java 23+
2. **Maven Dependencies**: Run `mvn clean install` to refresh dependencies
3. **Port Conflicts**: Change `server.port` in `application.properties`

### API Key Issues
1. **Environment Variable**: Ensure `OPENAI_API_KEY` is set
2. **API Key Valid**: Check your OpenAI dashboard for active API keys
3. **Usage Limits**: Verify you haven't exceeded OpenAI usage limits

## 📚 Technologies Used

- **Spring Boot 3.3.0** - Application framework
- **Spring AI 1.0.0-M1** - AI integration framework
- **Spring Web** - REST API capabilities
- **OpenAI GPT API** - AI chat functionality
- **Maven** - Dependency management
- **Tomcat** - Embedded web server

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is for educational purposes. Please ensure compliance with OpenAI's terms of service when using their API.

## 🆘 Support

If you encounter issues:
1. Check the troubleshooting section above
2. Review application logs for detailed error messages
3. Ensure all prerequisites are met
4. Verify your OpenAI API key is valid and active

