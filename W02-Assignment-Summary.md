# W02 Assignment - ASP.NET Core MVC Movie Application

**Student:** Kendahl Bingham  
**Course:** CSE 325  
**Date:** January 2026

## Assignment Completion Summary

I have successfully completed the W02 Assignment by building an ASP.NET Core MVC Movie application with all required features and customizations.

## Features Implemented

### ✅ 1. Movie Model
Created a Movie model with the following properties:
- Id (int)
- Title (string) - Required, length 3-60
- ReleaseDate (DateTime) - Date picker
- Genre (string) - Required, must start with capital letter
- Price (decimal) - Range 1-100, currency format
- Rating (string) - Required, max length 5

### ✅ 2. Database Integration
- Used SQLite database with Entity Framework Core 8.0
- Created MvcMovieContext DbContext class
- Configured database connection in appsettings.json
- Database automatically created on application startup

### ✅ 3. Seed Data with Favorite Movies
Added 3 favorite movies to the database:
1. **The Shawshank Redemption** (1994) - Drama - $9.99 - R
2. **The Dark Knight** (2008) - Action - $12.99 - PG-13
3. **Inception** (2010) - SciFi - $11.99 - PG-13

### ✅ 4. CRUD Operations
Implemented full Create, Read, Update, Delete functionality:
- **Index** - List all movies
- **Details** - View movie details
- **Create** - Add new movie
- **Edit** - Modify existing movie
- **Delete** - Remove movie with confirmation

### ✅ 5. Search and Filter Features
- **Genre Filter** - Dropdown to filter by genre
- **Title Search** - Text input to search by movie title
- **Year Filter** - Dropdown with years from 1900 to current year ⭐

### ✅ 6. Customizations
- **Application Title** - Changed from "MvcMovie" to "Bingham Movies" ⭐
- **Navigation** - Added "Movies" link to navbar
- **Index Page Title** - Changed from "Index" to "My Movies" ⭐
- **Brand Link** - Clicking "Bingham Movies" navigates to Movies/Index

### ✅ 7. Validation
All model properties have validation attributes:
- Required fields
- String length constraints
- Regular expression for Genre (must start with capital letter)
- Price range validation (1-100)
- Data type annotations

### ✅ 8. Form Styling
Enhanced form input styling:
- Added padding (0.75rem) to all form inputs ⭐
- Consistent spacing between form groups
- Bootstrap classes for responsive design
- Clear labels and error messages

## Technical Implementation

### NuGet Packages Used (Version 8.0.0)
- Microsoft.EntityFrameworkCore.Design
- Microsoft.EntityFrameworkCore.SQLite
- Microsoft.VisualStudio.Web.CodeGeneration.Design
- Microsoft.EntityFrameworkCore.SqlServer

### Project Structure
```
MvcMovie/
├── Controllers/
│   ├── HomeController.cs
│   └── MoviesController.cs
├── Data/
│   └── MvcMovieContext.cs
├── Models/
│   ├── Movie.cs
│   ├── MovieGenreViewModel.cs
│   └── SeedData.cs
├── Views/
│   ├── Home/
│   ├── Movies/
│   │   ├── Create.cshtml
│   │   ├── Delete.cshtml
│   │   ├── Details.cshtml
│   │   ├── Edit.cshtml
│   │   └── Index.cshtml
│   └── Shared/
│       └── _Layout.cshtml
├── wwwroot/
│   └── css/
│       └── site.css
├── Program.cs
├── appsettings.json
└── MvcMovie.csproj
```

## Application Execution

The application runs successfully on:
**http://localhost:5150**

### Database
- **Type:** SQLite
- **File:** MvcMovie.db
- **Location:** Project root directory
- **Status:** Created and seeded with 3 movies ✅

## Testing Results

✅ Application builds successfully  
✅ Database created automatically  
✅ Seed data inserted (3 movies)  
✅ All CRUD operations functional  
✅ Search and filter features working  
✅ Validation working correctly  
✅ Custom styling applied  
✅ Application title customized  

## Screenshots

(When submitting, include screenshots of:)
1. Home page with "Bingham Movies" title
2. Movies Index page showing "My Movies" heading
3. Movies list with 3 seeded movies
4. Search/filter functionality
5. Create movie form with validation
6. Edit movie page
7. Delete confirmation page

## Challenges and Solutions

1. **Package Installation Issue**: Initially tried to install EF Core 10.0 packages which were incompatible with .NET 8.0. Resolved by explicitly installing version 8.0.0.

2. **Code Generation**: The dotnet-aspnet-codegenerator tool had installation issues. Resolved by manually creating the controller and views.

3. **Year Filter**: Added a dropdown with years from 1900 to current year, implemented in the controller action and view.

## Submission

- **GitHub Repository**: (To be created)
- **Project Location**: `c:\Users\kendy\Desktop\MvcMovie`
- **Framework**: .NET 8.0
- **Database**: SQLite

## Conclusion

This assignment successfully demonstrates understanding of:
- ASP.NET Core MVC pattern
- Entity Framework Core database operations
- Model validation and data annotations
- Razor view syntax
- Search and filtering techniques
- Custom styling with CSS
- CRUD operations implementation

All required features have been implemented and tested successfully.
