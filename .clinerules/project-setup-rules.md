## Brief overview
This rule captures preferences for where new projects are created and how this rule file should evolve over time.

## Project location
- All new projects must be created inside the `projects/` directory relative to the workspace root.

## Project initialization
- Every new project must start with `git init`, a `.gitignore` file, and a `README.md` file.

## GitHub Actions deployment
- Every new project must include a `.github/workflows/deploy.yml` file set up to deploy the app in production.
- The deploy workflow must use the exact template shown below:
  ```yaml
  name: Deploy static content to Pages
  
  on:
    push:
      branches: ["main"]
    workflow_dispatch:
  
  permissions:
    contents: read
    pages: write
    id-token: write
  
  concurrency:
    group: "pages"
    cancel-in-progress: true
  
  jobs:
    deploy:
      runs-on: ubuntu-latest
      environment:
        name: github-pages
        url: ${{ steps.deployment.outputs.page_url }}
  
      steps:
        - name: Checkout
          uses: actions/checkout@v4
  
        - name: Set up Node
          uses: actions/setup-node@v4
          with:
            node-version: "lts/*"
            cache: "npm"
  
        - name: Install dependencies
          run: npm ci
  
        - name: Build
          run: npm run build
  
        - name: Setup Pages
          uses: actions/configure-pages@v5
  
        - name: Upload artifact
          uses: actions/upload-pages-artifact@v3
          with:
            path: "./dist"
  
        - name: Deploy to GitHub Pages
          id: deployment
          uses: actions/deploy-pages@v4
  ```

## Evolving rules
- Any new conventions, preferences, or constraints that arise when working on new projects should be added to this rule file to keep it up to date and useful.
