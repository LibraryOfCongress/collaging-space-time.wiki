
# Instance segmentation via EfficientSAM model (Aisaiah's write-up)

A goal of this project was to use emerging technologies. In alignment with this goal, and in addition to using the [Faster R-CNN  model](https://arxiv.org/abs/1506.01497), the [EfficientSAM model](https://arxiv.org/abs/2312.00863) was selected to complete the instance segmentation portion of our workflow. The model was chosen based on its ease of use and popularity within the field of machine learning.

Given the bounding box information from the object detection model, the EfficientSAM model generates a binary mask of an instance (a singular object). To elaborate, the binary mask is a silhouette of the object. While some of the binary masks appeared complete, there were objects whose masks were imperfect, missing features, or contained holes. Before object cutouts could be extracted using the binary masks, [morphological image processing techniques](https://www.cs.auckland.ac.nz/courses/compsci773s1c/lectures/ImageProcessing-html/topic4.html), such as closing, were used to refine the output and contribute to a more complete object cutout.

![image](https://github.com/user-attachments/assets/47edef50-e5e0-49f8-a2bd-d3465c7c656b)

[For further details on the Instance Segmentation process](https://github.com/beefoo/lclabs-jfp24/tree/main/evaluation)

# Ilayda's and Shauna-kay's portions to come.