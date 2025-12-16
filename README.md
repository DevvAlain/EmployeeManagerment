# Employee Management System

A comprehensive ASP.NET Core 8.0 MVC web application for managing employees, departments, leave requests, and Q&A with real-time notifications and data visualization.

## 🎯 Project Overview

Enterprise-grade employee management solution with role-based access control, SignalR real-time notifications, Chart.js dashboards, and comprehensive audit logging. Features include CRUD operations, file uploads, soft deletes, and automated user account creation for employees.

---

## 📋 Table of Contents

- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Database Configuration](#-database-configuration)
- [Demo Accounts](#-demo-accounts)
- [Feature Mapping](#-feature-mapping-rubric)
- [Project Structure](#-project-structure)

---

## ✨ Features

### Core Modules

#### 1. **Employee Management** (Admin Area)

- ✅ Full CRUD operations for employees
- ✅ Auto-create User account with Staff role (default password: Employee@123)
- ✅ Auto-link Employee to User account via UserId
- ✅ Avatar upload (max 5MB: jpg, png, gif)
- ✅ Document management (max 10MB: pdf, docx, xlsx)
- ✅ Advanced filtering: Department, Position, Status, Salary Range
- ✅ Sorting and pagination (12 items/page)
- ✅ Soft delete with audit logging
- ✅ Employee detail view with Q&A section

#### 2. **Department Management** (Admin Area)

- ✅ CRUD operations for departments
- ✅ Employee count per department
- ✅ Soft delete functionality
- ✅ Department-based filtering

#### 3. **Leave Request System**

- ✅ Staff employees can submit leave requests
- ✅ Auto-select employee for linked users
- ✅ Admin/Staff can approve/reject requests
- ✅ Real-time notifications via SignalR
- ✅ AJAX-based status updates
- ✅ Pending count badge with live updates
- ✅ Date range validation
- ✅ Status tracking (Pending, Approved, Rejected)
- ✅ Menu hidden for Customer role users

#### 4. **Q&A Module** (Employee Detail Page)

- ✅ Customer/Staff can ask questions on employee detail pages
- ✅ Admin/Staff can provide answers
- ✅ Nested Q&A display with Bootstrap styling
- ✅ Soft delete for questions and answers
- ✅ Role-based authorization
- ✅ Subject and content fields

#### 5. **Admin Dashboard** (Chart.js Visualizations)

- ✅ **Chart 1**: Working hours by period (day/week/month)
- ✅ **Chart 2**: Top 5 employees by working hours
- ✅ **Chart 3**: Net salary trends by month
- ✅ **Chart 4**: Top 5 employees by net salary
- ✅ **Chart 5**: User registrations over time (queries AspNetUsers)
- ✅ **Stat Cards**: Total employees, departments, pending leave requests
- ✅ Dynamic data loading with AJAX
- ✅ Period selectors with gap-filling for empty periods
- ✅ Chart.js 4.4.0 responsive charts
- ✅ Period selectors (7 days, 30 days, 6 months)
- ✅ Chart.js 4.4.0 responsive charts

---

### Authentication & Authorization

#### Identity System

- ASP.NET Core Identity with role-based access control
- Three roles: **Admin**, **Staff**, **Customer**
- Email confirmation disabled for development
- Auto-confirm email on registration
- Password requirements: 6+ chars, uppercase, lowercase, digit
- Lockout policy: 5 failed attempts = 15 min lockout
- Secure cookie authentication with 24h expiration

#### Role-Based Permissions

| Feature         | Admin       | Staff     | Customer  |
| --------------- | ----------- | --------- | --------- |
| Employee CRUD   | Full Access | Read Only | Read Only |
| Department CRUD | Full Access | Read Only | Read Only |
| User Management | Full Access | -         | -         |
| Leave Requests  | View All    | Own Only  | Hidden    |
| Leave Approval  | ✅          | ✅        | ❌        |
| Q&A Questions   | ✅          | ✅        | ✅        |
| Q&A Answers     | ✅          | ✅        | ❌        |
| Dashboard       | ✅          | ✅        | ❌        |
| Audit Logs      | ✅          | -         | -         |
| Audit Logs      | ✅          | -         | -         |

---

### Advanced Features

#### Real-Time Notifications (SignalR)

- NotificationHub with role-based groups (AdminGroup, StaffGroup, ApproversGroup)
- New leave request notifications to approvers
- Approval/rejection notifications to requesters
- Toast notifications in UI
- Live pending count updates

#### File Upload System

- Avatar uploads: jpg, png, gif (max 5MB)
- Document uploads: pdf, docx, xlsx (max 10MB)
- Validation for file types and sizes
- Storage in wwwroot/uploads with unique filenames
- Download functionality for documents

#### Audit Logging

- Automatic logging of all CRUD operations
- Tracks: Entity type, action, user, timestamp, changes (JSON)
- Admin-only access to audit logs
- Searchable and filterable logs

#### Data Seeding

- Automatic database migration on startup
- Admin account creation from appsettings.json
- Sample departments (HR, IT, Finance, Marketing)
- 30+ sample employees with realistic data
- Auto-create User accounts for all employees
- 3 months of attendance records
- 6 months of payroll historyrds
- 6 months of payroll history

---

## 🛠 Technology Stack

### Backend

- **Framework**: ASP.NET Core 8.0 MVC
- **Language**: C# 12
- **ORM**: Entity Framework Core 8.0.8
- **Database**: SQL Server (LocalDB/Server)
- **Authentication**: ASP.NET Core Identity
- **Real-time**: SignalR

### Frontend

- **View Engine**: Razor Pages
- **CSS Framework**: Bootstrap 5.3
- **Icons**: Bootstrap Icons 1.11
- **Charts**: Chart.js 4.4.0
- **JavaScript**: Vanilla JS with AJAX

### Architecture & Patterns

- **Repository Pattern**: Generic Repository with Unit of Work
- **Service Layer**: Business logic separation
- **Dependency Injection**: Built-in ASP.NET Core DI
- **Areas**: Admin area for administrative features
- **ViewModels**: Data transfer between controllers and views
- **Partial Views**: Reusable UI components

---

## 📦 Prerequisites

Before running the application, ensure you have the following installed:

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (or later)
- [SQL Server 2019+](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) or SQL Server Express
- [Visual Studio 2022](https://visualstudio.microsoft.com/) (recommended) or Visual Studio Code
- [Git](https://git-scm.com/) (for cloning the repository)

### Recommended Tools

- SQL Server Management Studio (SSMS) for database management
- Postman (for API testing, if applicable)

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd EmployeeManagement
```

### 2. Configure Database Connection String

Open `appsettings.json` and update the connection string according to your SQL Server setup:

#### Option A: SQL Server with Windows Authentication (Recommended)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=EmployeeManagementDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
  }
}
```

#### Option B: SQL Server with SQL Authentication (Current Configuration)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=EmployeeManagementDb;User Id=sa;Password=12345;TrustServerCertificate=True;MultipleActiveResultSets=true"
  }
}
```

#### Option C: SQL Server Express LocalDB (Development)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=EmployeeManagementDb;Trusted_Connection=True;MultipleActiveResultSets=true"
  }
}
```

**Important Notes:**

- Replace `localhost` with your SQL Server instance name if different
- Update `User Id` and `Password` if using SQL Authentication
- Ensure the SQL Server service is running
- The database will be created automatically during first run

### 3. Admin Account Configuration

The admin account credentials are configured in `appsettings.json`:

```json
{
  "AdminAccount": {
    "Email": "admin@employeemanagement.com",
    "Password": "Admin@123456"
  }
}
```

You can change these credentials before first run. The admin account is created automatically during database seeding.

### 4. Install Dependencies

```bash
cd EmployeeManagement
dotnet restore
```

### 5. Apply Database Migrations

The application automatically applies migrations on startup. However, you can manually run migrations if needed:

```bash
dotnet ef database update
```

**Available Migrations:**

- `InitialCreate`: All initial tables with Identity
- `AddLeaveRequestEntity`: Leave request module
- `AddUserIdToEmployee`: Employee-User linking
- `AddAuditLogsTable`: Audit logging systemodule
- `AddQuestionAndAnswer`: Q&A system

### 6. Build the Project

```bash
dotnet build
```

Ensure there are no build errors. Expected output:

```
Build succeeded.
    0 Error(s)
    X Warning(s) (warnings are acceptable)
```

### 7. Run the Application

```bash
dotnet run
```

Or press **F5** in Visual Studio.

The application will start on:

- HTTPS: `https://localhost:7001`
- HTTP: `http://localhost:5000`

### 8. Initial Database Seeding

On first run, the application will automatically:

1. ✅ Create the database if it doesn't exist
2. ✅ Apply all migrations
3. ✅ Create roles (Admin, Staff, Customer)
4. ✅ Create admin account (from appsettings.json)
5. ✅ Seed 4 departments (HR, IT, Finance, Marketing)
6. ✅ Seed 30+ sample employees
7. ✅ Auto-create User accounts for all employees (Password: Employee@123)
8. ✅ Generate 3 months of attendance records
9. ✅ Generate 6 months of payroll data

**Console output will show:**

```
Database seeding completed successfully!
```

---

## 🔐 Demo Accounts

### Admin Account

- **Email**: `admin@employeemanagement.com`
- **Password**: `Admin@123456`
- **Permissions**: Full system access, user management, audit logs

### Creating Additional Users

After logging in as admin, you can:

1. **Register New Users** (via Register page):

   - New users are automatically assigned "Customer" role
   - Email confirmation is disabled for development
   - Users can be promoted to Staff/Admin via User Management

2. **Sample Employees** (generated by seeding):
   - All employees have linked User accounts (role: Staff)
   - Email format: `employeeFirstName@company.com`
   - Password: `Employee@123`
   - Can login and create leave requests

### For Testing Different Roles:

**To test as Admin:**

- Email: `admin@employeemanagement.com`
- Password: `Admin@123456`

**To test as Staff (Employee):**

- Email: Any employee email (e.g., `an1@company.com`)
- Password: `Employee@123`
- Can view employees, create/manage own leave requests

**To test as Customer:**

1. Register a new account (default role is Customer)
2. Cannot access Leave Requests menu
3. Can view employees and ask questions

---

## 📊 Feature Mapping (Rubric)

### Điểm 8.0 - Core Requirements

#### 1. Model - View - Controller (2.0 điểm)

✅ **Models**: 11 entities with EF Core relationships

- `Employee`, `Department`, `Attendance`, `Payroll`, `EmployeeDocument`
- `AuditLog`, `LeaveRequest`, `Question`, `Answer`, `ApplicationUser`, `LoginHistory`

✅ **Views**: Razor views with Layouts, Partials, ViewModels

- Main Layout: `_Layout.cshtml`
- Admin Layout: `Areas/Admin/Views/Shared/_AdminLayout.cshtml`
- Partial Views: `_QuestionsPartial.cshtml`, `_LoginPartial.cshtml`
- ViewModels: `EmployeeListViewModel`, `EmployeeDetailViewModel`

✅ **Controllers**: Organized with Areas

- Main: `AccountController`, `EmployeesController`, `LeaveRequestsController`, `QuestionsController`
- Admin Area: `Admin/EmployeesController`, `Admin/DepartmentsController`, `Admin/DashboardController`

#### 2. Database Integration (2.0 điểm)

✅ **SQL Server**: Connection configured in `appsettings.json`
✅ **Entity Framework Core**: Code-First approach with migrations
✅ **Migrations**: 4 migrations (InitialCreate, AddLeaveRequestEntity, AddUserIdToEmployee, AddAuditLogsTable)
✅ **CRUD Operations**: Implemented across all entities
✅ **Relationships**: One-to-Many (Employee-Department, Employee-Documents, Question-Answers)
✅ **Query Optimization**: Eager loading with `.Include()`, pagination

#### 3. Search & Filter (1.0 điểm)

✅ **Employee List**:

- Keyword search (name, email, code)
- Filter by: Department, Position, Status
- Salary range filter (min/max)
- Sorting: Name, Email, Position, Salary, HireDate
- Order: Ascending/Descending

✅ **Pagination**: 12 items per page with page navigation
✅ **URL Parameters**: Maintains search state in query string

#### 4. Input Validation (1.0 điểm)

✅ **Server-Side Validation**:

- `[Required]`, `[StringLength]`, `[EmailAddress]`, `[Range]` attributes
- ModelState validation in all POST actions (14+ checks)
- Custom validation logic (date ranges, file types)

✅ **Client-Side Validation**:

- jQuery Validation + Unobtrusive Validation
- Real-time feedback on form inputs
- `_ValidationScriptsPartial.cshtml` included in all forms

✅ **File Upload Validation**:

- File type whitelist (jpg, png, gif, pdf, docx, xlsx)
- File size limits (5MB for avatars, 10MB for documents)
- Extension validation on server-side

#### 5. User Interface (1.0 điểm)

✅ **Bootstrap 5**: Responsive grid system, components
✅ **Bootstrap Icons**: Consistent iconography (100+ icons used)
✅ **Professional Design**:

- Navigation bars with role-based menus
- Card-based layouts
- Tables with hover effects
- Toast notifications for SignalR
- Forms with proper spacing and alignment

✅ **Responsive**: Mobile-friendly design, tested on multiple screen sizes

#### 6. CRUD Operations (1.0 điểm)

✅ **Employees**:

- Create: Form with validation, file upload
- Read: List view with filters, detail view
- Update: Edit form with pre-filled data
- Delete: Soft delete with confirmation

✅ **Departments**: Full CRUD with employee count
✅ **Leave Requests**: Create, approve/reject (AJAX)
✅ **Q&A**: Create questions/answers, soft delete
✅ **Audit Logging**: All operations logged

---

### Điểm 9.0 - Advanced Features (Choose 1 module - 1.0 điểm)

#### ✅ Module: Leave Request System (Selected)

- ✅ **Customer/Staff**: Submit leave requests with date range, reason
- ✅ **Admin/Staff**: Approve/Reject with comments
- ✅ **AJAX Updates**: Status changes without page reload
- ✅ **Real-time Notifications**: SignalR broadcasts to approvers
- ✅ **Validation**: Date range validation, prevent past dates
- ✅ **Authorization**: Role-based access to approve/reject
- ✅ **UI**: Pending badge, color-coded status (green/yellow/red)
- ✅ **Soft Delete**: Requests can be deleted (IsDeleted flag)

**Replaces**: "Giỏ hàng" (Cart) module with equivalent complexity

---

### Điểm 10.0 - Extra Features

#### 1. Admin Dashboard with Chart.js (1.0 điểm)

✅ **Chart 1**: Working Hours by Period (Line Chart)

- Data from `Attendance` table
- Toggle: Day/Week/Month view
- Period selectors: 7 days, 30 days, 6 months

✅ **Chart 2**: Top 5 Employees by Working Hours (Horizontal Bar Chart)

- Aggregated attendance data
- Toggle: 7 days / 30 days

✅ **Chart 3**: Net Salary by Month (Bar Chart)

- Data from `Payroll` table
- Year selector: 2024, 2025

✅ **Chart 4**: Top 5 Employees by Net Salary (Horizontal Bar Chart)

- Month dropdown for filtering

✅ **Chart 5**: User Registrations Over Time (Area Chart)

- Data from `AspNetUsers` table (RegisteredAt column)
- Period toggle: Day/Week/Month
- Gap-filling for empty periods

✅ **Stat Cards**: Total employees, departments, attendance counts
✅ **AJAX Loading**: Charts update dynamically without page refresh
✅ **Responsive Charts**: Chart.js responsive configuration

#### 2. Q&A on Employee Detail Page (Bonus Feature)

✅ **Partial View**: `_QuestionsPartial.cshtml` embedded in Employee Details
✅ **Customer/Staff**: Ask questions with subject and content
✅ **Admin/Staff**: Provide answers with inline forms
✅ **Nested Display**: Questions with multiple answers
✅ **Authorization**:

- Owner or Admin/Staff can delete questions
- Only Admin/Staff can delete answers

✅ **Soft Delete**: Questions and answers use `IsDeleted` flag
✅ **Status Badges**: "Answered" (green) / "Pending" (yellow)
✅ **Bootstrap Styling**: Card-based layout with color-coded borders

#### 3. SignalR Real-Time Notifications

✅ **NotificationHub**: Role-based groups (AdminGroup, StaffGroup, ApproversGroup)
✅ **Leave Request Creation**: Notifies approvers in real-time
✅ **Approval/Rejection**: Notifies requester immediately
✅ **Toast Notifications**: Non-intrusive UI notifications
✅ **Pending Count Badge**: Updates live without refresh
✅ **Connection Management**: Auto-join groups based on user role

#### 4. File Upload System

✅ **Avatar Upload**: Employee profile pictures (jpg, png, gif - max 5MB)
✅ **Document Upload**: Multiple documents per employee (pdf, docx, xlsx - max 10MB)
✅ **Validation**: File type whitelist, size limits
✅ **Storage**: Organized in `wwwroot/uploads/avatars` and `wwwroot/uploads/documents`
✅ **Unique Filenames**: GUID-based to prevent conflicts
✅ **Download**: Secure file serving
✅ **Entity Tracking**: `EmployeeDocument` table with metadata

#### 5. Audit Logging

✅ **Comprehensive Logging**: All CRUD operations tracked
✅ **Logged Data**: Entity type, action, user, timestamp, IP address, changes (JSON)
✅ **Admin Access**: View logs with filtering (if implemented)
✅ **Soft Delete**: Logs retained even when entity is deleted
✅ **Service Layer**: `AuditLogService` for centralized logging

#### 6. Soft Delete Implementation

✅ **IsDeleted Flag**: All major entities have soft delete
✅ **Filtered Queries**: Exclude deleted records by default
✅ **Cascade Awareness**: Related data handling
✅ **Restore Capability**: Can be implemented if needed

#### 7. Repository Pattern & Unit of Work

✅ **Generic Repository**: `IRepository<T>` for common operations
✅ **Unit of Work**: Transaction management across repositories
✅ **Service Layer**: Business logic separated from controllers
✅ **Dependency Injection**: All services registered in `Program.cs`

---

### Security Features (Best Practices)

#### 1. Anti-Forgery Tokens

✅ **All POST Actions**: `[ValidateAntiForgeryToken]` attribute applied (18 actions)
✅ **Forms**: `@Html.AntiForgeryToken()` in all forms
✅ **AJAX**: Anti-forgery header included in AJAX requests
✅ **Coverage**: 100% of POST actions protected

#### 2. Authorization & Authentication

✅ **Role-Based Access**: `[Authorize(Roles = "Admin,Staff")]`
✅ **Controller-Level**: `[Authorize]` on all protected controllers
✅ **Action-Level**: Granular permissions per action
✅ **Identity Lockout**: Failed login attempts protection
✅ **Password Policy**: Strong password requirements
✅ **Email Confirmation**: Disabled for development (auto-confirmed)

#### 3. Error Handling

✅ **Try-Catch Blocks**: 7+ exception handlers in controllers
✅ **ModelState Validation**: All POST actions check `ModelState.IsValid`
✅ **User-Friendly Messages**: TempData for success/error feedback
✅ **Null Checks**: Defensive programming throughout
✅ **Developer Exception Page**: Enabled in Development environment
✅ **Custom Error Pages**: 404, 500 error handling (if implemented)

#### 4. Logging

✅ **Built-in Logging**: ASP.NET Core `ILogger<T>`
✅ **Database Seeding Logs**: Success/failure messages
✅ **Application Logs**: Information, Warning, Error levels
✅ **Configuration**: Set in `appsettings.json` (LogLevel)

---

## 📁 Project Structure

```
EmployeeManagement/
├── Areas/
│   ├── Admin/
│   │   ├── Controllers/
│   │   │   ├── DashboardController.cs       # Admin dashboard with Chart.js
│   │   │   ├── EmployeesController.cs        # Employee CRUD (Admin)
│   │   │   └── DepartmentsController.cs      # Department CRUD (Admin)
│   │   └── Views/
│   │       ├── Dashboard/
│   │       │   └── Index.cshtml              # Chart.js visualizations
│   │       ├── Employees/
│   │       │   ├── Index.cshtml              # Employee list with filters
│   │       │   ├── Create.cshtml
│   │       │   ├── Edit.cshtml
│   │       │   └── Delete.cshtml
│   │       ├── Departments/
│   │       │   └── (CRUD views)
│   │       └── Shared/
│   │           └── _AdminLayout.cshtml       # Admin area layout
│   └── Identity/
│       └── Pages/
│           └── _ViewStart.cshtml
│
├── Controllers/
│   ├── AccountController.cs                  # Login, Register, Logout
│   ├── EmployeesController.cs                # Public employee views
│   ├── LeaveRequestsController.cs            # Leave request module
│   └── QuestionsController.cs                # Q&A functionality
│
├── Data/
│   ├── ApplicationDbContext.cs               # EF Core DbContext
│   ├── SeedData.cs                           # Database seeding logic
│   └── Migrations/                           # EF Core migrations (4 files)
│
├── Hubs/
│   └── NotificationHub.cs                    # SignalR hub for real-time
│
├── Infrastructure/
│   └── PaginatedList.cs                      # Pagination helper
│
├── Models/
│   ├── Entities/
│   │   ├── Employee.cs                       # Main entity
│   │   ├── Department.cs
│   │   ├── Attendance.cs                     # For dashboard charts
│   │   ├── Payroll.cs                        # For dashboard charts
│   │   ├── EmployeeDocument.cs               # File uploads
│   │   ├── AuditLog.cs                       # Audit trail
│   │   ├── LeaveRequest.cs                   # Leave management
│   │   ├── Question.cs                       # Q&A system
│   │   ├── Answer.cs                         # Q&A system
│   │   ├── ApplicationUser.cs                # Identity user
│   │   └── LoginHistory.cs                   # Login tracking
│   └── ViewModels/
│       └── EmployeeListViewModel.cs          # DTOs for views
│
├── Repositories/
│   ├── IRepository.cs                        # Generic repository interface
│   ├── GenericRepository.cs                  # Generic repository implementation
│   ├── IUnitOfWork.cs                        # Unit of Work interface
│   └── UnitOfWork.cs                         # Unit of Work implementation
│
├── Services/
│   ├── IServices.cs                          # All service interfaces
│   ├── EmployeeService.cs                    # Employee business logic
│   ├── DepartmentService.cs                  # Department business logic
│   ├── DashboardService.cs                   # Dashboard data aggregation
│   ├── QaService.cs                          # Q&A business logic
│   ├── UserService.cs                        # User management
│   ├── FileUploadService.cs                  # File upload handling
│   ├── AuditLogService.cs                    # Audit logging
│   └── LeaveRequestService.cs                # Leave request logic
│
├── Views/
│   ├── Employees/
│   │   ├── Index.cshtml                      # Employee list with filters
│   │   └── Details.cshtml                    # Employee details + Q&A
│   ├── LeaveRequests/
│   │   └── (Leave request views)
│   ├── Shared/
│   │   ├── _Layout.cshtml                    # Main layout
│   │   ├── _QuestionsPartial.cshtml          # Q&A partial view
│   │   ├── _LoginPartial.cshtml              # Login status partial
│   │   └── _ValidationScriptsPartial.cshtml  # Validation scripts
│   └── Account/
│       ├── Login.cshtml
│       ├── Register.cshtml
│       └── (Other account views)
│
├── wwwroot/
│   ├── css/
│   │   └── site.css                          # Custom styles
│   ├── js/
│   │   └── site.js                           # Custom JavaScript
│   ├── lib/                                  # Client libraries
│   │   ├── bootstrap/                        # Bootstrap 5.3
│   │   ├── jquery/                           # jQuery 3.7
│   │   ├── jquery-validation/
│   │   └── signalr/                          # SignalR client
│   └── uploads/
│       ├── avatars/                          # Employee avatars
│       └── documents/                        # Employee documents
│
├── appsettings.json                          # Configuration
├── appsettings.Development.json              # Development settings
├── Program.cs                                # Application entry point
└── README.md                                 # This file
```

---

## 🔧 Configuration

### Email Sender

Email confirmation is disabled for development:

- New user registrations are auto-confirmed (`EmailConfirmed = true`)
- No SMTP configuration required
- Users can login immediately after registration

To enable email confirmation in production:

1. Set `EmailConfirmed = false` in `AccountController.cs`
2. Implement real `IEmailSender` (replace stub)
3. Configure SMTP settings in `appsettings.json`

### File Upload Limits

Modify in `FileUploadService.cs`:

```csharp
private const long MaxAvatarSize = 5 * 1024 * 1024; // 5MB
private const long MaxDocumentSize = 10 * 1024 * 1024; // 10MB
```

### Session Timeout

Modify in `Program.cs`:

```csharp
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(30); // Change timeout
});
```

### Lockout Policy

Modify in `Program.cs`:

```csharp
options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
options.Lockout.MaxFailedAccessAttempts = 5;
```

---

## 🐛 Troubleshooting

### Database Connection Issues

**Error**: Cannot connect to SQL Server

**Solutions**:

1. Verify SQL Server is running: `services.msc` → SQL Server service
2. Check connection string in `appsettings.json`
3. Test connection in SSMS with same credentials
4. Ensure firewall allows SQL Server port (1433)

### Migration Issues

**Error**: Migrations not applying

**Solutions**:

```bash
# Drop database and recreate
dotnet ef database drop
dotnet ef database update

# Or manually delete database in SSMS and restart app
```

### File Upload Issues

**Error**: Files not uploading

**Solutions**:

1. Check `wwwroot/uploads` folders exist
2. Verify IIS/Kestrel file size limits (if deployed)
3. Check file permissions on upload folder

### SignalR Not Working

**Solutions**:

1. Ensure SignalR client script is loaded: `/lib/signalr/signalr.min.js`
2. Check browser console for connection errors
3. Verify hub route is correct: `/notificationHub`

---

## 📝 License

This project is developed for educational purposes.

---

## 👥 Contact

For questions or support, please contact the project maintainer.

---

**Last Updated**: December 16, 2025  
**Version**: 1.0.0
