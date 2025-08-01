# Voyager - Flutter Mobile Application

A comprehensive Flutter mobile application with user authentication, product management, and email functionality using Firebase and Riverpod state management.

## Features

### Authentication
- User registration with name, email, password confirmation
- Customer and Admin role selection
- Login with email and password
- Firebase Authentication integration

### Product Management
- Add products with code, name, description, price, quantity
- Image upload for products using Firebase Storage
- Category-based product organization
- Product listing with search functionality
- Product details view

### Email Integration
- Send selected product details via email
- HTML formatted emails with product information
- SMTP integration using Mailer package

### Admin Features
- Category management (add, delete)
- Product management (add, edit, delete)
- Admin-only access controls

### Customer Features
- Browse products by category
- Search products
- View product details
- Email product information

## Tech Stack

- **Framework**: Flutter
- **State Management**: Riverpod
- **Architecture**: MVC (Model-View-Controller)
- **Backend**: Firebase (Auth, Firestore, Storage)
- **Navigation**: GoRouter
- **Image Handling**: Image Picker, Cached Network Image
- **Email**: Mailer

## Project Structure

```
lib/
├── core/
│   ├── constants/
│   │   ├── app_colors.dart
│   │   ├── app_constants.dart
│   │   └── validation_helper.dart
│   └── router.dart
├── models/
│   ├── user_model.dart
│   ├── product_model.dart
│   └── category_model.dart
├── controllers/
│   ├── auth_controller.dart
│   ├── product_controller.dart
│   ├── category_controller.dart
│   └── email_controller.dart
├── services/
│   ├── auth_service.dart
│   ├── product_service.dart
│   ├── category_service.dart
│   ├── storage_service.dart
│   └── email_service.dart
├── views/
│   ├── login_screen.dart
│   ├── register_screen.dart
│   ├── dashboard_screen.dart
│   ├── products_screen.dart
│   ├── add_product_screen.dart
│   ├── categories_screen.dart
│   └── product_details_screen.dart
├── widgets/
│   ├── custom_button.dart
│   ├── custom_text_field.dart
│   ├── product_card.dart
│   └── common_widgets.dart
├── firebase_options.dart
└── main.dart
```

## Setup Instructions

### 1. Firebase Setup

1. Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
2. Enable Authentication with Email/Password
3. Create Firestore Database
4. Enable Firebase Storage
5. Run `flutterfire configure` to generate `firebase_options.dart`
6. Update the generated file with your project credentials

### 2. Email Configuration

1. Open `lib/services/email_service.dart`
2. Update the SMTP configuration:
   ```dart
   static const String _username = 'your-email@gmail.com';
   static const String _password = 'your-app-password';
   ```
3. For Gmail, use App Passwords instead of regular password

### 3. Dependencies Installation

```bash
flutter pub get
```

### 4. Run the Application

```bash
flutter run
```

## Firebase Rules

### Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Categories - read for all, write for admins
    match /categories/{categoryId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // Products - read for all, write for admins
    match /products/{productId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
  }
}
```

### Storage Security Rules

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    // Product images - read for all authenticated users, write for admins
    match /products/{allPaths=**} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
        firestore.get(/databases/(default)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // Profile images - read/write for authenticated users
    match /profiles/{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

## Features Overview

### User Roles
- **Customer**: Browse products, view details, send emails
- **Admin**: All customer features + product/category management

### Color Scheme
- Primary: Blue (#2196F3)
- Secondary: Amber (#FFC107)
- Success: Green (#4CAF50)
- Error: Red (#D32F2F)
- Warning: Orange (#FF9800)

### Key Screens
1. **Login/Register**: Authentication with role selection
2. **Dashboard**: Role-based navigation
3. **Products**: List, search, filter by category
4. **Add Product**: Admin-only product creation
5. **Categories**: Category management
6. **Product Details**: Detailed view with email option

## Best Practices Implemented

- Clean Architecture with MVC pattern
- Riverpod for state management
- Form validation
- Error handling
- Loading states
- Image optimization
- Responsive design
- Material Design guidelines
- Code organization and modularity

## Notes

- Replace Firebase configuration placeholders with actual values
- Update email SMTP settings for production use
- Add proper error handling for network issues
- Consider adding offline support with local storage
- Implement proper image compression for better performance
