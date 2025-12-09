# Bookstore Application

A full-stack web application for managing a bookstore, featuring user authentication, book catalog, shopping cart, and admin dashboard.

## Features

### Frontend (Angular)
- User registration and login with JWT authentication
- Browse books by categories
- Shopping cart functionality
- User dashboard with reading progress tracking
- Responsive design with Angular Material and Bootstrap

### Backend (Symfony)
- RESTful API built with API Platform
- User management with role-based access control
- Book, author, and category management
- Shopping cart and order management
- JWT authentication
- Database migrations with Doctrine

## Tech Stack

### Backend
- **Framework**: Symfony 7.0
- **API**: API Platform 3.2
- **Database**: MySQL with Doctrine ORM
- **Authentication**: Lexik JWT Authentication Bundle
- **CORS**: Nelmio CORS Bundle

### Frontend
- **Framework**: Angular 17
- **UI Library**: Angular Material, PrimeNG, Bootstrap
- **Styling**: Tailwind CSS
- **Icons**: FontAwesome, Bootstrap Icons

## Prerequisites

- PHP 8.2 or higher
- Node.js 18+ and npm
- MySQL 8.0 or higher
- Composer

## Installation

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd bookstorebackend
   ```

2. Install PHP dependencies:
   ```bash
   composer install
   ```

3. Copy the environment file and configure it:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` with your database credentials and other settings.

4. Generate JWT keys:
   ```bash
   php bin/console lexik:jwt:generate-keypair
   ```

5. Create the database and run migrations:
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```

6. Start the Symfony server:
   ```bash
   symfony server:start
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd bookstorefront
   ```

2. Install Node.js dependencies:
   ```bash
   npm install
   ```

3. Start the Angular development server:
   ```bash
   npm start
   ```

The application will be available at:
- Backend API: `http://localhost:8000`
- Frontend: `http://localhost:4200`

## API Documentation

Once the backend is running, visit `http://localhost:8000/api/docs` for the API Platform documentation.

## Project Structure

```
bookstore/
├── bookstorebackend/          # Symfony API backend
│   ├── config/               # Configuration files
│   ├── src/                  # Source code
│   │   ├── Controller/       # API controllers
│   │   ├── Entity/           # Doctrine entities
│   │   ├── Repository/       # Doctrine repositories
│   │   └── ApiResource/      # API Platform resources
│   ├── migrations/           # Database migrations
│   └── public/               # Public assets
└── bookstorefront/           # Angular frontend
    ├── src/
    │   ├── app/
    │   │   ├── admin/        # Admin components
    │   │   ├── components/   # Shared components
    │   │   ├── model/        # TypeScript models
    │   │   └── service/      # Angular services
    └── assets/               # Static assets
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Symfony](https://symfony.com/) - The PHP framework
- [Angular](https://angular.io/) - The web framework
- [API Platform](https://api-platform.com/) - API framework for Symfony
- [Doctrine](https://www.doctrine-project.org/) - ORM for PHP
