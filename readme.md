# Pandeyji Eatery Chatbot

Pandeyji Eatery Chatbot is a food ordering assistant built using Dialogflow, FastAPI, and a MySQL backend. It allows users to place, modify, and track food orders through a conversational interface, which can be accessed via a web frontend.

## Features

- **Conversational Ordering:** Users can place new orders, add or remove items, and complete orders using natural language.
- **Order Tracking:** Users can check the status of their orders by providing an order ID.
- **Menu Management:** Only menu items defined in the system are accepted.
- **Web Frontend:** A simple, responsive website with integrated Dialogflow chatbot for user interaction.
- **Database Integration:** Orders and their statuses are stored and managed in a MySQL database.

## Project Structure

```
backend/
    db_helper.py         # Database operations and helpers
    generic_helper.py    # Utility functions for session and order handling
    main.py              # FastAPI server and webhook endpoint for Dialogflow
    requirements.txt     # Python dependencies
db/
    pandeyji_eatery.sql  # SQL schema and procedures for the database
dialogflow_assets/
    training_phrases.txt # Example Dialogflow intents and training phrases
frontend/
    home.html            # Main website page
    styles.css           # CSS styles
    banner.jpg           # Banner image
    menu1.jpg/menu2.jpg/menu3.jpg # Menu item images
```

## How It Works

1. **User Interaction:** Users interact with the chatbot on the website ([frontend/home.html](frontend/home.html)), which is powered by Dialogflow.
2. **Dialogflow Webhook:** Dialogflow sends webhook requests to the FastAPI backend ([backend/main.py](backend/main.py)), which processes intents such as new order, add/remove item, complete order, and track order.
3. **Database Operations:** The backend uses helper functions ([backend/db_helper.py](backend/db_helper.py)) to store and retrieve order information from a MySQL database.
4. **Order Management:** Orders in progress are tracked in memory per user session, and finalized orders are saved to the database.

## Setup Instructions

### Prerequisites

- Python 3.10+
- MySQL server
- Node.js (optional, for frontend development)
- Dialogflow agent (for chatbot integration)

### Backend Setup

1. **Install dependencies:**
    ```sh
    pip install -r backend/requirements.txt
    ```

2. **Configure MySQL:**
    - Create the database and tables using [db/pandeyji_eatery.sql](db/pandeyji_eatery.sql).
    - Update MySQL credentials in [backend/db_helper.py](backend/db_helper.py) if needed.

3. **Run the FastAPI server:**
    ```sh
    uvicorn backend.main:app --reload
    ```

### Frontend Setup

- Open [frontend/home.html](frontend/home.html) in your browser.
- The Dialogflow chatbot widget is embedded and ready to use.

### Dialogflow Setup

- Import intents and training phrases from [dialogflow_assets/training_phrases.txt](dialogflow_assets/training_phrases.txt) into your Dialogflow agent.
- Set the webhook URL in Dialogflow to point to your FastAPI server.

## Customization

- **Menu Items:** Update menu items in Dialogflow intents and in your database as needed.
- **Styling:** Modify [frontend/styles.css](frontend/styles.css) for custom styles.
- **Database Logic:** Extend [backend/db_helper.py](backend/db_helper.py) for additional database operations.

