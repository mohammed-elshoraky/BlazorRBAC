# 🔐 نظام إدارة الصلاحيات Blazor RBAC

مشروع Blazor Server متكامل مع . NET 9 و SQLite لإدارة الأدوار والصلاحيات بشكل ديناميكي وآمن.

## ✨ المميزات

✅ نظام RBAC كامل (Role-Based Access Control)
✅ إدارة ديناميكية للصلاحيات
✅ واجهة عربية جميلة
✅ قاعدة بيانات SQLite
✅ 3 مستخدمين تجريبيين جاهزين
✅ 4 أقسام رئيسية (Users, Roles, Products, Reports)

## 📋 متطلبات التشغيل

- .NET 9 SDK أو أحدث
- Visual Studio / VS Code
- SQL Server Express (optional) أو SQLite

## 🎯 خطوات التثبيت والتشغيل

### 1️⃣ إنشاء المشروع

```bash
dotnet new blazor -n BlazorRBAC -f net9.0
cd BlazorRBAC
```

### 2️⃣ تثبيت المكتبات المطلوبة

```bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore. Sqlite
dotnet add package Microsoft. EntityFrameworkCore.Tools
dotnet add package BCrypt.Net-Next
```

### 3️⃣ نسخ ملفات المشروع

قم بنسخ الملفات التالية من القسم أدناه إلى المجلدات المناسبة:

```
BlazorRBAC/
├── Models/
│   ├── User.cs
│   ├── Role.cs
│   ├── Permission.cs
│   ├── RolePermission.cs
│   └── UserRole.cs
├── Data/
│   └── ApplicationDbContext.cs
├── Services/
│   ├── IPermissionService.cs
│   ├── PermissionService.cs
│   ├── IRoleService.cs
│   ├── RoleService.cs
│   ├── IUserService.cs
│   ├── UserService.cs
│   ├── IAuthorizationService.cs
│   └── AuthorizationService.cs
├── Components/
│   ├── AuthorizeByPermission.razor
│   └── ... 
├── Pages/
│   ├── Home.razor
│   ├── Admin/
│   │   └── RolesManagement.razor
│   ├── Users. razor
│   ├── Products.razor
│   └── Reports.razor
├── Program.cs
├── appsettings.json
└── BlazorRBAC.csproj
```

### 4️⃣ تشغيل المشروع

```bash
dotnet run
```

ثم افتح المتصفح على:
```
https://localhost:5001
```

## 🔑 بيانات الدخول التجريبية

| البريد الإلكتروني | كلمة المرور | الدور |
|---|---|---|
| admin@example. com | Admin@123 | Admin (صلاحيات كاملة) |
| manager@example.com | Manager@123 | Manager (صلاحيات محدودة) |
| user@example.com | User@123 | User (صلاحيات أساسية) |

## 📖 شرح النظام

### الأدوار الافتراضية:
1. **Admin**: كل الصلاحيات
2. **Manager**: إدارة المستخدمين والمنتجات والتقارير
3. **User**: عرض المنتجات والتقارير فقط

### الصلاحيات المتاحة:

#### Users Module
- `users. read` - عرض المستخدمين
- `users. create` - إضافة مستخدم
- `users.update` - تعديل مستخدم
- `users.delete` - حذف مستخدم

#### Roles Module
- `roles.read` - عرض الأدوار
- `roles.create` - إضافة دور
- `roles.update` - تعديل دور
- `roles.delete` - حذف دور
- `roles.manage_permissions` - إدارة صلاحيات الدور

#### Products Module
- `products.read` - عرض المنتجات
- `products.create` - إضافة منتج
- `products.update` - تعديل منتج
- `products.delete` - حذف منتج

#### Reports Module
- `reports.read` - عرض التقارير
- `reports.create` - إنشاء تقرير
- `reports.export` - تصدير التقارير

## 🛠️ كيفية الاستخدام

### إضافة صلاحية جديدة

1. انتقل إلى `/admin/roles`
2. اختر دوراً من القائمة
3. أضف الصلاحية بتحديد الخانة

### إضافة دور جديد

1. انتقل إلى `/admin/roles`
2. اضغط "إضافة دور جديد"
3. أدخل اسم الدور والوصف
4. أضف الصلاحيات المطلوبة

### تعيين دور لمستخدم

1.  انتقل إلى `/users`
2. اختر مستخدماً
3. حدد الأدوار المطلوبة

## 📚 هيكل المشروع

### Models
تحتوي على نماذج البيانات (User, Role, Permission, إلخ)

### Data
تحتوي على ApplicationDbContext مع الـ Seeding

### Services
خدمات مخصصة لكل جزء:
- PermissionService
- RoleService
- UserService
- AuthorizationService

### Components
مكونات Razor قابلة لإعادة الاستخدام

### Pages
صفحات التطبيق الرئيسية

## 🔒 الأمان

- كلمات المرور مشفرة باستخدام BCrypt
- نظام صلاحيات متعدد المستويات
- حماية من الوصول غير المصرح

## 📝 ملاحظات مهمة

- قاعدة البيانات تُنشأ تلقائياً عند التشغيل الأول
- البيانات الافتراضية تُدرج تلقائياً
- SQLite DB يُحفظ في جذر المشروع باسم `BlazorRBAC.db`

## 🚀 التطوير المستقبلي

- إضافة نظام المصادقة (Authentication)
- إضافة Audit Logging
- إضافة Dashboard إحصائي
- إضافة تحديثات الوقت الفعلي (SignalR)

## 📧 الدعم

في حالة وجود أي استفسارات، يمكنك التواصل معنا. 

---

**استمتع بالمشروع!  🎉**
