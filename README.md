# MaterialPro - MERN Notes-Sharing & Monetization Platform

A fully production-ready MERN-stack web application that allows coaching institutes to sell and distribute educational PDFs (class notes, test papers, DPPs, modules) with zero friction for buyers.

## 🚀 Key Features

- **No Mandatory Registration**: Buyers can purchase materials with just email and mobile
- **Instant Downloads**: Download PDFs immediately after payment (no email links, no expiring URLs)
- **Secure Admin Panel**: Admin-only backend with seeded credentials
- **Razorpay Integration**: Full INR payment integration with webhook fallback
- **GridFS Storage**: All files stored securely in MongoDB Atlas GridFS
- **Modern UI**: Mobile-first interface with MUI + subtle 3D enhancements (react-three-fiber)
- **Deploy Ready**: Configured for Vercel (frontend) + Render (backend)

## 📋 Tech Stack

### Frontend
- React 18 + Vite
- Material-UI (MUI) v5
- React Router v6
- Zustand (state management)
- Axios
- Framer Motion (animations)
- react-three-fiber + drei (3D elements)
- react-hot-toast (notifications)
- react-helmet-async (SEO)
- react-google-recaptcha-v3

### Backend
- Node.js 20 + Express
- Mongoose 8+
- GridFSBucket (MongoDB file storage)
- Razorpay Node SDK
- bcryptjs, jsonwebtoken
- express-rate-limit, helmet, cors, compression
- winston + morgan (logging)
- google-recaptcha (verification)
- pdfjs-dist + canvas (PDF processing)

### Database
- MongoDB Atlas (with GridFS)

## 📦 Installation & Setup

### Prerequisites
- Node.js 20+
- MongoDB Atlas account (or local MongoDB)
- Razorpay account (test or live keys)
- reCAPTCHA v3 keys (Google)

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file in backend directory:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=your_mongodb_atlas_connection_string

JWT_SECRET=your_super_secret_jwt_key_min_64_chars
JWT_EXPIRES_IN=7d

ADMIN_USERNAME=admin@yourinstitute.com
ADMIN_PASSWORD_PLAIN=SuperSecret123!

RAZORPAY_KEY_ID=rzp_test_...
RAZORPAY_KEY_SECRET=...
RAZORPAY_WEBHOOK_SECRET=webhook_secret_123

RECAPTCHA_SITE_KEY=...
RECAPTCHA_SECRET_KEY=...

FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:5000
```

4. Start the backend server:
```bash
npm run dev
```

The backend will automatically seed an admin user on first startup if it doesn't exist.

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file in frontend directory:
```env
VITE_API_URL=http://localhost:5000
VITE_RECAPTCHA_SITE_KEY=your_recaptcha_site_key
```

4. Start the development server:
```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`

## 🔐 Admin Access

Default admin credentials (will be created automatically on first startup):
- **Username**: `admin@yourinstitute.com` (or value from `ADMIN_USERNAME` in `.env`)
- **Password**: `SuperSecret123!` (or value from `ADMIN_PASSWORD_PLAIN` in `.env`)

**Important**: Change these credentials in production!

## 💳 Razorpay Setup

### Test Mode

1. Create a Razorpay account at https://razorpay.com
2. Navigate to Settings → API Keys
3. Generate test keys
4. Add keys to backend `.env`:
   - `RAZORPAY_KEY_ID=rzp_test_...`
   - `RAZORPAY_KEY_SECRET=...`
   - `RAZORPAY_WEBHOOK_SECRET=your_webhook_secret`

### Test Cards

Use these test cards for testing payments:

| Card Number | CVV | Expiry | Name |
|------------|-----|--------|------|
| 4111 1111 1111 1111 | Any | Any future date | Any name |
| 5555 5555 5555 4444 | Any | Any future date | Any name |

**Note**: Use any CVV and future expiry date for test cards.

### Webhook Setup

1. In Razorpay Dashboard, go to Settings → Webhooks
2. Create a new webhook with URL: `https://your-backend-url.com/api/webhooks/razorpay`
3. Select events: `payment.captured`, `payment.refunded`
4. Copy the webhook secret and add to `.env` as `RAZORPAY_WEBHOOK_SECRET`

## 📱 API Endpoints

### Public Routes

