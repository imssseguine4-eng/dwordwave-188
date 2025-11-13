
# DailyGrid Static Blog

This is a simple, responsive, and SEO-friendly static blog created with pure HTML and CSS. It's designed to be lightweight and easily deployable on various free static hosting services.

## Project Details

*   **Blog Name:** DailyGrid Blog
*   **Language:** English
*   **Theme:** Clean, modern, grid-based layout.
*   **Font:** Inter (Sans-Serif)
*   **Tone of Voice:** Informative & Straightforward

## Features

*   **Fully Responsive:** Uses a mobile-first approach with CSS Grid and Flexbox for optimal viewing on all devices.
*   **SEO Optimized:** Built with semantic HTML, unique meta tags for each page, and a clean structure.
*   **Categorized Content:** Articles are organized by supermarket on the "Offers" page for easy navigation.
*   **No Dependencies:** Pure HTML and CSS. No JavaScript, frameworks, or external libraries are required.
*   **Easy to Customize:** Colors, fonts, and spacing are controlled via CSS variables in `styles.css`.
*   **Scalable Structure:** Easily add new articles by creating new HTML files and adding a link to the corresponding category on `offers.html`.

## File Structure

```
/
├── index.html                       # Main homepage
├── offers.html                      # Main category listing page
├── about.html                       # Sub-page for about information
├── contact.html                     # Sub-page for contact details
├── article-checkers.html            # Article page
├── article-checkers-budget-meals.html # Article page
├── article-shoprite.html            # Article page
├── article-shoprite-money-market.html # Article page
├── article-picknpay.html            # Article page
├── article-picknpay-smartshopper.html # Article page
├── article-woolworths.html          # Article page
├── article-spar.html                # Article page
├── article-foodlovers.html          # Article page
├── article-boxer.html               # Article page
├── article-makro.html               # Article page
├── article-bluffmeat.html           # Article page
└── styles.css                       # Single CSS file for all styling
```

## How to Deploy for Free

This static website can be hosted for free on several platforms. Here’s how to do it with some popular options:

1.  **Netlify:**
    *   Sign up for a free account.
    *   Connect your GitHub, GitLab, or Bitbucket account.
    *   Create a new site from your repository.
    *   Netlify will automatically detect it's a static site and deploy it. No build command is needed.

2.  **Vercel:**
    *   Sign up for a free account.
    *   Connect your Git repository.
    *   Vercel will auto-detect the static files and deploy them.

3.  **GitHub Pages:**
    *   Create a public repository on GitHub named `<your-username>.github.io`.
    *   Push all the files to the `main` branch of this repository.
    *   Your site will be live at `https://<your-username>.github.io`.

4.  **GitLab Pages:**
    *   Create a repository on GitLab.
    *   Push your files.
    *   Add a `.gitlab-ci.yml` file to your repository to configure the deployment. GitLab provides templates for static sites.

5.  **Surge.sh:**
    *   Install the Surge CLI: `npm install --global surge`
    *   Navigate to your project directory in the terminal.
    *   Run the command: `surge`
    *   Follow the prompts to deploy your site to a unique URL.

6.  **Cloudflare Pages:**
    *   Sign up for a free Cloudflare account.
    *   Connect your Git repository.
    *   Select your project and Cloudflare will handle the deployment.