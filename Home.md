Welcome to the APS360_project wiki!

# APS360 Project Introduction

The main goal of this project is to predict or rewind the face on a currently taken photo of a person. This is a process that is either forward, from present to future, or backward, from present to the past. To obtain better accuracy of the result, not just simply resize, add or remove textures from the face, we would like to introduce machine learning to the project. By analyzing various samples of faces, the model learns about facial features that changed or unchanged over time and reflects the characteristics accordingly on the current photo.

## Structures and architectures

* CAAE: proposed by University of Tennessee, contains encoder, decoder and two discriminators
* GAN: a simpler structure involves encoder, decoder and one discriminator