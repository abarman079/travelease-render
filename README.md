<div align="center">

<img
width="100%"
src="https://capsule-render.vercel.app/api?type=venom&color=0:071521,30:123047,58:256D85,82:C49A5A,100:F1E4CE&height=260&section=header&text=TravelEase&fontSize=58&fontColor=FFFFFF&fontAlignY=42&desc=Curated%20journeys.%20Clear%20bookings.%20Thoughtful%20planning.&descAlignY=65&descSize=17"
/>

### **A role-based travel booking and itinerary management platform built with PHP & MySQL.**

<br/>

<a href="https://travelease.infinityfree.me/index.php">
<img src="https://img.shields.io/badge/HOSTED%20DEMO-EXPLORE%20TRAVELEASE-C49A5A?style=for-the-badge&logo=googlechrome&logoColor=071521&labelColor=F1E4CE"/>
</a>

 

<a href="https://github.com/abarman079/travelease-webApp">
<img src="https://img.shields.io/badge/SOURCE%20CODE-GITHUB-256D85?style=for-the-badge&logo=github&logoColor=white&labelColor=071521"/>
</a>

 

<a href="https://github.com/abarman079/travelease-webApp/blob/main/SETUP_GUIDE.md">
<img src="https://img.shields.io/badge/SETUP%20GUIDE-READ-6B7280?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=071521"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/PHP-8.x-777BB4?style=flat-square&logo=php&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Access-Traveler%20%7C%20Agent%20%7C%20Admin-C49A5A?style=flat-square"/>
<img src="https://img.shields.io/badge/Payment-Demonstration%20Flow-F59E0B?style=flat-square"/>

<br/><br/>

<img src="https://skillicons.dev/icons?i=php,mysql,js,html,css,bootstrap,docker&theme=dark" alt="TravelEase technology stack"/>

</div>

---

# **TravelEase**

TravelEase is a full-stack **travel booking, itinerary, and support platform** built around curated England-focused travel experiences.

The application separates its workflows across three user roles:

* **Traveler** — discover trips, make bookings, complete demonstration payments, manage itineraries, receive notifications, and contact support.
* **Agent** — create and manage travel offers and assist with traveler support.
* **Administrator** — monitor users, bookings, payment records, and support activity.

The project combines **PHP, MySQL, PDO, Bootstrap, JavaScript, PHPMailer, session-based authentication, role authorization, transactional database operations, and responsive interfaces** in a traditional server-rendered web architecture.

---

<div align="center">

# **The Journey**

### *From discovery to planning in one connected workflow.*

</div>

```mermaid
flowchart LR
    A["Discover Trips"] --> B["View Journey"]
    B --> C["Create Booking"]
    C --> D["Mock Payment"]
    D --> E["Booking Confirmed"]
    E --> F["Plan Itinerary"]
    F --> G["Notifications"]
    G --> H["Support"]

    I["Travel Agent"] --> A
    I --> H

    J["Administrator"] --> C
    J --> D
    J --> H
```

---

# **Core Experience**

<div align="center">

## **Discover Curated Journeys**

<img src="https://img.shields.io/badge/DISCOVERY-Active%20Trip%20Catalogue-C49A5A?style=for-the-badge&labelColor=071521"/>

</div>

TravelEase retrieves active travel packages from MySQL and presents them as responsive destination cards.

Each trip can include:

* Title
* Destination
* Category
* Description
* Duration
* Price
* Available seats
* Availability status

The trip-detail experience also adapts its visual treatment to destinations such as:

`London` · `Cotswolds` · `Lake District` · `Bath` · `York` · `Cornwall`

---

<div align="center">

## **Booking Workflow**

<img src="https://img.shields.io/badge/BOOKING-Validated%20Server--Side%20Flow-256D85?style=for-the-badge&labelColor=071521"/>

</div>

Authenticated travelers can create bookings for active trips.

The backend validates:

* Trip existence
* Trip status
* Traveler count
* Available seats
* Travel date
* Booking ownership

The total booking amount is calculated on the server using the stored trip price.

```text
Selected Trip
     ↓
Travel Date + Traveler Count
     ↓
Server Validation
     ↓
Pending Booking
     ↓
Payment Step
```

