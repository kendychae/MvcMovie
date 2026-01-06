# Bingham Movies - ASP.NET Core MVC Application

**Developer:** Kendahl Bingham

## Description

A full-featured movie management web application built with ASP.NET Core MVC that allows users to create, read, update, and delete movie records. Features include advanced filtering by genre, title search, and year-based filtering.

## Features

- ✅ Full CRUD operations for movie management
- ✅ Search movies by title
- ✅ Filter by genre using dropdown
- ✅ Filter by release year (1900 to present)
- ✅ Data validation with user-friendly error messages
- ✅ Responsive design using Bootstrap
- ✅ SQLite database with Entity Framework Core

## Technologies Used

- ASP.NET Core 8.0
- Entity Framework Core
- SQLite Database
- Bootstrap 5
- C# / Razor Pages

## How to Run

1. Clone this repository
2. Navigate to the project directory
3. Run the following commands:
   ```bash
   dotnet restore
   dotnet run
   ```
4. Open your browser and navigate to `https://localhost:5001` or the URL shown in the terminal

## Project Structure

- **Controllers/** - MVC controllers (MoviesController, HomeController)
- **Models/** - Data models (Movie, MovieGenreViewModel, SeedData)
- **Views/** - Razor view templates
- **Data/** - Database context (MvcMovieContext)
- **wwwroot/** - Static files (CSS, JavaScript, images)

## Database

The application uses SQLite with Entity Framework Core. The database is automatically created and seeded with sample movie data on first run.

## Sample Movies Included

- The Shawshank Redemption (1994) - Drama
- The Dark Knight (2008) - Action
- Inception (2010) - SciFi

## Technical Implementation

- Built with modern C# and .NET 8.0 best practices
- Entity Framework Core for data persistence
- Responsive UI with Bootstrap 5
- LINQ queries for efficient data filtering
- Data validation with annotations
- Clean MVC architecture

## License

MIT License - Free to use and modify.
