> 1. Motivation
- Increase in pet ownership, and cats have the second highest percentage.
- Increase in the number of pet households, and increase in sales of cat goods.
- Increased number of cat-related video views.
- People expect positive effects through interaction with animals.
- "One of the ways cats greet each other, the tail pointing upward, is for a cat to show affection to its owner in the same way.” - John Bradshaw, 「Cat Sense 」
- So, we found out that we can predict the cat's emotions with the cat's tail, and decided on the theme of 'Cat tail-based emotional awareness'.

> 2. Related application
- iPet, an application that print out emotions through the cat's crying.

> 3. Key feature
>> 3.1. Video Preparation
- Collecting cat videos
- Categorization of videos
- Reduce video length
>>  3.2. Emotional recognition modeling
- Input: Videos in less than 10 seconds
- Algorithm: Training data set Desired Output
- Precessing
- Output: Comfort, Defense & Scared, Doubtful, Familiarity, Obedience, Thought
>>  3.3. Mobile implementation
- Bring the learned model
- Models created with Phytocchi are saved with a .pt extension and imported into the Android studio.
- Shoot a video showing a cat's whole body including cat's tail.
- Analyzing cat's emotion by applying the cat's tail recognition we modelled.
- Show the result with simple mention.
- Another function: Ranking, Share, Save

> 4. Technologies used
>> 4.1. CNN - Convolutional Neural Network
- A class of deep neural networks most often used in analyzing visual imagery
- CNN is consisted of the feature extraction layer(convolutions, pooling), fully connected layer and softmax layer
- Convolution: mathematical operation on two functions (in this case the image matrix) that produces a third function expressing how the shape of one is modified by the other
- Pooling: used to downsize the activation map or emphasize some features in the activation map
- Softmax: used to predict the likely hood of an input’s class 
>> 4.2. C3D - 3D Convolutional Neural Network
- Reads the input with 3 parameters height, width and length
- Shows exceptional performance in action recognition
>> Tools
- Modeling: OpenCV, PyTorch
- Mobile implementation: Android Studio, Firebase

> 5. Expectation effectiveness
- It will be helpful for the study of animal emotions
- Meeting the needs of users
- It will help bring people and cats closer together