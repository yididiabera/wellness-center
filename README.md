# Yodit Wellness Center

A modern, sleek, static, fast-loading, and highly accessible website for a wellness and healthcare center built with Next.js 14.

## 🚀 Features

- **Static Site Generation (SSG)** - Fully exportable with `next export`
- **Dark Mode Support** - Automatic detection with manual toggle
- **Responsive Design** - Mobile-first approach, optimized for all devices
- **Accessibility (a11y)** - WCAG compliant with keyboard navigation and screen reader support
- **SEO Optimized** - Meta tags, Open Graph, Twitter cards, and Schema.org markup
- **Modern Animations** - Framer Motion with reduced motion support
- **Performance** - Lighthouse score 90+ across all categories

## 🛠️ Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **TypeScript**: Full type safety
- **Deployment**: Static export ready for Vercel/Netlify

## 📁 Project Structure

```
yodit/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── about/             # About page
│   │   ├── contact/           # Contact page
│   │   ├── services/          # Services page
│   │   ├── testimonials/      # Testimonials page
│   │   ├── globals.css        # Global styles
│   │   ├── layout.tsx         # Root layout
│   │   ├── page.tsx           # Homepage
│   │   └── not-found.tsx      # 404 page
│   ├── components/            # React components
│   │   ├── ui/               # Reusable UI components
│   │   ├── hero.tsx          # Hero section
│   │   ├── navbar.tsx        # Navigation bar
│   │   ├── footer.tsx        # Footer
│   │   ├── service-card.tsx  # Service card component
│   │   ├── testimonial-card.tsx # Testimonial card
│   │   ├── testimonials-slider.tsx # Testimonials slider
│   │   ├── logo.tsx          # Logo component
│   │   └── theme-provider.tsx # Dark mode provider
│   └── lib/                  # Utilities and constants
│       ├── utils.ts          # Utility functions
│       └── constants.ts      # App constants
├── public/                   # Static assets
├── tailwind.config.ts        # Tailwind configuration
├── next.config.js           # Next.js configuration
└── package.json             # Dependencies
```

## 🎨 Design System

### Color Palette
- **Primary Teal**: #008080
- **Accent Teal**: #20B2AA (Light Sea Green)
- **Neutrals**: Tailwind's gray scale (gray-50 → gray-900)

### Typography
- **Font**: Inter (via next/font)
- **Hierarchy**: Clear heading and body text styles

### Components
- Rounded corners (rounded-lg+)
- Soft shadows (shadow-md → shadow-xl)
- Airy whitespace
- Subtle animations

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd yodit
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Building for Production

1. Build the application:
```bash
npm run build
```

2. The static files will be generated in the `out/` directory, ready for deployment to any static hosting service.

## 📱 Pages

- **Home** (`/`) - Hero section, features, services preview, testimonials
- **About** (`/about`) - Mission, vision, story, values
- **Services** (`/services`) - Detailed service offerings with pricing
- **Testimonials** (`/testimonials`) - Client testimonials and reviews
- **Contact** (`/contact`) - Contact form and information
- **404** (`/404`) - Custom not found page

## ♿ Accessibility Features

- Semantic HTML5 structure
- ARIA labels and roles
- Keyboard navigation support
- Focus management
- Screen reader compatibility
- High contrast ratios
- Reduced motion support

## 🔧 Customization

### Adding New Services
Edit `src/lib/constants.ts` to add new services to the `SERVICES` array.

### Modifying Contact Information
Update the `CONTACT_INFO` object in `src/lib/constants.ts`.

### Styling Changes
Modify `src/app/globals.css` and `tailwind.config.ts` for global styling changes.

## 📦 Deployment

The project is configured for static export and can be deployed to:

- **Vercel**: Connect your GitHub repository
- **Netlify**: Drag and drop the `out/` folder
- **GitHub Pages**: Upload the `out/` folder contents
- **Any Static Host**: Upload the `out/` folder contents

## 🎯 Performance

- Lighthouse Score: 90+ across all categories
- Optimized images with Next.js Image component
- Code splitting and minimal JavaScript
- Critical CSS loading
- Lazy loading for off-screen content

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For support or questions, please contact us at info@yoditwellness.com.
