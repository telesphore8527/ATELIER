# L'Atelier Beauté

A polished, responsive salon website for **L'Atelier Beauté**, a premium hair and beauty atelier in Douala, Cameroon. The site presents the salon's services, portfolio, pricing, testimonials, and contact information, with direct booking through WhatsApp.

## Features

- Responsive layout for desktop, tablet, and mobile devices
- Animated hero carousel and parallax-style showcase
- Complete services, portfolio, pricing, and testimonials sections
- Filterable image gallery with a full-screen lightbox
- Pre-filled WhatsApp reservation form
- Floating WhatsApp shortcut
- Built-in visual content editor
- Local draft management through `localStorage`
- Standalone HTML and ZIP export tools
- Locally hosted WebP images for fast loading
- Smooth navigation, reveal animations, custom cursor, and scroll progress
- No build system or JavaScript framework required

## Preview

### Run locally

No installation is required. Download or clone the repository, then open `index.html` directly in a modern browser.

For the most reliable local preview, serve the project through a lightweight HTTP server:

```bash
git clone https://github.com/telesphore8527/ATELIER.git
cd ATELIER
python3 -m http.server 8080
```

Visit `http://localhost:8080`.

> Opening the file with `file://` works for most content, but local HTTP hosting is recommended for consistent image loading and browser behavior.

## Project Structure

```text
.
├── index.html        # Complete website, styles, markup, and application logic
├── config.js         # Editable brand, content, services, gallery, and pricing data
├── LISEZ-MOI.txt     # French quick-start guide included in exported ZIP packages
├── README.md         # English project documentation
└── images/
    └── *.webp        # Optimized local visual assets
```

## Configuration

The site's public content is centralized in `config.js` through `window.SALON_CONFIG`.

It includes:

- Brand name, address, contact details, and opening hours
- Hero text and carousel images
- About section content and statistics
- Service names, durations, descriptions, and prices
- Gallery entries and categories
- Pricing packages
- Customer testimonials
- WhatsApp number and social media links

Example:

```js
window.SALON_CONFIG = {
  brand: {
    name: "L'Atelier Beauté",
    city: "Douala, Cameroun",
    whatsapp: "237654202841",
    whatsappDisplay: "+237 654 20 28 41",
  },
  // Additional configuration follows...
};
```

Edit `config.js` to update these values, and replace the WebP files in `images/` or update their paths in the configuration.

## Built-in Admin

The website includes a visual content editor behind the **Espace gérant** control in the footer.

You can also open it through:

- The configured admin URL fragment
- `Ctrl + Shift + A`

The editor allows you to update the:

- Brand identity and contact information
- Hero content
- Services and prices
- Gallery
- Pricing packages
- Testimonials

Changes are saved as a browser-local draft with `localStorage`. Use **Réinitialiser** to discard the draft and restore `config.js`.

### Export Options

- **Exporter HTML** creates a single, self-contained HTML file.
- **Exporter ZIP** creates a portable package containing `index.html`, `config.js`, `LISEZ-MOI.txt`, and the required images.

### Admin Security Notice

The admin interface is implemented entirely in the browser and is not a server-side authentication system. The password protects convenience access only and should not be treated as a security boundary. Do not store sensitive information in this static site or expose a production deployment to untrusted content editing.

## WhatsApp Reservations

The reservation form collects the customer's name, phone number, optional email, preferred service, date, and message. Submitting the form opens WhatsApp with a preformatted booking request addressed to the number configured in `config.js`.

Update this value to change the destination:

```js
brand: {
  whatsapp: "237654202841",
}
```

Use the international dialing format without `+`, spaces, or dashes.

## Deployment

### GitHub Pages

1. Push the project to the repository's `main` branch.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**.
4. Choose `main` and the `/ (root)` folder.
5. Save the configuration.

The site can also be deployed to any static hosting provider, including Netlify, Vercel, Cloudflare Pages, or a standard web server.

No environment variables or server-side dependencies are needed.

## External Resources

The page loads:

- [Google Fonts](https://fonts.google.com/) for Outfit and Playfair Display
- [Font Awesome 6.5.2](https://fontawesome.com/) for icons

The core website and all salon images remain local. The external resources require an internet connection when the page is loaded; the main experience has no build-time dependencies.

## Browser Support

Use a current release of Chrome, Edge, Firefox, or Safari for the full feature set, including local exports and WebP image support.
