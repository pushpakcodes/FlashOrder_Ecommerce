# Flashorder Ecommerce API

A comprehensive e-commerce backend REST API built with **Go (Golang)** and **Gin Framework**, backed by **MongoDB**. 

This project covers essential e-commerce functionalities such as user authentication, product management, shopping cart operations, address management, and checkout.

---

## 🚀 Quick Start & Installation

### Prerequisites
- Docker & Docker Compose
- Go (1.19+ recommended)

### Running the Application

You can easily get the application and its dependencies (like MongoDB) running using Docker Compose:

```bash
# Start MongoDB (and other dependencies) via docker-compose
docker-compose up -d

# Run the Go application
go run main.go
```

The server will start on `http://localhost:8000`.

---

## 📖 API Documentation

### 👤 User Authentication

#### 1. Sign Up
- **URL**: `/users/signup`
- **Method**: `POST`
- **Body**:
  ```json
  {
      "first_name": "Pushpak",
      "last_name": "Jadhav",
      "email": "pushpak@gmail.com",
      "password": "12345",
      "phone": "+4534545435"
  }
  ```
- **Response**: `"Successfully Signed Up!!"`

#### 2. Login
- **URL**: `/users/login`
- **Method**: `POST`
- **Body**:
  ```json
  {
      "email": "pushpak@gmail.com",
      "password": "12345"
  }
  ```
- **Response**: Returns User JSON containing tokens (`token`, `Refresh_Token`) and user details.

---

### 📦 Products & Admin

#### 3. Admin Add Product
- **URL**: `/admin/addproduct`
- **Method**: `POST`
- **Body**:
  ```json
  {
      "product_name": "asus G15",
      "price": 2500,
      "rating": 10,
      "image": "asusg15.jpg"
  }
  ```
- **Response**: `"Successfully added our Product Admin!!"`

#### 4. View All Products
- **URL**: `/users/productview`
- **Method**: `GET`
- **Response**: Returns an array of all product JSON objects.

#### 5. Search Product 
- **URL**: `/users/search?name={search_query}`
- **Method**: `GET`
- **Description**: Search for products using Regex matching (e.g., `?name=al`).

---

### 🛒 Cart Management

> **Note:** All Cart, Address, and Checkout routes require authentication middleware (valid token).

#### 6. Add Item to Cart
- **URL**: `/addtocart?id={product_id}&userID={user_id}`
- **Method**: `GET`
- **Description**: Adds a specific product to the user's cart.

#### 7. Remove Item From Cart
- **URL**: `/removeitem?id={product_id}&userID={user_id}`
- **Method**: `GET`
- **Description**: Removes a specific product from the user's cart.

#### 8. List Cart Items
- **URL**: `/listcart?id={user_id}`
- **Method**: `GET`
- **Description**: Lists all items currently in the user's cart and returns the total price.

---

### 🏠 Address Management

#### 9. Add Address
- **URL**: `/addaddress?id={user_id}`
- **Method**: `POST`
- **Description**: Adds an address to the user's profile. Address arrays are limited to two values: Home and Work.
- **Body**:
  ```json
  {
      "house_name": "white house",
      "street_name": "white street",
      "city_name": "washington",
      "pin_code": "332423432"
  }
  ```

#### 10. Edit Home Address
- **URL**: `/edithomeaddress?id={user_id}`
- **Method**: `PUT`
- **Description**: Edits the user's home address. Requires identical JSON body structure to Address Add.

#### 11. Edit Work Address
- **URL**: `/editworkaddress?id={user_id}`
- **Method**: `PUT`
- **Description**: Edits the user's work address. Requires identical JSON body structure to Address Add.

#### 12. Delete Addresses
- **URL**: `/deleteaddresses?id={user_id}`
- **Method**: `GET`
- **Description**: Deletes both addresses associated with the user profile.

---

### 💳 Checkout System

#### 13. Cart Checkout Place Order
- **URL**: `/cartcheckout?id={user_id}`
- **Method**: `GET`
- **Description**: Places an order using the items currently in the user's cart. Cart items will be deleted after successful order placement.

#### 14. Instant Buy Product
- **URL**: `/instantbuy?userid={user_id}&pid={product_id}`
- **Method**: `GET`
- **Description**: Instantly buy a single product bypassing the cart completely.

---

## 🎓 Credits & Acknowledgments
- Original E-commerce structure and guidance inspired by **Akhil Sharma's** Code-Along Go Video Series on YouTube.
