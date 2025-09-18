# Mental Health ChatBot

A web-based mental health support application featuring an AI-powered chatbot and journaling capabilities to help users manage their mental well-being.

## Features

- **AI Chatbot**: Interactive chatbot powered by TensorFlow for mental health conversations
- **User Authentication**: Secure registration, login, and password reset functionality
- **Journaling**: Mood tracking and personal journaling with timestamped entries
- **Chat History**: Persistent chat message storage for conversation continuity
- **Responsive Design**: Mobile-friendly web interface
- **Email Notifications**: Password reset and other notifications via email
- **Profile Management**: User profile with customizable avatar

## Prerequisites

- Python 3.8 or higher
- MySQL database (or Docker for containerized setup)
- Git

## Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd Mental-Health-ChatBot
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment:**
   - Windows:
     ```bash
     venv\Scripts\activate
     ```
   - Linux/Mac:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up environment variables:**
   Create a `.env` file in the root directory with the following variables:
   ```env
   SECRET_KEY=your-secret-key-here
   SQLALCHEMY_DATABASE_URI=mysql+pymysql://username:password@localhost/chatbot
   MAIL_USERNAME=your-email@gmail.com
   MAIL_PASSWORD=your-email-password
   ```

   Or set them directly in your terminal:
   ```bash
   set SECRET_KEY=your-secret-key-here
   set SQLALCHEMY_DATABASE_URI=mysql+pymysql://username:password@localhost/chatbot
   set MAIL_USERNAME=your-email@gmail.com
   set MAIL_PASSWORD=your-email-password
   ```

6. **Set up the database:**
   - Ensure MySQL is running
   - Create a database named `chatbot`
   - The application will automatically create tables on first run

## Running the Application

1. **Activate virtual environment** (if not already activated):
   ```bash
   venv\Scripts\activate  # Windows
   source venv/bin/activate  # Linux/Mac
   ```

2. **Run the application:**
   ```bash
   python run.py
   ```

3. **Access the application:**
   Open your browser and navigate to `http://127.0.0.1:5000`

## Docker Setup (Alternative)

If you prefer using Docker:

1. **Build the Docker image:**
   ```bash
   docker build -t mental-health-chatbot .
   ```

2. **Run with Docker Compose:**
   ```bash
   docker-compose up
   ```

## Usage

1. **Register**: Create a new account with username, email, and password
2. **Login**: Access your account to start using the features
3. **Chat**: Interact with the AI chatbot for mental health support
4. **Journal**: Record your thoughts and track your mood
5. **Profile**: Update your profile information and avatar

## Configuration

### Environment Variables

- `SECRET_KEY`: Flask secret key for session management
- `SQLALCHEMY_DATABASE_URI`: Database connection string
- `MAIL_USERNAME`: Email address for sending notifications
- `MAIL_PASSWORD`: Email password or app password

### Database Configuration

The application uses SQLAlchemy with MySQL. Update the `SQLALCHEMY_DATABASE_URI` in `config.py` or via environment variables.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This application is not a substitute for professional mental health care. If you're experiencing mental health concerns, please consult with qualified healthcare professionals.