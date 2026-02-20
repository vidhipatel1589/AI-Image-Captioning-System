Project Topic: Image and video captioning with deep neural networks

Technique/Algorithm:
The technique and algorithm we plan to implement is the Convolutional Neural Network (CNN) model to extract image features. Then the features will then be fed to a Recurrent Neural 
Network (RNN) to generate a caption. The CNN will be used because it has a simple architecture, which makes it easier to set up and is more flexible to use. The CNN can be easily 
customized as it doesn't have strict architecture requirements. Additionally, the CNN is easier to train from scratch and debug which makes it a relatively straightforward and 
efficient model. Furthermore, the RNN will be used because it can handle sequential data required for captain generation which makes the RNN well suited for image captioning. 

Dataset details: 
The dataset that will be used is linked below: 
https://www.kaggle.com/datasets/hsankesara/flickr-image-dataset

Features:
Captions: 158K captions that describes the images
Coreference Chains: 244k that links mentions of the same entities across different captains for the same image.
Bounding Boxes: 276K that defines the spatial location of the entities within the images and are manually annotated. 

Instances:
Size: 30,000 images and about 5 different human-generated captions per image

Data Distribution:
Captain Distribution: The dataset has total 158k captions and about 5 captions per image
Coreference Chains Distribution: The dataset has a total 244K conference chains that defines the relationship between entities in the captains. This will allow us to determine the frequency of entities and their connections across various descriptions. 
Bounding Box Distribution: The dataset has a total 276K bounding boxes that represent the location of the entities in the image. This will allow us to determine the description of the image by understanding the spatial context.
