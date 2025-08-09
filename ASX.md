# ASX Alpha — Zero Setup

One-click deploy to Vercel, then open on iPhone → Share → **Add to Home Screen**.

## Deploy

1. Create a GitHub repo and push this folder.
2. Click this Deploy link (replace `YOUR_GH_USER` with your actual username):

https://vercel.com/new/clone?repository-url=https://github.com/YOUR_GH_USER/asx-alpha-zero

Vercel will build:
- Frontend (PWA) at `/index.html`
- Python serverless API at `/api/predict`

Open the deployed URL, type a ticker (e.g., BHP.AX), and tap **Predict**.
