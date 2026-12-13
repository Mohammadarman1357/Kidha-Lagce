
# 🍔 Kidha Lagce (খিদা লাগছে)
### Your Food, Your Cravings!

A modern food delivery and restaurant management platform designed for Bangladesh, bringing customers, restaurants, and administrators together in one ecosystem.

<p align="center">
  <a href="https://drive.google.com/file/d/1v3zxxhvUD-j_YWML5cKiqWAGGm7l2Lgr/view">
    <img src="https://img.shields.io/badge/Download-Android%20APK-FF6B35?style=for-the-badge&logo=android&logoColor=white" alt="Download APK" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Android%20%7C%20PWA-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge" alt="License" />
</p>

---

## 📱 Download the Android App

Experience Kidha Lagce on your Android device.

<p align="center">
  <a href="https://drive.google.com/file/d/1v3zxxhvUD-j_YWML5cKiqWAGGm7l2Lgr/view">
    <img src="https://img.shields.io/badge/⬇%20Download%20APK-Kidha%20Lagce-FF6B35?style=for-the-badge&logo=android&logoColor=white" alt="Download Kidha Lagce APK" />
  </a>
</p>

**APK Download:**  
[Download Kidha Lagce for Android](https://drive.google.com/file/d/1v3zxxhvUD-j_YWML5cKiqWAGGm7l2Lgr/view)

**Installation:**
1. Open the download link.
2. Download the APK file to your Android device.
3. Allow installation from the relevant source if Android asks for permission.
4. Install the application and start exploring.

---

## 📖 About the Project

**Kidha Lagce (খিদা লাগছে)** is a food delivery and restaurant management platform designed around the food ordering experience in Bangladesh.

The platform brings together customers, restaurant managers, and administrators through three dedicated portals.

It focuses on a modern food-discovery experience, restaurant menus, order management, payment options, delivery tracking, and platform administration.

### Project Information

| Property | Details |
|---|---|
| Application Name | Kidha Lagce (খিদা লাগছে) |
| Tagline | Your Food, Your Cravings! |
| Package Identifier | `com.kidhalagce.app` |
| Platform | Android & Progressive Web App |
| Mobile Packaging | Capacitor 6 |
| Developer | Mohammad Arman |
| Primary Market | Bangladesh |
| License | Apache-2.0 |

---

## ✨ Key Features

### 👤 1. Customer Portal

A mobile-first food ordering experience for discovering restaurants and ordering favorite meals.

#### Food Discovery
- Location selection with popular Dhaka neighborhoods.
- Food category browsing.
- Featured food and restaurant discovery.
- Restaurant ratings and delivery time estimates.
- Minimum order information.
- Vegetarian food indicators.

#### Food Categories
- Biryani & Kacchi
- Gourmet Burgers
- Artisan Pizza
- Pan-Asian & Ramen
- Charcoal Kababs
- Desserts
- Shakes
- Salads

#### Restaurant & Menu
- Restaurant listings and menus.
- Food photography.
- Dish descriptions and pricing.
- Portion size selection.
- Extra sides and add-ons.
- Spice-level customization.
- Special instructions for chefs.

#### Shopping Cart
- Add and remove food items.
- Update item quantities.
- Automatic subtotal and total calculation.
- Multi-restaurant cart conflict prevention.
- One-click cart replacement when switching restaurants.

#### Discount & Promotions
Supported promotional voucher examples:

| Coupon | Description |
|---|---|
| `KIDHA50` | Promotional discount |
| `CRAVING30` | Promotional discount |
| `FREEDEL` | Free delivery promotion |
| `WELCOME100` | Welcome promotion |

*Actual discount eligibility depends on the configured coupon rules.*

#### Payment Options

The platform includes the following payment options:

- **bKash** – Mobile financial service payment flow.
- **Nagad** – Mobile financial service payment flow.
- **SSLCommerz** – Card and internet banking integration option.
- **Stripe** – International card payment option.
- **Cash on Delivery (COD)** – Pay when the order arrives.

> Payment gateway availability and live transaction processing depend on valid merchant credentials and backend integration.

#### 📦 Order Tracking

The order workflow includes six stages:

1. Order Placed
2. Order Confirmed
3. Preparing Food
4. Ready for Pickup
5. Out for Delivery
6. Delivered

The delivery workflow is designed to support rider information, contact details, vehicle information, and simulated route tracking.

#### Additional Features
- Order cancellation before food preparation begins.
- Restaurant ratings and reviews.
- Favorite restaurants.
- Notifications.
- Promotional updates.

---

### 🏪 2. Restaurant Manager Dashboard

A dedicated management portal for restaurant operations.

#### Order Management
- Incoming order management.
- Visual order notifications.
- Kitchen Display System (KDS).
- One-click order status advancement.
- Order progress management.

#### Order Status Workflow

`Confirmed → Cooking → Ready → Out for Delivery → Delivered`

#### Menu Management
- Add new food items.
- Update dish information.
- Set food prices.
- Upload food photos.
- Organize menu categories.
- Toggle food availability.
- Mark dishes as sold out or available.

#### Restaurant Availability
- Accepting Orders.
- Store Offline.

---

### 🛡️ 3. Administrator Dashboard

A centralized administration portal for managing the platform.

#### Analytics & Business Overview
- Gross Merchandise Value (GMV).
- Platform revenue KPIs.
- Weekly revenue trends.
- Order volume overview.
- Interactive revenue charts.

#### Restaurant Management
- View merchant outlets.
- Add new restaurants.
- Edit restaurant information.
- Deactivate restaurants.
- Manage restaurant availability.

#### Global Order Management
- View customer orders.
- Monitor order statuses.
- Cancel orders.
- Manage refund workflows.

#### Coupon Management
- Create promotional coupons.
- Percentage-based discounts.
- Fixed-amount discounts.
- Minimum order requirements.
- Expiration dates.
- Activate or deactivate coupons.

---

## 🎨 UI/UX Design

Kidha Lagce follows a modern food-focused visual design approach.

| Design Element | Description |
|---|---|
| Primary Accent | `#FF6B35` |
| Theme | Premium food-focused dark aesthetic |
| Typography | Crisp and readable typography |
| Components | Responsive Material 3-inspired components |
| Layout | Mobile-first responsive design |
| Interactions | Animated and interactive UI elements |

---

## 🛠️ Technology Stack

The following technologies are specified for the application architecture.

| Layer | Technology |
|---|---|
| Frontend Framework | React 19 |
| Language | TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS v4 |
| Icons | Lucide Icons |
| Animation | Motion |
| Database & Realtime | Firebase Firestore |
| Additional Database Layer | PostgreSQL / Supabase |
| Authentication | Firebase Authentication |
| Mobile Packaging | Capacitor 6 |
| Android Development | Android Studio |
| Deployment Targets | Vercel / Google Cloud Run / Android APK / AAB |

---

## 🗄️ Database Architecture

The documented database model includes the following primary entities:

| Collection / Table | Purpose |
|---|---|
| `users` / `profiles` | User accounts, roles, phone numbers, addresses |
| `restaurants` | Restaurant information and availability |
| `food_categories` | Food category information |
| `menu_items` | Restaurant food items, prices, and availability |
| `orders` | Customer orders, items, totals, and payment status |
| `coupons` | Promotional discount configuration |
| `reviews` | Restaurant ratings and customer feedback |
| `notifications` | User notifications and read status |

### Main Data Relationships

- Users can place multiple orders.
- Restaurants can have multiple menu items.
- Orders contain customer, restaurant, food, and payment information.
- Coupons can be applied to eligible orders.
- Customers can submit restaurant reviews.
- Notifications are associated with individual users.

The project documentation references `SUPABASE_SCHEMA.sql` for PostgreSQL schema definitions and Row Level Security policies.

---

## 🔐 Authentication & Security

The documented authentication architecture includes:

- Firebase Authentication.
- Google Sign-In.
- Email and password authentication.
- Role-based access concepts for customers, restaurant managers, and administrators.
- Firestore realtime data listeners.

Security recommendations for production deployment:

- Enforce role-based authorization on the backend.
- Validate all order prices and coupon calculations server-side.
- Never expose private API keys in frontend code.
- Use secure payment gateway verification.
- Protect customer and payment-related information.
- Configure appropriate Firestore Security Rules and database access policies.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following tools installed:

- Node.js 18+
- npm
- Android Studio
- Android SDK
- Java Development Kit (JDK)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Navigate to the Project

```bash
cd YOUR_REPOSITORY
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
# Gemini API Key (optional AI features)
GEMINI_API_KEY=YOUR_GEMINI_API_KEY

# Application URL
APP_URL=https://your-domain.com
```

Configure any additional Firebase, Supabase, or payment gateway credentials required by your actual project setup.

### 5. Start the Development Server

```bash
npm run dev
```

### 6. Build for Production

```bash
npm run build
```

---

## 📲 Android Development

Kidha Lagce uses Capacitor 6 for Android application packaging.

### Install Capacitor

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
```

### Add Android Platform

```bash
npx cap add android
```

### Synchronize Android Project

```bash
npx cap sync android
```

### Open in Android Studio

```bash
npx cap open android
```

### Generate APK / AAB

1. Open the Android project in Android Studio.
2. Navigate to **Build → Generate Signed Bundle / APK**.
3. Select APK or Android App Bundle (AAB).
4. Configure your release keystore.
5. Select the release build variant.
6. Generate the signed application package.

---

## 🌐 Deployment

Potential deployment targets include:

- **Vercel** – Frontend deployment.
- **Google Cloud Run** – Backend/container deployment.
- **Firebase** – Authentication and Firestore services.
- **Supabase** – PostgreSQL database services.
- **Android APK/AAB** – Android distribution.

Actual deployment configuration depends on the services enabled and configured in the project.

---

## 🧪 Available Scripts

| Command | Description |
|---|---|
| `npm install` | Install project dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run lint` | Run configured lint checks |

---

## 🔮 Future Improvements

Potential improvements for the platform include:

- Real-time GPS-based rider tracking.
- Dedicated delivery partner application.
- Advanced restaurant analytics.
- Push notifications.
- Improved recommendation system.
- Expanded restaurant coverage across Bangladesh.
- More payment gateway integrations.
- Loyalty and rewards program.
- Enhanced accessibility and multilingual support.

---

## 👨‍💻 Developer

**Mohammad Arman**

Full-Stack Developer | MERN Stack | Next.js | AI Integration

- GitHub: [Mohammadarman1357](https://github.com/Mohammadarman1357)

---

## 📄 License

This project is licensed under the **Apache License 2.0**.

See the `LICENSE` file for details.

---

<p align="center">
  Made with ❤️ in Bangladesh
  <br />
  <strong>Kidha Lagce – Your Food, Your Cravings!</strong>
</p>
