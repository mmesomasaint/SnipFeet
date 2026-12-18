# SnipFeet

A modern, headless e-commerce storefront for footwear retail, built with Next.js, DatoCMS, and Snipcart.


## Overview


SnipFeet is a full-stack retail web application designed for fast performance, seamless content management, and frictionless checkout. By decoupling the frontend from the content and cart infrastructure, the platform leverages Server-Side Rendering (SSR) and Static Site Generation (SSG) to deliver rapid page loads and strong SEO for product catalogs.


## Live Demo

• Production URL: [LIVE](https://snipfeet.vercel.app "Live Store")


## Tech Stack

**• Frontend Framework:** Next.js (React)

**• Styling:** Tailwind CSS & PostCSS

**• Headless CMS:** DatoCMS (GraphQL Content Delivery API)

**• E-Commerce & Cart Engine:** Snipcart API

**• Deployment & Hosting:** Vercel

**• Linting & Code Quality:** ESLint


## Key Features


**• Headless Product Management:** Dynamic product listings, pricing, descriptions, and imagery managed effortlessly via DatoCMS.

**• Persistent Shopping Cart & Checkout:** Full cart drawer, quantity adjustments, tax/shipping calculation, and secure checkout powered by Snipcart.

**• Optimized Performance:** Utilizes Next.js routing and rendering strategies for instant transitions and optimized asset delivery.

**• Responsive UI:** Mobile-first retail storefront styled with Tailwind CSS utility classes.


## Project Structure


SnipFeet/
├── components/         # Reusable UI components (Navbar, ProductCard, Footer, etc.)
├── lib/                # API clients and data-fetching utilities (DatoCMS GraphQL helpers)
├── pages/              # Next.js file-based routes and API endpoints
├── public/             # Static assets (favicons, local images, icons)
├── styles/             # Global stylesheets and Tailwind CSS directives
├── .eslintrc.json      # ESLint configuration
├── next.config.js      # Next.js build and domain image configurations
├── postcss.config.js   # PostCSS plugin setup
└── tailwind.config.js  # Custom Tailwind theme, colors, and breakpoints


## Getting Started


### Prerequisites


Ensure you have the following installed and configured before running the project locally:

• Node.js (v16.x or higher recommended)

• npm or yarn

• A DatoCMS account with a configured product schema and read-only API toke

• A Snipcart account with a Public Test/Live API Key


### Installation

**1. Clone the repository:** 

```sh
git clone https://github.com/mmesomasaint/SnipFeet.git
cd SnipFeet
```

**2. Install dependencies:**
```sh
npm install
# or
yarn install
```


**3. Configure environment variables:**

Create a .env.local file in the root directory and add your API keys:env
```sh
NEXT_PUBLIC_DATOCMS_API_TOKEN=your_datocms_read_only_api_token
NEXT_PUBLIC_SNIPCART_API_KEY=your_snipcart_public_api_key
```

**4. Run the development server:**
```sh
npm run dev
# or
yarn dev
```


**5. Open http://localhost:3000 in your browser:** to view the application live.


## Deployment

This project is configured for continuous deployment on Vercel:

1. Push your code to your GitHub repository.
2. Import the repository into your Vercel dashboard.
3. Add the required environment variables `(NEXT_PUBLIC_DATOCMS_API_TOKEN and NEXT_PUBLIC_SNIPCART_API_KEY)` in the Vercel project settings.
4. Trigger a deployment.



## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch (git checkout -b feature/your-feature-name).
3. Commit your changes (git commit -m 'Add some feature').
4. Push to the branch (git push origin feature/your-feature-name).
5. Open a Pull Request.



## License

This project is open-source and available under the [MIT License](https://github.com/mmesomasaint/SnipFeet/blob/main/LICENSE)
