# Deploy SmartSpend to Render's free tier

This repository includes a `render.yaml` Blueprint for a free Render Static Site (React) and a free Python web service (Flask).

## Before deploying

1. Push this repository to GitHub. The current repository remote is already configured.
2. In Render, choose **New > Blueprint**, connect this repository, and select `render.yaml`.
3. Provide the prompted values in Render's dashboard:
   - `MONGODB_URI`: your MongoDB Atlas connection string. Render does not provide MongoDB; keep Atlas credentials out of Git.
   - `CLERK_JWT_KEY`: the JWT public key from your Clerk instance's API Keys page.
   - `CLERK_ISSUER`: the exact `iss` URL for your Clerk session tokens, such as your Clerk Frontend API origin.
   - `VITE_CLERK_PUBLISHABLE_KEY`: your Clerk publishable key.
   - Optional: add `OPENAI_API_KEY` (and `AI_PROVIDER` if needed) in the API service's Environment settings to enable Muneem.
4. Set the deployed frontend URL as an allowed origin in Clerk. The Blueprint wires the frontend and API URLs together for API calls and CORS.

## Free-tier behavior

- The API uses a small dependency set and one Gunicorn worker to stay within the free web-service memory limit.
- Receipt image OCR is disabled on this tier because its Torch/Paddle models need more memory. Image uploads return a manual-entry message. PDFs with embedded text can still be parsed.
- Render free web services spin down after 15 minutes without incoming traffic and can take about a minute to wake up. Their local filesystem is ephemeral; expenses are stored in MongoDB Atlas.
- Each Render free web service has 512 MB RAM and 0.1 CPU. See [Render's free-tier limits](https://render.com/docs/free).

## Security

The API verifies Clerk JWT signatures and issuer before accepting the frontend's user ID. Do not disable this check or commit `.env` files, database URIs, or private keys.
