🤖 Rust ChatGPT

A terminal-based AI chatbot built in Rust that communicates with the OpenAI API using asynchronous HTTP requests. This project demonstrates how to build an AI-powered command-line application with secure API authentication, JSON serialization, asynchronous programming, and a responsive user experience.

The application accepts user prompts from the terminal, sends them to the OpenAI API, and displays AI-generated responses in real time. A loading spinner provides visual feedback while waiting for the API response, creating a smooth command-line experience.

⸻

📖 Project Overview

Rust ChatGPT is designed as a beginner-to-intermediate backend project for developers interested in learning:

* Rust asynchronous programming
* REST API communication
* HTTP client development
* JSON serialization/deserialization
* Environment variable management
* Terminal-based applications
* API authentication
* Clean Rust project organization

Rather than relying on external GUI frameworks, the application runs entirely in the terminal, making it lightweight, fast, and portable.

⸻

✨ Features

* 🤖 AI-powered text generation
* ⚡ Asynchronous API requests with Tokio
* 🔒 Secure API key management using .env
* 🌐 HTTPS communication
* 📦 JSON serialization and deserialization
* 💬 Interactive command-line interface
* ⏳ Loading spinner while waiting for responses
* 🛡️ Error handling
* 🦀 Built entirely in Rust
* 🎯 Lightweight terminal application
* 🔄 Continuous conversation loop

⸻

🛠 Tech Stack

Language

* Rust

Runtime

* Tokio

Networking

* Hyper
* Hyper TLS

Serialization

* Serde
* Serde JSON

Environment Management

* dotenv

CLI Enhancements

* Spinners

⸻

📂 Project Structure

Rust-ChatGPT/
│
├── Cargo.toml
├── Cargo.lock
├── README.md
├── .env
├── .gitignore
│
└── src/
    └── main.rs

⸻

📦 Dependencies

Dependency	Purpose
Tokio	Async runtime
Hyper	HTTP client
Hyper TLS	HTTPS support
Serde	Serialization
Serde JSON	JSON parsing
dotenv	Environment variable loading
Spinners	Terminal loading animation

⸻

⚙️ Installation

Clone the repository:

git clone https://github.com/Hellboy28D/Rust-ChatGPT.git

Move into the project directory:

cd Rust-ChatGPT

Install dependencies:

cargo build

⸻

🔑 Environment Variables

Create a .env file in the root directory.

Example:

OAI_TOKEN=your_openai_api_key

Never upload your .env file to GitHub.

Ensure your .gitignore contains:

.env
target/

⸻

▶️ Running the Application

Compile and start the chatbot:

cargo run

Example:

> Explain Rust ownership
OpenAI is Thinking...
Ownership is one of Rust's core concepts...

⸻

💻 How It Works

1. User enters a prompt.
2. The prompt is combined with the application preamble.
3. The request is serialized into JSON.
4. Hyper sends an HTTPS POST request.
5. OpenAI processes the request.
6. JSON response is deserialized.
7. The generated text is displayed in the terminal.
8. The application waits for the next prompt.

⸻

🧠 Concepts Demonstrated

This project covers many important Rust concepts:

* Ownership
* Borrowing
* Structs
* Traits
* Async/Await
* Error Handling
* Generic Result Types
* Environment Variables
* JSON Serialization
* HTTP Requests
* HTTPS Communication
* External Crates
* Terminal Applications

⸻

📡 Request Flow

User
   │
   ▼
Terminal Input
   │
   ▼
Rust Application
   │
   ▼
Serialize JSON
   │
   ▼
HTTPS Request
   │
   ▼
OpenAI API
   │
   ▼
JSON Response
   │
   ▼
Deserialize
   │
   ▼
Display Answer

⸻

🚀 Future Improvements

Some ideas to expand this project:

* Conversation history
* Streaming responses
* Support for the latest OpenAI Responses API
* Multiple AI model selection
* Markdown rendering
* Syntax highlighting for code
* Configuration file support
* Chat history export
* Colored terminal output
* Logging system
* Docker support
* Unit and integration tests
* Rate limit handling
* Retry mechanisms
* Interactive menus
* Command aliases
* Token usage statistics

⸻

📚 Learning Outcomes

Building this project helped reinforce:

* Building HTTP clients in Rust
* Working with asynchronous programming
* Making authenticated API requests
* Parsing complex JSON responses
* Using third-party crates effectively
* Creating reusable data structures
* Designing clean command-line applications
* Managing secrets with environment variables

⸻

⚠️ Note

This project was originally written against an older OpenAI completion endpoint. The overall architecture remains valuable for learning Rust networking, but the API endpoint and request format should be updated to the latest OpenAI API before using it in production.

⸻

🤝 Contributing

Contributions are welcome.

If you have ideas for improvements, bug fixes, or additional features, feel free to:

* Fork the repository
* Create a new branch
* Submit a pull request
* Open an issue

⸻

📄 License

This project is released under the MIT License.

⸻

👨‍💻 Author

Hellboy

If you found this project helpful, consider giving it a ⭐ on GitHub. Feedback and suggestions are always appreciated.
