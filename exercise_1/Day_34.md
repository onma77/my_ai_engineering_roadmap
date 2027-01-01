WHAT IS MACHINE LEARNING – PERSONAL STUDY ROUGH WORK

Topic: Introduction to Machine Learning Language: Python Time: Approximately 45 minutes

1. Introduction to Machine Learning

Machine learning is a branch of AI that allows computers to learn patterns from data and make predictions without being given every instruction manually.

Instead of writing rules for everything, we provide data and allow the computer to learn from examples.

Example: A spam filter can learn to identify spam emails by studying thousands of emails labelled as spam or not spam.

2. Types of Machine Learning

There are three major types:

* Supervised Learning: The model learns from labelled data (input and correct answers). Example: predicting house prices or identifying spam emails.
* Unsupervised Learning: The model works with data without labels and discovers patterns or groups. Example: grouping customers based on buying behaviour.
* Reinforcement Learning: The model learns through actions, rewards and penalties. Example: training a robot or game AI.

Other approaches include:

* Semi-supervised learning: Uses both labelled and unlabelled data.
* Self-supervised learning: Creates learning targets from the data itself.

3. Classification vs Regression

* Classification: Predicts categories or groups. Example: identifying whether an email is spam or not.
* Regression: Predicts numerical values. Example: predicting the price of a house.

Classification uses loss functions like cross-entropy, while regression commonly uses Mean Squared Error (MSE) and MAE.

4. Machine Learning Workflow

The general steps involved in building an ML model are:

* Collect data.
* Clean and explore the data.
* Perform feature engineering.
* Split data into training, validation and testing sets.
* Train the model.
* Evaluate its performance.
* Deploy the model.
* Monitor and retrain when necessary.

5. Training, Validation and Test Data

Data is divided into different sections:

* Training data (70%): Used to teach the model.
* Validation data (15%): Used to tune and improve the model.
* Test data (15%): Used to check the final performance.

The test data should not be used during training because we need to know how well the model performs on unseen data.

6. Overfitting and Underfitting

* Overfitting: The model memorizes training data instead of learning general patterns. It performs well during training but poorly on new data.
* Underfitting: The model is too simple to understand the patterns in the data.
* Good fit: The model learns the important patterns and performs well on new data.

Ways to reduce overfitting include getting more data, reducing model complexity, regularization and early stopping.

7. Bias-Variance Tradeoff

* Bias occurs when a model makes too many wrong assumptions and fails to capture patterns.
* Variance occurs when a model is too sensitive to changes in training data.

The goal is to balance both to achieve good predictions and generalization.

8. When to Use Machine Learning

ML is useful for:

* Detecting fraudulent transactions.
* Predicting customer behaviour.
* Recognizing images.
* Predicting future sales.
* Building recommendation systems.

ML is not always necessary. Simple tasks like converting temperatures, sorting numbers and basic calculations are better handled with normal programming rules.

9. Practical: Nearest Centroid Classifier

I learned that a nearest centroid classifier works by calculating the average position (centroid) of each class in a dataset.

When new data is introduced, the model calculates its distance from each centroid and assigns it to the closest class.

Basic process:

* Train using labelled data.
* Calculate the centroid of each class.
* Calculate distances for new data.
* Predict the closest class.
* Evaluate accuracy against a random baseline.

Using Python and NumPy, the classifier can be implemented from scratch. Scikit-learn also provides a ready-made NearestCentroid implementation.

10. Key Terms

* Model: A mathematical system that makes predictions.
* Training: Teaching a model using data.
* Feature: An input property used for prediction.
* Label: The correct answer associated with training data.
* Hyperparameter: A setting configured before training.
* Loss Function: Measures how wrong a model’s predictions are.
* Generalization: Ability to perform well on unseen data.
* Regularization: Helps prevent overfitting.
* Data Drift: When incoming data changes over time.
* Cross-validation: Testing a model using different data splits.

11. What I Learned

Machine learning is about allowing computers to discover patterns from data instead of manually writing all the rules.

I understood the three main learning types, the difference between classification and regression, how datasets are divided, and why overfitting and underfitting affect model performance.

I also learned how a simple nearest centroid classifier can train on examples and make predictions on new data.

Conclusion: Machine learning depends on good data, proper training, evaluation and the ability to generalize to new information.
