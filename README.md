# Monthly Temperature Trend Visualizer 📈

A Python script that processes a weather forecast CSV file to calculate and visualize the monthly average temperature trends over time. This project uses the **Pandas** library for data manipulation and **Matplotlib** for plotting.

---

## 🌦️ Features

-   **CSV Data Ingestion:** Loads time-series data from a `.csv` file.
-   **Data Cleaning:** Handles missing columns and sets a proper DatetimeIndex.
-   **Time-Series Resampling:** Aggregates daily data into monthly averages for clearer trend analysis.
-   **Data Visualization:** Generates a clean, easy-to-read line plot of the monthly average temperatures.
-   **Saves Output:** Automatically saves the generated plot as a `png` image file.

---

## 🛠️ Prerequisites

Before you begin, ensure you have Python installed on your system. This script requires the following Python libraries:

-   Pandas
-   Matplotlib
-   NumPy

You can install them using pip:
```bash
pip install pandas matplotlib numpy
```

---

## 🚀 How to Use

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    cd your-repository-name
    ```

2.  **Place your data file:**
    Make sure your data file, `weather_forecast_data.csv`, is in the root directory of the project. The CSV file must contain at least a `Temperature` column.

3.  **Run the script:**
    Execute the Python script from your terminal:
    ```bash
    python your_script_name.py
    ```
    *(Replace `your_script_name.py` with the actual name of your Python file).*

4.  **Check the output:**
    The script will print the first few rows of the data and the calculated monthly averages to the console. A plot window will appear, and the graph will be saved as `monthly_weather_forecast.png` in the same directory.

---

## 📊 Sample Output

After running the script, a plot will be generated that visualizes the monthly average temperature.

**Generated Plot (`monthly_weather_forecast.png`):**


*An example of the generated plot showing temperature fluctuations over several months.*

---

## 📜 Code Overview

The script performs the following steps:

1.  **Load Data**: It reads the `weather_forecast_data.csv` file into a Pandas DataFrame.
2.  **Pre-process Data**: It cleans the data by dropping an unnecessary 'Rain' column and sets a proper daily frequency `DatetimeIndex` starting from January 1, 2022.
3.  **Resample and Aggregate**: It resamples the daily temperature data into monthly (`ME` - Month End) frequency and calculates the mean temperature for each month.
4.  **Plot Data**: It uses Matplotlib to create a line plot of the monthly average temperatures, with markers for each data point.
5.  **Customize and Save**: The plot is styled for readability with a title, axis labels, and a grid. Finally, it's displayed and saved to a file.
