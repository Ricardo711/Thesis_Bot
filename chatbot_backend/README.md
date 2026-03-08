# Backend - FastAPI Server

This is the core engine of the Chatbot Game, handling data persistence in MongoDB and processing AI requests.

##  Requirements
* Python 3.9+
* pip (Python package manager)

##  Installation & Setup

1.  **Create a Virtual Environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Environment Variables:**
    Copy the `.env.example` to a new file named `.env` and fill in your credentials:
    ```bash
    cp .env.example .env
    ```
    * `MONGO_URI`: Your MongoDB connection string.
    * `OPENAI_API_KEY`: Your OpenAI secret key.
    * `SECRET_KEY`: A secure string for JWT encoding.

##  Running the Server
Start the development server with:
```bash
uvicorn main:app --reload