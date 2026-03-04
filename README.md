# 📰 PWA News Aggregator

A production-ready Progressive Web Application (PWA) built with Next.js 16, TypeScript, and Tailwind CSS. Features offline support, push notifications, and responsive design.

## 🚀 Features

- **📱 Progressive Web App**: Installable, offline-first design
- **🔔 Push Notifications**: Subscribe to news updates
- **💾 Offline Support**: IndexedDB for bookmarks, service worker caching
- **📰 News Categories**: Business, Technology, Sports, Entertainment, Health, Science
- **🎨 Modern UI**: Responsive design with Tailwind CSS
- **🔍 Search & Filter**: Dynamic category navigation
- **📖 Article Reading**: Full article view with bookmark/share functionality
- **⚡ Performance**: Optimized with Lighthouse 90+ score target
- **🐳 Docker Ready**: Containerized deployment included

## 🛠️ Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **PWA**: next-pwa with Workbox
- **Database**: IndexedDB (idb library)
- **API**: NewsAPI.org
- **Notifications**: Web Push API with VAPID
- **Containerization**: Docker & Docker Compose

## 📋 Prerequisites

- Node.js 18+ 
- npm or yarn
- Docker & Docker Compose (for containerized deployment)
- Git

## 🚀 Quick Start

### Option 1: Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd pwa-news
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your actual API keys
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

5. **Open browser**
   Navigate to `http://localhost:3000`

### Option 2: Docker Deployment

1. **Clone and navigate**
   ```bash
   git clone <repository-url>
   cd pwa-news
   ```

2. **Set up environment**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Run with Docker Compose**
   ```bash
   docker-compose up --build
   ```

4. **Access application**
   Navigate to `http://localhost:3000`

## ⚙️ Environment Variables

Create a `.env.local` file with the following variables:

```env
# Required: NewsAPI Key (get from https://newsapi.org/register)
NEXT_PUBLIC_NEWS_API_KEY=your_newsapi_key_here

# Required: VAPID Public Key (generate with `npx web-push generate-vapid-keys`)
NEXT_PUBLIC_VAPID_PUBLIC_KEY=your_vapid_public_key_here

# Optional: Environment
NODE_ENV=development
```

### Getting API Keys

1. **NewsAPI Key**:
   - Visit [NewsAPI.org](https://newsapi.org/register)
   - Sign up for a free account
   - Copy your API key

2. **VAPID Keys** (for Push Notifications):
   ```bash
   npm install -g web-push
   web-push generate-vapid-keys
   ```
   - Copy the public key to `.env.local`
   - Keep the private key secure (not needed in browser)

## 📁 Project Structure

```
pwa-news/
├── app/                    # Next.js App Router pages
│   ├── page.tsx            # Homepage with news feed
│   ├── category/[slug]/      # Dynamic category pages
│   ├── article/[id]/        # Article detail pages
│   └── bookmarks/           # Saved bookmarks page
├── components/              # Reusable React components
│   ├── Navbar.tsx           # Navigation header
│   ├── ArticleCard.tsx       # News article card
│   ├── CategoryTabs.tsx      # Category navigation
│   ├── BookmarkButton.tsx    # Bookmark functionality
│   ├── ShareButton.tsx       # Article sharing
│   └── SubscribeButton.tsx   # Push notifications
├── lib/                    # Utility libraries
│   ├── api.ts               # NewsAPI integration
│   ├── db.ts                # IndexedDB operations
│   └── notifications.ts     # Push notification helpers
├── public/                  # Static assets
│   ├── manifest.json         # PWA manifest
│   ├── icon-192.svg         # App icons
│   └── icon-512.svg
├── worker/                  # Service worker
│   └── index.js             # Custom worker logic
├── tests/                   # Test files
├── Dockerfile               # Container configuration
├── docker-compose.yml       # Multi-container setup
├── .env.example            # Environment template
└── README.md               # This file
```

## 🧪 Testing

### Run Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

### Test Structure

- **Unit Tests**: Component logic, utility functions
- **Integration Tests**: API integration, database operations
- **E2E Tests**: User flows, PWA functionality

## 📱 PWA Features

### Offline Support
- Service worker caches articles and images
- Background sync for bookmarked articles
- Offline page fallbacks

### Push Notifications
- Subscribe to news updates
- Permission handling
- Cross-browser compatibility

### Installability
- App manifest for installation
- Splash screens and icons
- Standalone mode support

## 🔧 Development Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run test         # Run tests
npm run lighthouse    # Run Lighthouse audit
```

## 📊 Performance

### Optimization Features
- Image lazy loading
- Service worker caching
- Code splitting
- Tree shaking
- Compression ready

### Lighthouse Score Targets
- **Performance**: 90+
- **Accessibility**: 95+
- **Best Practices**: 90+
- **SEO**: 90+

## 🚢 Deployment

### Production Deployment

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Deploy with Docker**
   ```bash
   docker-compose up -d
   ```

3. **Environment Setup**
   - Set production environment variables
   - Configure SSL certificate
   - Set up CDN for static assets

### Platform-Specific Deployment

- **Vercel**: Connect repository, automatic deployment
- **Netlify**: Connect repository, configure build settings
- **AWS**: Use Docker container on ECS or Fargate
- **Google Cloud**: Deploy to Cloud Run

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Run tests and ensure they pass
6. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Troubleshooting

### Common Issues

1. **"No articles found"**
   - Check NewsAPI key in `.env.local`
   - Verify API key is valid and active

2. **Push notifications not working**
   - Ensure VAPID public key is set
   - Check browser notification permissions
   - Verify service worker is registered

3. **Docker build fails**
   - Check Node.js version (requires 18+)
   - Verify all dependencies are in package.json

4. **Performance issues**
   - Run Lighthouse audit
   - Check service worker caching
   - Optimize images and assets

### Getting Help

- Check the [Issues](../../issues) page
- Review [Discussions](../../discussions)
- Consult Next.js [Documentation](https://nextjs.org/docs)

---

**Built with ❤️ for modern web development**

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
