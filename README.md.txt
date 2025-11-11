# Django Blog API

A robust Django REST API for a blogging platform with user authentication, posts, comments, and likes.

## 🚀 Features

- **User Authentication** (JWT-based)
- **Blog Posts** with categories and tags
- **Comments & Replies** system
- **Like/Unlike** functionality
- **RESTful API** design
- **Permission-based** access control
- **Search & Filtering** capabilities

## 📚 API Endpoints

### Authentication
- `POST /api/auth/register/` - User registration
- `POST /api/auth/login/` - User login
- `GET /api/auth/profile/` - User profile

### Posts
- `GET /api/posts/` - List all posts
- `POST /api/posts/` - Create new post
- `GET /api/posts/{id}/` - Get post details
- `PUT /api/posts/{id}/` - Update post
- `DELETE /api/posts/{id}/` - Delete post

### Comments & Likes
- `GET /api/posts/{id}/comments/` - Get post comments
- `POST /api/posts/{id}/comments/` - Create comment
- `POST /api/posts/{id}/like/` - Like/unlike post

## 🛠️ Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/django-blog-api.git
cd django-blog-api