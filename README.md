# House Price Prediction

## Project Overview
An end-to-end machine learning application that predicts residential property prices based on location, square footage, number of bedrooms (BHK), and bathrooms.

The application integrates a trained machine learning model with a Flask REST API and an interactive web interface. The model is trained on residential property data from Bengaluru, India.
## Application Demo

![House Price Prediction Application](application_demo.png)

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- HTML
- CSS
- JavaScript
- jQuery
- Jupyter Notebook
- Postman

## Key Features
- Data cleaning and preprocessing
- Feature engineering
- Machine learning model training
- Property price prediction
- REST API development using Flask
- Interactive web interface
- Dynamic location selection
- API testing using Postman

## Project Architecture

User Interface → Flask REST API → Trained ML Model → Price Prediction

## Project Structure
- client/ - Frontend application
- model/ - Model training notebook and saved model
- server/ - Flask backend and prediction logic
- server/artifacts/ - Trained model and feature metadata

## How to Run the Project

1. Clone the repository:

       git clone https://github.com/JuhithaArumalla/house-price-prediction.git

2. Navigate to the project directory:

       cd house-price-prediction

3. Install the required Python libraries:

       pip install flask numpy pandas scikit-learn

4. Start the Flask server:

       cd server
       python server.py

5. Open client/app.html in a web browser.

6. Enter the property details and click Estimate Price.

## API Endpoints

- GET /get_location_names
  - Retrieves available property locations.

- POST /predict_home_price
  - Returns the estimated property price based on user inputs.

## Sample Prediction

- Area: 1000 square feet
- Bedrooms: 3 BHK
- Bathrooms: 3
- Location: 1st Phase JP Nagar
- Estimated Price: 86.81 Lakhs (INR)

## Future Enhancements
- Cloud deployment
- Improved model performance
- Support for additional cities
- Enhanced user interface

## Author
Juhitha Arumalla
