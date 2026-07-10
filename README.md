# Asmit Parajuli — Personal Portfolio

A clean, modern, and fully responsive single-page portfolio website built with **HTML5** and **CSS3** only (no JavaScript).

## Project Structure

```
portfolio/
├── index.html      # Main HTML file with all sections
├── style.css       # All styling, responsive design, and animations
├── images/         # Folder for profile photo and other assets
└── README.md       # Project documentation
```

## Sections

1. **Hero/Home** — Name, title, introduction, profile image placeholder, and Contact Me button
2. **About Me** — Professional introduction and career goals
3. **Skills** — Technical and soft skills displayed as interactive cards
4. **Education** — Academic timeline with GPA details
5. **Leadership & Activities** — Clubs, volunteering, and extracurriculars
6. **Contact** — Email, phone, location, and social links

## How to Run Locally

1. Clone or download this repository
2. Open the `portfolio` folder
3. Double-click `index.html` to open it in your browser

Alternatively, use a local server:

```bash
# Using Python
cd portfolio
python -m http.server 8000
# Visit http://localhost:8000

# Using VS Code Live Server extension
# Right-click index.html → "Open with Live Server"
```

## Customization

- **Profile photo:** Add `images/profile.jpg` and uncomment the CSS block in `style.css` under the hero section
- **LinkedIn/GitHub:** Replace `#` in `index.html` with your actual profile URLs
- **Colors:** Edit CSS custom properties in `:root` at the top of `style.css`

## Deploy on GitHub Pages

1. Create a new repository on GitHub (e.g., `portfolio`)
2. Push your code:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   git push -u origin main
   ```
3. Go to **Settings → Pages**
4. Under **Source**, select `main` branch and `/ (root)` folder
5. Click **Save** — your site will be live at `https://YOUR_USERNAME.github.io/portfolio/`

## Deploy on Netlify

1. Go to [netlify.com](https://www.netlify.com) and sign up/log in
2. Drag and drop the `portfolio` folder onto the Netlify dashboard, **or**
3. Connect your GitHub repository:
   - Click **Add new site → Import an existing project**
   - Select your GitHub repo
   - Build command: leave empty
   - Publish directory: `/` (root)
   - Click **Deploy**
4. Netlify provides a free `.netlify.app` URL; you can add a custom domain later

## Technologies Used

- HTML5 (semantic tags)
- CSS3 (Flexbox, Grid, custom properties, media queries)
- Google Fonts (Inter)

## Author

**Asmit Parajuli** — BSc CSIT Student  
📧 asmitpara89@gmail.com  
📍 Pokhara, Nepal
