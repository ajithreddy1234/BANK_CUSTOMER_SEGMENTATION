# BANK_CUSTOMER_SEGMENTATION

## Project Overview

This project applies **K-Means clustering** to segment bank customers based on their demographic and behavioral data. Customer segmentation enables banks to identify distinct groups within their clientele, allowing for targeted marketing, personalized services, and improved customer relationship management.

## Key Features

- **Data Preparation:** Clean and preprocess customer data from the bank database.
- **Customer Segmentation:** Use K-Means clustering to group customers with similar attributes.
- **Model Artifacts:** Includes pre-trained KMeans model (`kmeans_model.pkl`) and scaler (`scaler.pkl`) for reproducibility and deployment.
- **Detailed Analysis:** Documented workflow and insights in the Jupyter Notebook `k_means.ipynb`.

## How to Use

1. Clone this repository:
git clone https://github.com/ajithreddy1234/BANK_CUSTOMER_SEGMENTATION.git
2. Navigate to the project directory and install dependencies:
3. Open and run `k_means.ipynb` to:
- Explore and understand the customer data.
- Perform clustering and visualize the segments.
4. Use the saved model and scaler files (`kmeans_model.pkl`, `scaler.pkl`) for integration into your applications.

## Project Structure

| File/Folder             | Description                                         |
|------------------------|-----------------------------------------------------|
| `k_means.ipynb`         | Main notebook with exploratory analysis and clustering workflow. |
| `kmeans_model.pkl`      | Pre-trained KMeans clustering model.                |
| `scaler.pkl`            | Scaler object used for feature normalization.       |
| `bank_database.sql`     | Sample database schema and data for the bank.        |

## Applications

- Personalized marketing campaigns tailored to customer groups.
- Customer behavior analysis to enhance banking product recommendations.
- Improving customer retention by identifying at-risk segments.

## Technologies & Libraries

- Python 3.x
- pandas
- scikit-learn
- numpy
- Jupyter Notebook

## License

This project is intended for educational and demonstration purposes.

---

**Explore customer segmentation with K-Means to unlock valuable insights and drive data-informed banking strategies!**
