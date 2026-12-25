# Forma — 3D Portfolio Generator

Forma is a responsive portfolio builder with a live, interactive 3D scene. Edit your profile, projects, links, skills, and accent colour; preview the result instantly; then export a standalone HTML portfolio or your profile data as JSON.

## Features

- Interactive Three.js scene with orbit controls, floating geometry, lighting, and stars.
- Live profile preview while editing.
- Profile, projects, and social-link editor tabs.
- Custom accent colour and comma-separated skills.
- Export a standalone `my-portfolio.html` website.
- Export and reuse your content as `portfolio-data.json`.
- Responsive dark UI built with React and Vite.

## Tech stack

- React 18
- Vite
- Three.js
- React Three Fiber
- Drei
- Lucide React

## Requirements

- Node.js 18.0 or newer
- npm (included with Node.js)

## Run locally

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/3d-portfolio-generator.git

# 2. Enter the project folder
cd 3d-portfolio-generator

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

The optimized site is generated in the `dist/` directory.

## How to use

1. Edit your name, title, bio, location, skills, and accent colour in **Profile**.
2. Add your two featured projects in **Projects**.
3. Update your email, website, GitHub, and LinkedIn details in **Links**.
4. Drag the 3D preview to rotate the scene.
5. Select **Export site** to download a standalone HTML portfolio.
6. Select **Export data** to download your profile as JSON.

## Project structure

```text
3d-portfolio-generator/
├── index.html
├── package.json
├── README.md
├── LICENSE
├── .gitignore
└── src/
    ├── App.jsx
    ├── main.jsx
    └── styles.css
```

## Notes

- The editor runs entirely in your browser. Your profile is not uploaded to a server.
- The exported HTML is a clean, standalone profile page. The interactive 3D editor itself is the React application.
- Replace the example content and social links before publishing.
- Google Fonts are loaded from Google Fonts; the app otherwise runs locally.

## License

Released under the MIT License. See [LICENSE](./LICENSE).