---

<div align="center">

## **Demonstration Payment**

<img src="https://img.shields.io/badge/PAYMENT-MOCK%20TRANSACTION-F59E0B?style=for-the-badge&labelColor=071521"/>

</div>

TravelEase includes a **project demonstration payment workflow**.

> **No real money is charged. This is not connected to a production payment gateway.**

Supported demonstration methods include:

* Credit Card
* Debit Card
* Bank Transfer
* Digital Wallet

After successful validation, the backend:

```text
Validates booking ownership
        ↓
Checks existing payment
        ↓
Creates transaction reference
        ↓
Begins database transaction
        ↓
Stores payment status
        ↓
Confirms booking
        ↓
Creates notification
        ↓
Commits transaction
        ↓
Sends confirmation email
```

Transaction references are generated using cryptographically secure random bytes.

---

<div align="center">

## **Itinerary Planning**

<img src="https://img.shields.io/badge/PLANNING-PERSONAL%20ITINERARY-648B78?style=for-the-badge&labelColor=071521"/>

</div>

Confirmed bookings unlock an itinerary-planning workspace.

Travelers can organize trip information around:

* Itinerary title
* General notes
* Day number
* Activity title
* Location
* Activity time
* Activity notes

Itinerary access is scoped to the authenticated traveler and their own booking.

---

<div align="center">

## **Support Center**

<img src="https://img.shields.io/badge/SUPPORT-TICKET%20WORKFLOW-A65A4E?style=for-the-badge&labelColor=071521"/>

</div>

Travelers can submit support tickets containing:

* Subject
* Priority
* Message

Priorities include:

`Low` · `Medium` · `High`

Travelers can then review:

* Ticket status
* Staff response
* Creation time
* Latest update

Agents and administrators have dedicated support-management areas for reviewing and updating traveler issues.

---

<div align="center">

## **Notifications & Email**

<img src="https://img.shields.io/badge/COMMUNICATION-IN--APP%20%2B%20SMTP-C49A5A?style=for-the-badge&labelColor=071521"/>

</div>

The application supports both **database-backed notifications** and SMTP email communication.

Email workflows include:

* Traveler registration confirmation
* New traveler notification for administrators
* Password reset
* Booking confirmation
* Booking cancellation
* Relevant staff notifications

PHPMailer handles SMTP delivery with STARTTLS support.

---

# **Role-Based Workspaces**

<div align="center">

<br/>

<img src="https://img.shields.io/badge/TRAVELER-Personal%20Journey%20Workspace-256D85?style=for-the-badge&labelColor=071521"/>

</div>

### Traveler capabilities

```text
Explore Trips
     │
     ├── View Trip Details
     ├── Create Booking
     ├── Complete Mock Payment
     ├── Review My Bookings
     ├── Cancel Booking
     ├── Build Itinerary
     ├── View Notifications
     └── Submit Support Tickets
```

The Traveler dashboard brings booking, payment, planning, support, and notification workflows together in one area.

---

<div align="center">

<img src="https://img.shields.io/badge/AGENT-Trip%20%26%20Support%20Operations-648B78?style=for-the-badge&labelColor=071521"/>

</div>

### Agent capabilities

```text
Agent Dashboard
     │
     ├── View Trip Statistics
     ├── View Trips
     ├── Add Travel Offers
     ├── Manage Created Trips
     ├── Review Bookings on Own Trips
     └── Manage Support Tickets
```

Agent dashboards display information such as:

* Total trips
* Agent-created trips
* Bookings associated with the agent's trips

---

<div align="center">

<img src="https://img.shields.io/badge/ADMIN-System%20Oversight-A65A4E?style=for-the-badge&labelColor=071521"/>

</div>

### Administrator capabilities

```text
Admin Dashboard
     │
     ├── Monitor Total Users
     ├── Monitor Total Trips
     ├── Monitor Total Bookings
     ├── Monitor Paid Payments
     ├── View Registered Users
     ├── Review Booking Records
     └── Manage Support Tickets
```

The booking overview combines traveler, trip, payment, amount, booking status, and transaction-reference information.

---

# **Authentication & Access Control**

TravelEase uses PHP sessions and server-side role checks.

