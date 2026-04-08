# Bus Ticket Booking - Centralized Database Setup Guide

> **Concept:** ONE person (Master/Admin) hosts the MySQL database. The other 4 team members connect to it remotely over the network.

---

## PHASE 1: EXPLANATION - How This Works

### The Problem

You have 5 team members. Everyone's Spring Boot app needs to talk to the **same database** so that data stays consistent. You can't have 5 separate databases with 5 separate copies of data.

### The Solution: One Centralized MySQL Server

```
                        INTERNET / LAN
                             |
              +--------------+--------------+
              |              |              |
         Member 2       Member 3       Member 4       Member 5
         (User Svc)     (Booking Svc)  (Payment Svc)  (Frontend)
         Spring Boot    Spring Boot    Spring Boot    Spring Boot
              |              |              |              |
              +--------------+--------------+--------------+
                             |
                     MySQL Port 3306
                             |
                    +--------+--------+
                    |   MEMBER 1      |
                    |   (DB Admin)    |
                    |   MySQL Server  |
                    |   busticketbooking DB |
                    +-----------------+
```

### Key Concepts

**1. MySQL Users != Your Windows/Linux Users**

MySQL has its OWN user system. When you install MySQL, you get a `root` user. You'll create separate MySQL users for each team member.

**2. MySQL Listens on a Port (default 3306)**

By default, MySQL only accepts connections from `localhost` (the same machine). To let others connect, you must:
- Change MySQL's `bind-address` from `127.0.0.1` to `0.0.0.0` (accept from any IP)
- Open port `3306` in your Windows Firewall
- Create MySQL users that are allowed to connect from remote IPs

**3. Each Team Member Connects Using:**
- **Host:** The admin's IP address (e.g., `192.168.1.100` on LAN, or public IP)
- **Port:** `3306`
- **Username:** Their assigned MySQL username
- **Password:** Their assigned password
- **Database:** `busticketbooking`

**4. Access Control - Who Can Do What**

You don't want everyone to have full admin access. Here's the role breakdown:

| Role | Who | Permissions |
|------|-----|-------------|
| **DB Admin (root)** | Member 1 (You/Admin) | EVERYTHING - create/drop tables, create users, grant permissions |
| **Developer (read/write)** | Members 2-5 | SELECT, INSERT, UPDATE, DELETE on `busticketbooking` only |
| **Read-only** | For testing/demo | SELECT only |

This means team members CAN read/write data but CANNOT accidentally drop tables, create new databases, or mess with other users.

**5. How Spring Boot Connects**

Each team member's `application.properties` will look like:

```properties
# Instead of localhost, use the admin's IP
spring.datasource.url=jdbc:mysql://ADMIN_IP_ADDRESS:3306/busticketbooking
spring.datasource.username=their_username
spring.datasource.password=their_password
```

**6. What Happens at Runtime**

```
Member 3's Spring Boot App starts
  -> Reads application.properties
  -> Tries to connect to mysql://192.168.1.100:3306/busticketbooking
  -> MySQL Server on Admin's machine checks:
       Is user 'member3' allowed from IP '192.168.1.105'? YES
       Does 'member3' have access to 'busticketbooking'? YES
       Does 'member3' have SELECT/INSERT permission? YES
  -> Connection established
  -> App runs queries against the shared database
```

### Network Options

| Scenario | How to Connect | Complexity |
|----------|---------------|------------|
| **Same WiFi/LAN** | Use admin's local IP (`192.168.x.x`) | Easiest |
| **Same college network** | Use admin's local IP | Easy |
| **Different networks (home)** | Use ngrok tunnel OR cloud DB | Medium |
| **Cloud hosted** | Use AWS RDS / Railway / PlanetScale | Easiest but costs money |

### Recommendation for Your Team

**If you're on the same network (college/office):** Host on admin's machine, connect via local IP.

