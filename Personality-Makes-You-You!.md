![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcSuiLL6EXefM3MUIpdFEu7UKyui1Dcm9AwfyLnLfqam7kw8Jwdh)

In this project we looked at personality survey data from Kaggle.  Fifty questions were posted to over 1 million respondents from all over the world.  We look at this data and what it can tell us about people and if we can predict anything about them.  We looked at 4 questions of interest based on this survey data:
    1.  Can we predict the person's country based on his survey answers?  
    2.  Can we predict a person's time spent on the survey based on his survey answers?
    3.  Are the questions in a group correlated with one another more than with other questions in other groups?
    4.  Can we predict the person's country more accurately if we ignore some survey answers?

## Question 1
![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcT7v-21nSl_vigbqU2YiSfR9olEHf3vfaDrqdDvCGHi-LCeKvVv)

First we looked to predict a person's country of origin based on the survey answers.  Does culture strongly define your personality so we can do such a prediction?  After loading and cleaning the data and converting the countries to categories, we found we could only predict up to 54% accuracy, not very good.  We tried various classification models including logistic regression, K nearest neighbors, and decision tree but 54% was the highest we could get.  This shows how unique you truly are!

## Question 2
![](https://www.google.com/imgres?imgurl=https%3A%2F%2Fworkingsolutions.com%2Fwp-content%2Fuploads%2F2019%2F10%2Fwoman-taking-survey-at-a-cafe-on-customer-experience.jpg&imgrefurl=https%3A%2F%2Fworkingsolutions.com%2Fcustomer-satisfaction-metrics%2Fwoman-taking-survey-at-a-cafe-on-customer-experience%2F&tbnid=nwe4MkzNwT2rxM&vet=12ahUKEwjZroWfofznAhUFZK0KHe4OAv8QMygqegQIARBX..i&docid=XRpAgcUqC6jSGM&w=775&h=416&q=taking%20survey&ved=2ahUKEwjZroWfofznAhUFZK0KHe4OAv8QMygqegQIARBX)

Next we looked to see if personalities of one type had any predictive ability for the amount of time taken on the survey.  Were personalities of one kind slow while others were fast?  This time we used a linear regression after combining the times for the start, middle, and end of the survey.  We found that there was no predictive ability at all based on the shockingly low r2 score.

## Question 3
Next we looked at the grouping of questions on the survey and whether the groups had strong correlation within the group.  After looking at the heatmap pattern we clearly saw this strong correlation within the group (box pattern along diagonal).  The checkerboard pattern in the box signifying strong positive and negative correlation was because some of the questions were phrased to be opposite to one another along that personality dimension.  For example "I am the life of the party." and "I don't talk a lot." are survey questions in the same group.

## Question 4
Next we tried to predict a person's country but this time we only used the top 20 correlated survey answers.  With logistic regression again we found no difference in prediction accuracy, reaching only 54% again.

The results of our analysis were not entirely surprising.  Personality characteristics are quite varied across all the respondents and we saw that based on our prediction results.  In the end we enjoyed seeing how unique personality is because personality makes you you!