```mermaid
flowchart TD
    A["Login Form"] --> B["Find User by Username / Email / Phone"]
    B --> C{"Password Valid?"}

    C -- No --> D["Generic Login Error"]
    C -- Yes --> E{"Account Active?"}

    E -- No --> F["Reject Login"]
    E -- Yes --> G["Regenerate Session ID"]

    G --> H["Store Authenticated Session"]
    H --> I{"User Role"}

    I --> J["Traveler Dashboard"]
    I --> K["Agent Dashboard"]
    I --> L["Admin Dashboard"]
```

### Login identifiers

A user may sign in with:

* Username
* Email address
* Full phone number

### Password storage

Passwords are stored using PHP's native:

```php
password_hash($password, PASSWORD_DEFAULT);
```

and verified using:

```php
password_verify($password, $storedHash);
```

### Session handling

After a successful login:

```php
session_regenerate_id(true);
```

is called before authenticated user data is stored in the session.

### Route authorization

Protected pages call role guards such as:

```php
requireRole(['traveler']);
```

```php
requireRole(['agent']);
```

```php
requireRole(['admin']);
```

Unauthorized users are redirected rather than relying only on hidden navigation links.

---

# **Password Reset Flow**

TravelEase includes an email-based password-reset workflow.

```mermaid
flowchart LR
    A["Reset Request"] --> B["Find User"]
    B --> C["Generate Random Token"]
    C --> D["Store SHA-256 Token Hash"]
    D --> E["Set 1-Hour Expiration"]
    E --> F["Email Reset Link"]
    F --> G["Validate Token"]
    G --> H["Update Password Hash"]
    H --> I["Mark Token Used"]
```

The implementation uses:

```php
bin2hex(random_bytes(32))
```

for token generation.

Only the SHA-256 hash of the token is stored in the database.

Reset links expire after **one hour**, and used reset records cannot be reused.

---

# **Technology Stack**

<div align="center">

<br/>

<img src="https://skillicons.dev/icons?i=php,mysql,js,html,css,bootstrap,docker&theme=dark" alt="TravelEase stack"/>

<br/><br/>

<img src="https://img.shields.io/badge/PHP-Server%20Side-071521?style=for-the-badge&logo=php&logoColor=777BB4"/>
<img src="https://img.shields.io/badge/MySQL-Relational%20Database-071521?style=for-the-badge&logo=mysql&logoColor=4479A1"/>
<img src="https://img.shields.io/badge/PDO-Prepared%20Queries-071521?style=for-the-badge&logo=php&logoColor=C49A5A"/>

<br/>

<img src="https://img.shields.io/badge/Bootstrap-Responsive%20UI-071521?style=for-the-badge&logo=bootstrap&logoColor=7952B3"/>
<img src="https://img.shields.io/badge/JavaScript-Client%20Interactions-071521?style=for-the-badge&logo=javascript&logoColor=F7DF1E"/>
<img src="https://img.shields.io/badge/PHPMailer-SMTP%20Email-071521?style=for-the-badge&logo=gmail&logoColor=EA4335"/>

<br/>

<img src="https://img.shields.io/badge/Docker-PHP%208.3%20Apache-071521?style=for-the-badge&logo=docker&logoColor=2496ED"/>
<img src="https://img.shields.io/badge/XAMPP-Local%20Development-071521?style=for-the-badge&logo=xampp&logoColor=FB7A24"/>
<img src="https://img.shields.io/badge/Apache-Web%20Server-071521?style=for-the-badge&logo=apache&logoColor=D22128"/>

</div>

---

# **Application Architecture**

TravelEase follows a traditional server-rendered PHP structure with reusable configuration, authentication, layout, and mail modules.

```mermaid
flowchart TB
    Browser["Browser"]

    subgraph Public["Public Area"]
        Home["Homepage"]
        Trips["Trip Catalogue"]
        Details["Trip Details"]
        AuthUI["Login / Registration"]
    end

    subgraph Roles["Protected Role Areas"]
        Traveler["Traveler"]
        Agent["Agent"]
        Admin["Admin"]
    end

    subgraph Services["Application Services"]
        Auth["Auth / Role Guards"]
        Mail["PHPMailer"]
        Session["Sessions / Flash Messages"]
    end

    subgraph Data["Data Layer"]
        PDO["PDO"]
        DB[("MySQL")]
    end

    Browser --> Public
    Browser --> Roles

    Public --> Auth
    Roles --> Auth

    Public --> PDO
    Roles --> PDO

    Auth --> Session
    Roles --> Mail

    PDO --> DB
```