**If working remotely from different locations:** Use one of these free/cheap options:
- **ngrok** - Tunnels your local MySQL to the internet (free tier works)
- **Railway.app** - Free MySQL hosting (500 MB free)
- **Aiven.io** - Free MySQL tier
- **AWS RDS Free Tier** - 12 months free (750 hrs/month of db.t3.micro)

---

## PHASE 2: ADMINISTRATOR SETUP (Member 1 Does This)

### Step 1: Install MySQL Server (if not already installed)

Download MySQL Community Server 8.0 from the official MySQL website and install it. During installation:
- Choose "Server Only" or "Developer Default"
- Set a strong root password (save it somewhere safe)
- Keep the default port `3306`

After installation, verify it works:

```bash
mysql -u root -p
# Enter your root password
# You should see: mysql>
```

### Step 2: Configure MySQL to Accept Remote Connections

**Find your MySQL config file:**
- Windows: `C:\ProgramData\MySQL\MySQL Server 8.0\my.ini`
- Linux: `/etc/mysql/mysql.conf.d/mysqld.cnf`
- Mac: `/usr/local/etc/my.cnf` or `/opt/homebrew/etc/my.cnf`

**Edit the config file** (run as Administrator/sudo):

Find this line:
```ini
bind-address = 127.0.0.1
```

Change it to:
```ini
bind-address = 0.0.0.0
```

This tells MySQL to accept connections from ANY IP address, not just localhost.

**Restart MySQL service:**

```bash
# Windows (run as Administrator in CMD)
net stop MySQL80
net start MySQL80

# Linux
sudo systemctl restart mysql

# Mac
brew services restart mysql
```

### Step 3: Open Port 3306 in Windows Firewall

**Option A: Using Windows GUI**

1. Open **Windows Defender Firewall with Advanced Security**
   - Press `Win + R`, type `wf.msc`, press Enter
2. Click **Inbound Rules** (left panel)
3. Click **New Rule** (right panel)
4. Select **Port** -> Next
5. Select **TCP**, Specific local ports: `3306` -> Next
6. Select **Allow the connection** -> Next
7. Check all: Domain, Private, Public -> Next
8. Name: `MySQL Remote Access` -> Finish

**Option B: Using Command Line (Run as Administrator)**

```cmd
netsh advfirewall firewall add rule name="MySQL Remote Access" dir=in action=allow protocol=tcp localport=3306
```

### Step 4: Create the Database and Load Data

Login to MySQL as root and run your SQL file:

```bash
mysql -u root -p < path/to/your/database.sql
```

Or from inside MySQL:

```sql
mysql -u root -p

-- Then paste or source your SQL file
SOURCE C:/path/to/your/busticketbooking.sql;
```

Verify the database was created:

```sql
USE busticketbooking;
SHOW TABLES;
SELECT COUNT(*) FROM agencies;
SELECT COUNT(*) FROM customers;
SELECT COUNT(*) FROM buses;
```

You should see:
- 10 tables: agencies, addresses, agency_offices, customers, buses, drivers, routes, trips, bookings, payments, reviews
- 10 agencies
- 160 customers
- 75 buses

### Step 5: Create MySQL Users for Each Team Member

