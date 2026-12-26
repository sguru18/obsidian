it's funny that I'm writing this but I'm finding that as I read, I'm having to stop to look up many terms that I should have better understandings of by this point but don't. so i'll write them down here to better remember them and review when needed

**Kalman filters look cool**
- used to evaluate the hidden state of a system given only measurements of the system containing inaccuracies 

**rotating vectors inside attention (RoPE)**
- how modern LLMs do positional embeddings
- self-attention in transformers does not depend on order for the sake of speed, so man bites dog == dog bites man
- then when attention dots these rotated vectors, it gets information about relative distance as well as meaning. very cool

**data distributions**
- an inherent assumption in standard training is that unseen data comes from the same distribution as the training data
- very obvious but never really read it stated anywhere until now

**GATs**
- burned so much time today reading through stuff for 498 project idea but has given me a much better understanding of these things
- far too expensive computationally on dense graphs bc attention scales with number of edges, and is redone on every pass (n-hop)
- this is why they are barely used in industry except specific cases like small and sparse graphs

**multilabel** (alternatives to BCEloss)
- bce assumes that the labels in multilabel problems are independent, many solutions if you suspect they are not independent though, such as:
- GNNs to learn label relations, which lets the model learn abstract vector representations of how the labels relate, this is continuous and fed into an activation layer, not necessarily mathematically optimal joint probability
- conditional random fields, which also use a graph representation with unweighted edges to learn relations but do so during the final classification step, more reliant on mathematical constraints like maximizing joint probability. graph nodes themselves are predictions, not labels
- gnns scale better for this, pretty cool stuff

**regularization**
- strategies used to prevent a model from overfitting to training data by adding a penalty term in the loss 
- main ones are L1 (lasso) and L2 (ridge)
- L1 = drop some weights fully to 0, eliminating some features. this makes models sparser and more interpretable 
- L2 = drop ALL weights to near 0, preventing any single feature from dominating

**logistic regression**
- a model using the sigmoid function for classification
- works by taking a probability (0-1), calculating odds using P / 1-P, (0-inf), taking the natural log of the odds, which makes the bounds of the value (-inf,inf)
- this means we can fit a line to it, so ln(P/1-P) = B0 + B1x1 + B2x2 + ...
- solving for P (since that is what is useful to someone) yields the sigmoid equation
- **the predictor variables and log-odds must be linearly related**, or in other words the predictor variables and outcome odds must NOT be linear, they must follow the sigmoid shape. ie. middle range changes to predictor changes outcome the most
- example: marketing spend vs likelihood to buy. first $0-10 spend, not much increase in chance. middle $10-40, large impact, customer is convinced. final $40-50 doesn't change much again.
- **if this relationship between predictors and outcome is not present, using logistic regression makes no sense**. i think understandings like these are why stats fluency is so important