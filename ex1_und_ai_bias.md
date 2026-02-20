#       Part A: Build Your Foundation (no AI first)
###     Find or simulate a short example of model bias (e.g., gender, nationality, profession).
#####    Profession Bias in a Hiring Model
-    A company builds a machine hiring model to predict who will succeed as a software engineer. The model is trained on past employees, and historically, most successful engineers came from Computer Science degrees but very few came from self-taught or bootcamp backgrounds. This means the model gives higher scores to engineers with an actual degree in computer science and lower score to engineers that don't have an institutional background in their craft. 
####     Explain in your own words why that bias may exist.
-   This bias may exist due to historical imbalance with the training data containing mostly one group which is computer graduates.
-   Also, due to limited feature exposure whereby the model has seen fewer examples of successful self-taught engineers. 
-   This bias may also exist due to wrong assumption and beliefs that equates computer science degree to success.
###     Propose one mitigation (data balancing, prompt phrasing, model choice).
-   One strong mitigation is balancing the training dataset. The system should collect more data from successful self-taught engineers, include more examples from bootcamp graduates and ensure similar representation across backgrounds.
#       Part B: Strategic AI Use
###     Ask AI to deepen your understanding:
-       First: Bias Is Not Just “Unfairness”. In technical terms, Model bias = systematic error caused by incorrect assumptions, incomplete data, or structural imbalance. There are two layers of bias which are: Statistical bias (underfitting, overly simple model) and Societal/data bias (representation imbalance, historical skew).
###     Then explore edge cases:
-   If the minority group is very small, balancing the data might just repeat the same few examples, and the model may still memorize them instead of learning properly.
-   If the labels themselves are biased, balancing the data will not fix the problem because the model is still learning from unfair outcomes.
-   If the real-world data is not balanced, training on artificially balanced data may cause the model to perform poorly when deployed.
-   If you improve fairness for one group, the performance for another group might decrease, so fairness can involve tradeoffs.
#       Part C: Critical Reflection
###     What % did you complete before using AI?
-   i completed about 60% before using AI 
###     Did AI replace your thinking or amplify it?
-   AI actaully amplified my thinking.
###     Could you explain this to someone else without AI?
-   Yes, i can do that in clear terms
###     What did you contribute that AI couldn't?
-   Everything i contributed has been mentioned by AI as well.