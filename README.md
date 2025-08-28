# Phonepe_trasaction_insights

# 📊 PhonePe Pulse Data Visualization & Analytics Dashboard

A comprehensive, interactive Streamlit dashboard that visualizes and analyzes transaction, user, and insurance data from PhonePe Pulse. This project demonstrates skills in end-to-end data engineering, from raw JSON data extraction to building an interactive web application.

**🔗 Live Demo:** [Streamlit App Link](https://your-username-phonepe-dashboard.streamlit.app/) *(Replace with your actual deployment link)*

## 🌟 Overview

This project is a clone and expansion of the official **PhonePe Pulse** platform. It processes complex, nested JSON data from the Pulse GitHub repository, transforms it into structured formats, stores it in a MySQL database, and serves it through an interactive and visually appealing Streamlit dashboard.

The application provides deep insights into India's digital payment landscape, including:
-   **Aggregated Transaction Analysis** (Volume, Value, Types)
-   **User Engagement Metrics** (Brand-wise usage, Registered users, App opens)
-   **Insurance Penetration Trends** (State-wise, District-wise, and Pincode-level data)
-   **Geographical Visualization** with interactive India maps (Choropleth)
-   **Temporal Analysis** with filters for Year and Quarter (2018 - 2023)

---

## ✨ Features

-   **📈 Home Page:** A welcoming introduction with an overview of the project's capabilities.
-   **💼 Business Case Study:**
    -   **Transaction Analysis:** View total transactions, revenue, and state-wise performance on an interactive map.
    -   **User Analysis:** Explore registered users and app opens across states, districts, and pincodes.
    -   **Insurance Analysis:** Track insurance transaction growth and penetration across different regions.
-   **🔍 Case Study Insights:** Deep-dive analytical views with advanced visualizations:
    -   Decoding Transaction Dynamics
    -   Device Dominance and User Engagement
    -   Insurance Penetration and Growth Potential
    -   Transaction Analysis for Market Expansion
    -   User Engagement and Growth Strategy
-   **🗺️ Interactive Maps:** Built with Plotly and GeoJSON for a seamless geographical data experience.
-   **📊 Rich Visualizations:** Bar charts, Pie charts, Line graphs, Scatter plots, and more.
-   **⏱️ Dynamic Filtering:** Analyze data by selecting specific Years and Quarters.


## 🏗️ Architecture & Data Flow

1.  **Data Extraction:** Python scripts recursively traverse the local clone of the PhonePe Pulse data directory, reading thousands of nested JSON files.
2.  **Data Transformation:** Raw JSON data is flattened and structured into Pandas DataFrames with appropriate columns (State, Year, Quarter, District, Pincode, Count, Amount, etc.).
3.  **Data Storage:** Transformed data is inserted into a normalized MySQL database schema with tables for aggregated, map, and top-level data for transactions, users, and insurance.
4.  **Data Serving:** A Streamlit application connects to the MySQL database, executes dynamic SQL queries based on user input (filters), and fetches the required data.
5.  **Data Visualization:** The fetched data is rendered using Plotly to create interactive charts and maps, which are displayed on the Streamlit dashboard.

---

## ⚙️ Installation & Setup

### Prerequisites

Ensure you have the following installed on your system:
-   Python 3.8 or higher
-   MySQL Server
-   Git

### Steps

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/your-username/phonepe-pulse-visualization.git
    cd phonepe-pulse-visualization
    ```

2.  **Set up a Virtual Environment (Recommended)**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install Python Dependencies**
    ```bash
    pip install -r requirements.txt
    ```
    *(If you don't have a `requirements.txt`, install manually:)*
    ```bash
    pip install streamlit pandas mysql-connector-python plotly requests
    ```

4.  **Set up the MySQL Database**
    -   Create a database named `phone_db`.
    -   Update the database connection parameters in the script (`host`, `user`, `password`) to match your local MySQL configuration.

5.  **Download and Prepare the Data**
    -   Clone the PhonePe Pulse data repository:
        ```bash
        git clone https://github.com/PhonePe/pulse.git
        ```
    -   Update the path variables in the script (e.g., `p1`, `p2`, etc.) to point to the correct local directories where you cloned the `pulse` data.

6.  **Run the Data Pipeline**
    -   Execute the script. This will:
        -   Extract data from the JSON files.
        -   Process and clean the data.
        -   Create the necessary tables in your `phone_db` database.
        -   Populate the tables with the processed data.
    -   *This step may take several minutes due to the large volume of files.*

7.  **Launch the Dashboard**
    ```bash
    streamlit run phonepe_dashboard_app.py
    ```
    The application will open in your default web browser at `http://localhost:8501`.

---

## 🎮 Usage

1.  **Navigation:** Use the sidebar to switch between the **Home**, **Business Case Study**, and **Case Study Insights** pages.
2.  **Filtering:** On the analysis pages, use the `Year` and `Quarter` dropdowns to filter the data for a specific time period.
3.  **Interacting with Visuals:** Hover over charts and maps to see detailed tooltips. Click on legend items to show/hide data series.
4.  **Exploring Insights:** Select different analysis options from the dropdowns to explore various facets of the data, such as "Device Dominance" or "Insurance Penetration".

---

## 🔄 Data Extraction & Processing

The data processing pipeline is a core part of this project. It involves:
-   **Recursive Directory Traversal:** Navigating through a complex directory structure of state/year/quarter JSON files.
-   **JSON Parsing:** Loading and parsing JSON files to extract relevant nested data.
-   **Data Cleaning:** Standardizing state names (e.g., "andaman-&-nicobar-islands" -> "Andaman and Nicobar"), handling missing data, and ensuring correct data types.
-   **Dataframe Creation:** Compiling the extracted data into structured Pandas DataFrames for each category (aggregated, map, top).

---

## 🗃️ Database Schema

The MySQL database (`phone_db`) contains the following key tables:
-   `aggregate_transaction`
-   `aggregate_user`
-   `map_transaction`
-   `map_user`
-   `top_transaction`
-   `top_user`
-   `aggregated_insurance`
-   `map_insurance`
-   `top_insurance`

Each table is designed to efficiently store and retrieve data based on dimensions like `States`, `Years`, `Quarter`, and metrics like `Transaction_count`, `Transaction_amount`, and `RegisteredUser`.

---
