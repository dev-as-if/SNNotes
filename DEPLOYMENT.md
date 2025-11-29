# Deployment Guide for Render and Vercel

This guide will help you deploy MaterialPro to production on Render (backend) and Vercel (frontend).

## Prerequisites

1. GitHub account
2. Render account (for backend)
3. Vercel account (for frontend)
4. MongoDB Atlas account
5. Razorpay account
6. MailerSend account (for contact form emails)

## Backend Deployment on Render

### Step 1: Prepare Backend

1. Ensure your backend code is pushed to GitHub
2. Create a `.env` file with all required environment variables (see below)

### Step 2: Create Render Web Service

1. Go to [Render Dashboard](https://dashboard.render.com/)
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Select the repository and branch
5. Configure the service:
   - **Name**: `materialpro-backend` (or your preferred name)
   - **Root Directory**: `backend`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free or Paid (Free has limitations)

### Step 3: Environment Variables on Render

Add these environment variables in Render dashboard:

```env
# Database
MONGODB_URI=your_mongodb_atlas_connection_string

# JWT
JWT_SECRET=your_very_secure_jwt_secret_key_here
JWT_EXPIRES_IN=7d

# Admin
ADMIN_USERNAME=admin@yourinstitute.com
ADMIN_PASSWORD_PLAIN=your_admin_password

# Razorpay
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

# MailerSend SMTP
MAILERSEND_SMTP_HOST=smtp.mailersend.net
MAILERSEND_SMTP_PORT=587
MAILERSEND_SMTP_USER=your_mailersend_smtp_user
MAILERSEND_SMTP_PASSWORD=your_mailersend_smtp_password
MAILERSEND_FROM_EMAIL=noreply@yourdomain.com

# Frontend URL (for CORS)
FRONTEND_URL=https://your-frontend-domain.vercel.app

# Environment
NODE_ENV=production
PORT=10000
```

### Step 4: Deploy

1. Click "Create Web Service"
2. Render will automatically build and deploy your backend
3. Note the service URL (e.g., `https://materialpro-backend.onrender.com`)

## Frontend Deployment on Vercel

### Step 1: Prepare Frontend

1. Ensure your frontend code is pushed to GitHub
2. Create a `.env` file with required variables (see below)

### Step 2: Create Vercel Project

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click "Add New..." → "Project"
3. Import your GitHub repository
4. Configure the project:
   - **Framework Preset**: Vite
   - **Root Directory**: `frontend`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
   - **Install Command**: `npm install`

### Step 3: Environment Variables on Vercel

Add these environment variables in Vercel dashboard:

```env
# API URL (your Render backend URL)
VITE_API_URL=https://your-backend-url.onrender.com/api

# reCAPTCHA (optional)
VITE_RECAPTCHA_SITE_KEY=your_recaptcha_site_key
```

### Step 4: Deploy

1. Click "Deploy"
2. Vercel will automatically build and deploy your frontend
3. Note the deployment URL (e.g., `https://materialpro.vercel.app`)

## Post-Deployment Steps

### 1. Update CORS Settings

Update `FRONTEND_URL` in Render backend environment variables with your Vercel frontend URL.

### 2. Update Frontend API URL

Update `VITE_API_URL` in Vercel with your Render backend URL.

### 3. Configure Razorpay Webhooks

1. Go to Razorpay Dashboard → Settings → Webhooks
2. Add webhook URL: `https://your-backend-url.onrender.com/api/webhooks/razorpay`
3. Select events: `payment.captured`, `payment.failed`
4. Copy the webhook secret and add to Render environment variables:
   ```
   RAZORPAY_WEBHOOK_SECRET=your_webhook_secret
   ```

### 4. Test the Application

1. Test admin login
2. Test material upload
3. Test payment flow
4. Test contact form
5. Test preview images

## Environment Variables Reference

### Backend (Render)

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGODB_URI` | MongoDB Atlas connection string | Yes |
| `JWT_SECRET` | Secret key for JWT tokens | Yes |
| `JWT_EXPIRES_IN` | JWT expiration time | No (default: 7d) |
| `ADMIN_USERNAME` | Admin username/email | Yes |
| `ADMIN_PASSWORD_PLAIN` | Admin password (plain text) | Yes |
| `RAZORPAY_KEY_ID` | Razorpay API key ID | Yes |
| `RAZORPAY_KEY_SECRET` | Razorpay API key secret | Yes |
| `RAZORPAY_WEBHOOK_SECRET` | Razorpay webhook secret | Yes |
| `MAILERSEND_SMTP_HOST` | MailerSend SMTP host | Yes |
| `MAILERSEND_SMTP_PORT` | MailerSend SMTP port | Yes |
| `MAILERSEND_SMTP_USER` | MailerSend SMTP username | Yes |
| `MAILERSEND_SMTP_PASSWORD` | MailerSend SMTP password | Yes |
| `MAILERSEND_FROM_EMAIL` | From email address | Yes |
| `FRONTEND_URL` | Frontend URL for CORS | Yes |
| `NODE_ENV` | Environment (production) | Yes |
| `PORT` | Server port | No (default: 5000) |

### Frontend (Vercel)

| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_API_URL` | Backend API URL | Yes |
| `VITE_RECAPTCHA_SITE_KEY` | Google reCAPTCHA site key | No |

## Troubleshooting

### Backend Issues

1. **Build fails**: Check Node.js version (should be 18+)
2. **Database connection fails**: Verify MongoDB URI and network access
3. **CORS errors**: Check FRONTEND_URL matches your Vercel URL
4. **Preview images not loading**: Check GridFS bucket initialization

### Frontend Issues

1. **API calls fail**: Verify VITE_API_URL is correct
2. **Build fails**: Check for TypeScript/ESLint errors
3. **Images not loading**: Check image paths and API URLs

## Security Checklist

- [ ] All environment variables are set
- [ ] JWT_SECRET is strong and unique
- [ ] Admin password is secure
- [ ] MongoDB Atlas has IP whitelist configured
- [ ] Razorpay webhook secret is set
- [ ] CORS is properly configured
- [ ] HTTPS is enabled (automatic on Render/Vercel)
- [ ] Rate limiting is enabled
- [ ] Helmet security headers are enabled

## Monitoring

1. **Render**: Check logs in Render dashboard
2. **Vercel**: Check logs in Vercel dashboard
3. **MongoDB**: Monitor in MongoDB Atlas dashboard
4. **Razorpay**: Check webhook logs in Razorpay dashboard

## Support

For issues or questions:
- Check application logs
- Verify environment variables
- Test API endpoints directly
- Check database connectivity

