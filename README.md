# CoSupply front-end prototype

A single-file static site (`index.html`). No build step, no dependencies. Fonts load from Google Fonts.

Every click opens its own page (hash routes, so it works on any static host), and every page except Home has a Back button.

Main pages: Home `#/`, Explore `#/explore`, How it works `#/how`, FAQs `#/faq`, Become a Supplier `#/supplier`, Sign in `#/signin`, Get Started `#/signup`, Equipment details `#/details`, Booking `#/booking`, Pay `#/pay`, Plans `#/plans`.
Dashboards: Renter `#/renter`, Owner `#/owner`, Admin `#/admin`, each with its own sub-pages.

Booking flow: send request, owner approves, pay, confirmed. On the booking page use "Prototype only: owner approves" to move past approval.

All listings, prices, names and ratings are demo data. Nothing is saved or sent anywhere.

## Deploy on GitHub Pages

1. Create a new repo on GitHub and upload `index.html` and `README.md`.
2. Go to Settings → Pages.
3. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

Netlify and Vercel also work: drag the folder in, or import the repo.