```sql
-- Login as root
mysql -u root -p

-- ============================================
-- CREATE USERS FOR EACH TEAM MEMBER
-- ============================================

-- The '%' means "allow from any IP address"
-- For more security, replace '%' with specific IPs like '192.168.1.105'

-- Member 2 (e.g., works on User/Agency Service)
CREATE USER 'member2'@'%' IDENTIFIED BY 'Member2@BusDB2026';

-- Member 3 (e.g., works on Booking Service)
CREATE USER 'member3'@'%' IDENTIFIED BY 'Member3@BusDB2026';

-- Member 4 (e.g., works on Payment Service)
CREATE USER 'member4'@'%' IDENTIFIED BY 'Member4@BusDB2026';

-- Member 5 (e.g., works on Frontend/Thymeleaf)
CREATE USER 'member5'@'%' IDENTIFIED BY 'Member5@BusDB2026';

-- A read-only user for demo/testing
CREATE USER 'readonly'@'%' IDENTIFIED BY 'ReadOnly@BusDB2026';

-- ============================================
-- GRANT PERMISSIONS
-- ============================================

-- Members 2-5: Full read/write on busticketbooking database ONLY
-- They can SELECT, INSERT, UPDATE, DELETE but CANNOT drop tables or create new ones
GRANT SELECT, INSERT, UPDATE, DELETE ON busticketbooking.* TO 'member2'@'%';
GRANT SELECT, INSERT, UPDATE, DELETE ON busticketbooking.* TO 'member3'@'%';
GRANT SELECT, INSERT, UPDATE, DELETE ON busticketbooking.* TO 'member4'@'%';
GRANT SELECT, INSERT, UPDATE, DELETE ON busticketbooking.* TO 'member5'@'%';

-- Read-only user: Can only SELECT (for demos, testing)
GRANT SELECT ON busticketbooking.* TO 'readonly'@'%';

-- If team members need to CREATE/ALTER tables during development:
-- (Only add this if they need to modify schema)
-- GRANT CREATE, ALTER, DROP, INDEX ON busticketbooking.* TO 'member2'@'%';
-- GRANT CREATE, ALTER, DROP, INDEX ON busticketbooking.* TO 'member3'@'%';
-- GRANT CREATE, ALTER, DROP, INDEX ON busticketbooking.* TO 'member4'@'%';
-- GRANT CREATE, ALTER, DROP, INDEX ON busticketbooking.* TO 'member5'@'%';

-- Apply all permission changes
FLUSH PRIVILEGES;

-- ============================================
-- VERIFY USERS WERE CREATED
-- ============================================
SELECT user, host FROM mysql.user WHERE user LIKE 'member%' OR user = 'readonly';
```

Expected output:
```
+---------+------+
| user    | host |
+---------+------+
| member2 | %    |
| member3 | %    |
| member4 | %    |
| member5 | %    |
| readonly| %    |
+---------+------+
```

### Step 6: Find Your IP Address

```bash
# Windows
ipconfig
# Look for "IPv4 Address" under your active network adapter
# Example: 192.168.1.100

# Linux/Mac
hostname -I
# or
ifconfig
```

**Write down your IP.** You'll share this with your team.

### Step 7: Test Remote Access Locally First

Test that a non-root user can connect:

```bash
mysql -u member2 -p -h 127.0.0.1 busticketbooking
# Enter: Member2@BusDB2026

# Try a query
SELECT COUNT(*) FROM customers;
# Should return 160

# Try something they SHOULDN'T be able to do
DROP TABLE customers;
# Should get: ERROR 1142 - DROP command denied
```

### Step 8: (If Working Remotely) Set Up ngrok Tunnel

If team members are NOT on the same network:

```bash
# Install ngrok (download from ngrok.com)
# Sign up for free account and get auth token

ngrok config add-authtoken YOUR_AUTH_TOKEN

# Start TCP tunnel to MySQL
ngrok tcp 3306
```

ngrok will give you something like:
```
Forwarding: tcp://0.tcp.in.ngrok.io:12345 -> localhost:3306
```

Share `0.tcp.in.ngrok.io` and port `12345` with your team. They'll use THAT instead of your local IP.

---

## PHASE 3: TEAM MEMBER SETUP (Members 2-5 Do This)

### What Admin Shares With Each Member

Admin sends each member this info (via WhatsApp/email):

```
=== YOUR DATABASE CONNECTION DETAILS ===
Host: 192.168.1.100          (or ngrok address)
Port: 3306                    (or ngrok port)
Database: busticketbooking
Username: member2             (unique per person)
Password: Member2@BusDB2026   (unique per person)
```

### Step 1: Test Connection First (Before Coding)

**Option A: Using MySQL CLI (if installed)**

```bash
mysql -u member2 -p -h 192.168.1.100 -P 3306 busticketbooking
```

**Option B: Using MySQL Workbench (GUI)**

