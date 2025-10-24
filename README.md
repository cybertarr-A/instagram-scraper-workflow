# Instagram Followers Scraper Workflow

This repository contains an [n8n](https://n8n.io/) workflow designed to scrape Instagram followers for a given username, filter them based on specific criteria, and store the results in Airtable. The workflow uses the RocketAPI for Instagram data retrieval and OpenAI for profile analysis.

## Workflow Overview

The workflow automates the following tasks:
- **Triggers**: Runs every 3 hours to check for unscraped Instagram usernames.
- **Data Retrieval**:
  - Fetches unscraped usernames from an Airtable base.
  - Uses RocketAPI to retrieve user information and followers list for a given Instagram username.
- **Filtering**:
  - Excludes private Instagram accounts.
  - Filters accounts with 1,000 or fewer followers and following.
  - Analyzes profiles using OpenAI's `gpt-4.1-nano` model to determine if they are personal (not business, agency, meme, or brand), likely male, and US-based.
- **Pagination**: Handles paginated follower lists using `next_max_id`.
- **Data Storage**:
  - Updates the original Airtable base to mark usernames as scraped.
  - Stores filtered followers in a separate Airtable table.

The workflow is defined in `workflows/Scraping_followers_list.json`.

## Prerequisites

To use this workflow, you need:
- An [n8n](https://n8n.io/) instance (self-hosted or cloud).
- A [RocketAPI](https://rocketapi.io/) account with an API token for Instagram data access.
- An [Airtable](https://airtable.com/) account with a base containing Instagram usernames and a table for storing scraped followers.
- An [OpenAI](https://openai.com/) account with API access to the `gpt-4.1-nano` model.
- Basic familiarity with n8n workflows and JSON configuration.

## Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-username/instagram-scraper-workflow.git
   cd instagram-scraper-workflow
   ```

2. **Import the Workflow into n8n**:
   - Open your n8n instance.
   - Go to **Workflows** > **Import from File**.
   - Select `workflows/Scraping_followers_list.json` from this repository.
   - The workflow will appear in your n8n dashboard.

3. **Configure Credentials**:
   - **RocketAPI**: Add your RocketAPI token in the `Get Followers`, `Get Followers1`, and `HTTP Request` nodes.
     - Replace the placeholder in the `Authorization` header (e.g., `Token [YOUR_ROCKETAPI_TOKEN]`).
   - **Airtable**: Set up an Airtable Personal Access Token in n8n’s credentials manager.
     - Update the `Airtable2`, `Update record`, and `Create a record` nodes with your Airtable base and table IDs.
   - **OpenAI**: Configure your OpenAI API key in the `OpenAI` node.
     - Ensure the `gpt-4.1-nano` model is selected.

4. **Set Up Airtable**:
   - Create a base with two tables:
     - **IG Pages (Scraping)**: Contains usernames to scrape with columns like `username`, `user_id`, and `Scraped?` (boolean).
     - **Scraped**: Stores filtered followers with columns like `Username` and `IG Page`.
   - Update the `Airtable2`, `Update record`, and `Create a record` nodes with the correct base and table IDs.

5. **Environment Variables (Recommended)**:
   - Store sensitive data (API tokens, Airtable base/table IDs) in n8n environment variables or the n8n credentials manager.
   - Update the workflow to reference these variables (e.g., `{{ env.ROCKETAPI_TOKEN }}`).

6. **Test the Workflow**:
   - Run the workflow manually in n8n to ensure all nodes execute correctly.
   - Verify that followers are fetched, filtered, and stored in Airtable as expected.

7. **Activate the Schedule**:
   - Enable the `Schedule Trigger` node to run the workflow every 3 hours.

## Dependencies

- **n8n Nodes**:
  - `n8n-nodes-base.httpRequest` (v4.0, v4.2)
  - `n8n-nodes-base.set` (v2.0, v3.4)
  - `n8n-nodes-base.if` (v1.0, v2.2)
  - `n8n-nodes-base.splitOut` (v1.0)
  - `n8n-nodes-base.airtable` (v2.1)
  - `n8n-nodes-base.code` (v2.0)
  - `n8n-nodes-base.scheduleTrigger` (v1.2)
  - `@n8n/n8n-nodes-langchain.openAi` (v1.8)
- **External Services**:
  - RocketAPI (Instagram API)
  - Airtable
  - OpenAI (`gpt-4.1-nano`)

## Security Notes

- **Sensitive Data**: The `workflows/Scraping_followers_list.json` file contains placeholders for API tokens and credentials. **Do not share these publicly**. Replace sensitive values with environment variables or store them in n8n’s credentials manager.
- **Private Repository**: If sharing this workflow, use a private GitHub repository to prevent exposing sensitive data.
- **Rate Limits**: Be aware of RocketAPI and OpenAI rate limits to avoid service interruptions.

## Usage

1. Ensure all credentials and Airtable configurations are set.
2. Activate the workflow in n8n.
3. The workflow will:
   - Fetch unscraped Instagram usernames from Airtable.
   - Retrieve followers using RocketAPI.
   - Filter followers based on privacy, follower/following count, and OpenAI analysis.
   - Store valid followers in Airtable and mark usernames as scraped.
4. Monitor the workflow in n8n’s execution log for errors or issues.

## Troubleshooting

- **API Errors**: Check RocketAPI token validity and rate limits if HTTP requests fail.
- **Airtable Issues**: Verify base and table IDs, and ensure the Airtable token has the required permissions.
- **OpenAI Errors**: Confirm the `gpt-4.1-nano` model is accessible and your API key is valid.
- **Pagination Issues**: If followers are not fully scraped, check the `next_max_id` logic in the `Check Next Page` and `Set Next Page` nodes.

## Contributing

Contributions are welcome! Please:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit changes (`git commit -m "Add your feature"`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.