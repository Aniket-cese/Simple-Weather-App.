# 🌤️ Live Weather Tracker

A Python desktop application for checking weather information by city.

## Features

-   Search for a city.
-   Display the selected city's current temperature.
-   Show the weather condition.
-   Display humidity information.
-   Simple desktop graphical interface.

## Technologies

-   **Python** --- application logic
-   **Tkinter** --- desktop graphical user interface (if used by this
    project)
-   **Weather API** --- retrieves weather data (confirm the provider
    used in the code)
-   **UV** --- Python project and dependency management

## Project Structure

``` text
Simple-Weather-App/
├── Simple Weather App.py
├── pyproject.toml
├── uv.lock
├── .gitignore
└── README.md
```

## Getting Started

### 1. Download or clone the project

``` bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Simple-Weather-App
```

Alternatively, download the repository as a ZIP file and extract it.

### 2. Install dependencies

Install [UV](https://docs.astral.sh/uv/getting-started/installation/) if
it is not already installed.

From the project directory, run:

``` bash
uv sync
```

This installs the dependencies declared by the project.

### 3. Configure the weather API key

If the application requires an API key, obtain one from the
weather-service provider used in the source code.

Keep the key private. Do not commit API keys or other secrets to GitHub.
If the project reads its key from an environment variable or a `.env`
file, configure it using the variable name expected by the code.

### 4. Run the application

``` bash
uv run "Simple Weather App.py"
```

## Application Preview

Add a screenshot of the running application here. For example, save a
screenshot in the repository as `screenshots/weather-app.png`, then add:

``` markdown
![Live Weather Tracker](screenshots/weather-app.png)
```

## Notes

-   The exact weather fields and API provider depend on the
    implementation in `Simple Weather App.py`.
-   Make sure `pyproject.toml` lists all required dependencies.
-   Do not upload your real API key, `.env` file, or virtual-environment
    folder to GitHub.

## Author

Aniket Singh Thakur
