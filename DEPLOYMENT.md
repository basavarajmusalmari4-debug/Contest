# Vercel Deployment Guide

## 🚀 Deploy to Vercel in 3 Easy Steps

### Method 1: Deploy via Vercel CLI (Recommended)

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel:**
   ```bash
   vercel login
   ```

3. **Deploy:**
   ```bash
   vercel
   ```
   
   Follow the prompts:
   - Set up and deploy? `Y`
   - Which scope? Choose your account
   - Link to existing project? `N`
   - What's your project's name? `lis-visualizer` (or any name)
   - In which directory is your code located? `./`
   - Want to override settings? `N`

4. **Production Deployment:**
   ```bash
   vercel --prod
   ```

Your app will be live at: `https://your-project-name.vercel.app`

---

### Method 2: Deploy via Vercel Dashboard (Easiest)

1. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Ready for deployment"
   git push origin main
   ```

2. **Go to Vercel:**
   - Visit [vercel.com](https://vercel.com)
   - Sign in with GitHub
   - Click "New Project"

3. **Import Repository:**
   - Select your repository
   - Click "Import"

4. **Configure Project:**
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
   - **Install Command**: `npm install`
   - **Root Directory**: `./` (leave as is)

5. **Deploy:**
   - Click "Deploy"
   - Wait 1-2 minutes
   - Your site is live! 🎉

---

### Method 3: Deploy from Local Folder (No Git Required)

1. **Build the project:**
   ```bash
   npm run build
   ```

2. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

3. **Deploy the dist folder:**
   ```bash
   cd dist
   vercel --prod
   ```

---

## 🔧 Environment Variables

This project doesn't require any environment variables. Everything runs client-side!

---

## 📋 Vercel Configuration

The `vercel.json` file is already configured with:
- ✅ Build command: `npm run build`
- ✅ Output directory: `dist`
- ✅ SPA routing handled via rewrites
- ✅ Optimized for static deployment

---

## 🎯 After Deployment

Once deployed, you'll get:
- **Production URL**: `https://your-project-name.vercel.app`
- **Preview URLs**: For every git push
- **Analytics**: Visit your Vercel dashboard
- **Automatic HTTPS**: SSL certificate included
- **Global CDN**: Fast loading worldwide

---

## 🔄 Updating Your Deployment

### Via Git (if using GitHub integration):
```bash
git add .
git commit -m "Update visualization"
git push origin main
```
Vercel will automatically redeploy!

### Via CLI:
```bash
vercel --prod
```

---

## 🐛 Troubleshooting

### Build Fails
- Check `npm run build` works locally
- Ensure all dependencies are in `package.json`
- Check Node.js version compatibility

### Routes Don't Work
- The `vercel.json` rewrites handle SPA routing
- All routes redirect to `index.html`

### Fonts Not Loading
- All Google Fonts are in `index.html`
- They load from Google's CDN automatically

---

## 📊 Performance Tips

Your app is already optimized with:
- ✅ Code splitting via Vite
- ✅ Tree shaking for smaller bundles
- ✅ Minified CSS and JS
- ✅ Optimized Google Fonts loading
- ✅ Lazy loading components

---

## 🎉 Success!

Your LIS Algorithm Visualizer is now:
- 🌍 Live on the internet
- ⚡ Blazing fast with Vercel's CDN
- 🔒 Secure with HTTPS
- 📱 Mobile responsive
- 🎨 Fully functional with all animations

Share your link and submit it for your DSA contest! 🚀