---

# **Database Domains**

The codebase works with several related application areas.

```text
USERS & ACCESS
├── users
├── roles
└── password_resets

TRAVEL
├── trips
└── bookings

PAYMENT
└── payments

PLANNING
├── itineraries
└── itinerary_items

COMMUNICATION
├── notifications
└── support_tickets
```

---

# **Booking State Flow**

```text
TRIP AVAILABLE
      │
      ▼
BOOKING CREATED
      │
      ▼
   PENDING
      │
      ├──────────────► CANCELLED
      │
      ▼
MOCK PAYMENT COMPLETED
      │
      ▼
  CONFIRMED
      │
      ▼
ITINERARY AVAILABLE
```

---

# **Data Access**

Database access uses **PDO with exception mode and prepared statements**.

Example pattern:

```php
$stmt = $pdo->prepare("
    SELECT *
    FROM bookings
    WHERE booking_id = :booking_id
      AND user_id = :user_id
");

$stmt->execute([
    'booking_id' => $bookingId,
    'user_id' => $userId
]);
```

This also allows ownership constraints to be included directly in queries for traveler-specific data.

---

# **Database Transactions**

The demonstration-payment flow uses a database transaction because several records must change together.

```text
BEGIN TRANSACTION
      │
      ├── Create / Update Payment
      ├── Confirm Booking
      └── Create Notification
      │
      ▼
COMMIT
```

If processing fails after the transaction begins, the transaction is rolled back.

---

# **Email Configuration**

SMTP settings are loaded from either:

```text
config/secrets.php
```

or server environment variables.

Supported variables include:

```env
MAIL_FROM_ADDRESS=
MAIL_FROM_NAME=TravelEase
MAIL_SMTP_HOST=smtp.gmail.com
MAIL_SMTP_PORT=587
MAIL_SMTP_USERNAME=
MAIL_SMTP_PASSWORD=
```

Keep SMTP passwords out of version control.

For Gmail SMTP, use an appropriate application-specific credential rather than exposing an account password.

---

# **Database Configuration**

