# Implementation Plan - Smart Complaint Management System

Build a full-stack municipal problem reporting application **Smart Complaint Management System**. Citizens can submit geotagged photo complaints auto-routed to regional municipal admins, admins receive SMS alerts and manage resolution states, and citizens track status updates in real-time.

## Tech Architecture & Stack

- **Backend Architecture**: Spring Boot 3 REST API (Java 21/25 runtime)
  - **Security & JWT**: Spring Security 6 with JWT Token authentication & BCrypt password hashing. Dual roles: `ROLE_USER` and `ROLE_ADMIN`.
  - **Database & ORM**: Spring Data JPA + Hibernate with MySQL configuration (`application-mysql.properties`) and H2 embedded fallback database for instant local execution.
  - **File Storage**: Local filesystem image storage (`./uploads/complaints/`) with security validation (MIME types, max 5MB size limit) and static WebMvc resource handler (`/uploads/**`).
  - **SMS Integration**: Pluggable `SmsService` with real HTTP clients for Twilio / Fast2SMS / MSG91 and dev fallback logging.
  - **Database Seeding**: Automatic startup seeder (`DataInitializer`) creating municipal areas (Central, North, East, South, West) and municipal admins.
- **Frontend Architecture**: React 18 SPA built with Vite & Tailwind CSS / Modern UI styling
  - Mobile-responsive design optimized for smartphones at complaint locations.
  - Citizen Portal: Signup with Ward selection, Complaint creation with image upload & Geolocation auto-fill, Live Status Timeline tracking.
  - Admin Portal: Scoped Area Dashboard, Status Update Modal with remarks, SMS trigger status indicator, Complaint metrics.

---

## User Review Required

> [!IMPORTANT]
> **Database Configuration**: The application will include configuration files for **MySQL** (`application-mysql.properties`) as specified in the prompt. By default, it will use an auto-configured embedded H2/file database so the project runs out-of-the-box immediately without needing a running MySQL instance pre-installed, but you can switch to MySQL at any time by passing `--spring.profiles.active=mysql` or updating `application.properties`.

> [!NOTE]
> **SMS API Credentials**: The backend includes ready-to-use SMS service integrations (Fast2SMS, Twilio, MSG91). If no live API keys are provided in `application.yml`, the backend logs formatted SMS payload details to the application console while returning a successful dispatch state to ensure uninterrupted workflow testing.

---

## Proposed Changes

### Backend Component (`backend/`)

