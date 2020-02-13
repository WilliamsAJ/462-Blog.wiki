
## Problem:
Attackers can target neural networks with adversarial data. Contrary to my initial expectations, there are ways to manipulate data, especially pictures to look normal to human observers yet throw wrenches in machine learning. I didn't believe there was much of a point or opportunity to carry out attacks on neural networks. I can see them now, after learning about the possible effects of causing misclassification, but don't see adversarial input attacks as worth the time. This feeling is increased tenfold when the people responsible for training neural networks take precautions to withstand adversarial inputs.
## Defenses:

### Model training
In this category are adversarial training and defensive distillation.

Adversarial training is uses adversarial data in its training to be more robust, but is computationally expensive and only protects against the certain kinds of manipulation the workers are aware of. I still find this to be the most productive method of dealing with adversarial inputs today.

Defensive distillation uses two neural networks. One to go through data to classify it, the other to predict what the first neural network will conclude. This works because the neural networks can receive slightly different data in that the second can have less precise data to work with. The result is a smoothing of results.

Both of these defenses work against low-cost attacks.
### Input Validation
Input validation requires a way to verify the safety or realness of the inputs. This is extremely difficult to do while maintaining a robust neural network. There is the possibility of building a network that cannot adapt to the small changes in the environment. Changing a camera, or the time a picture was taken could throw off results. Because the changes attackers can make to data are not recognizable to our eyes, there would also need to be software that verified for us. It would then only be effective against known manipulation methods.

### Architecture Modifications
Nonlinear machine learning models are more robust to adversarial data. This robustness comes with the trade-off of difficulty training and also is not as successful without adversarial inputs. In the future, there could be advancements in this area to improve accuracy and training ease.

## Conclusion
Because machine learning is still fairly new, there are many improvements to be made. Defending against adversarial inputs presents an area where attackers will advance at the same time as defenders, creating an arms race. The best possible way to stifle attackers might be to protect the data rather than the interpretation of it, but that's none of my business...

This was an overview of "Making Machine Learning Robust Against Adversarial Inputs" from Vol. 61, No. 07 of"Communications of the ACM"