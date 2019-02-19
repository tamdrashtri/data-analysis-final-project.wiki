We have previously analyzed our models using the variable importance plot, which shows how each variable contributes to the overall predictions of a machine learning model. This is a global perspective of the model, identifying the largest overall impact of a feature on a response variable in all observations. This, however, is not useful on understanding the local perspective, which shows the most influential variables influencing the predicted outcome. Though a most important variable might not drive the reason causing churn. We need to understand what is most influential for the specific employee.

To solve this problem, we need a local interpretable Model Agnostic Explanations (LIME), a framework that solves this problem of the lack of local interpretation. LIME assumes that every complex model is linear on a local scale, so it works by applying a simple model around a single observation or a group of similar observations that is similar to the global model. 

The general algorithm of LIME is followed:

1. Given an observation, permute it to create replicated feature data with slight value modifications.
2. Compute similarity distance measure between original observation and permuted observations.
3. Apply selected machine learning model to predict outcomes of permuted data.
4. Select m number of features to best describe predicted outcomes.
5. Fit a simple model to the permuted data, explaining the complex model outcome with m features from the permuted data weighted by its similarity to the original observation .
6. Use the resulting feature weights to explain local behavior.

This framework therefore extends our analysis and understanding on the local scale, and see what might be the specific variable that influence each churner (need improve).
The common problem of any complex model is that it is a black box model and is extremely hard to interpret. So it is quite difficult to trust the model. Because it makes complex models interpretable, it is good for human practitioners, businesses to understand and build trust to the algorithm. LIME helps us solve this specific case.