Database configuration can also come from an untracked secrets file or environment variables.

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=travelease_db
DB_USER=root
DB_PASS=
```

The PDO connection uses:

```text
utf8mb4
```

for the database character set.

---

# **Project Structure**

```text
travelease-webApp/
│
├── admin/
│   ├── dashboard.php
│   ├── manage-bookings.php
│   ├── manage-support.php
│   ├── manage-users.php
│   └── update-ticket.php
│
├── agent/
│   ├── dashboard.php
│   ├── add-trip.php
│   ├── manage-trips.php
│   ├── manage-support.php
│   ├── save-trip.php
│   └── update-ticket.php
│
├── traveler/
│   ├── dashboard.php
│   ├── book-trip.php
│   ├── create-booking.php
│   ├── my-bookings.php
│   ├── cancel-booking.php
│   ├── payment.php
│   ├── process-payment.php
│   ├── itinerary.php
│   ├── save-itinerary.php
│   ├── add-itinerary-item.php
│   ├── notifications.php
│   ├── support.php
│   └── save-ticket.php
│
├── auth/
│   ├── login-handler.php
│   ├── register-handler.php
│   ├── forgot-password-handler.php
│   └── reset-password-handler.php
│
├── config/
│   ├── config.php
│   ├── db.php
│   └── mail.php
│
├── includes/
│   ├── auth.php
│   ├── mailer.php
│   ├── header.php
│   ├── navbar.php
│   └── footer.php
│
├── lib/
│   └── PHPMailer/
│
├── assets/
│   ├── css/
│   ├── images/
│   └── js/
│
├── index.php
├── trips.php
├── trip-details.php
├── login.php
├── register.php
├── forgot-password.php
├── reset-password.php
├── contact.php
├── about.php
│
├── Dockerfile
├── SETUP_GUIDE.md
└── README.md
```

---

# **Local Development**

## **Requirements**

For the existing local-development workflow:

* XAMPP
* Apache
* MySQL
* PHP
* phpMyAdmin

---

## **1. Clone the repository**

```bash
git clone https://github.com/abarman079/travelease-webApp.git
```

---

## **2. Place the project in XAMPP**

For the current `BASE_URL` configuration, place or rename the project directory as:

```text
C:\xampp\htdocs\travelease
```

---

## **3. Start services**

Open XAMPP and start:

```text
Apache
MySQL
```

---

## **4. Create the database**

Open:

```text
http://localhost/phpmyadmin
```

Create:

```text
travelease_db
```

Then import the TravelEase database schema/data dump used by your local copy of the project.

> The repository's setup documentation expects the TravelEase SQL schema to be imported before the application is started.

---

## **5. Check database configuration**

Default local values are:

```text
Host:     localhost
Port:     3306
Database: travelease_db
Username: root
Password: empty
```

You can also configure these through environment variables.

---

## **6. Open TravelEase**

```text
http://localhost/travelease/
```

---

# **Docker**

The repository also includes a PHP/Apache Docker image.

The Dockerfile uses:

```text
PHP 8.3 + Apache
PDO
PDO MySQL
mod_rewrite
```

Build the web image with:

```bash
docker build -t travelease .
```

Run it with an environment that provides access to an appropriate MySQL database.

> The current repository contains the application Dockerfile; MySQL orchestration should be configured separately for a complete containerized environment.

---

# **Security-Oriented Implementation Details**

TravelEase includes several useful backend practices.

### Password hashing

```text
password_hash()
password_verify()
```

### Session renewal

Session IDs are regenerated after successful authentication.

### Role authorization

Protected route access is checked server-side.

### Prepared statements

User-specific and write operations use PDO prepared statements.

### Password-reset tokens

Reset tokens are:

* Randomly generated
* Hashed before database storage
* Time limited
* Marked as used after reset

### Generic errors

Database exceptions are not directly printed to public users in normal application workflows.

### Secrets configuration

Database and SMTP credentials can be read from server environment variables rather than being embedded directly in application code.

---

# **Important Payment Note**

<div align="center">

<img src="https://img.shields.io/badge/DEMO%20ONLY-NO%20REAL%20PAYMENTS-F59E0B?style=for-the-badge&labelColor=111827"/>

</div>

TravelEase **does not process real financial transactions**.

The payment page exists to demonstrate:

* Payment-form workflow
* Validation
* Booking/payment relationships
* Transaction references
* Transactional database updates
* Payment status
* Booking confirmation
* Notification generation
* Confirmation email workflow

Real card data should never be submitted to this demonstration implementation.

A production version should use a PCI-compliant payment provider such as Stripe, PayPal, Adyen, or another appropriate gateway rather than processing card details directly.

---

# **Current Scope**

### Implemented

* Public homepage
* Trip catalogue
* Trip-detail pages
* Traveler registration
* Login using username/email/phone
* Session-based authentication
* Traveler / Agent / Admin authorization
* Password reset
* SMTP email support
* Traveler booking creation
* Demonstration payment workflow
* Booking confirmation
* Booking cancellation
* Notifications
* Itinerary planning
* Support tickets
* Agent trip creation/management
* Agent support management
* Admin user overview
* Admin booking/payment overview
* Admin support management
* Responsive Bootstrap-based UI
* PDO/MySQL data layer
* PHP/Apache Docker image

---

# **Areas for Future Development**

<div align="center">

<img src="https://img.shields.io/badge/NEXT-Real%20Payment%20Gateway-256D85?style=flat-square"/>
<img src="https://img.shields.io/badge/NEXT-Weather%20Integration-C49A5A?style=flat-square"/>
<img src="https://img.shields.io/badge/NEXT-Trip%20Images-648B78?style=flat-square"/>
<img src="https://img.shields.io/badge/NEXT-Search%20%26%20Filtering-A65A4E?style=flat-square"/>

<br/>

<img src="https://img.shields.io/badge/NEXT-Testing-256D85?style=flat-square"/>
<img src="https://img.shields.io/badge/NEXT-CSRF%20Protection-C49A5A?style=flat-square"/>
<img src="https://img.shields.io/badge/NEXT-CI%20Pipeline-648B78?style=flat-square"/>
<img src="https://img.shields.io/badge/NEXT-Full%20Docker%20Compose-A65A4E?style=flat-square"/>

</div>

### Product

* Search and filter trips
* Richer trip imagery
* Destination weather integration
* More itinerary tools
* Agent-specific booking operations
* Improved notification controls

### Engineering

* CSRF protection for state-changing forms
* Automated PHP tests
* Static analysis
* GitHub Actions CI
* Complete Docker Compose environment
* Environment template
* Database migrations
* Centralized validation helpers
* Structured application logging

### Production

* Integrate a real payment provider
* Stronger session-cookie configuration
* Rate limiting
* Production mail provider
* Deployment documentation
* Monitoring and error reporting

---

# **What This Project Demonstrates**

<div align="center">

<br/>

<img src="https://img.shields.io/badge/PHP-Server--Rendered%20Application-777BB4?style=for-the-badge&labelColor=071521"/>
<img src="https://img.shields.io/badge/MySQL-Relational%20Data%20Model-4479A1?style=for-the-badge&labelColor=071521"/>

<br/>

<img src="https://img.shields.io/badge/AUTH-Session%20%2B%20Role%20Access-C49A5A?style=for-the-badge&labelColor=071521"/>
<img src="https://img.shields.io/badge/PDO-Prepared%20Statements-648B78?style=for-the-badge&labelColor=071521"/>

<br/>

<img src="https://img.shields.io/badge/WORKFLOW-Booking%20%2B%20Payment-256D85?style=for-the-badge&labelColor=071521"/>
<img src="https://img.shields.io/badge/PLANNING-Itinerary%20Management-A65A4E?style=for-the-badge&labelColor=071521"/>

<br/>

<img src="https://img.shields.io/badge/EMAIL-PHPMailer%20SMTP-C49A5A?style=for-the-badge&labelColor=071521"/>
<img src="https://img.shields.io/badge/SUPPORT-Ticket%20Workflow-648B78?style=for-the-badge&labelColor=071521"/>

</div>

---

# **Design Direction**

TravelEase uses a soft editorial travel aesthetic rather than a generic administrative template.

The UI combines:

```text
Warm neutral surfaces
Deep navy typography
Muted blue-green accents
Soft gold travel accents
Rounded content panels
Responsive Bootstrap layouts
Destination-led imagery
Role-specific dashboards
```

The public side emphasizes the travel experience, while authenticated areas prioritize clarity around bookings, payments, planning, and support.

---

# **Engineering Takeaway**

TravelEase connects several workflows that are often built separately in smaller student projects:

```text
Authentication
      +
