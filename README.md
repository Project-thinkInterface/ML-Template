# ML-Template

This notebook uses recorded EEG data during motor imagery and turns each trial into a set of frequency features, and then train and validate a basic model on it. I want our foundational pipeline to start from first principles before we move to playing with neural networks just so we understand how standard systems work. Take a look and see what can be useful for this project, then add in EEGNet and compare its results with the other common models like LDA using cross validation and confusion matrices. LETS GOOOOOO :D

Remember to message the channel if you have any questions, issues, ideas or anything related! Let's get some discussion moving! 

Here's a quick overview of the parts of this notebook:
1. Load the data
2. Filter and re-reference it
3. Split it into training and testing sets
4. Train a model and check it with cross validation and a confusion matrix