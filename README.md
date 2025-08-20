# Laravel React CRUD Application

A modern full-stack CRUD application built with Laravel backend and React frontend, demonstrating seamless API integration and responsive user interface.

## ✨ Features

- **Complete CRUD Operations** - Create, Read, Update, Delete functionality
- **RESTful API** - Laravel backend with clean API endpoints
- **React Frontend** - Modern, responsive user interface
- **Real-time Validation** - Form validation on both client and server side
- **MySQL Database** - Robust data storage with migrations

## 🛠️ Tech Stack

- **Backend**: Laravel 10.x, PHP 8.1+, MySQL
- **Frontend**: React 18, JavaScript/TypeScript, Axios
- **Styling**: Bootstrap/Tailwind CSS
- **Tools**: Composer, npm/yarn, Artisan CLI

## 🚀 Quick Setup

### Backend (Laravel)
```bash
# Clone and setup backend
git clone https://github.com/ihilalahmad/laravel-react-crud.git
cd laravel-react-crud/backend

# Install dependencies
composer install

# Environment setup
cp .env.example .env
php artisan key:generate

# Database configuration in .env
DB_DATABASE=laravel_react_crud
DB_USERNAME=your_username
DB_PASSWORD=your_password

# Run migrations
php artisan migrate
php artisan serve  # Runs on http://localhost:8000
```

## 💡 Usage

1. Start both Laravel and React servers
2. Access the app at `http://localhost:3000`
3. Use the interface to create, view, edit, and delete records
4. All changes are reflected in real-time through API calls

## 🔧 Configuration

### CORS Setup
Ensure Laravel accepts requests from React frontend in `config/cors.php`:
```php
'allowed_origins' => ['http://localhost:3000'],
```

### Environment Variables
**Laravel (.env)**
```
APP_URL=http://localhost:8000
DB_DATABASE=laravel_react_crud
```

**React (.env)**
```
REACT_APP_API_URL=http://localhost:8000/api
```

## 🚀 Deployment

**Laravel**: Deploy to any PHP hosting with MySQL
**React**: Build with `npm run build` and deploy to Netlify/Vercel

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/new-feature`)
3. Commit changes (`git commit -m 'Add new feature'`)
4. Push to branch (`git push origin feature/new-feature`)
5. Open Pull Request

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Hilal Ahmad**  
GitHub: [@ihilalahmad](https://github.com/ihilalahmad)

---
⭐ Star this repo if you found it helpful!
