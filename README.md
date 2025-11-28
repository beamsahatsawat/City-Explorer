# World Cities

A PHP web application for managing and viewing world cities data.

## Features

- View comprehensive world cities database
- Search and filter cities
- Edit city information
- Database-backed storage with MySQL/MariaDB

## Project Structure

```
├── city.php              # Single city view page
├── edit.php              # City editing page
├── helper.php            # Helper functions
├── index.php             # Main entry point
├── data/                 # Database files and imports
│   ├── worldcities.csv   # CSV data source
│   ├── worldcities.sql   # SQL database schema
│   └── import.php        # Data import script
├── inc/                  # Include files
│   ├── all.inc.php       # All includes loader
│   ├── db-connect.inc.php # Database connection
│   └── functions.inc.php  # Utility functions
├── src/                  # Source classes
│   ├── WorldCityModel.php        # City data model
│   └── WorldCityRepository.php   # Data access layer
├── styles/               # CSS stylesheets
│   ├── custom.css        # Custom styles
│   └── simple.css        # Simple theme
└── views/                # View templates
    ├── layouts/
    │   └── main.view.php # Main layout template
    └── pages/
        ├── city.view.php     # City view template
        ├── edit.view.php     # Edit form template
        └── index.view.php    # Home page template
```

## Installation

1. Clone the repository
2. Set up database connection in `inc/db-connect.inc.php`
3. Import the database schema from `data/worldcities.sql`
4. Configure web server to serve from project root
5. Access via `http://localhost/cities/`

## Database Setup

Import the SQL file:
```bash
mysql -u username -p database_name < data/worldcities.sql
```

Or import CSV data using the import script:
```
php data/import.php
```

## Requirements

- PHP 7.0+
- MySQL/MariaDB 5.7+
- Web server (Apache, Nginx, etc.)

## License

See `data/license.txt` for license information.
