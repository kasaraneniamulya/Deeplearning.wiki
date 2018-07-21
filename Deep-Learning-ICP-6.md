Team Id:14
Amulya Kasaraneni, Class Id:10

**Objective:**
* To implement the MNIST dataset and clothes data set using Zalando Fashion MNIST dataset.
* To change the different parameters and calculating the training and test accuracy of MNIST and fashion dataset.

Step1:
Calculated accuracy for MNIST dataset with three different optimizers by changing filter size and final value

**Observations:**
Adam Optimizer has greater accuracy when compared to Adagrad and GradientDescent Optimizers

Step2:
Calculated accuracy for Zalando fashion dataset with three different optimizers by changing filter size and final value

**Observations:**
Adam optimizers performs better than other optimizers in terms of accuracy

**Common observation from both the dataset:**
 Filter size 32,64,1024 gives more accuracy than the filter size 16,36,128 for Adagrad and GradientDescent Optimizers

**Observation table:**
![](https://github.com/kasaraneniamulya/Deeplearning/blob/master/DeepLearning_Lesson6/documentation/icp6.JPG)

**Tensor Flow Graph for Fashion dataset:**

![](https://github.com/kasaraneniamulya/Deeplearning/blob/master/DeepLearning_Lesson6/documentation/Screenshot%20(135).png)

**Cross entropy:**
![](https://github.com/kasaraneniamulya/Deeplearning/blob/master/DeepLearning_Lesson6/documentation/Screenshot%20(136).png)