# ALFI
Autonomous Learning for Facial Identification
___

## What is ALFI?

ALFI is an application (and the name of the character that represents it) that interacts with humans to learn to identify them by looking their faces. ALFI is meant to run in a computer equipped with a camera, placed in a physical space where people transit. Through a character on the screen, ALFI is gonna call for people attentions and convince them to let it take images and data of the person's face. Using this data, a machine learning model for facial identification is trained so then ALFI can recognized the person if it interacts with him on a different occasion.

The project implements concepts of game development and machine learning to bring an innovative concept in machine-human interaction: Autonomous Learning.
___
## About Autonomous Learning
The field of Machine Learning have seen a massive growth in the past years. Various ML methods are being use in countless fields: economy analytics, medical research, computer graphics, security, etc. The limits of their power and potential have yet to be seen. Nevertheless, there are still big barriers for ML to be used more widely, mainly the need for Big Data for it to work accurately.

### Supervised Learning
There are several branches of Machine Learning, one the most used ones is Supervised Learning which excels in data classification, data regression and prediction making. The way supervised learning works in two stages: training and production. In the training stage, a machine learning model is fed previously classified data. Using an error function, the model compare the labels it predicts with the real ones and modify its parameters to reduce the difference between them. After the training stage, the model have an approximate function that can be used to classified an input data. Therefore, in the production stage the model can be fed unseen, unlabeled data and output an accurate label for it.

There's one big problem in supervised learning: you need to have a sufficient amount of correctly label data to perform the training of the model in a successful way. Where do you get this data? How do you know is correctly label? How do you do cleanups to reduce errors and noise in the data? All this are problems currently being study and solve in the Big Data field. But what if we let the model itself recollect the data it needs to be trained.

### Autonomous vs Supervised
My proposal for Autonomous Learning is to give supervised model a layer of human-machine interaction, making it capable of recollect and save data from the world. The model can them perform training over this data and put it to test in a real scenario through the same layer of interaction, estimating its accuracy and being able to recollect more data if needed. A well implemented Autonomous Learning model is a machine that can ask for advice, learn from it and put its knowledge to test, in a recurrent cycle of learning and testing.

### Problems in Autonomous Learning
Some problems of supervised learning will translate to Autonomous Learning: How do you know people are not lying? For a successful training you need accurate information. The use of autonomous methods brings new challenges: How do you design your interaction layer to be attractive enough so people are interested in being part of the process? How do you ensure the safety and confidentiality of the information you might receive from the people? It also introduces the data recollection stage which, depending on the goal task and the amount of data required, may take a extremely long time.

### Advantages of Autonomous Learning
The use of an autonomous method bring two big advantages: 
* It eliminates the need to search, acquire, clean and pre-process big amounts of data. A well design model will only recollect the information it needs and it will ensure this information is clean and usable.
* The model will be adaptable to changes in trends. Recognizing losses in its accuracy and recollecting new information to best fit the current state of the world. Let's say we want to create an Autonomous model that learns to suggest clothes. If a shift in the trends of the fashion industry happens, the model will see its predictions are losing accuracy and start recollecting new information that will inherently have the new trends.
___
## Facial Identification... and much more
ALFI is an Autonomous learning model with the goal task of Facial identification. It will interact with people to recollect images and 3D information of their faces along to their name or nickname. It will train a classification model with this data, having as input the images and 3D information and using the names as labels. After the training, ALFI will be able to see a new image of a person and be able to say either if it have seen it before or not. In the former is true, it will be able to recall the name of the person.

### Why use Autonomous Learning for this task?
Unlike Facial Recognition, where the model recognize human faces, Facial identification needs to identify which human does the face belongs to as well. For this task, it needs several photos of a person along with a unique identification for it. Then for the model to be effective it needs to test it's training seeing the same person again.

There are several face images databases on the internet, correctly labeled as male, female, age range and other aspects. This data is perfect for training face recognition or gender and age classification models. But it doesn't suit a Face identification model, they rarely have various photos of the same person, and their names doesn't appear. This is where an Autonomous Learning model excels, collecting specific information for a small population of an specific area of the world.

### What other task could an Autonomous Learning model achieve?
Since the approach of Autonomous learning is adding a layer on top of a Supervised Model, in theory it would be able to achieve any task Supervised models can. Nevertheless, as mention before there are limitations of the amount of data an autonomous model can collect in a short period of time but have an advantage on the quality of the information gather. In general, this method works very well in problems where a small sample of very specific information is sufficient, and this information can be easily crowd sourced by people.

Some possible examples where Autonomous learning could excel:

* Customer service enhancement in restaurants, shops, etc.
* Entertainment (such as music or movies) custom recommendations for users.
___
## Tools used

* **Unity** as the developing platform for the user experience and interaction.
* **Kinect v2** as the hardware that facilitates data acquisition. In this case it will capture RGB photos and 3D topology of the person's face using the camera and infrared sensors accordingly.
* **OpenCV** to use algorithms such as facial recognition and feature extraction from images.
* **Tensorflow** as the machine learning platform to develop the classification models.

___
#### References
[1] Stuart J. Russell, Peter Norvig (2010) _Artificial Intelligence: A Modern Approach_, Third Edition, Prentice Hall ISBN 9780136042594.

[2] Wikipedia contributors. (2018, August 29). Facial recognition system. In Wikipedia, The Free Encyclopedia. Retrieved from https://en.wikipedia.org/w/index.php?title=Facial_recognition_system&oldid=857043478

[3] Alexandre, Frederic. (October 2016). Autonomous Machine learning. _ERCIM News 107, Special theme: Machine Learning_


