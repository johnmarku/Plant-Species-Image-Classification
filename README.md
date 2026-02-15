# Plant-Species-Image-Classification
A. Project Overview

● Brief description of the project 

This project is a Seaweed Identification that uses Machine Learning to recognize different types of seaweed species. I trained a model using Teachable Machine with 20 different seaweed species found in coastal areas. For each seaweed type, I collected over 250 images showing different colors, shapes, and sizes. The model can now identify these seaweeds when shown a new picture. This could be useful for marine biology students, researchers, or anyone interested in learning about seaweeds along the shore.

● Purpose of the image classification model

The purpose of this image classification model is to automatically identify different types of seaweed species from photos.

B. Plant Species Section
For each of the 20 plant species:

● Provide a basic description, including:

1. Sargassum
Common name: Sargassum / Gulfweed

Scientific name: Sargassum species / Seaweed

Description: Sargassum is a brown seaweed that floats on the ocean surface. It has small, berry-like air bladders that help it stay afloat to reach sunlight. It can grow up to several meters long and has a rough, slightly sticky texture. It is famous for forming large floating mats in the Sargasso Sea, where it provides shelter for fish, turtles, and crabs. When it washes ashore in large amounts, it can smell like rotten eggs as it decomposes.

C. Model Training Details
● Epochs 50
● Batch size 16
● Learning rate 0.001
● Number of images per class 250 class

D. Model Evaluation

● Embedded screenshots of:
○ Confusion matrix   sample screenshot LINK (https://drive.google.com/file/d/1s0DuPa4XZHGFMlxs3RSzFIcdmmSqWWvj/view?usp=drive_link)
Sargassum 100%. The model is VERY confident this is Sargassum
Other seaweeds20% or less	All other species got very low scores

○ Accuracy per class 90%

○ Overall model accuracy 84%

E. Model Testing
LINK TM FILE(https://drive.google.com/file/d/16OS7xzQoNY9HW3Xwzeh5roCNPjULcyES/view?usp=drive_link)

● Embedded 10 testing screenshots from the Preview section
LINK (https://drive.google.com/file/d/1s0DuPa4XZHGFMlxs3RSzFIcdmmSqWWvj/view?usp=drive_link)
LINK (https://drive.google.com/file/d/1PsMPGHCu1GxMv1ho3zUohtTDWUcyvC1P/view?usp=drive_link)
LINK (https://drive.google.com/file/d/1X_-LHqB-qBjOhVi980q9xN03-oL0MwBp/view?usp=drive_link)
LINK (https://drive.google.com/file/d/1uJrlWdIH0L3VjL8jrYyZg8Jjx0Xg6eOW/view?usp=drive_link)
LINK (https://drive.google.com/file/d/1OQqnWaJuUtfkG-RdDueMup9rsaL8bhdr/view?usp=drive_link)
LINK (https://drive.google.com/file/d/1RItMzoUMb1e3oYyMxGUsdiuQDwKK4VGe/view?usp=drive_link)
LINK (https://drive.google.com/file/d/1Z_xTFrDx2QmE9I7HfyoypeQfYSr16B39/view?usp=drive_link)
LINK (https://drive.google.com/file/d/1Zzr0OgZjx8BH4151A-ShppA8LGqgTVb6/view?usp=drive_link)
LINK (https://drive.google.com/file/d/1p2iIQssXTSZ_x52WjkJo-kObWbt7aQYY/view?usp=drive_link)
LINK (https://drive.google.com/file/d/16MIKY9NyS1cOUeCGJq5kfusBeMSUxkjH/view?usp=drive_link)



Reflection Questions:
1. How did the number of images per class affect your model’s accuracy? More images = better accuracy. Species with 250+ images (like Sargassum) got 100% correct. Species with fewer images got only 70-80% accuracy. The model needs enough examples to learn properly.

2. Which plant species were most commonly misclassified and why? Brown seaweeds like Fucus and Kelp got mixed up most often because They look very similar (same color, shape, texture)Poor lighting in some photos made them hard to tell apart

3. How did changing the epochs, batch size, or learning rate affect the training results? Epochs: 50 worked best. 100 caused overfitting (model just memorized).
Batch size: 16 was good. 32 made training faster but less accurate.
Learning rate: Kept at 0.001 (default) because it worked fine

4. What challenges did you encounter during dataset collection and labeling? Hard to find 250+ good photos for every seaweed
Some seaweeds look almost identical easy to mislabel
Backgrounds (rocks, sand) sometimes confused the model
Different lighting made same seaweed look different

5. If you were to improve your model, what specific changes would you make and why?
My model works best when it has lots of good photos to learn from, and it struggles most with brown seaweeds that look alike.