1. Open MySQL Workbench
2. Click `+` to add new connection
3. Fill in:
   - Connection Name: `BusBooking-Remote`
   - Hostname: `192.168.1.100` (admin's IP)
   - Port: `3306`
   - Username: `member2`
   - Password: (click Store in Vault, enter password)
4. Click **Test Connection**
5. Should say "Successfully made the MySQL connection"

**Option C: Using DBeaver (free GUI tool)**

Same idea - create new MySQL connection with the credentials above.

### Step 2: Configure Spring Boot application.properties

In your Spring Boot project, update `src/main/resources/application.properties`:

```properties
# ============================================
# DATABASE CONNECTION (REMOTE)
# ============================================
spring.datasource.url=jdbc:mysql://192.168.1.100:3306/busticketbooking?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Kolkata
spring.datasource.username=member2
spring.datasource.password=Member2@BusDB2026
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# ============================================
# JPA / HIBERNATE
# ============================================
# IMPORTANT: Use 'validate' or 'none' - NOT 'create' or 'update'
# The schema already exists, you don't want Hibernate to modify it
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
spring.jpa.properties.hibernate.format_sql=true

# ============================================
# CONNECTION POOL (HikariCP - Spring Boot default)
# ============================================
spring.datasource.hikari.maximum-pool-size=5
spring.datasource.hikari.minimum-idle=2
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000

# ============================================
# SERVER PORT (each service runs on different port)
# ============================================
# Member 2 (Agency/User Service): 8081
# Member 3 (Booking Service):     8082
# Member 4 (Payment Service):     8083
# Member 5 (Frontend/Thymeleaf):  8080
server.port=8081
```

### Step 3: Add MySQL Dependency in pom.xml

```xml
<dependencies>
    <!-- Spring Boot Starter Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring Boot Starter Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Thymeleaf -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-thymeleaf</artifactId>
    </dependency>

    <!-- MySQL Connector -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Lombok (optional but recommended) -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

### Step 4: Create JPA Entity Classes (Map to Existing Tables)

Each team member creates entities for the tables they work with. Here's how your existing tables map to JPA entities:

**Agency.java** (Member 2)
```java
package com.busbooking.model;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "agencies")
@Data @NoArgsConstructor @AllArgsConstructor
public class Agency {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "agency_id")
    private Integer agencyId;

    @Column(nullable = false)
    private String name;

    @Column(name = "contact_person_name", nullable = false, length = 30)
    private String contactPersonName;

    @Column(nullable = false)
    private String email;

    @Column(nullable = false, length = 15)
    private String phone;
}
```

**Address.java** (Shared - everyone might need this)
```java
@Entity
@Table(name = "addresses")
@Data @NoArgsConstructor @AllArgsConstructor
public class Address {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "address_id")
    private Integer addressId;

    @Column(nullable = false)
    private String address;

    @Column(nullable = false)
    private String city;

    @Column(nullable = false)
    private String state;

    @Column(name = "zip_code", nullable = false, length = 10)
    private String zipCode;
}
```

**Customer.java** (Member 2 or 3)
```java
@Entity
@Table(name = "customers")
@Data @NoArgsConstructor @AllArgsConstructor
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "customer_id")
    private Integer customerId;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private String email;

    @Column(nullable = false, length = 15)
    private String phone;

    @ManyToOne
    @JoinColumn(name = "address_id")
    private Address address;
}
```

**Bus.java** (Member 2)
```java
@Entity
@Table(name = "buses")
@Data @NoArgsConstructor @AllArgsConstructor
public class Bus {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "bus_id")
    private Integer busId;

    @ManyToOne
    @JoinColumn(name = "office_id", nullable = false)
    private AgencyOffice office;

    @Column(name = "registration_number", nullable = false, length = 20)
    private String registrationNumber;

    @Column(nullable = false)
    private Integer capacity;

    @Column(nullable = false, length = 30)
    private String type;
}
```

**Trip.java** (Member 3)
```java
@Entity
@Table(name = "trips")
@Data @NoArgsConstructor @AllArgsConstructor
public class Trip {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "trip_id")
    private Integer tripId;

    @ManyToOne
    @JoinColumn(name = "route_id", nullable = false)
    private Route route;

    @ManyToOne
    @JoinColumn(name = "bus_id", nullable = false)
    private Bus bus;

    @ManyToOne
    @JoinColumn(name = "boarding_address_id", nullable = false)
    private Address boardingAddress;

    @ManyToOne
    @JoinColumn(name = "dropping_address_id", nullable = false)
    private Address droppingAddress;

    @Column(name = "departure_time", nullable = false)
    private LocalDateTime departureTime;

    @Column(name = "arrival_time", nullable = false)
    private LocalDateTime arrivalTime;

    @ManyToOne
    @JoinColumn(name = "driver1_driver_id", nullable = false)
    private Driver driver1;

    @ManyToOne
    @JoinColumn(name = "driver2_driver_id", nullable = false)
    private Driver driver2;

    @Column(name = "available_seats", nullable = false)
    private Integer availableSeats;

    @Column(nullable = false)
    private BigDecimal fare;

    @Column(name = "trip_date", nullable = false)
    private LocalDateTime tripDate;
}
```

**Booking.java** (Member 3)
```java
@Entity
@Table(name = "bookings")
@Data @NoArgsConstructor @AllArgsConstructor
public class Booking {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "booking_id")
    private Integer bookingId;

    @ManyToOne
    @JoinColumn(name = "trip_id")
    private Trip trip;

    @Column(name = "seat_number", nullable = false)
    private Integer seatNumber;

    @Enumerated(EnumType.STRING)
    @Column(columnDefinition = "ENUM('Available','Booked') DEFAULT 'Available'")
    private BookingStatus status;
}

