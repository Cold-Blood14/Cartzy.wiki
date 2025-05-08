Welcome to the Cartzy wiki! The SRS PDF is attached hereby : 
[SRS_Cartzy_E-Commerce-Platform.pdf](https://github.com/user-attachments/files/20106391/SRS_Cartzy_E-Commerce-Platform.pdf)
SRS :
Software Requirements Specification
for
Cartzy – E-Commerce Website Version 1.0 Prepared by:
NAME
STUDENT ID
Zuairia Kabir
2252421013
Md Spondon Sarwar
2252421017
Israt Tabassum Kochy
2252421055
Shamsee Subah
2252421071
Fazle Rabbi Noor
2252421113
Farhan Tanvir
2252421115
Organization: Bangladesh University of Professionals Date Created: 7th May, 2025
Table of Contents
Software Requirements Specification .................................................................................................... 1
Chapter 1: Introduction ......................................................................................................................... 1
1.1 Purpose .............................................................................................................................................. 1
1.2 Document Conventions ................................................................................................................ 1
1.3 Intended Audience ......................................................................................................................... 1
1.4 Intended Use .................................................................................................................................... 2
1.5 Product Scope .................................................................................................................................. 3
1.6 References ......................................................................................................................................... 4
1.7 Risk Assessment ............................................................................................................................. 4
Chapter 2: Overall Description ........................................................................................................... 7
2.1 Product Perspective ...................................................................................................................... 7
2.2 Product Functions ......................................................................................................................... 7
2.3 User Classes and Characteristics............................................................................................. 8
2.4 Operating Environment ............................................................................................................ 10
2.5 Design and Implementation Constraints ............................................................................ 12
2.6 User Documentation ................................................................................................................... 12
2.7 Assumptions and Dependencies ............................................................................................. 13
Chapter 3: External Interface Requirements .............................................................................. 14
3.1 User Interfaces .............................................................................................................................. 14
3.2 Hardware Interfaces ................................................................................................................... 14
3.3 Software Interfaces ..................................................................................................................... 14
3.4 Communications Interfaces ..................................................................................................... 14
Chapter 4: System Features ................................................................................................................ 15
4.1 Product Listing and Catalogue Management ................................................................... 15
4.2 Search and Filter Functionality ............................................................................................. 17
4.3 Shopping Cart System ............................................................................................................... 18
4.4 Wishlist/Favorites ........................................................................................................................ 21
4.5 Checkout and Order Placement ............................................................................................ 22
4.6 Order Tracking and Management ........................................................................................ 24
4.7 Admin Dashboard ....................................................................................................................... 25
4.8 Review and Rating System ....................................................................................................... 26
4.9 Responsive and User-Friendly Interface ............................................................................ 28
4.10 Customer Support Page .......................................................................................................... 28
4.11 Notification System ................................................................................................................... 29
4.12 Discount and Coupon System ............................................................................................... 31
Chapter 5: Nonfunctional Requirements ..................................................................................... 33
5.1 Performance Requirements ..................................................................................................... 33
5.2 Safety Requirements ................................................................................................................... 33
5.3 Security Requirements .............................................................................................................. 34
5.4 Software Quality Attributes .................................................................................................... 34
Chapter 6: Other Requirements ....................................................................................................... 35
1
Chapter 1: Introduction
1.1 Purpose
This document outlines the software requirements for the “Cartzy” E-commerce Platform, version 1.0. The system is designed to enable users to browse, search, and purchase a wide range of products online from various categories such as electronics, clothing, home goods, and more. It also allows sellers to register, manage their inventories, and process orders efficiently. The primary aim of this platform is to simplify the buying and selling process by offering a convenient, secure, and user-friendly environment for both consumers and vendors. This system promotes digital commerce, supports local businesses, and enhances the overall online shopping experience. This document provides a comprehensive overview of all necessary requirements, including features, system performance, limitations, and integration points, for the successful development, deployment, and maintenance of the e-commerce system. It covers the entire application scope rather than focusing on isolated modules.
1.2 Document Conventions
● REQ-XX: Unique identifier for requirements
● H/M/L: Priority levels – High, Medium, Low
● Italics used for field names, bold for section headers
1.3 Intended Audience
● Developers: Will use the SRS to understand how to implement user-facing features such as product listings, shopping carts and payment integration.
● Project Managers: Will rely on the SRS to plan development phases, assign tasks (e.g., frontend vs backend), monitor progress, and ensure timely delivery within scope and budget.
● Testers: Will use the SRS to create test cases for core e-commerce functionalities like login, product browsing, checkout, payment processing, and admin operations.
● Stakeholders: Includes business owners and marketing teams who want assurance that the website supports their business objectives, such as increasing sales, improving customer experience, and supporting promotions.
2
● UI/UX Designers: Use the SRS to understand user needs, functional requirements, and constraints so they can design intuitive and visually appealing interfaces.
● Customer Support Team: May refer to the SRS to understand system workflows and features in order to assist end users effectively.
1.4 Intended Use
● Developers: Will use the SRS to understand all system requirements—both functional (e.g., user registration, shopping cart, checkout) and non-functional (e.g., performance, security)—and translate them into working code and database structures.
● Project Managers:
Will use this document to define project scope, establish timelines, assign responsibilities, and track progress. The SRS ensures all teams are working toward the same goals and prevents scope creep.
● Testers: Will reference the SRS to create detailed test plans and test cases that validate system functionality, performance, usability, and compliance with defined requirements.
● UI/UX Designers:
Will use the SRS to understand user expectations, workflows, and system constraints. This helps them design interfaces that are both user-friendly and aligned with the overall system behavior.
● Stakeholders / Business Owners:
Will review the SRS to ensure the system addresses business goals, supports required features, and aligns with user needs. It also serves as a point of agreement between clients and the development team.
● Customer Support Team:
Will use the SRS to understand the workflows and functionalities of the online business website, such as how users register, place orders, track shipments, or request refunds. This knowledge enables them to provide accurate and efficient support to customers.
3
1.5 Product Scope
System Objective:
The Online Business Website is an e-commerce solution that enables end-users to browse, search, and purchase products online, while providing administrators with tools to manage inventory, users, orders, and marketing campaigns.
Core Functionalities:
● - Customer Features:
● - Product browsing with category-based filtering and keyword search
● - User registration, profile management, and order history
● - Persistent shopping cart and wishlist functionality
● - Secure checkout process via third-party payment gateways (e.g., Payments Cards, Mobile banking)
● - Order tracking with status updates
● - Product reviews and star ratings
● - Support ticket submission and notification system
● - Coupon code entry and automatic discount application
Administrative Features:
● - Admin dashboard with analytics (sales trends, user behavior)
● - Full CRUD operations for products, categories, users, and orders
● - Discount and promotion management
● - Order status management (e.g., Processing, Shipped, Delivered)
● - Access control via role-based permissions
Non-Functional Scope:
● - Responsive and accessible UI (WCAG 2.1 compliance)
● - Scalability to handle 1000+ concurrent users
● - Page load times under 2 seconds on average
● - Compliance with GDPR, PCI-DSS, and security best practices (e.g., encrypted passwords, HTTPS)
4
Future Enhancements (Out-of-Scope for v1.0):
● - Multilingual support
● - AI-driven product recommendations
● - Integration with ERP/CRM systems
● - Progressive Web App (PWA) offline mode
1.6 References
● ISO/IEC/IEEE 29148:2018 (Systems and software engineering — Life cycle processes — Requirements engineering)
● W3C Web Content Accessibility Guidelines (WCAG)
● Bootstrap & TailwindCSS for frontend responsiveness
1.7 Risk Assessment
This section identifies potential risks that may impact the project and outlines mitigation strategies to reduce their probability impact.
A. Technical Risks
Risk
Description
Impact
Mitigation Strategy
Payment Integration Failure
Outage or malfunction of Stripe/PayPal APIs
High
Use test/sandbox modes early; provide error fallbacks and retry mechanisms
Performance Bottlenecks
Slow page loads or timeouts under traffic surges
High
Perform load/stress testing; deploy auto-scaling infrastructure (AWS/Azure)
5
B. Security Risks
Risk
Description
Impact
Mitigation Strategy
Data Breach
Exposure of personal or payment data
Critical
Enforce HTTPS, input validation, encryption, and regular audits
Fraudulent Activities
Abuse via fake accounts or stolen payment methods
Medium
Use CAPTCHA, AVS checks, rate limiting, and fraud monitoring tools
Weak Authentication
Poor password policies or session management leading to account hijacking
High
Enforce strong password rules, MFA, and secure session management
C. Operational Risks
Risk
Description
Impact
Mitigation Strategy
Inventory Sync Issues
Stock not updated in real-time leading to overselling
Medium
Enable automated inventory syncing and low-stock thresholds
Fulfilment Delays
Late deliveries due to shipping or supply chain issues
Medium
Integrate with real-time logistics APIs; show delivery ETAs
Supplier Downtime
Key suppliers unable to fulfill or ship orders
Medium
Diversify suppliers; provide estimated restock times to users
High-Traffic Load Mismanagement
Operational slowdown during peak times
High
Automate order queuing and resource scaling; alert staff of traffic surges
6
D. Compliance Risks
Risk
Description
Impact
Mitigation Strategy
GDPR Non-compliance
Mishandling of user data without consent
Critical
Implement cookie consent, data anonymization, and opt-out policies
Lack of Data Transparency
Users unaware of how their data is collected and processed
High
Include clear privacy policies and data usage disclosures
E. Business Risks
Risk
Description
Impact
Mitigation Strategy
Checkout Abandonment
Users drop off due to complex checkout flow
High
Simplify UX, allow guest checkout, enable quick pay options
Revenue Loss from Downtime
Lost sales due to unexpected outages
High
Monitor uptime with alerting tools; use redundant hosting and auto-recovery setup
Negative User Feedback
Poor reviews due to delays or confusing UI
Medium
Improve UI/UX via user testing; address complaints quickly via support channels
7
Chapter 2: Overall Description
The e-commerce system is an online platform designed to facilitate the buying and selling of various products. It connects sellers who list their goods with customers who browse and purchase items. The system aims to provide a seamless and secure online shopping experience for customers and an efficient platform for sellers to manage their inventory and sales. The mission of this system is to become a leading online marketplace, offering a wide range of products, competitive prices, and excellent customer service, thereby promoting online commerce and supporting businesses of all sizes. This document provides a comprehensive overview of the requirements for the e-commerce platform, detailing its features, performance expectations, constraints, and interfaces necessary for development, implementation, and maintenance.
2.1 Product Perspective
This is a standalone web application consisting of user and admin portals. It will integrate with third-party payment APIs and email services. Hosted on cloud platforms like AWS or Azure.
2.2 Product Functions
● Product Catalogue Management
● Product Search & Filter
● Shopping Cart & Wishlist
● Checkout & Order Tracking
● Review & Rating
● Admin Panel
● Customer Support & Notifications
● Discounts & Coupons
8
2.3 User Classes and Characteristics
In this e-commerce system, user classes are defined based on their roles and interactions with the platform.
2.3.1 User Class: Customer
Description: End-users who register on the Cartzy platform to explore, purchase, and manage products.
Key Characteristics:
• Varying technical skills; interface must be user-friendly and accessible.
• Actively browse products across categories, evaluating details, images, reviews, and price.
• Can create an account, log in/out, and manage profile information.
• Add products to cart or wishlist, and proceed to checkout.
• View past and current orders, track shipments.
• Submit product reviews and ratings.
• Receive email/SMS notifications regarding orders, offers, and system updates.
Access Rights:
• View product listings and details.
• Add/remove items in cart and wishlist.
• Access personal dashboard, order history, and shipment tracking.
• Submit support queries.
2.3.2 User Class: Seller
Description: Registered vendors who use the platform to list, manage, and sell products to customers.
Key Characteristics:
• Provide product information, images, pricing, and stock availability.
• Manage inventory, product listings, pricing, and descriptions.
9
• Fulfill orders: handle packaging and shipment processes.
• Access reporting tools to track sales and performance.
• Manage seller profile and payment details.
Access Rights:
• Add/edit/delete product listings.
• Manage stock levels and prices.
• View order details and customer delivery information.
• Access sales reports and transaction summaries.
• Communicate with customers regarding orders if needed.
2.3.3 User Class: Administrator
Description: Authorized personnel responsible for maintaining, monitoring, and managing the platform’s backend.
Key Characteristics:
• Technically proficient; responsible for the overall system integrity and user management.
• Manages customer and seller accounts, enforcing compliance and platform policies.
• Oversees product listings, verifies product authenticity and accuracy.
• Resolves reported issues, handles disputes, and applies system-wide updates.
• Manages promotional campaigns, including discounts and coupons.
• Ensures platform security and data protection.
Access Rights:
• Full CRUD access to users, products, categories, orders, and content.
• Can apply discounts and promotional offers.
• Can update order statuses (e.g., "Processing", "Shipped", "Delivered").
10
• Access to an admin dashboard with analytics and real-time metrics.
2.3.4 User Class: Support Agent
Description: Dedicated team members who assist users by handling customer support queries and resolving issues.
Key Characteristics:
• Skilled in communication and issue resolution.
• Access to a dedicated customer support dashboard.
• Can view customer profiles and order history to provide informed support.
• Can respond to support tickets, initiate follow-ups, or escalate unresolved issues.
• May work across shifts to ensure 24/7 customer assistance.
Access Rights:
• View and manage customer-submitted support tickets.
• Read-only access to user details and order history.
• Respond to queries directly via the platform or external communication (email/chat).
• Escalate technical or policy-related concerns to administrators.
2.4 Operating Environment
Client-Side (Frontend Environment)
● Supported Operating Systems:
○ Windows 10/11
○ Linux distributions (Ubuntu, Fedora – browser-dependent)
○ Android (v10 and up)
○ iOS (v13 and up)
11
● Supported Browsers:
○ Google Chrome (latest 3 versions)
○ Mozilla Firefox (latest 3 versions)
○ Microsoft Edge (Chromium-based)
● Technologies:
○ HTML5, CSS3, JavaScript
○ Responsive design frameworks: CSS or Bootstrap
● Display Requirements:
○ Mobile: Minimum resolution of 360px width
○ Desktop: Fully responsive up to 1920x1080
Server-Side (Backend Environment)
● Operating Systems (Server):
○ Ubuntu 20.04+ (Linux-based hosting)
○ Windows Server 2019 or later (if on IIS)
● Backend Technology Stack:
○ Node.js v18+
○ PHP 8.1+
○ Python 3.10+
● Database:
○ MySQL 8.0+ or MariaDB 10.5+
● Web Server:
○ Apache 2.4
○ HTTPS support
12
● External Dependencies:
○ Payment Gateway APIs (e.g., Stripe, PayPal)
○ Email Services (SendGrid, SMTP, Mailgun)
2.5 Design and Implementation Constraints
The following constraints apply to the design and development of the system:
• Cross-Platform Support:
The application must be responsive and optimized for both desktop (web browsers) and mobile (smartphones and tablets). The UI design must follow responsive web design principles to ensure consistent functionality and user experience across different screen sizes and orientations.
• Data Privacy Compliance:
All user data collection, storage, and processing must comply with relevant data privacy regulations such as the General Data Protection Regulation (GDPR). This includes:
o Obtaining user consent before data collection.
o Allowing users to request deletion or access to their data.
o Ensuring secure data storage and encryption where applicable.
• Third-Party Payment Integration:
The system must integrate with bKash or Nagad (or both) to process online payments securely. This includes handling payment initiation, transaction verification, and response management, with adherence to PCI-DSS standards for handling payment data.
• RESTful API Usage:
All internal and external communication between frontend and backend components should be based on RESTful API principles, including stateless communication, proper use of HTTP methods (GET, POST, PUT, DELETE), and standardized response codes and formats (e.g., JSON).
2.6 User Documentation
Proper documentation must be created and maintained for end users and administrators to ensure efficient use of the system:
13
● User Manual:
A comprehensive guide explaining how Buyers can register, browse products, manage their cart, make purchases, and view their order history.
● Admin Manual:
Documentation tailored for Admins, detailing how to log in, manage products, categories, users, view analytics, and handle order fulfillment or disputes.
● Online Help / FAQ:
A publicly accessible help section or FAQ that addresses common user questions such as “How do I reset my password?” or “What payment options are available?”
● Inline Tooltips and Guidance:
The user interface must include tooltips, contextual hints, or brief instructions (e.g., next to form fields or buttons) to guide users through actions, especially for critical flows such as checkout or product upload.
2.7 Assumptions and Dependencies
This section outlines assumptions and external factors that the successful operation of the system depends on:
● Availability of Payment Services:
The payment gateways (Stripe, PayPal) are assumed to be functional and available during transactions. Downtime or API failures on their end may affect order processing.
● Internet Connectivity:
It is assumed that all users (Buyers and Admins) will access the system through a reliable internet connection. The system is not designed for offline use.
● Third-Party APIs for Notifications:
The system depends on external email and SMS gateway APIs to send notifications (e.g., order confirmations, password resets). Service availability and delivery rates of these APIs affect the reliability of notification features.
14
Chapter 3: External Interface Requirements
3.1 User Interfaces
● Intuitive layout with responsive design
● Search bar, filters, product cards
● Shopping cart icon on all pages
● Login/Register and profile menu
● Admin dashboard with tabs and charts
3.2 Hardware Interfaces
● Standard client devices: mobile, tablet, PC
● Server requirements: minimum 8GB RAM, SSD storage
3.3 Software Interfaces
● Payment Gateway (Stripe, PayPal)
● Email Service (SendGrid, SMTP)
● SMS Notification API (Twilio)
● Database: MySQL/MongoDB
3.4 Communications Interfaces
● HTTPS for secure communication
● REST API with JSON format
● Webhooks for order events
● SSL/TLS encryption for data transmission
15
Chapter 4: System Features
4.1 Product Listing and Catalogue Management
Description: Admins can add, edit, delete products.
Priority: High
Functional Requirements:
● REQ-1: Admin can upload product images and details
● REQ-2: Products must be grouped by category
As a Buyer, I want to add products to my shopping cart and manage them so that I can easily review and purchase multiple items in a single order.
Success:
• As a buyer, I can log in and browse products.
• Buyer selects a product and clicks Add to Cart; the system adds the item to the cart and updates the cart count.
• Buyer views the cart page and sees all added items with correct details (name, price, quantity, subtotal).
• Buyer updates item quantities or removes items; the system recalculates the cart totals accordingly.
• Buyer clicks Proceed to Checkout, and the system transitions to the checkout process with the cart contents intact.
Failure:
• If the Buyer is not authenticated and tries to add to the cart, the system prompts them to log in or create an account (or uses a temporary guest cart and requests login at checkout).
• If the Buyer attempts to add more items than available in stock, the system displays an out-of-stock error and limits the quantity to available inventory.
• If the Buyer inputs an invalid quantity (e.g. negative number or non-numeric value), the system shows a validation error and prevents the action.
• If a cart item becomes unavailable (e.g. deleted by the Seller or goes out of stock) while in the cart, the system notifies the Buyer and removes or flags the item.
16
• If a system/network error occurs during cart operations, the system displays an error message and allows the Buyer to retry the action.
Functional Flow (Steps):
1. Buyer logs into their account (if not already authenticated).
2. Buyer browses the product catalogue or searches for a specific item.
3. Buyer selects a product, chooses desired options/quantity, and clicks Add to Cart.
4. System checks product availability and adds the selected item to the Buyer’s shopping cart.
5. System updates the shopping cart indicator (e.g. the cart icon count) and provides a confirmation message to the Buyer.
6. Buyer clicks on the shopping cart icon or link to view the cart contents.
7. System displays the shopping cart page with a list of items, each showing name, selected options, unit price, quantity, item subtotal, and the cart total.
8. Buyer modifies the cart by changing item quantities or removing items; the system immediately recalculates and displays the updated subtotal and total.
9. Buyer clicks Proceed to Checkout; the system carries over the final list of items into the checkout process.
Acceptance Criteria:
• Only authenticated Buyers can add items to the cart (unauthenticated users are prompted to log in).
• The cart must display each item’s name, selected options (if any), unit price, chosen quantity, and item subtotal.
• The cart icon or header indicator must reflect the accurate total number of items in the cart in real time.
• Updating an item’s quantity or removing an item updates the cart subtotal and total dynamically.
• The system stores the cart contents in the user’s session (and associates it with the user account) so that cart contents persist across page navigations and logins.
• Attempting to add an item exceeding available stock shows an appropriate error message; the quantity is constrained to the available stock.
• Attempting to checkout with an empty cart is prevented; an error prompts the user to add items first.
17
• Clear and user-friendly error messages are provided for all invalid actions (unauthenticated access, invalid input, system errors).
Key System Behaviours:
• Validate user authentication before permitting cart operations (login flow or guest cart handling).
• Check and reserve product stock when adding to the cart; update inventory on order placement.
• Recalculate pricing totals (including taxes, shipping estimates, discounts) whenever the cart contents change.
• Update the user interface dynamically (cart icon count, cart page contents) in response to Buyer actions.
• Persist the cart state (in session/database) so that the Buyer’s selections are not lost on navigation or after logout/login.
• Handle concurrency and data integrity (e.g. if stock changes while the Buyer is viewing the cart, the system updates or warns the Buyer).
• Provide feedback (messages/toasts) for successful additions and for any errors encountered.
• Maintain a log of cart operations for audit or analytics (optional, for Admin review).
4.2 Search and Filter Functionality
Priority: High
Description: The system must allow users to quickly and accurately locate products of interest using a search bar and filtering tools. This functionality should help improve user experience, reduce bounce rates, and increase conversions.
As a user, I want to search for products and apply filters such as category, price, and availability so that I can quickly find items that match my preferences.
Functional Requirements:
● REQ-3: The system shall provide a search bar on all product listing pages and the homepage, allowing users to search products by keywords (e.g., name, brand, category).
18
■ The search should support:
■ Autocomplete suggestions based on most relevant products.
■ Case-insensitive and partial keyword matching.
● REQ-4: The system shall allow users to filter product results based on:
■ Category: Only show products from a selected category (e.g., Electronics, Apparel).
■ Price Range: User can set a min–max slider or select from predefined brackets.
■ Availability: Filter by “In Stock” or “Out of Stock” (if implemented).
○ Additional filters (optional future scope):
■ Brand, color, size, discount %.
● Non-Functional Notes:
○ Search and filtering should be responsive and fast (preferably under 2 seconds).
○ Filters should work in combination, narrowing down results as more filters are applied.
4.3 Shopping Cart System
Priority: High
Description: Customers can add/remove items
Functional Requirements:
● REQ-5: Cart persists across sessions
● REQ-6: Cart updates total price dynamically
19
As a Buyer, I want to add products to my shopping cart and manage them so that I can easily review and purchase multiple items in a single order.
Success:
• As a buyer, I can log in and browse products.
• Buyer selects a product and clicks Add to Cart; the system adds the item to the cart and updates the cart count.
• Buyer views the cart page and sees all added items with correct details (name, price, quantity, subtotal).
• Buyer updates item quantities or removes items; the system recalculates the cart totals accordingly.
• Buyer clicks Proceed to Checkout, and the system transitions to the checkout process with the cart contents intact.
Failure:
• If the Buyer is not authenticated and tries to add to the cart, the system prompts them to log in or create an account (or uses a temporary guest cart and requests login at checkout).
• If the Buyer attempts to add more items than available in stock, the system displays an out-of-stock error and limits the quantity to available inventory.
• If the Buyer inputs an invalid quantity (e.g. negative number or non-numeric value), the system shows a validation error and prevents the action.
• If a cart item becomes unavailable (e.g. deleted by the Seller or goes out of stock) while in the cart, the system notifies the Buyer and removes or flags the item.
• If a system/network error occurs during cart operations, the system displays an error message and allows the Buyer to retry the action.
Functional Flow (Steps):
● Buyer logs into their account (if not already authenticated).
● Buyer browses the product catalog or searches for a specific item.
● Buyer selects a product, chooses desired options/quantity, and clicks Add to Cart.
● System checks product availability and adds the selected item to the Buyer’s shopping cart.
● System updates the shopping cart indicator (e.g. the cart icon count) and provides a confirmation message to the Buyer.
20
● Buyer clicks on the shopping cart icon or link to view the cart contents.
● System displays the shopping cart page with a list of items, each showing name, selected options, unit price, quantity, item subtotal, and the cart total.
● Buyer modifies the cart by changing item quantities or removing items; the system immediately recalculates and displays the updated subtotal and total.
● Buyer clicks Proceed to Checkout; the system carries over the final list of items into the checkout process.
Acceptance Criteria:
• Only authenticated Buyers can add items to the cart (unauthenticated users are prompted to log in).
• The cart must display each item’s name, selected options (if any), unit price, chosen quantity, and item subtotal.
• The cart icon or header indicator must reflect the accurate total number of items in the cart in real time.
• Updating an item’s quantity or removing an item updates the cart subtotal and total dynamically.
• The system stores the cart contents in the user’s session (and associates it with the user account) so that cart contents persist across page navigations and logins.
• Attempting to add an item exceeding available stock shows an appropriate error message; the quantity is constrained to the available stock.
• Attempting to checkout with an empty cart is prevented; an error prompts the user to add items first.
• Clear and user-friendly error messages are provided for all invalid actions (unauthenticated access, invalid input, system errors).
Key System Behaviors:
• Validate user authentication before permitting cart operations (login flow or guest cart handling).
• Check and reserve product stock when adding to the cart; update inventory on order placement.
• Recalculate pricing totals (including taxes, shipping estimates, discounts) whenever the cart contents change.
• Update the user interface dynamically (cart icon count, cart page contents) in response to Buyer actions.
21
• Persist the cart state (in session/database) so that the Buyer’s selections are not lost on navigation or after logout/login.
• Handle concurrency and data integrity (e.g. if stock changes while the Buyer is viewing the cart, the system updates or warns the Buyer).
• Provide feedback (messages/toasts) for successful additions and for any errors encountered.
• Maintain a log of cart operations for audit or analytics (optional, for Admin review).
4.4 Wishlist/Favorites
Description: The Wishlist/Favorites feature allows logged-in users to save products they are interested in purchasing later. This enhances the user experience by enabling easier return visits and personalized engagement.
Priority: Medium
Functional Requirements:
• REQ-7: Logged-in users can add/remove from wishlist
As a logged-in user, I want to add or remove products from my wishlist so that I can easily save items I'm interested in for future purchase.
Success:
● User clicks “Add to Wishlist” on a product detail page.
● System confirms with a visual cue (e.g., icon changes or message like "Added to Wishlist").
● User navigates to the wishlist page on the User Dashboard and sees all previously saved items.
● Wishlist items display product name, price, and quick actions like “Move to Cart.”
● User clicks “Remove from Wishlist,” and the item is immediately removed.
● Wishlist persists across sessions, allowing the user to access it after logging out and back in.
● Wishlist syncs across devices for the same account.
Failure:
● User clicks “Add to Wishlist,” but nothing happens due to a backend error.
22
● Wishlist icon remains unchanged, giving no feedback to the user.
● User navigates to the wishlist page but sees an empty list despite adding items.
● Items added from one device do not appear on another due to sync issues.
● User clicks “Remove” but the item remains in the wishlist.
● Wishlist page fails to load or shows an error message.
● User contacts support due to repeated issues, and the bug is escalated and resolved.
Non-Functional Notes:
o Guests should see the wishlist option but be prompted to log in before saving.
o Performance should allow for fast load times even if the wishlist contains many items.
4.5 Checkout and Order Placement
Priority: High
Description: This feature allows registered users to complete purchases securely and reliably. The system must handle the full checkout process from cart review to payment and order confirmation and store all relevant order data.
As a buyer, I want to securely place an order for the items in my cart and complete the checkout process with location and payment details so that I can receive the products I want to purchase.
Functional Requirements:
● REQ-8: The system shall allow users to place orders via a secure checkout process that includes:
○ Cart Review Page: Displays products, quantity, subtotal.
○ Address Form: Allows users to enter or select saved shipping/billing addresses.
○ Payment Method Selection: Includes options such as credit/debit cards, digital wallets (e.g., PayPal), or cash-on-delivery (if applicable).
○ Order Summary Page: Shows all costs (subtotal, shipping, tax, total) before final confirmation.
23
○ Order Confirmation Page: Displays confirmation number, and summary.
● REQ-9: Upon successful checkout:
○ The order must be stored in the database with the following metadata:
■ Unique order ID
■ Timestamp of order placement
■ Status (initially “Pending” or “Processing”)
■ User ID (linked to the customer)
■ List of items, quantity, and price
■ Shipping and billing addresses
■ Payment status
○ The customer and admin shall receive confirmation notifications (via email or dashboard alert).
● Non-Functional Notes:
○ The system must ensure transactional integrity — the order is only stored if the payment is successful.
○ Checkout pages must load quickly and be mobile optimised.
○ Session timeouts or refreshes during checkout must not lose cart data.
24
4.6 Order Tracking and Management
Priority: High
Description: This functionality allows users to view the status of their past and existing orders, while Admins can update order statuses throughout the order lifecycle. It ensures transparency for users and efficient order processing for Admins.
As a user, I want to track my past and current orders so that I can stay informed about my order status and delivery progress.
As an Admin, I want to update order statuses so that users are aware of their order progress in real-time.
Functional Requirements:
• REQ-10: Users can view past and current orders.
o Users must be able to access an "Order History" section from their profile/dashboard.
o Orders must display key details (order ID, products, quantities, total price, current status, and shipping information).
o Users can track order status updates (e.g., “Processing,” “Shipped,” “Out for Delivery,” “Delivered,” or “Canceled”).
• REQ-11: Admin can update order status.
o Admins can modify order statuses from the Admin dashboard (Processing → Shipped → Delivered, etc.).
o Admin can cancel orders if necessary (e.g., due to stock issues).
o The system must notify users of status changes via email (linked to Notification System - REQ-17).
Success:
• User navigates to “My Orders” and sees a list of all past and current orders with correct details and statuses.
• User clicks on a specific order to view its detailed status and tracking information.
25
• Admin logs into the Admin dashboard, selects an order, and updates the status appropriately (e.g., from “Processing” to “Shipped”).
• System sends an email notification to the user informing them of the status update.
• Users can see completed and canceled orders within their history.
Failure:
• Order history fails to load or displays incomplete/incorrect data.
• Unauthorized users attempt to access order information → Access denied error.
• Admin attempts to update an order to an invalid or incorrect status → System prevents this action and displays an error message.
• If system/network issues occur during a status update, the update fails and prompts the Admin to retry.
• Email notifications for order status updates fail to send, resulting in a missing user update.
Non-Functional Notes:
• Real-time status updates must reflect immediately on the user’s order page.
• Order history must be accessible on both desktop and mobile devices.
• System must ensure integrity of order status data (e.g., cannot mark as "Delivered" before "Shipped").
• Order statuses must persist across sessions and should not be modifiable by unauthorized users.
4.7 Admin Dashboard
Priority: High
Description:
The Admin Dashboard provides authorized administrators with centralized access to monitor, manage, and maintain all aspects of the e-commerce platform. It acts as the control panel for overseeing users, products, orders, financial metrics, and website content.
26
As an Admin, I want to access a centralized dashboard so that I can easily manage products, users, orders, and system settings from a single interface.
Functional Requirements:
REQ-12: Admin Dashboard Functionality
Admins can monitor platform activity, manage products, and handle user-related operations through a secure dashboard.
• REQ-12.1: Admin login must include role-based access control.
• REQ-12.2: Dashboard shall display real-time analytics (e.g., sales trends, user activity, product engagement).
• REQ-12.3: Admins can manage products, categories, user accounts, orders, and promotional banners.
• REQ-12.4: Visual charts and tables must be used for better data presentation.
• REQ-12.5: System alerts (e.g., low stock, refund requests) shall be delivered to admins.
• REQ-12.6: All admin actions shall be logged for audit purposes.
Non-Functional Notes:
- The dashboard must load within 2 seconds under normal load conditions.
- All sensitive actions (e.g., user deletions, financial edits) must be confirmed with a secondary prompt.
4.8 Review and Rating System
Priority: Medium
Description: This system allows users to provide feedback on products they have purchased. Ratings and reviews enhance transparency, guide future buyers, and provide insight to administrators and sellers.
As a user, I want to rate and review the products I’ve purchased so that I can share my experience and help others make informed buying decisions.
27
Functional Requirements:
• REQ-13: Only users who have completed a purchase of a product shall be able to submit a review and rating for that product.
Success:
● User accesses “My Orders” and clicks “Review Product” for an eligible item.
● System displays a user-friendly review form with a star rating (e.g., 1 to 5 stars) and comment box.
● User submits a review, and the system confirms submission with a success message.
● Review appears publicly on the product page with the user's name and rating.
● User is allowed to edit or delete their own review later.
● User can see whether they’ve already reviewed a product.
● Multiple reviews by different users are displayed in chronological or rating order.
● Admin panel shows submitted reviews for moderation if needed.
Failure:
● Review form fails to load or loads with missing input fields (e.g., no star rating options).
● User submits a review, but the page refreshes with no confirmation or saves partial input only.
● Submission triggers an error like “Unable to submit review at this time.”
● User is allowed to review a product they haven’t purchased, indicating a logic flaw.
● Duplicate reviews are submitted due to repeated clicking without confirmation.
● Review is submitted but doesn't appear on the product page, even after refresh.
● User tries to edit/delete a review but receives a permission or system error.
● User reports the issue to support, and after investigation, the problem is resolved.
Admins shall be able to:
● Moderate reviews (approve/delete/report).
● Flag abusive or inappropriate content.
Non-Functional Notes:
• Ratings should be aggregated and updated in real-time.
• Reviews must be displayed in a way that is mobile-responsive and easy to navigate.
• The system must prevent duplicate reviews for the same product by the same user.
28
4.9 Responsive and User-Friendly Interface
Priority: High
Description:
The platform’s user interface should be visually appealing, intuitive, and responsive across all devices (desktops, tablets, and smartphones). It must ensure seamless navigation, accessibility, and usability for all users, including customers, sellers, and administrators.
As a user on any device, I want the platform interface to adapt to my screen size and be intuitive to use so that I can navigate and perform tasks without confusion or delay.
Functional Requirements:
REQ-14: UI adapts to various screen sizes
The system interface must adapt seamlessly across devices while ensuring accessibility and consistent branding.
• REQ-14.1: The interface shall be responsive using frameworks like Bootstrap or Tailwind.
• REQ-14.2: Design shall maintain brand consistency across devices.
• REQ-14.3: Navigation shall be intuitive and mobile-friendly.
• REQ-14.4: Buttons, forms, and interactive elements must be easily tappable.
• REQ-14.5: Real-time feedback (e.g., loaders, success messages) must be provided.
• REQ-14.6: Accessibility guidelines (WCAG 2.1) shall be followed.
Non-Functional Notes:
 Pages must load in under 2 seconds on standard 4G networks.
 User interface components should be tested for cross-browser compatibility and responsiveness across major devices.
4.10 Customer Support Page
Priority: Medium
Description: This feature allows users (both Customers and Sellers) to submit support inquiries when they face issues or need assistance. Admins or support staff can respond to these tickets to ensure
29
problems are resolved in a timely manner. This improves platform reliability and enhances user trust.
As a platform user (Customer or Seller), I want to access a customer support page to find answers to common questions or contact support so that I can resolve any issues I encounter.
Functional Requirements:
● REQ-15: Users can submit inquiries or support tickets through a dedicated form, including details like subject, message, and optional attachments.
● REQ-16: Admins or support staff can view, respond to, and manage submitted tickets through an internal dashboard.
Success
● The user navigates to the "Customer Support" or "Help" section of the website.
● The system displays a page with frequently asked questions (FAQs) categorized for easy navigation.
● The user can search the FAQs for specific keywords.
● The page provides options to contact customer support via a contact form, email address, or live chat (if available).
● Submitting a contact form successfully sends the inquiry to the support team and provides the user with a confirmation.
Failure
● The user attempts to access the page but encounters a technical error, and the system displays an error message.
● The search functionality for FAQs returns no relevant results for the user's query.
● Submitting the contact form fails due to network issues or server errors, and the system notifies the user of the failure.
4.11 Notification System
Priority: Medium
Description: The notification system sends automated email updates to users regarding critical order events such as order confirmation, status changes, cancellations, and delivery updates. This ensures that users are well-informed about their order progress.
30
As a user, I want to receive timely notifications about my orders so that I am updated on their status without having to check the website manually.
Functional Requirements:
• REQ-17: Email notifications for order events.
o The system shall send an email notification to users for key order events, including:
 Order placement/confirmation
 Order status updates (Processing, Shipped, Delivered, Canceled)
 Order cancellation requests and confirmations
o Emails must contain relevant order details such as order ID, product summary, and updated status.
o Admin actions that change order status should trigger corresponding email notifications automatically.
Success:
• User places an order and receives a confirmation email with order details.
• Order status is updated (e.g., from “Processing” to “Shipped”), and the user receives a notification email reflecting the new status.
• Order cancellation is approved by Admin, and a cancellation confirmation email is sent to the user.
• Notifications are received promptly and display accurate information.
Failure:
• User does not receive an email upon order placement or status update due to delivery issues: System logs the failure and retries sending the email.
• Email content displays incomplete or incorrect order information.
• Duplicate email notifications are sent for a single event, causing confusion.
• Email service integration fails, preventing outbound notifications: System alerts admin of the issue.
31
• Unauthorized users receive notifications due to incorrect email handling : Investigation and resolution required.
Non-Functional Notes:
• Email notifications must be delivered within a reasonable timeframe (less than 1 minute after an order event occurs).
• The notification system must comply with data privacy regulations (e.g., GDPR).
• Emails should be formatted clearly with responsive design for both desktop and mobile email clients.
• System should prevent duplicate notifications for the same event.
• The notification system must be integrated with secure third-party email services (e.g., SendGrid, Mailgun).
4.12 Discount and Coupon System
Priority: Medium
Description: This feature enables the creation and application of discount codes and promotional coupons. Admins can configure discount rules, while users can redeem coupons during checkout to receive price reductions. This encourages user engagement and helps drive sales during campaigns or special events.
As an Administrator, I want to create, manage, and apply discounts and coupons to products or orders so that I can run promotional campaigns and attract more customers. As a user, I want to enter a coupon code during checkout so that I can receive discounts on my order.
Functional Requirements:
● REQ-18: Admins can create and manage discount codes with specific rules (e.g., percentage-based, flat-rate, expiry date, usage limits). ● REQ-19: Users can enter and apply valid coupon codes at checkout, and the system will recalculate the order total accordingly.
Success
● The Admin accesses the "Discount and Coupon Management" section in the admin panel.
32
● The system provides options to create new discounts (e.g., percentage off, fixed amount off) or coupons (with unique codes).
● The Admin can specify the criteria for applying discounts/coupons (e.g., specific products, categories, minimum order value, validity period, usage limits).
● The Admin can view, edit, activate, deactivate, or delete existing discounts and coupons.
● Customers can apply valid coupon codes during the checkout process to receive the corresponding discount.
● The system correctly calculates and applies the discount to the order total.
Failure
● The Admin attempts to create a discount/coupon but misses required fields or enters invalid data, and the system displays validation errors.
● A customer attempts to apply an invalid, expired, or already used coupon code, and the system displays an error message indicating the coupon is not valid.
● The system fails to apply a valid discount/coupon due to a technical error during checkout, and the user is notified.
● The Admin attempts to delete a discount or coupon that is currently active and linked to ongoing promotions, and the system prevents deletion or warns the Admin of the implications.
33
Chapter 5: Nonfunctional Requirements
5.1 Performance Requirements
● System Responsiveness
○ Homepage and product listing pages must load in ≤1.5 seconds for 95% of users under normal and peak conditions (up to 10,000 concurrent users).
○ Checkout process, from cart review to payment confirmation, must complete in ≤3 seconds.
● Scalability
○ The platform must handle up to 50,000 concurrent users during high-traffic events (e.g., flash sales) without performance degradation.
○ System resource usage must stay within ≤80% CPU and ≤85% memory thresholds during peak load.
○ 99% of database queries should respond within ≤500ms.
● Throughput
○ Cartzy should be capable of processing ≥500 orders per minute during promotional or festive peaks.
5.2 Safety Requirements
● Data Integrity
○ All transactional operations must be atomic to prevent partial updates.
○ Use write-ahead logging (WAL) to ensure consistency and durability.
○ Perform automated backups every 15 minutes, retaining data for 30 days.
● Failover & Recovery
○ System recovery time objective (RTO): ≤5 minutes.
○ Recovery point objective (RPO): ≤1 minute.
34
5.3 Security Requirements
● Authentication & Authorization
○ All users must adhere to strong password policies (minimum 12 characters).
○ MFA (Multi-Factor Authentication) is mandatory for sellers and admins, optional for buyers.
○ Session inactivity timeout after 15 minutes.
● Data Protection
○ Ensure PCI-DSS compliance for all payment processes.
○ Use AES-256 encryption for data at rest and TLS 1.3 or higher for data in transit.
○ Encrypt all PII (Personally Identifiable Information).
● Threat Mitigation
○ Implement OWASP Top 10 protections including SQL injection and XSS prevention via parameterized queries and CSP headers.
○ Employ rate limiting, CAPTCHA, and WAFs for DDoS mitigation.
5.4 Software Quality Attributes
● Usability
○ Ensure 90%+ success rate for first-time users completing the checkout process during UX testing.
○ Platform must meet WCAG 2.1 AA accessibility standards.
● Reliability
○ Provide 99.95% uptime SLA (Service Level Agreement), with annual downtime ≤4.4 hours.
○ Use real-time monitoring tools (e.g., Prometheus, Grafana) with alerts triggered for error rates ≥1%.
35
● Maintainability
○ Maintain ≥80% unit test coverage across backend logic and APIs.
○ Provide OpenAPI/Swagger documentation for all APIs.
● Compatibility
○ Full support for latest two versions of Chrome, Firefox, Safari, and Edge.
○ Ensure responsiveness and functionality across last three OS versions of iOS and Android.
Chapter 6: Other Requirements
• Multilingual Support (Future Phase):
The system should be designed with scalability in mind to support multiple languages in the future. This includes storing translatable content in a flexible format (e.g., language files or databases) and structuring the UI to adapt dynamically based on user language preferences.
• SEO Optimization:
All public-facing pages must follow SEO best practices to improve visibility in search engine results. This includes using semantic HTML, meta tags (title, description), structured data (e.g., Schema.org), clean URLs, and optimized load times.
• Google Analytics Integration:
The platform should include support for Google Analytics to track user behavior, page views, conversion rates, and traffic sources. This data will assist in improving marketing strategies and enhancing user experience through data-driven decisions.
