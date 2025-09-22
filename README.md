# My Spline App

A modern Next.js application featuring interactive 3D experiences powered by Spline.

## ✨ Features

- **Interactive 3D Graphics**: Built with Spline for immersive 3D experiences
- **Next.js 15**: Latest Next.js with App Router and Turbopack support
- **TypeScript**: Fully typed for better development experience
- **Tailwind CSS**: Utility-first CSS framework for rapid styling
- **Modern React**: React 19 with latest features
- **ESLint**: Code linting for better code quality

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ 
- npm, yarn, or pnpm

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd my-spline-app
```

2. Install dependencies:
```bash
npm install
# or
yarn install
# or
pnpm install
```

3. Run the development server:
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🛠️ Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build the application for production
- `npm run start` - Start the production server
- `npm run lint` - Run ESLint to check code quality

## 🎨 Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **3D Graphics**: [Spline](https://spline.design/) with [@splinetool/react-spline](https://github.com/splinetool/react-spline)
- **Bundler**: [Turbopack](https://turbo.build/pack)
- **Linting**: [ESLint](https://eslint.org/)

## 📁 Project Structure

```
my-spline-app/
├── public/               # Static assets
├── src/
│   └── app/             # Next.js App Router
│       ├── globals.css  # Global styles
│       ├── layout.tsx   # Root layout
│       └── page.tsx     # Home page with Spline scene
├── eslint.config.mjs    # ESLint configuration
├── next.config.ts       # Next.js configuration
├── tailwind.config.ts   # Tailwind CSS configuration
├── tsconfig.json        # TypeScript configuration
└── package.json         # Dependencies and scripts
```

## 🎮 Spline Integration

This app showcases 3D interactive content using Spline. The main scene is embedded in the home page and loads from:
```
https://prod.spline.design/h60L8UJjPxwubKxo/scene.splinecode
```

To customize the 3D scene:
1. Create or edit your scene at [spline.design](https://spline.design/)
2. Export your scene and get the scene URL
3. Update the scene URL in `src/app/page.tsx`

## 🚀 Deployment

### Vercel (Recommended)

The easiest way to deploy is using [Vercel](https://vercel.com/):

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy with zero configuration

### Other Platforms

This Next.js app can be deployed to any platform that supports Node.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you have any questions or need help:
- Check out the [Next.js Documentation](https://nextjs.org/docs)
- Visit [Spline Documentation](https://docs.spline.design/)
- Open an issue in this repository

---

Built with ❤️ using Next.js and Spline
