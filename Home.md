# DNS Traffic Control Machine Learning Model
## Overview
This repository contains a machine learning model that aims to classify DNS traffic as benign or malicious. The model is trained on a stateless dataset, which includes various features such as source IP address, destination IP address, query name, and query type.

## Usage
To use this model, you first need to clone the repository to your local machine. Once you have done so, you can run the dns_traffic_model.py script, which will load the trained model and start listening for incoming DNS traffic. The script will capture the traffic and extract relevant features, which will then be passed to the model for classification. The script will output the predicted label for each incoming query, along with a probability score indicating the model's confidence in the classification.

## Dependencies
To run the model, you will need to have Python 3 installed on your machine, along with the following packages:

Scikit-learn
Pandas
NumPy

## Future Work
Currently, the model only supports stateless data. In the future, we plan to train a model on stateful data using a sliding window approach to capture temporal patterns in the traffic. Additionally, we plan to deploy the model to a cloud-based platform for easier integration into existing DNS infrastructures.

## Contributing
We welcome contributions from the community! If you would like to contribute to this project, please fork the repository and submit a pull request with your changes. We ask that all contributors adhere to the code of conduct outlined in the repository.

## License
This project is licensed under the MIT License. See the LICENSE file for more details.