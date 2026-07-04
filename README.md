## Quickstart

To get started, you'll need the following API keys/software:

- [OpenAI API](https://platform.openai.com/api-keys) - General LLM
- [LangSmith](https://smith.langchain.com/) - LangSmith API key required to run the LangGraph server locally (free)
- [FireCrawl API](https://www.firecrawl.dev/) - Web scraping. New users get 500 credits for free (If you want more, faster web scrapes you can use the code `MAYO10` at checkout for 10% off any plan)

1. Clone the repository:
2. Install dependencies:

```bash
yarn install
```

3. Set environment variables.

Copy the values of the quickstart `.env.example` to `.env`, then add the values:

```bash
cp .env.example .env
```

Once done, ensure you have the following environment variables set:

```bash
# For LangSmith tracing (optional)
LANGCHAIN_API_KEY=
LANGCHAIN_TRACING_V2=true

# For LLM generations
OPENAI_API_KEY=

# For web scraping and extraction of data
FIRECRAWL_API_KEY=

```

### Local Development: How to Visualize and Debug the LangGraph Agent in Local Development

After installing dependencies, you can run a LangGraph API server in development mode with hot reloading capabilities without docker installation. Run the following command:

```bash
npx @langchain/langgraph-cli dev
```

After a few seconds, you should see a pop up in the browser with the langsmith url and in your terminal you should API url, studio UI, and API docs. Once you login, you should see the UI of your agent workflow.

The LangGraph Studio UI offers a new way to develop LLM applications by providing a specialized agent IDE that enables visualization, interaction, and debugging of complex agentic applications.

## Demo

In addition to visualizing your workflow in the LangGraph Studio UI, you can also run the demo of the langgraph workflow using the API directly.

To run the demo, you can run the following command:

```bash
yarn demo
```

This will run the `demo.ts` file, which will start the workflow and stream the output to the console.

## Customization

You can customize the generated reports, you can modify the prompts in the `generateReport.ts` to change the style, content and format. In `fallbackSearch.ts`, you can change the queries used to fetch extra information via web search. In `extractCompanyData.ts` you can modify the prompt used by firecrawl to extract specific structured data from web pages it crawls.

If you want to change the schema of data extracted from web pages and used to generate the report, you can change it in `schema.ts.`