// BookingStatus.java
public enum BookingStatus {
    Available, Booked
}
```

**Payment.java** (Member 4)
```java
@Entity
@Table(name = "payments")
@Data @NoArgsConstructor @AllArgsConstructor
public class Payment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "payment_id")
    private Integer paymentId;

    @ManyToOne
    @JoinColumn(name = "booking_id", nullable = false)
    private Booking booking;

    @ManyToOne
    @JoinColumn(name = "customer_id")
    private Customer customer;

    @Column(precision = 10, scale = 2)
    private BigDecimal amount;

    @Column(name = "payment_date")
    private LocalDateTime paymentDate;

    @Enumerated(EnumType.STRING)
    @Column(name = "payment_status")
    private PaymentStatus paymentStatus;
}

// PaymentStatus.java
public enum PaymentStatus {
    Success, Failed
}
```

### Step 5: Verify Connection Works

Create a simple test controller:

```java
@RestController
@RequestMapping("/api/test")
public class TestController {

    @Autowired
    private DataSource dataSource;

    @GetMapping("/db")
    public String testDb() {
        try (Connection conn = dataSource.getConnection()) {
            return "Connected to: " + conn.getMetaData().getURL() +
                   " as user: " + conn.getMetaData().getUserName();
        } catch (Exception e) {
            return "FAILED: " + e.getMessage();
        }
    }
}
```

Run your app and visit `http://localhost:8081/api/test/db`. You should see:
```
Connected to: jdbc:mysql://192.168.1.100:3306/busticketbooking as user: member2
```

---

## PHASE 4: TEAM MEMBERS ACCESSING THE DATABASE

### Work Distribution by Tables

| Member | Role | Tables They Primarily Work With |
|--------|------|-------------------------------|
| **Member 1** | DB Admin + Gateway + Auth | All tables (admin), security config |
| **Member 2** | Agency/Bus Service | `agencies`, `agency_offices`, `addresses`, `buses`, `drivers`, `routes` |
| **Member 3** | Booking/Trip Service | `trips`, `bookings`, `customers`, `reviews` |
| **Member 4** | Payment Service | `payments`, `bookings` (read), `customers` (read) |
| **Member 5** | Frontend (Thymeleaf) | All tables (read mostly), builds UI pages |

### IMPORTANT Rules for the Team

**1. NEVER set `ddl-auto=create` or `ddl-auto=create-drop`**

