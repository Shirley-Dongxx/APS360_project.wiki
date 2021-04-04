# Leave some of the notes here if related to the project

## Data preprocessing

* The actual Wikipedia image dataset contains more than 60 thousand images which would be a huge burden for training. We decided to use only the first 20 minisets and a total of 12000+ images to reduce training time
* The dataset provider actually offers a set of images that have been cropped with a 40% face margin. We will directly use this dataset to save time.
* Many of the images obtained from the dataset are invalid. Some of them are broken during the unzip process, some of them contain no face or more than one face without a clear indication of which face is recorded as the label. 
* Since we are using the celebrity dataset, the actual age distribution of the images is biased since there are few images of kids with age ranging from 0-10
* The originally proposed dataset has a fatal issue relating to the alignment of faces. The eyes, noses and mouths of the portrayed celebrity are not on the same line, making the learned features a mixture of organs.
* For better training, we decided to invest another set of facial images, the "UTKFace aligned & cropped" dataset. Within this set, the data are more evenly distributed among different age labels and the organs are aligned with the same line. The original Wiki dataset will be used for testing purposes.

## CAAE Architecture

* The convoluted architecture contains multiple layers and a large number of weights. The training time for one epoch usually lasts more than 10 minutes making the training process time exhaustive.
* The structure has a clear change to the input image but the change in ages is not significant. The regression has a better performance than progression since we have more images within the lower age range.
* After adjusting the number of images within each label set, the actual realization of progression and regression is much better than before.

## GAN Architecture

* Have started building both a simple GAN and a CycleGAN. The CycleGAN structure seems to be complicated and takes a large portion of the memory. Keeping running out of CUDA memory.TAT
* The results generated from GAN are much clearer than CAAE. But the images have minor differences from the input, some of the wrinkles are deepening but only limited to a number of images.

## Other events