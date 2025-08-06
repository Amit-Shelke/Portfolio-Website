# Amit Shelke - Personal Portfolio Website

A modern, responsive portfolio website showcasing Amit Shelke's skills, projects, and experience as a Final Year B.E Computer Engineering Student and aspiring Backend Developer.

## 🌟 Features

- **Responsive Design**: Optimized for all devices (mobile, tablet, desktop)
- **Modern UI**: Clean and professional design using TailwindCSS
- **Smooth Animations**: CSS animations and JavaScript interactions
- **Contact Form**: Functional contact form with EmailJS integration
- **Interactive Elements**: Hover effects, smooth scrolling, and dynamic content
- **SEO Optimized**: Proper meta tags and semantic HTML structure
- **Fast Loading**: Optimized assets and efficient code structure

## 📋 Sections

1. **Hero Section**: Introduction with tagline and call-to-action buttons
2. **About Me**: Personal background and professional interests
3. **Education**: Academic journey with timeline layout
4. **Technical Skills**: Programming languages, tools, and technologies
5. **Projects**: Featured projects with descriptions and tech stacks
6. **Achievements**: Certifications and accomplishments
7. **Contact**: Contact information and functional contact form

## 🚀 Quick Start

### Prerequisites
- A modern web browser
- Basic knowledge of HTML, CSS, and JavaScript (for customization)

### Installation

1. **Clone or Download** the project files
2. **Open** `index.html` in your web browser
3. **Customize** the content as needed (see customization section below)

### Local Development

For local development, you can use any local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## ⚙️ Setup Instructions

### 1. Contact Form Setup (EmailJS)

The contact form uses EmailJS to send emails. Follow these steps to set it up:

1. **Sign up** for a free account at [EmailJS](https://www.emailjs.com/)
2. **Create an Email Service**:
   - Go to Email Services in your dashboard
   - Add a new service (Gmail, Outlook, etc.)
   - Connect your email account

3. **Create an Email Template**:
   - Go to Email Templates
   - Create a new template
   - Use variables: `{{from_name}}`, `{{from_email}}`, `{{subject}}`, `{{message}}`

4. **Update the JavaScript**:
   - Open `script.js`
   - Replace `YOUR_EMAILJS_USER_ID` with your EmailJS User ID
   - Replace `YOUR_SERVICE_ID` with your Email Service ID
   - Replace `YOUR_TEMPLATE_ID` with your Email Template ID

Example:
```javascript
emailjs.init("user_abc123def456"); // Your User ID
emailjs.send('service_xyz789', 'template_abc123', templateParams);
```

### 2. Profile Photo

Replace the placeholder image with your actual photo:

1. **Add your photo** to the project folder
2. **Update** the image source in `index.html`:
   ```html
   <img src="path/to/your/photo.jpg" alt="Amit Shelke" class="w-32 h-32 rounded-full mx-auto mb-6 border-4 border-white shadow-lg">
   ```

### 3. Social Media Links

Update the social media links in `index.html` and `script.js` with your actual profiles:

```html
<a href="https://github.com/your-username" target="_blank" class="social-link">
    <i class="fab fa-github"></i>
</a>
<a href="https://linkedin.com/in/your-profile" target="_blank" class="social-link">
    <i class="fab fa-linkedin"></i>
</a>
```

### 4. Project Links

Update the project links with actual GitHub repositories and live demos:

```html
<div class="project-links">
    <a href="https://github.com/your-username/project-name" class="project-link">
        <i class="fab fa-github mr-2"></i>
        Code
    </a>
    <a href="https://your-project-demo.com" class="project-link">
        <i class="fas fa-external-link-alt mr-2"></i>
        Live Demo
    </a>
</div>
```

## 🎨 Customization

### Colors and Styling

The website uses TailwindCSS for styling. You can customize colors by modifying the CSS classes in `index.html` and `styles.css`.

Main color scheme:
- Primary Blue: `blue-600`
- Background: `gray-50`, `gray-100`
- Text: `gray-900`, `gray-600`

### Adding New Sections

To add a new section:

1. **Add navigation link** in the nav menu
2. **Create section** with proper ID
3. **Add content** following the existing structure
4. **Update JavaScript** if needed for interactions

### Modifying Skills

Update the skills section by modifying the skill bars in `index.html`:

```html
<div class="skill-item">
    <span class="skill-name">Your Skill</span>
    <div class="skill-bar">
        <div class="skill-progress" style="width: 85%"></div>
    </div>
</div>
```

## 📱 Responsive Design

The website is fully responsive and includes:

- **Mobile-first** design approach
- **Breakpoints**: sm (640px), md (768px), lg (1024px), xl (1280px)
- **Mobile menu** for smaller screens
- **Optimized images** and layouts for all devices

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio. If you find any bugs or have suggestions for improvements, please open an issue or submit a pull request.

## 📞 Support

If you need help setting up or customizing the portfolio:

1. Check the [EmailJS documentation](https://www.emailjs.com/docs/)
2. Review the [TailwindCSS documentation](https://tailwindcss.com/docs)
3. Open an issue in this repository

## 🎯 About Amit Shelke

**Final Year B.E Computer Engineering Student | Aspiring Backend Developer**

- **Location**: Pune, Maharashtra, India
- **Email**: amitshelke499@gmail.com
- **Phone**: +91-7558782957
- **GitHub**: [github.com/Amit-Shelke](https://github.com/Amit-Shelke)
- **LinkedIn**: [linkedin.com/in/amitshelke](https://linkedin.com/in/amitshelke)

Specializing in backend development, cloud technologies, and scalable systems with expertise in Python, Java, AWS, and modern web technologies.

---

**Built with ❤️ using HTML5, CSS3 (TailwindCSS), and JavaScript** 