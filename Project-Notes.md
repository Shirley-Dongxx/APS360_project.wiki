# Leave some of the notes here if related to the project

## Data preprocessing

* The actual Wikipedia image dataset contains more than 60 thousand images which would be a huge burden for training. We decided to use only the first 20 minisets and a total of 12000+ images to reduce training time
* The dataset provider actually offers a set of images that have been cropped with a 40% face margin. We will directly use this dataset to save time.
* Many of the images obtained from the dataset are invalid. Some of them are broken during the unzip process, some of them contain no face or more than one face without a clear indication of which face is recorded as the label. 
* Since we are using the celebrity dataset, the actual age distribution of the images is biased since there are few images of kids with age ranging from 0-10

## CAAE Architecture

## GAN Architecture

## Other events