# Mehboob Mobile Shop

A full-stack e-commerce website for mobile phones built with Next.js 15, TypeScript, and Tailwind CSS.

## Features

### Frontend
- **Responsive Design**: Mobile-first design that works on all devices
- **Modern UI/UX**: Clean, professional design with Tailwind CSS
- **Homepage**: Hero section, featured products, services overview
- **Product Catalog**: Searchable product listing with filters (brand, price range)
- **Product Details**: Detailed product pages with specifications and features
- **Shopping Cart**: Add/remove items, quantity management, persistent storage
- **Checkout**: Complete order form with customer information
- **Payment Integration**: Easypaisa and JazzCash payment methods

### Backend
- **API Routes**: RESTful APIs for products and orders management
- **Order Management**: Create, read, update, delete orders
- **Product Management**: Full CRUD operations for products
- **Admin Panel**: Manage orders and products with status updates

### Payment Methods
- **Easypaisa**: 03322847506
- **JazzCash**: 03322847506

## Technology Stack

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **State Management**: React Context API
- **Icons**: Heroicons (via SVG)
- **Development**: Turbopack for fast development

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. **Navigate to the project directory**
   ```bash
   cd mehboob-mobile-shop
   ```

2. **Install dependencies (if not already installed)**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build the production application
- `npm run start` - Start the production server
- `npm run lint` - Run ESLint

## Pages Overview

### Customer-Facing Pages
- **/** - Homepage with featured products and services
- **/products** - Product catalog with filtering options
- **/products/[id]** - Individual product detail pages
- **/checkout** - Order form and payment options

### Admin Pages
- **/admin** - Admin panel for managing orders and products

## API Endpoints

### Products
- `GET /api/products` - Get all products (with optional filters)
- `POST /api/products` - Create a new product
- `GET /api/products/[id]` - Get a specific product
- `PUT /api/products/[id]` - Update a product
- `DELETE /api/products/[id]` - Delete a product

### Orders
- `GET /api/orders` - Get all orders (with optional filters)
- `POST /api/orders` - Create a new order
- `GET /api/orders/[id]` - Get a specific order
- `PUT /api/orders/[id]` - Update an order
- `DELETE /api/orders/[id]` - Delete an order

## Features in Detail

### Shopping Cart
- Persistent storage using localStorage
- Real-time cart updates
- Quantity management
- Cart modal with sliding animation
- Cart badge showing item count

### Payment Process
1. Customer adds items to cart
2. Proceeds to checkout
3. Fills in shipping information
4. Selects payment method (Easypaisa or JazzCash)
5. Places order
6. Receives payment instructions
7. Admin manages order status

### Admin Panel
- View and manage all orders
- Update order status (pending, confirmed, shipped, delivered, cancelled)
- Update payment status (pending, received, failed)
- Manage product inventory
- Toggle product stock status
- Contact customers directly

### Responsive Design
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Optimized layouts for all screen sizes
- Touch-friendly interface on mobile devices

## Contact Information

**Mehboob Mobile Shop**
- Phone: 03322847506
- Easypaisa: 03322847506
- JazzCash: 03322847506

## License

This project is created for Mehboob Mobile Shop. All rights reserved.

---

**Note**: This is a demonstration project with mock data. In production, you would need to integrate with a real database and payment processing system.
