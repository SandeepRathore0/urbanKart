# UrbanKart - Project Documentation

## 1. Overview
**UrbanKart** is a Java-based desktop application that simulates an e-commerce platform with multi-role support. It provides robust functionalities for buying, selling, bidding (auctions), and renting (lending) products.

## 2. Tech Stack
- **Language**: Java (JDK 17)
- **GUI Framework**: Java Swing (javax.swing)
- **Database**: MySQL 8.0
- **Build Tool / Dependency Management**: Maven

## 3. System Architecture & Patterns
The project follows a standard multi-tiered architecture using the **DAO (Data Access Object)** design pattern to separate business/UI logic from database operations:
- **`com.urbankart.model`**: Contains POJOs representing the entities (e.g., `User`, `Product`, `Bid`, `Order`, `CartItem`, etc.).
- **`com.urbankart.dao`**: Contains DAO interfaces and their implementations (e.g., `ProductDAOImpl`, `UserDAOImpl`, `BidDAOImpl`), abstracting the standard CRUD SQL queries.
- **`com.urbankart.db`**: Manages the JDBC connection (singleton pattern approach) to the MySQL database via `DBConnection.java`.
- **`com.urbankart.ui`**: Contains the Java Swing panels, dialogs, and frames corresponding to the application's screens.
- **`com.urbankart.Main`**: The entry point of the desktop application, launching the login interface.

## 4. User Roles and Privileges
UrbanKart handles three distinct types of users:

1. **BUYER**
   - Can browse products (Buy, Rent, Bid).
   - Can manage their Cart and place Orders.
   - Can view and manage their Bids in active auctions.
   - Can track their Rentals (Loans).
   
2. **SELLER**
   - Has access to the **Seller Dashboard**.
   - Can list new products with three `ListingType`s:
     - `BUY`: Fixed price purchase.
     - `BID`: Auction starting at a base price.
     - `LEND`: Rentable products on a per-day basis.
   - Can manage (edit, delete, view statistics) their listed inventory.
   - Can approve winning bids and convert them into sales.
   - Can view sales and orders (future roadmap module).

3. **ADMIN**
   - Has access to the **Admin Dashboard**.
   - **User Management**: Can view user details, modify roles, toggle active status, and delete users.
   - **Product Management**: Oversees all the listings on the platform. Can edit or take down any product to maintain platform standards.
   - **System Overview**: Gets analytical counts on total active users, roles ratio, and total products listed.

## 5. Main Modules

### A. Authentication Module (`LoginFrame`, `RegisterFrame`)
Verifies user credentials from the database and loads the `MainDashboardFrame`. The dashboard automatically orchestrates what tabs to show based on the logged-in User's Role.

### B. Product Module
Products are the core entity. A product's `AvailabilityStatus` manages its state (`AVAILABLE`, `OUT_OF_STOCK`, `ON_LOAN`). The UI component `ProductBrowserPanel` queries the database for active, available products, rendering dynamic UI cards where buyers can perform actions matching the `ListingType`. 

### C. Bidding (Auction) System (`MyBidsPanel`, `BidDAO`, Seller Dashboard)
When a seller defines a product as `ListingType.BID`:
1. Buyers can place bids over the `startingPrice` or `currentBid`.
2. The system tracks the highest bid on the product.
3. Once the auction concludes (or standard seller intervention), the Seller can review all bids under "Manage Bids".
4. The Seller can click "Approve & Sell", which automatically creates an `Order` and transitions the Product to `OUT_OF_STOCK`.

### D. Rental & Lending System
Products tagged as `ListingType.LEND` involve a rental fee logic per day. This interfaces heavily with `LoanDAO` to keep track of out-on-loan items and handles returning inventory back to `AVAILABLE`.

### E. Cart & Orders (`CartPanel`, `CheckoutDialog`)
Standard e-commerce flow for fixed-price (`BUY`) items. Users can add products to their cart. The `CartDAO` saves their session. During checkout, the app generates an `Order` entry along with `OrderItem` entries, subsequently reducing or changing the availability status of the matched products.

## 6. Database Schema Summary
While the explicit SQL script is external, the DAO mappings indicate the existence of the following tables in the `urbancart` schema:
- `users`: Tracks ID, username, password, email, role, and active status.
- `products`: Tracks ID, seller ID, name, description, categories, various price columns (price, starting bid), listing type, and stock availability.
- `bids`: Tracks the bid amount, user ID, product ID, and winning status.
- `orders` & `order_items`: Financial transaction and history links.
- `cart_items`: User carts.
- `loans`: For the lending mechanism.

## 7. How to Run Locally

1. **Database Setup**: 
   - You must have MySQL running with a database named `urbancart`.
   - Update `src/main/java/com/urbankart/db/DBConnection.java` with your actual MySQL `USERNAME` and `PASSWORD`.
   
2. **Build and Execute**:
   - Open command line in the project root containing `pom.xml`.
   - Run `mvn clean install` to resolve dependencies.
   - Run `mvn exec:java` or build the jar via `mvn package` and run it. The configured main class is `com.urbankart.Main`.