Role Authorization
      +
Trip Management
      +
Booking Logic
      +
Payment State
      +
Database Transactions
      +
Email Communication
      +
Notifications
      +
Itinerary Planning
      +
Support Operations
```

That makes the project useful as an example of a **multi-role, database-backed business application**, rather than only a collection of isolated PHP pages.

---

<div align="center">

<br/>

# **TravelEase**

### *Discover. Book. Plan.*

<br/>

<a href="https://travelease.infinityfree.me/index.php">
<img src="https://img.shields.io/badge/EXPLORE-HOSTED%20DEMO-C49A5A?style=for-the-badge&logo=googlechrome&logoColor=071521&labelColor=F1E4CE"/>
</a>

 

<a href="https://github.com/abarman079">
<img src="https://img.shields.io/badge/DEVELOPER-Md.%20Akibul%20Hasan%20Arman-256D85?style=for-the-badge&logo=github&logoColor=white&labelColor=071521"/>
</a>

<br/><br/>

**PHP · MySQL · PDO · JavaScript · Bootstrap · PHPMailer · Docker**

<br/><br/>

<sub>
A portfolio project demonstrating traditional full-stack web development,
relational data workflows, role-based access, and multi-step application logic.
</sub>

<br/><br/>

<img
width="100%"
src="https://capsule-render.vercel.app/api?type=wave&color=0:F1E4CE,25:C49A5A,55:256D85,78:123047,100:071521&height=155&section=footer"
/>

</div>
