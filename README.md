# Personal Project Showcase

A simple, clean, and responsive webpage to showcase personal projects, hosted on GitHub Pages.

## 🌐 Live Site

Once GitHub Pages is enabled, your site will be available at:
`https://jeff18616748.github.io/webpage/`

## 🚀 Setup GitHub Pages

1. Go to your repository settings on GitHub
2. Navigate to **Pages** in the left sidebar
3. Under **Source**, select the branch you want to deploy (e.g., `main` or `copilot/add-github-pages-setup`)
4. Click **Save**
5. Your site will be live in a few minutes!

## ✏️ Customization

### Adding Your Projects

Edit `index.html` and update the project cards in the Projects section:

```html
<article class="project-card">
    <h3>Your Project Title</h3>
    <p class="project-description">
        Description of your project and technologies used.
    </p>
    <div class="project-links">
        <a href="https://your-project-url.com" class="btn">View Project</a>
        <a href="https://github.com/yourusername/your-repo" class="btn btn-secondary">Source Code</a>
    </div>
</article>
```

### Customizing Colors

Edit `styles.css` to change the color scheme. The main gradient is in the header section:

```css
header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### Customizing Content

- **Header**: Update the `<h1>` and tagline in the header section
- **About**: Modify the intro section to describe yourself and your work
- **Footer**: Update the copyright text in the footer

## 📱 Features

- ✅ Responsive design (mobile-friendly)
- ✅ Modern gradient header
- ✅ Project card grid layout
- ✅ Hover effects on cards
- ✅ Clean, professional styling
- ✅ Easy to customize

## 🛠️ Technologies Used

- HTML5
- CSS3 (with Flexbox and Grid)
- No frameworks required - pure HTML/CSS

## 📄 License

Feel free to use this template for your own projects!