- `GET /api/materials` - Get all materials (with filters, pagination)
- `GET /api/materials/featured` - Get featured materials
- `GET /api/materials/:id` - Get material details
- `GET /api/materials/:id/preview` - Get preview image
- `POST /api/checkout/free` - Free material checkout
- `POST /api/checkout/create-order` - Create Razorpay order
- `POST /api/checkout/verify` - Verify payment and create order
- `GET /api/download/free/:materialId` - Download free material
- `GET /api/download/paid/:orderId` - Download paid material

### Admin Routes (Protected)

- `POST /api/admin/login` - Admin login
- `GET /api/admin/dashboard` - Dashboard stats
- `POST /api/admin/materials` - Create material
- `PUT /api/admin/materials/:id` - Update material
- `DELETE /api/admin/materials/:id` - Delete material
- `GET /api/admin/orders` - Get all orders
- `GET /api/admin/orders/csv` - Export orders as CSV
- `POST /api/admin/refund/:orderId` - Process refund
- `POST /api/admin/logout` - Logout

### Webhooks

- `POST /api/webhooks/razorpay` - Razorpay webhook handler

## 🚢 Deployment

### Frontend (Vercel)

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Navigate to frontend directory and deploy:
```bash
cd frontend
vercel
```

3. Add environment variables in Vercel dashboard:
   - `VITE_API_URL=https://your-backend-url.com`
   - `VITE_RECAPTCHA_SITE_KEY=your_recaptcha_site_key`

4. Configure custom domain if needed.

### Backend (Render)

1. Create a new Web Service on Render
2. Connect your GitHub repository
3. Set build command: `cd backend && npm install`
4. Set start command: `cd backend && npm start`
5. Add environment variables in Render dashboard (same as `.env` file)
6. Enable Persistent Disk if needed (optional, GridFS doesn't require it)
7. Set custom domain if needed

### Environment Variables for Production

Update these in your deployment platforms:

**Backend (.env on Render):**
- Set `NODE_ENV=production`
- Use production MongoDB URI
- Use production Razorpay keys
- Set production `FRONTEND_URL` and `BACKEND_URL`
- Use strong `JWT_SECRET` (64+ characters)
- Change admin credentials

**Frontend (.env on Vercel):**
- Set production `VITE_API_URL`
- Use production reCAPTCHA site key

## 📊 Database Collections

### Materials
- Stores material metadata (title, description, price, etc.)
- References GridFS file IDs for PDF, preview, and cover images
- Supports versioning (multiple PDF versions per material)

### Orders
- Stores payment information
- Links to materials and buyer details
- Tracks payment status (captured, refunded, failed)

### Downloads
- Analytics collection for download tracking
- Records free and paid downloads

### Admin
- Stores admin user credentials (hashed passwords)

## 🔒 Security Features

- **reCAPTCHA v3**: All checkout actions protected
- **Rate Limiting**: 10 checkout attempts/IP/15min, 100 downloads/IP/hour
- **Helmet**: Security headers
- **CORS**: Configured for allowed origins only
- **JWT Authentication**: Secure admin access
- **Password Hashing**: bcryptjs with salt rounds
- **Secure Downloads**: No direct GridFS URL exposure
- **Payment Verification**: Razorpay signature verification
- **File Validation**: PDF magic bytes and size validation

## 🎨 UI Features

- Fully responsive (mobile-first)
- Custom MUI theme
- Smooth page transitions (Framer Motion)
- 3D floating book on homepage (react-three-fiber)
- Loading skeletons
- Dark mode ready (theme supports it)
- SEO optimized (react-helmet-async)

## 📝 File Upload Limits

- **PDF Size**: Maximum 100 MB
- **Supported Formats**: PDF only
- **Cover Image**: Optional, any image format
- **Automatic Preview**: First page of PDF extracted as preview image

## 🧪 Testing

Run tests (if implemented):
```bash
cd backend
npm test
```

## 📄 License

ISC

## 🤝 Contributing

This is a production-ready project. Contributions are welcome!

## 📧 Support

For issues or questions, please open an issue on GitHub.

## 🎯 Roadmap

- [ ] Email receipts after purchase
- [ ] Bulk upload via CSV + ZIP
- [ ] Download count analytics dashboard
- [ ] Affiliate/referral tracking
- [ ] Sitemap.xml generation
- [ ] Advanced SEO meta tags
- [ ] Dark mode toggle
- [ ] Multi-admin support

---

**Built with ❤️ for educational institutes**

