# AgentReviewPoc

A proof of concept for AI-powered code reviews using agents, built as a [Databricks Asset Bundle](https://docs.databricks.com/en/dev-tools/bundles/index.html).

## Prerequisites

- [Databricks CLI](https://docs.databricks.com/en/dev-tools/cli/install.html) v0.218.0+
- Access to a Databricks workspace
- Python 3.10+

## Getting Started

1. **Configure Databricks authentication:**

   ```bash
   databricks auth login --host <workspace-url>
   ```

2. **Validate the bundle configuration:**

   ```bash
   databricks bundle validate
   ```

3. **Deploy the bundle:**

   ```bash
   databricks bundle deploy -t <target>
   ```

4. **Run a job or pipeline:**

   ```bash
   databricks bundle run -t <target> <job-name>
   ```

## Project Structure

```
AgentReviewPoc/
├── databricks.yml          # Bundle configuration
├── resources/              # Job and pipeline definitions
├── src/                    # Source code
└── README.md
```

## License

MIT
