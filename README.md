# MAR Cosmetic

React and Vite website with a separate Express contact service. The API sends form submissions through Nodemailer.

## Frontend

From the repository root, run `npm install` and `npm run dev`. Run `npm run build` to generate the production assets in `dist/`.

## Contact API

In `api/`, run `npm install`, configure the mail environment variables used by `index.js`, then run `node index.js`. Use a test mailbox during development.

- `GET /health` checks API availability.
- `POST /contact` handles form submissions.

## Deployment

Review `.github/workflows/deploy.yml` before merging. A push to `main` triggers the deployment workflow.
