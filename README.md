Project:Online Shopping System

SDLC (Software Development Life Cycle) Phases:

1. Planning:
    - Define project scope: Develop an online shopping system for customers to browse and purchase products.
    - Identify target audience: Online shoppers.
    - Determine technical requirements: Web application, database, payment gateway integration.
2. Analysis:
    - Gather requirements:
        - User registration and login
        - Product catalog with search and filter functionality
        - Shopping cart and checkout process
        - Payment processing
        - Order management
    - Create use cases and user stories.
3. Design:
    - Create wireframes and mockups of the user interface.
    - Design database schema:
        - Users table
        - Products table
        - Orders table
        - Order items table
    - Choose technology stack: HTML, CSS, JavaScript, Node.js, Express.js, MySQL.
4. Implementation:
    - Set up project structure and dependencies.
    - Implement user authentication and authorization.
    - Create product catalog and search functionality.
    - Implement shopping cart and checkout process.
    - Integrate payment gateway (e.g., PayPal).
    - Implement order management.
5. Testing:
    - Unit testing: Test individual components.
    - Integration testing: Test interactions between components.
    - Functional testing: Test overall system functionality.
6. Deployment:
    - Deploy application to a cloud platform (e.g., Heroku).
    - Configure database and payment gateway.
7. Maintenance:
    - Monitor application performance.
    - Fix bugs and implement new features.

Implementation:

I'll provide a simplified implementation of the online shopping system using Node.js, Express.js, and MySQL.

Database Schema:
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR(255),
  email VARCHAR(255),
  password VARCHAR(255)
);

CREATE TABLE products (
  id INT PRIMARY KEY,
  name VARCHAR(255),
  price DECIMAL(10, 2),
  description TEXT
);

CREATE TABLE orders (
  id INT PRIMARY KEY,
  user_id INT,
  order_date DATE,
  total DECIMAL(10, 2),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE order_items (
  id INT PRIMARY KEY,
  order_id INT,
  product_id INT,
  quantity INT,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
);

Node.js and Express.js Implementation:
const express = require('express');
const app = express();
const mysql = require('mysql');
const bcrypt = require('bcrypt');

// Database connection
const db = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: '',
  database: 'online_shopping'
});

// User registration
app.post('/register', (req, res) => {
  const { name, email, password } = req.body;
  const hashedPassword = bcrypt.hashSync(password, 10);
  db.query('INSERT INTO users SET ?', { name, email, password: hashedPassword }, (err, results) => {
    if (err) {
      res.status(500).send({ message: 'Error registering user' });
    } else {
      res.send({ message: 'User registered successfully' });
    }
  });
});

// Product catalog
app.get('/products', (req, res) => {
  db.query('SELECT * FROM products', (err, results) => {
    if (err) {
      res.status(500).send({ message: 'Error fetching products' });
    } else {
      res.send(results);
    }
  });
});

// Shopping cart and checkout
app.post('/cart', (req, res) => {
  const { productId, quantity } = req.body;
  db.query('INSERT INTO order_items SET ?', { product_id: productId, quantity }, (err, results) => {
    if (err) {
      res.status(500).send({ message: 'Error adding product to cart' });
    } else {
      res.send({ message: 'Product added to cart successfully' });
    }
  });
});

// Payment processing
app.post('/payment', (req, res) => {
  // Integrate payment gateway (e.g., PayPal)
});

app.listen(3000, () => {
  console.log('Server started on port 3000');
});
