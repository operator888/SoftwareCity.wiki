# Exporting Bugs for Your Coding AI

A list of 200 findings is a lot to triage by hand. Software City can hand it to Claude, ChatGPT, Copilot, Cursor or any other coding assistant.

## How

1. Open your project and press **B** for the bug list.
2. Filter by severity if you want to start with the critical ones.
3. Click **Export CSV**, then **AI review prompt**.

You get:

- a **CSV file** (RFC 4180) with one row per finding, including the file, the function and the **code excerpt**;
- a ready-made **review prompt** that asks the AI to mark each finding as *real* or *false positive* and to fix the real ones.

## Using it

Give your coding assistant the prompt, the CSV and access to your repository. A good loop is:

1. Let the AI classify every row.
2. Review its "real" list and let it fix those, one detector at a time.
3. Re-open the project in Software City and check that the markers are gone.

## Privacy

The export is created in your browser and saved to your disk. Nothing is sent anywhere by Software City. What you then share with an AI service is up to you, so check the CSV before sending code you may not share.

The CSV uses the same columns as the export in *Software City: Patrol*, so tooling works with both.
