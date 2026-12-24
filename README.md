# X (Twitter) Clone UI

A responsive front-end UI clone of **X (formerly Twitter)** built with **HTML** and **Tailwind CSS**, featuring a dark-mode aesthetic, Material Symbols icons, a three-column layout, a post composer, sample feed posts, and trending/follow sidebars.

## Features

* **Responsive Three-Column Layout**: Left navigation sidebar (collapses to icons on smaller screens), central timeline feed, and right discovery panel (visible on `md+` screens).
* **Navigation Rail**: Includes Home, Explore, Notifications, Grok, Lists, Bookmarks, Communities, Premium, Profile, More, and a Post button.
* **Feed & Composer**: *For You* / *Following* tabs, a *"What is happening?!"* input bar with media/poll/schedule/location action icons, and sample posts with engagement counters.
* **Discovery Widgets**: Search bar, *What's Happening* trending topics section, and *Who to Follow* cards with follow buttons.

## Project Structure

```text
├── src/                  # Tailwind input/output stylesheet assets (output.css)
├── image.png             # Logo / profile avatar placeholder
├── image2.jpg            # Sample post media (post 1)
├── image3.jpg            # Sample post media (post 2)
├── index.html            # Main X/Twitter clone markup
├── package.json          # Project dependencies and scripts
└── package-lock.json     # Locked dependency tree
## Getting Started

### Prerequisites

* [Node.js](https://nodejs.org/) and npm (for building Tailwind CSS into `./src/output.css`)

### Installation & Running

1. Clone the repository:
   ```bash
   git clone [https://github.com/HeritageAni/](https://github.com/HeritageAni/)<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
   *(Note: `node_modules` should be excluded from Git via `.gitignore`.)*
3. Build or watch your Tailwind CSS so `./src/output.css` is generated (check `package.json` for your exact script name, e.g., `npm run build` or Tailwind CLI).
4. Open `index.html` in your browser (or serve it with a local static server such as VS Code Live Server).

## Built With

* **HTML5**
* **Tailwind CSS** (compiled to `./src/output.css`)
* **Google Material Symbols Outlined**

## Notes & Next Steps

* This project is currently a **static UI prototype** (no backend, authentication, or interactive state wiring yet).
* Add a `.gitignore` containing `node_modules/` before pushing to GitHub.
* Consider replacing placeholder assets (`image.png`, `image2.jpg`, `image3.jpg`) and adding interactivity with JavaScript if you expand it into a full app.

## License

This project is open source and available under the [MIT License](LICENSE).
