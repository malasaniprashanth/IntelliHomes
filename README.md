# IntelliHomes
IntelliHomes is a Bengaluru house-price prediction web application. It uses a scikit-learn regression model to estimate property prices from area, BHK count, bathroom count, and location.

Features
Responsive landing page and prediction interface
Location selection loaded dynamically from the Flask API
House-price estimates in lakhs
Pre-trained model and sample dataset included
Jupyter notebook for data analysis and model training
Tech Stack
HTML5 and CSS3
JavaScript and jQuery
Python and Flask
NumPy and scikit-learn
Project Structure
.
├── index.html       # Landing page
├── styles.css       # Landing-page styles
├── app.html         # Price-estimation interface
├── app.css          # Application styles
├── app.js           # Frontend API requests and form logic
├── server.zip       # Flask API, model, and saved artifacts
└── model.zip        # Training notebook, dataset, model, and columns
Getting Started
Prerequisites
Python 3
A virtual environment is recommended
The repository includes legacy dependency pins. For the most compatible setup, use a Python version that supports Flask==1.0.2, numpy==1.16.2, and scikit-learn==0.20.3, or update the dependencies to versions compatible with your Python installation.

1. Extract the server
From the project root:

unzip server.zip
cd server
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
2. Start the Flask API
python server.py
The API loads the bundled model and starts locally at:

http://127.0.0.1:5000
3. Start the frontend
Open a second terminal in the extracted project, then serve the repository files:

python -m http.server 8000
Visit http://127.0.0.1:8000/index.html. Select Go to open the prediction form at http://127.0.0.1:8000/app.html.

API
Get available locations
GET /get_location_names
Example response:

{
  "locations": ["1st phase jp nagar", "2nd phase judicial layout"]
}
Predict a house price
POST /predict_home_price
Form fields:

Field	Type	Description
total_sqft	number	Total area in square feet
bhk	integer	Number of bedrooms
bath	integer	Number of bathrooms
location	string	Bengaluru location name
Example response:

{
  "estimated_price": 85.42
}
The estimated_price value is returned in lakhs.

Model Training
To inspect or retrain the model:

unzip model.zip
cd model
jupyter notebook Project.ipynb
The archive contains bengaluru_house_prices.csv, the training notebook, columns.json, and the serialized model.

Notes
Keep the API running while using the frontend.
The frontend expects the API at http://127.0.0.1:5000.
Run server.py from inside the extracted server directory so relative paths to artifacts/ resolve correctly.