```properties
# WRONG - This will DELETE all data and recreate tables
spring.jpa.hibernate.ddl-auto=create

# CORRECT - Only validates that entities match the schema
spring.jpa.hibernate.ddl-auto=validate

# ALSO OK - Does nothing, you manage schema manually
spring.jpa.hibernate.ddl-auto=none
```

**2. Schema changes go through the Admin ONLY**

If you need a new column or table:
- Tell Member 1 (Admin)
- Admin runs the ALTER TABLE / CREATE TABLE
- Everyone updates their entity classes

**3. Don't hardcode credentials in code pushed to Git**

Use `application-dev.properties` and add it to `.gitignore`:

```
# .gitignore
application-dev.properties
```

Then in `application.properties`:
```properties
spring.profiles.active=dev
```

And in `application-dev.properties` (NOT committed to git):
```properties
spring.datasource.url=jdbc:mysql://192.168.1.100:3306/busticketbooking
spring.datasource.username=member2
spring.datasource.password=Member2@BusDB2026
```

**4. Use environment variables (better approach for production)**

```properties
# application.properties
spring.datasource.url=jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3306}/busticketbooking
spring.datasource.username=${DB_USER:root}
spring.datasource.password=${DB_PASS:password}
```

Each member sets environment variables on their machine:
```bash
# Windows (System Environment Variables or in terminal)
set DB_HOST=192.168.1.100
set DB_PORT=3306
set DB_USER=member2
set DB_PASS=Member2@BusDB2026

# Linux/Mac
export DB_HOST=192.168.1.100
export DB_PORT=3306
export DB_USER=member2
export DB_PASS=Member2@BusDB2026
```

---

## Troubleshooting

### "Communications link failure" or "Connection refused"

```
Checklist:
[ ] Is MySQL running on admin's machine? (net start MySQL80)
[ ] Is bind-address set to 0.0.0.0? (check my.ini)
[ ] Is port 3306 open in Windows Firewall?
[ ] Is the IP address correct? (admin runs: ipconfig)
[ ] Are you on the same network?
[ ] Did MySQL restart after config changes?
```

### "Access denied for user 'member2'@'192.168.x.x'"

```sql
-- Admin runs this:
SELECT user, host FROM mysql.user WHERE user = 'member2';
-- Should show: member2 | %

-- If not, recreate:
DROP USER 'member2'@'%';
CREATE USER 'member2'@'%' IDENTIFIED BY 'Member2@BusDB2026';
GRANT SELECT, INSERT, UPDATE, DELETE ON busticketbooking.* TO 'member2'@'%';
FLUSH PRIVILEGES;
```

### "Public Key Retrieval is not allowed"

Add this to your JDBC URL:
```
?allowPublicKeyRetrieval=true&useSSL=false
```

### "The server time zone value is unrecognized"

Add this to your JDBC URL:
```
?serverTimezone=Asia/Kolkata
```

### Full Safe JDBC URL

```
jdbc:mysql://192.168.1.100:3306/busticketbooking?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Kolkata&characterEncoding=UTF-8
```

---

## Quick Reference Card (Share with Team)

```
================================================
  BUS TICKET BOOKING - DATABASE ACCESS CARD
================================================

Server:   192.168.1.100 (or ngrok address)
Port:     3306
Database: busticketbooking
Tables:   agencies, addresses, agency_offices,
          customers, buses, drivers, routes,
          trips, bookings, payments, reviews

Accounts:
  member2 / Member2@BusDB2026
  member3 / Member3@BusDB2026
  member4 / Member4@BusDB2026
  member5 / Member5@BusDB2026
  readonly / ReadOnly@BusDB2026

JDBC URL:
  jdbc:mysql://192.168.1.100:3306/busticketbooking
  ?useSSL=false
  &allowPublicKeyRetrieval=true
  &serverTimezone=Asia/Kolkata

RULES:
  1. ddl-auto = validate (NEVER create)
  2. Schema changes -> ask Admin only
  3. Don't commit passwords to Git
================================================
```
