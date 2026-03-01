<div align="center">

# 🤖 Sprint AI App

**A Generative AI-powered REST API built with Spring Boot**

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](#)
[![Maven](https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](#)
[![AI](https://img.shields.io/badge/Generative_AI-000000?style=for-the-badge&logo=openai&logoColor=white)](#)

*A robust backend application demonstrating the integration of Generative AI capabilities into a Spring Boot ecosystem, featuring chat functionality, image generation, and smart recipe suggestions.*

</div>

<br />

## 📑 Table of Contents
- [✨ Key Features](#-key-features)
- [🏗️ Architecture & Structure](#️-architecture--structure)
- [🚀 Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation & Execution](#installation--execution)
- [🤝 Contributing](#-contributing)

---

## ✨ Key Features

* **✔️ AI Chat Assistant:** Interactive conversational endpoints powered by Generative AI (`ChatService`).
* **✔️ Image Generation:** Automated image creation and processing capabilities based on text prompts (`ImageService`).
* **✔️ Smart Recipe Generator:** Specialized endpoints designed to generate recipes dynamically using AI (`RecipeService`).
* **✔️ RESTful API Design:** Clean and structured endpoints exposed via `GenAIController`.
* **✔️ Service-Oriented Architecture:** Strong separation of concerns keeping the business logic decoupled from the HTTP layer.

---

## 🏗️ Architecture & Structure

The project follows a standard MVC-inspired Spring Boot directory structure:

```text
sprintaiapp/
├── src/main/java/com/david/springboot/sprintaiapp/
│   ├── SprintAiappApplication.java    # Main Spring Boot entry point
│   ├── GenAIController.java           # REST API endpoints controller
│   ├── ChatService.java               # AI text/chat business logic
│   ├── ImageService.java              # AI image generation logic
│   └── RecipeService.java             # AI recipe generation logic
├── src/main/resources/
│   └── application.properties         # Environment configurations & API keys
├── .mvn/wrapper/                      # Maven wrapper files
└── pom.xml                            # Project dependencies (Maven)
```

---

## 🚀 Getting Started

### Prerequisites

To run this project, ensure you have the following installed on your local machine:

* **Java Development Kit (JDK):** Version 17 or higher (check your `pom.xml` for specific requirements).
* **Maven:** (Optional, as the project includes a Maven Wrapper).
* **API Keys:** You may need active API keys (e.g., OpenAI API Key) configured in your `application.properties` to utilize the AI generation features.

### Installation & Execution

#### Option 1: Using the Maven Wrapper (Command Line)
1. Clone this repository to your local machine:
   ```bash
   git clone <your-repository-url>
   ```
2. Navigate to the project directory:
   ```bash
   cd sprintaiapp
   ```
3. Run the application using the included Maven wrapper:
   ```bash
   # On Windows
   mvnw.cmd spring-boot:run

   # On macOS/Linux
   ./mvnw spring-boot:run
   ```
4. The API will start locally. You can test the endpoints using tools like Postman or cURL.

#### Option 2: Using an IDE (IntelliJ IDEA, Eclipse, VS Code)
1. Open your preferred Java IDE.
2. Select **Open** or **Import Project** and point to the `sprintaiapp` folder.
3. Wait for the IDE to resolve the Maven dependencies.
4. Run the `SprintAiappApplication.java` main class.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! If you'd like to improve this project:

1. **Fork** the repository.
2. **Create** a new branch for your feature:
   ```bash
   git checkout -b feature/NewAIFeature
   ```
3. **Commit** your changes:
   ```bash
   git commit -m 'Add new AI text summarization endpoint'
   ```
4. **Push** to the branch:
   ```bash
   git push origin feature/NewAIFeature
   ```
5. Open a **Pull Request**.

<br />

<div align="center">
  <i>Developed with ☕ to explore the power of Generative AI in Java.</i>
</div>
