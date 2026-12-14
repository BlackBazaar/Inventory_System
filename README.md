# Inventory System

An inventory management web application built with ASP.NET MVC. It follows the standard MVC layout (controllers, models and views) and ships with a login area, a home dashboard area and PDF output support through the Rotativa library.

## Project structure

| Path | Description |
| --- | --- |
| `Inventory_Sys.sln` | Visual Studio solution file |
| `Inventory_Sys/Controllers/` | MVC controllers |
| `Inventory_Sys/Models/` | Data models |
| `Inventory_Sys/Views/` | Razor views |
| `Inventory_Sys/HomeStatic/`, `LoginStatic/` | Static assets for the home and login pages |
| `Inventory_Sys/Rotativa/` | Rotativa tooling used for PDF generation |
| `Inventory_Sys/Content/`, `Scripts/`, `fonts/` | Front-end assets |

## Tech stack

- ASP.NET MVC (.NET Framework)
- Razor views, JavaScript and CSS
- Rotativa for PDF generation

## Getting started

1. Clone the repository.
2. Open `Inventory_Sys.sln` in Visual Studio.
3. Restore the NuGet packages (right-click the solution and choose **Restore NuGet Packages**).
4. Update the database connection string in `Web.config` if the project uses one in your environment.
5. Press **F5** to build and run.


---

**Author:** Umut Kuruluk · [Portfolio](https://www.umutkuruluk.com/en/projects) · [LinkedIn](https://www.linkedin.com/in/umut-kuruluk/)
