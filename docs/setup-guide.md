# Setup Guide for Instagram Followers Scraper Workflow

This guide provides detailed steps to configure and run the Instagram followers scraper workflow in n8n.

## 1. Set Up n8n
- Install n8n locally or use n8n cloud: [n8n Installation Guide](https://docs.n8n.io/getting-started/installation/).
- Ensure you have the required n8n nodes installed (listed in `README.md`).

## 2. Configure External Services
### RocketAPI
- Sign up for a [RocketAPI](https://rocketapi.io/) account and obtain an API token.
- In n8n, create a credential for RocketAPI:
  - Go to **Credentials** > **Add Credential** > **HTTP Request**.
  - Add the token in the `Authorization` header as `Token YOUR_TOKEN`.

### Airtable
- Create an Airtable base with two tables:
  - **IG Pages (Scraping)**: Columns include `username` (string), `user_id` (string), `Scraped?` (boolean).
  - **Scraped**: Columns include `Username` (string), `IG Page` (string).
- Generate an Airtable Personal Access Token: [Airtable Docs](https://airtable.com/developers/web/guides/personal-access-tokens).
- In n8n, add the token under **Credentials** > **Airtable Token API**.
- Update the `Airtable2`, `Update record`, and `Create a record` nodes with your base and table IDs.

### OpenAI
- Create an OpenAI API key: [OpenAI Platform](https://platform.openai.com/).
- In n8n, add the key under **Credentials** > **OpenAI API**.
- Ensure the `OpenAI` node uses the `gpt-4.1-nano` model.

## 3. Import and Configure the Workflow
- In n8n, go to **Workflows** > **Import from File**.
- Select `workflows/Scraping_followers_list.json` from this repository.
- Update the following nodes with your credentials:
  - `Get Followers`, `Get Followers1`, `HTTP Request`: Set the RocketAPI token.
  - `Airtable2`, `Update record`, `Create a record`: Set the Airtable credential and base/table IDs.
  - `OpenAI`: Set the OpenAI credential.

## 4. Use Environment Variables (Recommended)
- Store sensitive data in n8n environment variables:
  ```bash
  export ROCKETAPI_TOKEN="your-rocketapi-token"
  export AIRTABLE_BASE_ID="your-base-id"
  export AIRTABLE_TABLE_ID="your-table-id"
  ```
- Update the workflow to reference these variables, e.g., `{{ env.ROCKETAPI_TOKEN }}`.

## 5. Test the Workflow
- Run the workflow manually in n8n to verify:
  - Unscraped usernames are fetched from Airtable.
  - Followers are retrieved via RocketAPI.
  - Profiles are filtered (non-private, ≤1000 followers/following, personal/male/US-based).
  - Data is stored in Airtable.
- Check the execution log for errors.

## 6. Schedule the Workflow
- Enable the `Schedule Trigger` node to run every 3 hours.
- Monitor executions in n8n to ensure consistent performance.

## 7. Troubleshooting
- **Rate Limits**: Check RocketAPI and OpenAI dashboards for rate limit issues.
- **Credential Errors**: Verify all API keys and tokens are correct.
- **Airtable Errors**: Ensure base/table IDs match and the token has write permissions.
- **OpenAI Output**: If the `OpenAI` node fails, check the JSON parsing in the `Code1` node.

For additional help, refer to the [README](../README.md) or open an issue in the repository.