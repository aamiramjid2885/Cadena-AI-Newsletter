# Cadena AI Newsletter Wrapper and Automated News Aggregator

## Project Overview
Cadena AI is an advanced, fully automated AI-driven newsletter inspired by the popular Rundown AI. This project wraps the daily Rundown AI newsletter, extracts and summarizes its key stories, and supplements it with the latest AI news from two external APIs. The result is a modern, curated, and visually appealing daily newsletter delivered automatically to subscribers.

## Features
- **Rundown AI Wrapper**: Extracts, filters, and summarizes genuine news articles from the Rundown AI newsletter, removing ads and sponsored content.
- **External API Integration**: Fetches and merges fresh AI news from two reputable APIs (e.g., NewsData.io, GNews.io), ensuring up-to-date and relevant content.
- **Automation**: The entire workflow is automated using n8n, running daily without manual intervention. Includes error handling and logging.
- **Modern Newsletter Design**: Generates a clean, minimalist, and engaging HTML newsletter optimized for readability and user engagement.
- **Subscriber Management**: Integrates with Google Sheets for managing subscriber lists and Mailgun for email distribution.

## Technologies Used
- [n8n](https://n8n.io/) (workflow automation)
- Node.js (custom code nodes)
- External APIs: NewsData.io, GNews.io (or similar)
- Mailgun (email delivery)
- Google Sheets (subscriber management)

## Project Structure
- `Email_Scraping_Automation.json`: Main n8n workflow file. Import this into n8n to use the workflow.
- `README.md`: Project documentation.

## Setup Instructions
1. **Clone the Repository**
   ```sh
   git clone https://github.com/yourusername/cadena-ai-newsletter.git
   cd cadena-ai-newsletter
   ```
2. **Import Workflow into n8n**
   - Open your n8n instance.
   - Import `Email_Scraping_Automation.json` via the workflow import feature.
3. **Configure Environment Variables**
   - Set the following environment variables in your n8n instance or use n8n credentials for API keys:
     - `NEWS_DATA_API_KEY` (for NewsData.io)
     - `GNEWS_API_KEY` (for GNews.io)
     - `MAILGUN_API_KEY` (for Mailgun)
     - `OPENAI_API_KEY` (for OpenAI, if using LLM nodes)
     - `GOOGLESHEETS_OAUTH2` (for Google Sheets integration)
   - Replace all placeholder credential IDs/names in the workflow with your actual credential names/IDs.
4. **Set Up API Credentials**
   - Obtain API keys from NewsData.io, GNews.io, Mailgun, OpenAI, and Google Sheets as needed.
   - Add them to n8n's credential manager or as environment variables.
5. **Schedule the Workflow**
   - The workflow is set to run daily. Adjust the schedule as needed in the Gmail Trigger or n8n's workflow settings.
6. **Deploy and Test**
   - Activate the workflow in n8n.
   - Test with your own email address to verify newsletter delivery and formatting.

## Security & Best Practices
- **No API keys or sensitive credentials are included in this repository.**
- Always use environment variables or n8n's credential manager for secrets.
- Review and update the workflow before deploying to production.

## Customization
- You can modify the HTML template, filtering logic, or add more news sources as needed.
- The workflow is modular and can be extended for additional features (e.g., analytics, user preferences).

## License
This project is open-source and available under the MIT License.

## Credits
- Inspired by [Rundown AI](https://www.therundown.ai/)
- Built with [n8n](https://n8n.io/)

---
For questions or contributions, please open an issue or pull request on GitHub.
