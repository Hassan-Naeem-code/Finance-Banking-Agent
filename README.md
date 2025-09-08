
# Finance & Banking Automation

This project uses Python and Playwright to automate trade execution and compliance checking for financial analysts. It can:
- Monitor broker dashboards for trade signals
- Enter trades in simulated/manual broker platforms
- Navigate compliance portals for regulatory checks
- Capture screenshots and logs for audit trails

## Setup
1. Install Python 3.8+
2. Install dependencies:
    ```bash
    pip install playwright
    python -m playwright install
    ```

## Usage
- Edit `main.py` to set your dashboard URLs, login credentials, and update selectors as needed.
- Run the main script:
   ```bash
   python main.py
   ```

## Features
- Automated browser navigation using Playwright
- Trade entry automation
- Compliance portal checks
- Screenshot and log capture for audit trails

## Note
Replace placeholder URLs, credentials, and logic in `main.py` with your actual broker and compliance portal details. Update element selectors to match your platforms.
