The Global Gazette - News Portal Template

A high-performance, responsive, and typographically rich news landing page template built with a modern "Bento Box" design philosophy. This project serves as a sophisticated starting point for digital journalism platforms, news aggregators, or personal blogs.

📰 Project Overview

The Global Gazette is designed to mimic the feel of a premium broadsheet newspaper while maintaining the speed and interactivity of a modern web application. It features a unique Single Page Application (SPA) logic within a single file, allowing users to browse different news categories without page refreshes.

✨ Key Features

Dynamic Navigation Engine: Built-in JavaScript router that swaps content based on selected categories (World, Tech, Politics, etc.).

Live Market Ticker: A real-time (mocked) financial ticker that fluctuates stock and commodity prices to create a "live newsroom" atmosphere.

Auto-Updating Metadata:

Live Clock: High-precision time display updating every second.

Contextual Date: Automatically formats and displays the current local date.

Weather Integration: Placeholder for real-time weather data.

Professional Typography: Strategic pairing of Playfair Display (Serif) for headlines and Inter (Sans-serif) for body text and UI.

Responsive "Bento" Layout: A grid-based system that reorganizes content seamlessly from a 12-column desktop view to a single-column mobile view.

Immersive Search: A full-screen, backdrop-blurred search overlay for a premium user experience.

🛠️ Tech Stack

HTML5: Semantic structure for SEO and accessibility.

Tailwind CSS: Utility-first styling for rapid, responsive design and modern UI components.

Vanilla JavaScript: Handles all logic, including the navigation engine, tickers, and modal interactions (no heavy frameworks required).

Google Fonts: Integrated Playfair Display and Inter.

Font Awesome: Used for scalable vector iconography.

🚀 Getting Started

Since the project is built as a self-contained unit, getting started is simple:

Clone the repository (or download index.html).

Open the file: Simply double-click index.html in your browser.

No dependencies needed: All styles and scripts are loaded via CDN, so no npm install is required for the basic template.

📂 File Structure

.
└── index.html       # All structure, styles, and logic (100% self-contained)
└── README.md        # Project documentation


🔧 Customization

Changing the News Content

The content is managed via the CATEGORIES object within the <script> tag. To add or change articles, simply update the keys:

const CATEGORIES = {
    Tech: {
        hero: {
            title: "Your New Headline",
            desc: "Your story description...",
            // ...
        }
    }
};


Adjusting the Ticker

To add more stocks or assets to the live markets bar, update the MARKETS array:

const MARKETS = [dummy data)
    { name: 'S&P 500', value: 5123.44, change: 0.12 },
    // Add your items here
];


📝 License

This project is open-source and free to use for personal or commercial projects.

Created with focus on performance, accessibility, and high-end editorial design.
