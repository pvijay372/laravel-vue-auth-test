# Laravel Vue.js Auth Demo

A simple full-stack authentication demo built with Laravel and Vue.js. I created this project to showcase a clean implementation of user authentication using modern web technologies.

## What's Inside?

**Backend (Laravel)**
- Laravel 12.x with Sanctum for API authentication
- SQLite database (easy to switch to MySQL/PostgreSQL)
- RESTful API with proper validation
- Token-based authentication system

**Frontend (Vue.js)**
- Vue 3 with Vue Router for navigation
- Axios for API calls
- Tailwind CSS for styling
- Vite for fast development

## Features

- User registration and login
- Protected dashboard and profile pages
- Form validation with error messages
- Automatic token handling
- Responsive design
- Route protection for authenticated users

## Getting Started

**What you need:**
- PHP 8.2+
- Composer
- Node.js 18+
- npm or yarn

**Setup steps:**

1. Clone the repo and navigate to the project
   ```bash
   git clone <your-repo-url>
   cd laravel-vue-auth-test
   ```

2. Install dependencies
   ```bash
   composer install
   npm install
   ```

3. Set up environment
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Run database migrations
   ```bash
   php artisan migrate
   ```

5. Start the development servers
   ```bash
   # Terminal 1 - Laravel
   php artisan serve
   
   # Terminal 2 - Vite
   npm run dev
   ```

6. Visit `http://localhost:8000` in your browser

## API Endpoints

**Authentication:**
- `POST /api/auth/register` - Create new account
- `POST /api/auth/login` - Sign in
- `POST /api/auth/logout` - Sign out (auth required)
- `GET /api/auth/me` - Get current user (auth required)

**User Management:**
- `GET /api/users/profile` - View profile (auth required)
- `PUT /api/users/profile` - Update profile (auth required)

## Project Structure

```
├── app/                    # Laravel application code
├── resources/js/          # Vue.js components and app logic
│   ├── components/        # Vue components
│   │   ├── auth/         # Auth-related components
│   │   ├── Dashboard.vue
│   │   └── Profile.vue
│   └── api.js            # Axios configuration
├── routes/               # API and web routes
└── database/            # Database files and migrations
```

## Tech Choices

**Why Laravel Sanctum?** - Simple, lightweight API authentication that integrates perfectly with Laravel.

**Why Vue 3?** - Modern, reactive, and great for building SPAs with excellent performance.

**Why Tailwind CSS?** - Rapid development without writing custom CSS, keeps the design clean and consistent.

## Notes

- Uses SQLite by default for simplicity
- No email verification or password reset (kept simple for demo)
- Single user role (no admin/user hierarchy)
- Assumes local development environment

## License

MIT License - feel free to use this for your own projects!
