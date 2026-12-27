# FINAL EXAMINATION PROJECT
## MongoDB Database Development

**Project:** E-Commerce Management System  
**Database:** MongoDB  
**Development Tools:** MongoDB Community Server, MongoDB Compass, and mongosh  
**Total Score:** 20 Points

---

## 1. Project Objectives

Students are required to design and implement an **E-Commerce Management System** using MongoDB.

The project evaluates students' ability to:

1. Understand MongoDB database architecture.
2. Design databases and collections.
3. Store documents using appropriate BSON data types.
4. Perform CRUD operations.
5. Query documents using comparison and logical operators.
6. Apply projection to display selected fields.
7. Update and delete documents.
8. Design relationships using embedding and referencing.
9. Retrieve related data using `$lookup` and `$unwind`.
10. Sort, count, and paginate query results.

## 2. Project Overview

Develop an E-Commerce Management System that manages the following information:

- Customers
- Products
- Orders
- Order Items

The system should support these business operations:

- Register customers.
- Manage product information.
- Create customer orders.
- Store multiple products in each order.
- Track order status.
- Search and filter customers, products, and orders.
- Display order information together with customer and product details.
- Generate basic business reports using MongoDB queries.

### Database Name

```javascript
ecommerce_management
```

## 3. Database Design

Students must create the following four collections:

```text
ecommerce_management
│
├── customers
├── products
├── orders
└── order_items
```

### 3.1 Customers Collection

Each customer must contain the following information:

```javascript
{
    customerId: "CUS001",
    name: "Dara",
    gender: "Male",
    email: "dara@example.com",
    phone: "012345678",
    address: {
        city: "Phnom Penh",
        country: "Cambodia"
    },
    registeredAt: new Date(),
    active: true
}
```

### 3.2 Products Collection

Each product must contain:

```javascript
{
    productId: "PRO001",
    productName: "Laptop",
    category: "Electronics",
    price: NumberDecimal("850.00"),
    stock: 20,
    description: "Laptop for programming",
    active: true,
    createdAt: new Date()
}
```

### 3.3 Orders Collection

Each order must contain:

```javascript
{
    orderId: "ORD001",
    customerId: "CUS001",
    orderDate: new Date(),
    totalAmount: NumberDecimal("900.00"),
    paymentMethod: "KHQR",
    status: "Completed"
}
```

### 3.4 Order Items Collection

Each order item must contain:

```javascript
{
    orderId: "ORD001",
    productId: "PRO001",
    quantity: 1,
    unitPrice: NumberDecimal("850.00"),
    subtotal: NumberDecimal("850.00")
}
```

**Important:** Students must use appropriate BSON data types, including String, Integer, Decimal128, Boolean, Date, Array, and embedded Object where appropriate.

## 4. Data Insertion Requirements

Students must insert sufficient sample data to demonstrate all required MongoDB operations.

| Collection | Minimum documents |
|---|---:|
| customers | 10 |
| products | 15 |
| orders | 15 |
| order_items | 25 |
| **Total** | **65** |

Additional requirements:

- Customers must have different names, cities, and contact information.
- Products must have different categories and prices.
- Products must have different stock quantities.
- Orders must belong to different customers.
- Each order should contain one or more order items.
- Orders must have different payment methods and statuses.
- Use realistic Cambodian customer and business information where appropriate.

## 5. CRUD Operations

Students must demonstrate all four CRUD operations.

### 5.1 Create Operations

Demonstrate:

- `insertOne()`
- `insertMany()`

Requirements:

1. Insert one new customer.
2. Insert multiple customers.
3. Insert at least 15 products.
4. Insert at least 15 orders.
5. Insert at least 25 order items.

### 5.2 Read Operations

Demonstrate:

- `find()`
- `findOne()`
- Projection

Requirements:

1. Display all customers.
2. Display all products.
3. Display all orders.
4. Find a customer using `customerId`.
5. Find a product using `productId`.
6. Display only `productName`, `category`, and `price`.
7. Hide the default `_id` field.

### 5.3 Update Operations

Demonstrate:

- `updateOne()`
- `updateMany()`
- `$set`
- `$inc`
- `$unset`
- `$rename`
- `$push`
- `$pull`

Requirements:

1. Update a customer's phone number.
2. Change a product's price.
3. Increase product stock using `$inc`.
4. Decrease product stock using `$inc`.
5. Update multiple products in a category.
6. Remove a temporary field using `$unset`.
7. Rename a product field using `$rename`.
8. Add a new value to an array using `$push`.
9. Remove a value from an array using `$pull`.

### 5.4 Delete Operations

Demonstrate:

- `deleteOne()`
- `deleteMany()`

Requirements:

1. Delete one customer.
2. Delete one product.
3. Delete multiple inactive products.
4. Delete orders with a specified status.

Students must demonstrate safe deletion using appropriate filters.

**Note:** `drop()` and `dropDatabase()` are not required for this project.

## 6. Query Operations

Students must write MongoDB queries to solve the following business problems.

### 6.1 Basic Queries

1. Display all customers.
2. Display all products.
3. Display all orders.
4. Find a customer by `customerId`.
5. Find a product by `productId`.
6. Find all products in the Electronics category.
7. Find all completed orders.

### 6.2 Comparison Operators

Use the following operators:

`$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`

Requirements:

1. Find products with prices greater than 500.
2. Find products with prices less than 100.
3. Find products with stock greater than or equal to 10.
4. Find products with stock less than 5.
5. Find orders with total amounts greater than 500.
6. Find orders whose status is not Completed.
7. Find products belonging to Electronics or Accessories.
8. Find products that do not belong to Electronics.

### 6.3 Logical Operators

Use:

- `$and`
- `$or`
- `$not`
- `$nor`

Requirements:

1. Find products with price greater than 100 AND stock greater than 5.
2. Find products in Electronics OR Accessories.
3. Find products whose price is NOT greater than 500.
4. Find products that are neither Electronics nor Accessories.

### 6.4 Projection

Write queries to:

1. Display only product name and price.
2. Display customer name, email, and phone.
3. Display order ID, order date, and total amount.
4. Hide `_id` from the results.

### 6.5 Sorting and Counting

Use:

- `sort()`
- `limit()`
- `skip()`
- `countDocuments()`

Requirements:

1. Display products sorted by price from lowest to highest.
2. Display products sorted by price from highest to lowest.
3. Display the top five most expensive products.
4. Display the latest five orders.
5. Count the total number of customers.
6. Count the total number of products.
7. Count completed orders.
8. Count products with stock less than 5.

### 6.6 Pagination

Implement pagination for the products collection.

Requirements:

- Display 5 products per page.
- Implement Page 1.
- Implement Page 2.
- Implement Page 3.

Students must combine `sort()`, `skip()`, and `limit()`.

Pagination formula:

\[
skip = (page - 1) \times limit
\]

Example:

```javascript
db.products
    .find()
    .sort({ price: -1 })
    .skip(5)
    .limit(5)
```

## 7. Database Relationships and `$lookup`

Students must demonstrate MongoDB relationships using referencing.

### 7.1 Referencing

Establish the following relationships:

```text
customers
    │
    │ customerId
    ▼
orders
    │
    │ orderId
    ▼
order_items
    │
    │ productId
    ▼
products
```

### 7.2 `$lookup`

Requirements:

1. Retrieve orders with customer information.
2. Retrieve order items with product information.
3. Retrieve customers together with their orders.
4. Retrieve complete order details containing:
   - Order information
   - Customer information
   - Product information
   - Quantity
   - Unit price
   - Subtotal

### 7.3 `$lookup` and `$unwind`

Students must demonstrate:

- `$lookup` to combine related collections.
- `$unwind` to convert an array of related documents into individual documents.

Example:

```javascript
db.orders.aggregate([
    {
        $lookup: {
            from: "customers",
            localField: "customerId",
            foreignField: "customerId",
            as: "customer"
        }
    },
    {
        $unwind: "$customer"
    }
])
```

The final result should display each order together with its customer information.

## 8. Business Reporting Challenges

Students must create the following reports using MongoDB queries and aggregation.

| No. | Report | Expected result |
|---|---|---|
| 1 | Customer Report | Display all customers |
| 2 | Product Report | Display products with category and price |
| 3 | Low Stock Report | Products with stock below 5 |
| 4 | Completed Orders Report | Display completed orders |
| 5 | Customer Order Report | Display customers with their orders |
| 6 | Order Detail Report | Display order details with products |
| 7 | Product Ranking Report | Top 5 most expensive products |
| 8 | Sales Summary | Count total orders |