#### [NEW] [pom.xml](file:///d:/Complaint%20Management/backend/pom.xml)
- Spring Boot 3.4 dependencies: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-security`, `spring-boot-starter-validation`, `jjwt-api`, `jjwt-impl`, `jjwt-jackson`, `mysql-connector-j`, `h2`, `lombok`.

#### [NEW] [Application & Configuration Files](file:///d:/Complaint%20Management/backend/src/main/resources/application.properties)
- `application.properties`: Core application settings, file upload limits (5MB), static resource handler mapping for `/uploads/**`.
- `application-mysql.properties`: Production MySQL connection settings (`jdbc:mysql://localhost:3306/complaint_db`).
- `SecurityConfig.java`: Spring Security filter chain with CORS configuration, stateless session, JWT request filter, permitted routes (`/api/auth/**`, `/api/areas`, `/uploads/**`).
- `WebMvcConfig.java`: Static resource routing for `./uploads/` directory.

#### [NEW] Entities & Repositories (`backend/src/main/java/com/smart/complaint/model/`)
- `User.java`: Citizen entity (`id`, `name`, `email`, `phone`, `password`, `area`, `role`, `createdAt`).
- `Admin.java`: Municipal admin entity (`id`, `name`, `email`, `phone`, `departmentArea`, `password`, `role`).
- `Area.java`: Municipal ward/district entity (`id`, `areaName`, `code`, `admin`).
- `Complaint.java`: Complaint entity (`id`, `user`, `area`, `imageUrl`, `description`, `locationText`, `latitude`, `longitude`, `status`, `adminRemark`, `createdAt`, `updatedAt`).
- `Status.java`: Enum (`SUBMITTED`, `IN_PROGRESS`, `RESOLVED`, `REJECTED`).
- Repositories: `UserRepository`, `AdminRepository`, `AreaRepository`, `ComplaintRepository`.

#### [NEW] DTOs & Payload classes (`backend/src/main/java/com/smart/complaint/dto/`)
- Request DTOs: `RegisterRequest`, `LoginRequest`, `ComplaintCreateDto`, `StatusUpdateRequest`.
- Response DTOs: `JwtAuthResponse`, `UserDto`, `ComplaintResponseDto`, `AreaDto`, `ApiResponse`.

#### [NEW] Security & JWT Service (`backend/src/main/java/com/smart/complaint/security/`)
- `JwtTokenProvider.java`: Token generation, claim parsing, token validation.
- `JwtAuthenticationFilter.java`: Per-request JWT authentication validation filter.
- `CustomUserDetailsService.java`: Unified user/admin details lookup for Spring Security.

#### [NEW] Business Services (`backend/src/main/java/com/smart/complaint/service/`)
- `AuthService.java`: User registration, authentication, JWT token generation for Users and Admins.
- `ComplaintService.java`: Complaint creation, auto-routing mapping (User Area → Area Admin), scoped retrieval for admins, status updating, remark history.
- `FileStorageService.java`: Secure disk storage for complaint photos, file type validation (`image/jpeg`, `image/png`, `image/webp`), unique file naming.
- `SmsNotificationService.java`: SMS dispatch logic with Fast2SMS/Twilio integration and fallback logging.
- `AreaService.java`: Municipal areas listing and management.

#### [NEW] Controllers (`backend/src/main/java/com/smart/complaint/controller/`)
- `AuthController.java`: Signup & login endpoints.
- `AreaController.java`: Ward/Area listing endpoint.
- `ComplaintController.java`: Create complaint (with file upload), get citizen complaints, get admin area complaints, update complaint status.

#### [NEW] Data Seeder (`backend/src/main/java/com/smart/complaint/config/DataInitializer.java`)
- Seeds initial Municipal Areas (e.g. Ward 1 - Central, Ward 2 - North, Ward 3 - South, Ward 4 - East) and assigned Admins (`admin.central@city.gov`, `admin.north@city.gov`, etc.) with hashed passwords.

---

### Frontend Component (`frontend/`)

#### [NEW] Vite + React App Setup (`frontend/`)
- Package dependencies: `react`, `react-dom`, `react-router-dom`, `lucide-react`, `axios`, `tailwindcss`, `autoprefixer`, `postcss`.
- Configure `vite.config.js` with API proxy target `http://localhost:8080`.

#### [NEW] Components & Views (`frontend/src/`)
- `context/AuthContext.jsx`: Authentication context managing token storage, current user/admin profile, and role state.
- `components/Navbar.jsx`: Responsive navigation header with user profile menu, badge notifications, and role switches.
- `components/StatusBadge.jsx`: Visual status chip component with color coding & icon indicators.
- `components/ComplaintCard.jsx`: Interactive card displaying photo, address, map preview link, timeline status, and admin remarks.
- `pages/LandingPage.jsx`: Hero showcase of the Smart Complaint Management System with features & statistics.
- `pages/LoginPage.jsx`: Unified toggle login for Citizens and Municipal Admins.
- `pages/RegisterPage.jsx`: Citizen registration form with Ward dropdown selection.
- `pages/UserDashboard.jsx`: Citizen dashboard with status tab filtering, real-time stats, and "Report New Problem" trigger.
- `pages/SubmitComplaintPage.jsx`: Mobile-friendly reporting interface with live camera/file preview, geolocation acquisition button, address fields, and area verification.
- `pages/AdminDashboard.jsx`: Municipal admin workspace scoped strictly to assigned ward complaints, with SMS notification history log, status update modal, and filtering controls.

---

## Verification Plan

### Automated & Build Verification
1. Build & compile Spring Boot backend with Maven Wrapper (`./mvnw clean compile` or Gradle/javac execution test).
2. Validate frontend compilation with Vite build (`cmd /c "npm run build"`).

### Manual Verification & Flow Validation
1. **Database & Seeding**: Start backend service and verify auto-seeded Municipal Areas and Admins.
2. **User Registration & Login**: Register a new Citizen, select Ward "Ward 1 - Central", verify JWT token issuance.
3. **Complaint Submission & Photo Upload**: Submit a complaint with an image file and location coordinates. Confirm image is saved in `./uploads/complaints/` and accessible via HTTP URL.
4. **Auto-Routing & SMS Notification**: Verify complaint is auto-routed to "Ward 1 - Central" Municipal Admin, and SMS notification log is generated.
5. **Admin Portal Verification**: Log in as Admin (`admin.central@city.gov`), verify ONLY Ward 1 complaints are shown. Update status from `SUBMITTED` → `IN_PROGRESS` → `RESOLVED` with an admin remark.
6. **Citizen Status Tracking**: Log back in as Citizen, verify updated status and admin remark are displayed in the tracking dashboard.
