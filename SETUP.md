# Zaviya - Artificial Jewelry E-commerce

A modern, full-stack e-commerce website for artificial jewelry built with Next.js 14, MongoDB, and shadcn/ui.

## Tech Stack

- **Frontend:** Next.js 14 (App Router) + TypeScript
- **UI:** shadcn/ui + Tailwind CSS
- **Database:** MongoDB + Mongoose
- **Authentication:** NextAuth.js (Email/Password + Google OAuth)
- **State Management:** React Context (Cart/Wishlist)

## Prerequisites

- Node.js 18+ installed
- Docker installed (for MongoDB) OR a MongoDB Atlas account
- npm or yarn package manager

## Setup Instructions

### 1. Install Dependencies

```bash
cd daud-ecom
npm install
```

### 2. Start MongoDB

**Option A: Using Docker (Recommended)**

```bash
docker run -d --name zaviya-mongo -p 27017:27017 mongo:7
```

**Option B: Using MongoDB Atlas**

Create a free cluster at [MongoDB Atlas](https://www.mongodb.com/atlas) and get your connection string.

### 3. Configure Environment Variables

Create a `.env.local` file in the root directory:

```env
# MongoDB Connection
MONGODB_URI=mongodb://localhost:27017/zaviya

# NextAuth Configuration
NEXTAUTH_SECRET=your-secret-key-here-change-in-production
NEXTAUTH_URL=http://localhost:3000

# Google OAuth (Optional)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

> **Note:** For MongoDB Atlas, replace `MONGODB_URI` with your Atlas connection string.

### 4. Seed the Database

Start the development server first:

```bash
npm run dev
```

Then visit this URL in your browser to seed the database with sample data:

```
http://localhost:3000/api/seed
```

This will create:
- 5 product categories (Rings, Bracelets, Necklaces, Earrings, Pendants)
- 10 sample products
- 1 admin user

**Admin Credentials:**
- Email: `admin@zaviya.com`
- Password: `admin123`

### 5. Run the Application

```bash
# Development mode
npm run dev

# Production build
npm run build
npm start
```

The app will be available at: **http://localhost:3000**

## Project Structure

```
daud-ecom/
├── app/
│   ├── (auth)/           # Login & Register pages
│   ├── (shop)/           # Shop pages (home, products, cart, etc.)
│   ├── admin/            # Admin dashboard
│   └── api/              # API routes
├── components/
│   ├── ui/               # shadcn/ui components
│   ├── layout/           # Header, Footer
│   ├── products/         # Product card, grid, filters
│   └── cart/             # Cart components
├── lib/
│   ├── db.ts             # MongoDB connection
│   └── auth.ts           # NextAuth configuration
├── models/               # Mongoose models
├── providers/            # React context providers
└── types/                # TypeScript types
```

## Features

### Customer Features
- Browse products by category
- Search and filter products
- Add products to cart/wishlist
- User authentication (Email + Google)
- Checkout with shipping info
- View order history

### Admin Features
- Dashboard with sales stats
- Add/edit/delete products
- Manage categories
- View and update order status

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint |

## Stopping MongoDB (Docker)

```bash
# Stop the container
docker stop zaviya-mongo

# Remove the container (optional)
docker rm zaviya-mongo
```

## Troubleshooting

**MongoDB Connection Error:**
- Ensure Docker is running and the MongoDB container is up
- Check if port 27017 is not being used by another process
- Verify your `MONGODB_URI` in `.env.local`

**Build Errors:**
- Delete `.next` folder and run `npm run build` again
- Clear node_modules and reinstall: `rm -rf node_modules && npm install`

## License

MIT License
