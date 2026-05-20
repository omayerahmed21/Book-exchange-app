# 📚 BookNest Exchange App

A full-stack Flutter + Supabase book exchange application built for university defense.

---

## 🚀 How to Run This Project

### Step 1 — Install Dependencies
Open a terminal in this folder and run:
```bash
flutter pub get
```

### Step 2 — Setup Supabase Database
1. Go to [https://supabase.com](https://supabase.com) and open your project dashboard
2. Click **SQL Editor** in the left sidebar
3. Click **New Query**
4. Open the file `SUPABASE_SQL.sql` from this project folder
5. Copy ALL the SQL content and paste it into the editor
6. Click **Run** (green button)
7. You should see "Success. No rows returned."

### Step 3 — Run the App
```bash
flutter run
```

---

## 📁 Project Structure

```
lib/
├── main.dart                     ← App entry point + Supabase init
├── utils/
│   └── app_theme.dart            ← Colors, fonts, UI theme
├── services/
│   ├── auth_service.dart         ← Login, Register, Logout
│   ├── book_service.dart         ← Book CRUD (Supabase)
│   └── exchange_service.dart     ← Exchange request system
├── screens/
│   ├── splash_screen.dart        ← Loading + auth check
│   ├── login_screen.dart         ← Email/password login
│   ├── register_screen.dart      ← New account creation
│   ├── home_screen.dart          ← Browse + My Books tabs
│   ├── add_edit_book_screen.dart ← Add or Edit a book
│   ├── book_detail_screen.dart   ← View book + Request exchange
│   └── exchange_requests_screen.dart ← Manage sent/received requests
└── widgets/
    ├── book_card.dart            ← Reusable book card UI
    ├── status_badge.dart         ← Colored status indicator
    ├── category_chip.dart        ← Filter category button
    ├── custom_text_field.dart    ← Styled form input
    └── loading_button.dart       ← Button with loading state
```

---

## 🗄️ Database Schema

### `profiles` table
| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Linked to auth.users |
| full_name | TEXT | User's display name |
| email | TEXT | User email |

### `books` table
| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| user_id | UUID | Owner (foreign key) |
| title | TEXT | Book title |
| author | TEXT | Author name |
| category | TEXT | Fiction, Science, etc. |
| description | TEXT | Book description |
| status | TEXT | available / requested / accepted / exchanged |

### `exchange_requests` table
| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| book_id | UUID | The requested book |
| requester_id | UUID | Who wants the book |
| owner_id | UUID | Who owns the book |
| status | TEXT | pending / accepted / rejected / exchanged |
| message | TEXT | Optional note from requester |

---

## ✨ Features

- ✅ Supabase Authentication (email/password)
- ✅ Register + Login + Logout
- ✅ Add, Edit, Delete, View books
- ✅ Books stored in Supabase (not local)
- ✅ Each book linked to a user (user_id)
- ✅ Browse other users' available books
- ✅ Category filtering + search
- ✅ 🌟 **BONUS**: Exchange Request System
  - Request a book from another user
  - Accept / Reject incoming requests
  - Mark as Exchanged (complete the flow)
  - Status flow: available → requested → accepted → exchanged

---

## 🔐 Security

- Row Level Security (RLS) enabled on all tables
- Users can only edit/delete their own books
- Exchange requests only visible to the two involved users
- Supabase handles all authentication tokens automatically
