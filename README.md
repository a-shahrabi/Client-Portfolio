# Bee — Designer & Interdisciplinary Artist Portfolio

An artistic, responsive portfolio website for Bee, a Toronto-based graphic designer and interdisciplinary artist. The design is inspired by archival publications, physical collage, aged paper, and editorial art catalogues.

## Live Website

Add the published website address here after deployment:

`https://your-website-address.com`

## Features

- Responsive one-page layout
- Deep forest green, moss, parchment, sand, and muted-rust palette
- Editorial collage-inspired composition
- Animated paper cards and layered parallax
- Pointer-responsive hero artwork
- Scroll-based artwork and typography reveals
- Project hover effects
- Subtle animated paper texture
- Reduced-motion support for accessibility
- Contact-form validation
- Mobile-friendly navigation and layout

## Built With

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts: Archivo and Cormorant Garamond

No framework or build process is required.

## Project Structure

```text
portfolio/
├── index.html
├── README.md
└── images/                  # Add this folder when artwork is available
    ├── artwork-01.jpg
    ├── artwork-02.jpg
    └── workshop.jpg
```

The CSS and JavaScript are currently included inside `index.html`.

## Running the Website Locally

You can preview the website by double-clicking `index.html` and opening it in a browser.

For a better development experience in VS Code, install the **Live Server** extension. Then right-click `index.html` and select **Open with Live Server**.

## Adding Artwork

1. Create an `images` folder beside `index.html`.
2. Place the optimized portfolio images inside that folder.
3. Find an artwork placeholder in `index.html`, such as:

```html
<div class="art-well">
  <span>Add thesis artwork</span>
</div>
```

4. Replace the placeholder with an image:

```html
<div class="art-well">
  <img
    src="images/thesis-artwork.jpg"
    alt="Mixed-media artwork from the Collaging Polemic Jewelry project"
  >
</div>
```

Use meaningful `alt` descriptions so visitors using screen readers can understand the artwork.

## Image Recommendations

- Use `.jpg` or `.webp` for photographs and artwork.
- Use `.png` only when transparency is required.
- Keep most images below 1 MB when possible.
- Use lowercase filenames without spaces, such as `collage-workshop-2023.jpg`.
- Avoid absolute computer paths such as `/Users/name/Desktop/photo.jpg`.

## Contact Form Setup

The contact form is not connected to an email service yet. In `index.html`, find:

```html
action="YOUR_FORM_ENDPOINT_HERE"
```

Replace it with the endpoint supplied by a form service such as Formspree. Until an endpoint is added, the website will display a setup message instead of sending the form.

Never place private passwords or secret API keys directly inside `index.html`.

## Editing the Content

Before publishing, review and confirm:

- Artist name and biography
- Job titles and employment dates
- Education details
- Exhibition and presentation information
- Project descriptions
- Contact information
- Image permissions and credits

## Saving Changes to GitHub

After making changes, open the VS Code terminal inside the project folder and run:

```bash
git status
git add .
git commit -m "Update portfolio website"
git push
```

Use a short, descriptive commit message that explains what changed.

## Deployment

This static website can be hosted using services such as:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

After deployment, add the published URL to the **Live Website** section near the top of this README.

## Accessibility

The website includes keyboard focus styles and respects the visitor's reduced-motion preference. When adding content, preserve descriptive image text, readable color contrast, clear headings, and labeled form fields.

## Credits

Portfolio content and artwork belong to Bee unless otherwise credited.

Website design and development: add your name here.

## License

All artwork, images, and written portfolio content are protected and may not be reused without permission from their owner. Add a separate software license only if you intend to allow others to reuse the website code.
