# Tweet Sentiment Analysis

A Flask web application that analyzes sentiment of tweets on any topic using machine learning. The app fetches recent tweets via Twitter API and classifies them as positive, negative, or neutral using a DistilBERT model.

## Features

- 🐦 Fetch recent tweets on any topic
- 🤖 AI-powered sentiment analysis using Hugging Face Transformers
- 📊 Categorize tweets into positive, negative, and neutral sentiments
- 💾 Export results to CSV
- 🎨 Clean and responsive user interface

## Prerequisites

- Python 3.8 or higher
- Twitter Developer Account with API credentials
- macOS, Linux, or Windows

## Installation

1. **Clone or download this repository**

2. **Navigate to the project directory**
   ```bash
   cd "Tweet sentiment analysis"
   ```

3. **Create a virtual environment**
   ```bash
   python3 -m venv venv
   ```

4. **Activate the virtual environment**
   
   On macOS/Linux:
   ```bash
   source venv/bin/activate
   ```
   
   On Windows:
   ```bash
   venv\Scripts\activate
   ```

5. **Install required dependencies**
   ```bash
   pip install tweepy flask transformers torch
   ```

## Configuration

Before running the application, you need to configure your Twitter API credentials:

1. **Get Twitter API Credentials**
   - Go to [Twitter Developer Portal](https://developer.twitter.com)
   - Create a new app or use an existing one
   - Navigate to your app's "Keys and tokens" section
   - Generate OAuth 2.0 Client ID and Client Secret

2. **Update app.py**
   
   Open `app.py` and replace the placeholder values:
   ```python
   # Replace these with your actual credentials
   CLIENT_ID = 'your_actual_client_id_here'
   CLIENT_SECRET = 'your_actual_client_secret_here'
   app.secret_key = 'your_secret_key_here'  # Generate a random secret key
   ```

   To generate a secure secret key, run:
   ```python
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

## Usage

1. **Start the Flask application**
   ```bash
   python app.py
   ```

2. **Open your web browser and navigate to**
   ```
   http://127.0.0.1:5000
   ```

3. **Use the application**
   - Enter a topic/keyword to search for tweets
   - Specify the number of tweets to analyze (10-100)
   - Click "Analyze Tweets"
   - Authorize the app with your Twitter account
   - View the sentiment analysis results

4. **View results**
   - The app will display counts of positive, negative, and neutral tweets
   - Results are also saved to `sentiment_analysis_results.csv`

## Project Structure

```
Tweet sentiment analysis/
├── app.py                  # Main Flask application
├── templates/
│   └── index.html         # Frontend interface
├── static/
│   └── 2.png              # Background image
├── result.html            # Results display page
├── venv/                  # Virtual environment (created after installation)
└── README.md              # This file
```

## Technologies Used

- **Flask** - Web framework
- **Tweepy** - Twitter API client
- **Transformers** (Hugging Face) - Sentiment analysis model
- **PyTorch** - Deep learning framework
- **DistilBERT** - Pre-trained sentiment analysis model

## Model Information

This application uses the `distilbert-base-uncased-finetuned-sst-2-english` model from Hugging Face, which is fine-tuned for sentiment analysis on the Stanford Sentiment Treebank (SST-2) dataset.

## Troubleshooting

### "Access Denied" Error
- Ensure you have correctly configured your Twitter API credentials in `app.py`
- Verify that your Twitter app has OAuth 2.0 enabled
- Check that the redirect URI in your Twitter app settings matches `http://127.0.0.1:5000/callback`

### "Module Not Found" Error
- Make sure your virtual environment is activated
- Reinstall dependencies: `pip install tweepy flask transformers torch`

### Server Won't Start
- Check if port 5000 is already in use
- Try running on a different port: `flask run --port 5001`

## Limitations

- Only fetches recent tweets (last 7 days for standard API access)
- Tweet count limited by Twitter API rate limits
- Requires active internet connection
- Sentiment analysis accuracy depends on the pre-trained model

## Security Notes

⚠️ **Important Security Reminders:**
- Never commit your API credentials to version control
- Keep your `CLIENT_ID`, `CLIENT_SECRET`, and `secret_key` confidential
- Consider using environment variables for production deployments
- This is a development server - use a production WSGI server (like Gunicorn) for production

## License

This project is open source and available for educational purposes.

## Contributing

Feel free to fork this project and submit pull requests for any improvements.

## Support

For issues or questions, please check the troubleshooting section or consult the documentation for:
- [Flask](https://flask.palletsprojects.com/)
- [Tweepy](https://docs.tweepy.org/)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
