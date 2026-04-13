# 📒 Rehber Uygulaması / Contact Book Application

<p align="center">
  <img src="https://img.shields.io/badge/C%23-WinForms-blue?style=for-the-badge&logo=csharp" />
  <img src="https://img.shields.io/badge/Database-SQL%20Server-red?style=for-the-badge&logo=microsoftsqlserver" />
  <img src="https://img.shields.io/badge/.NET-Framework-purple?style=for-the-badge&logo=dotnet" />
</p>

---

## 🇹🇷 Türkçe

### 📌 Proje Hakkında

Bu proje, **C# Windows Forms** ve **Microsoft SQL Server** kullanılarak geliştirilmiş basit bir kişi rehber uygulamasıdır. Kullanıcılar kişi bilgilerini sisteme ekleyebilir, güncelleyebilir, silebilir ve listeleyebilir.

### 🖼️ Ekran Görüntüsü

<img width="2197" height="749" alt="Ekran görüntüsü 2026-04-13 201434" src="https://github.com/user-attachments/assets/cfe8da25-d016-4fff-9047-94c6419ccfed" />


### ✨ Özellikler

- ➕ Yeni kişi ekleme (Ad, Soyad, Telefon, Mail)
- ✏️ Mevcut kişi bilgilerini güncelleme
- 🗑️ Kişi silme (onay mesajı ile)
- 📋 Tüm kişileri listeleme (DataGridView)
- 🔒 Silme işleminde onay penceresi

### 🛠️ Kullanılan Teknolojiler

| Teknoloji | Açıklama |
|-----------|----------|
| C# | Uygulama geliştirme dili |
| Windows Forms | Masaüstü arayüz kütüphanesi |
| Microsoft SQL Server | Veritabanı yönetim sistemi |
| ADO.NET (SqlClient) | Veritabanı bağlantısı |

### ⚙️ Kurulum

1. Bu repoyu klonlayın:
   ```bash
   git clone https://github.com/yelda-batti0/Project_Rehber.git
   ```

2. **SQL Server Management Studio (SSMS)** açın ve aşağıdaki sorguyu çalıştırarak veritabanını oluşturun:
   ```sql
   CREATE DATABASE DbRehber;

   USE DbRehber;

   CREATE TABLE KISILER (
       ID       INT IDENTITY(1,1) PRIMARY KEY,
       AD       NVARCHAR(50),
       SOYAD    NVARCHAR(50),
       TELEFON  NVARCHAR(20),
       MAIL     NVARCHAR(100)
   );
   ```

3. `Form1.cs` dosyasındaki bağlantı dizesini kendi SQL Server bilgilerinize göre güncelleyin:
   ```csharp
   SqlConnection baglanti = new SqlConnection(
       "Data Source=.;Initial Catalog=DbRehber;Integrated Security=True"
   );
   ```

4. Projeyi **Visual Studio** ile açın ve çalıştırın (`F5`).

### 📋 Gereksinimler

- Visual Studio 2019 veya üzeri
- .NET Framework 4.7+
- Microsoft SQL Server (LocalDB / Express / Full)

---

## 🇬🇧 English

### 📌 About the Project

This is a simple **Contact Book (Rehber)** desktop application built with **C# Windows Forms** and **Microsoft SQL Server**. Users can add, update, delete, and list contact information.

### ✨ Features

- ➕ Add new contacts (First Name, Last Name, Phone, Email)
- ✏️ Update existing contact details
- 🗑️ Delete contacts (with confirmation dialog)
- 📋 List all contacts in a DataGridView
- 🔒 Confirmation popup before deleting a record

### 🛠️ Technologies Used

| Technology | Description |
|------------|-------------|
| C# | Primary programming language |
| Windows Forms | Desktop UI framework |
| Microsoft SQL Server | Relational database system |
| ADO.NET (SqlClient) | Database connectivity |

### ⚙️ Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/yelda-batti0/Project_Rehber.git
   ```

2. Open **SQL Server Management Studio (SSMS)** and run the following script to create the database:
   ```sql
   CREATE DATABASE DbRehber;

   USE DbRehber;

   CREATE TABLE KISILER (
       ID       INT IDENTITY(1,1) PRIMARY KEY,
       AD       NVARCHAR(50),
       SOYAD    NVARCHAR(50),
       TELEFON  NVARCHAR(20),
       MAIL     NVARCHAR(100)
   );
   ```

3. Update the connection string in `Form1.cs` to match your SQL Server setup:
   ```csharp
   SqlConnection baglanti = new SqlConnection(
       "Data Source=.;Initial Catalog=DbRehber;Integrated Security=True"
   );
   ```

4. Open the project in **Visual Studio** and run it (`F5`).

### 📋 Requirements

- Visual Studio 2019 or later
- .NET Framework 4.7+
- Microsoft SQL Server (LocalDB / Express / Full)

---

## 📁 Project Structure

```
Project_Rehber/
├── Form1.cs           # Main form logic (CRUD operations)
├── Form1.Designer.cs  # UI layout (auto-generated)
├── Program.cs         # Application entry point
└── README.md
```

---

<p align="center">Made with ❤️ using C# & Windows Forms</p>
