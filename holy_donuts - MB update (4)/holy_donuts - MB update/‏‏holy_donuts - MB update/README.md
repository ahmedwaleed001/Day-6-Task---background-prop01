# Holy Donuts - Website Project

A modern, responsive website for Holy Donuts bakery, featuring a complete e-commerce experience with multiple pages, shopping cart functionality, and user authentication.

## Project Structure

```
holy_donuts/
├── index.html              # Homepage
├── css/
│   └── style.css           # Main stylesheet
├── js/
│   └── main.js            # JavaScript functionality
├── images/                # All website images
│   ├── hero-donut.jpg
│   ├── classic-glazed.jpg
│   ├── chocolate-frosted.jpg
│   ├── strawberry-sprinkled.jpg
│   ├── boston-cream.jpg
│   ├── jelly-filled.jpg
│   ├── old-fashioned.jpg
│   ├── blueberry-muffin.jpg
│   ├── chocolate-chip-muffin.jpg
│   ├── banana-nut-muffin.jpg
│   ├── butter-croissant.jpg
│   ├── almond-croissant.jpg
│   ├── apple-cinnamon-croissant.jpg
│   ├── coffee.jpg
│   ├── hot-chocolate.jpg
│   ├── fresh-juice.jpg
│   ├── team-sarah.jpg
│   ├── team-mike.jpg
│   ├── team-emma.jpg
│   └── about-hero.jpg
└── pages/                 # Individual page files
    ├── menu.html          # Product menu page
    ├── about.html         # About us page
    ├── contact.html       # Contact information page
    ├── cart.html          # Shopping cart page
    ├── login.html         # User login page
    └── signup.html        # User registration page
```

## Features

### Homepage (index.html)
- Hero section with call-to-action
- Why choose us section
- Product categories
- Featured products
- Responsive navigation
- Footer with contact information

### Menu Page (pages/menu.html)
- Complete product catalog
- Category filtering (Donuts, Muffins, Croissants, Beverages)
- Product search functionality
- Add to cart functionality
- Product images and descriptions

### About Page (pages/about.html)
- Company story and mission
- Core values section
- Team member profiles
- Awards and recognition
- Store hours and location

### Contact Page (pages/contact.html)
- Contact information
- Contact form with validation
- Store location and hours
- FAQ section with accordion
- Map placeholder

### Shopping Cart (pages/cart.html)
- Cart item management
- Quantity controls
- Order summary with tax calculation
- Promo code functionality
- Checkout process
- Recommended products

### Authentication
- **Login Page (pages/login.html)**: User sign-in form
- **Signup Page (pages/signup.html)**: User registration form
- Local storage for user session management

## Technical Features

### Responsive Design
- Mobile-first approach
- Bootstrap 5 framework
- Custom CSS variables for theming
- Responsive navigation with mobile menu

### JavaScript Functionality
- Shopping cart management
- User authentication
- Form validation
- Search functionality
- Category filtering
- Local storage integration
- Notification system

### Styling
- Custom CSS with CSS variables
- Pink and gray color scheme
- Smooth transitions and hover effects
- Card-based layout design
- Professional typography

## Dependencies

### External Libraries
- **Bootstrap 5.3.0**: CSS framework for responsive design
- **Font Awesome 6.0.0**: Icons and symbols
- **Google Fonts**: Typography (Arial fallback)

### Browser Compatibility
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile responsive design
- Touch-friendly interface

## Setup Instructions

1. **Download/Clone the project**
   ```bash
   # If using git
   git clone [repository-url]
   cd holy_donuts
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - No server setup required for basic functionality

3. **For development**
   - Use a local server (like Live Server in VS Code) for better development experience
   - Ensure all file paths are relative and working

## Usage

### Navigation
- Use the top navigation menu to browse different sections
- Logo click returns to homepage
- Mobile-friendly hamburger menu on smaller screens

### Shopping Experience
1. Browse products on the Menu page
2. Use category filters to find specific items
3. Add items to cart using "Add to Cart" buttons
4. View cart by clicking the cart icon
5. Adjust quantities or remove items in cart
6. Proceed to checkout (requires login)

### User Account
1. Click "Sign Up" to create a new account
2. Fill in required information
3. Use "Login" for returning users
4. User session persists using local storage

### Contact
- Use the contact form for inquiries
- View store hours and location information
- Check FAQ section for common questions

## Customization

### Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-pink: #ff69b4;
    --secondary-pink: #ff91c7;
    --light-pink: #ffe4f0;
    --dark-gray: #333;
    --light-gray: #f8f9fa;
}
```

### Products
Modify the products array in `js/main.js`:
```javascript
let products = [
    { 
        id: 1, 
        name: 'Product Name', 
        price: 2.50, 
        image: 'images/product.jpg', 
        category: 'category' 
    },
    // Add more products...
];
```

### Content
- Update text content directly in HTML files
- Replace images in the `images/` folder
- Modify contact information in footer sections

## Future Enhancements

### Potential Features
- Backend integration for real user accounts
- Payment processing integration
- Order tracking system
- Admin panel for product management
- Email notifications
- Social media integration
- Customer reviews and ratings
- Loyalty program
- Online ordering with delivery tracking

### Technical Improvements
- Progressive Web App (PWA) features
- Advanced search with filters
- Wishlist functionality
- Multi-language support
- Advanced analytics integration
- SEO optimization
- Performance optimization

## Support

For questions or issues:
- Check the FAQ section on the contact page
- Review the code comments for implementation details
- Ensure all file paths are correct for your setup

## License

This project is created for educational and demonstration purposes. All images are sourced from public domains or stock photo services. Please ensure proper licensing for commercial use.

---

**Holy Donuts** - Sprinkles Happiness Since 2020🍩

