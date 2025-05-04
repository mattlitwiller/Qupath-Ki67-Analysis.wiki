# YOLO Predictions

The YOLO library used to train our custom models allows us to assess the quality of the trained models with a variety of metrics. The version of YOLO selected for this project performs segmentation in addition to object detection. One interesting metric is "Segmentation (Mask F1 score)", where YOLO helps quantify the optimal confidence values in order to strike a good balance between confidence and recall values, where a value 
Figures 6.1-6.3 show the relationship between the confidence threshold and the F1 score for the mask predictions of all models. It shows the threshold around 0.327 gives the best trade-off between precision and recall, leading to the highest F1 score (0.75) for the mask predictions.

![image18](https://github.com/user-attachments/assets/7f6fcbad-1eb1-4cc3-bea6-293a197ba0fe)

Figure 6.1: GC & Mantle F1 Mask Curve

![image10](https://github.com/user-attachments/assets/744180df-e37c-4fbd-a5ee-7015931eec02)

Figure 6.2: LZ & DZ Mask F1 Curve

![image3](https://github.com/user-attachments/assets/f7c5fb11-635f-4a1b-ae65-48164181e875)

Figure 6.3: Tonsil & Appendix Mask F1 Curve

![image26](https://github.com/user-attachments/assets/c7d5d73d-b1d3-4175-96df-7d32f692da62)

Figure 7.1: GC & Mantle Precision-Recall Curves

![image2](https://github.com/user-attachments/assets/7ce40ca8-770e-4643-9eb1-3faf51037beb)

Figure 7.2: LZ & DZ Precision-Recall Curves

![image20](https://github.com/user-attachments/assets/8159f2d3-e053-4686-ad36-33041382a0b2)

Figure 7.3: Tonsil & Appendix Precision-Recall Curves

Figures 7.1-7.3 show the precision-recall curve which shows trade-off between precision and recall for the mask predictions. The curve starts at high precision when recall is low, which means the model is highly accurate but it can only identify a small amount of the regions in question. As recall increases, precision gradually declines and eventually reaches a point where all models struggle to maintain accuracy. These figures help inform us about what confidence thresholds to set for the model when performing predictions outside of the training dataset.
Figures 8.1-8.3 show the confusion matrix of the models. It gives a detailed view of how well the model performs in terms of correctly and incorrectly classifying the testing instances. The GC model is extremely accurate (91%) in identifying GCs, with 267 true positives in figure 8.1. There are some false positives (34 instances), where background areas are misclassified as GCs. As for the mantle, accuracy drops significantly as bounding this region is quite difficult. 

![image23](https://github.com/user-attachments/assets/d0c7122c-4aee-4c6d-9ed3-098548c5fbb9)

Figure 8.1: GC & Mantle Confusion Matrix

![image27](https://github.com/user-attachments/assets/c5b9e95b-fdd1-4688-af45-840adf8fb856)

Figure 8.2: LZ & DZ Confusion Matrix

![image9](https://github.com/user-attachments/assets/21b31b8f-f25b-4052-bed9-b696209276e5)

Figure 8.3: Tonsil & Appendix Confusion Matrix

The performance of the detection models was evaluated using several key metrics. The model achieved a Mean Precision of 0.8867, indicating that 88.67% of the positive identifications were correct. The Mean Recall was 0.6573, reflecting the model's ability to identify 65.73% of the actual positive cases. Additionally, the F1-Score was calculated to be 0.7550, providing a balanced measure of the model's precision and recall. These metrics collectively demonstrate the effectiveness of the model in accurately detecting relevant features within the dataset.
Figures 9.1-9.3 show three example subsets of ground truth comparisons with the predicted segmentations. Top shows ground truth annotations for 4x4 tiles, and bottom shows the predictions of the trained models over these same tiles. Each label is made up of a bounding box and a segmentation mask. Each prediction also has a confidence score, such as "germinal_center 0.9," indicating the model's confidence in that prediction. 

![image12](https://github.com/user-attachments/assets/cf204738-385c-4706-ae99-6772f41a6a29)
![image21](https://github.com/user-attachments/assets/1e05361a-f761-4ade-a533-b5a3721fe65e)

Figure 9.1: GC & Mantle Ground Truth vs. Predictions

![image22](https://github.com/user-attachments/assets/a6cea5c0-2446-44ff-aeec-8fb251a57460)
![image24](https://github.com/user-attachments/assets/8c3a3475-a9bf-4b36-9ac4-40edbda0502c)

Figure 9.2: LZ & DZ Ground Truth vs. Predictions

![image17](https://github.com/user-attachments/assets/c61b3ac2-702b-4ec2-b091-ec8b553542e8)
![image25](https://github.com/user-attachments/assets/1e0e8aff-45d8-46ed-be6c-8ee36f4c1db0)

Figure 9.3: Tonsil & Appendix Ground Truth vs. Predictions

Figure 10.1-10.4 shows the model predictions on a single new slide after post-processing within QuPath. The results are very accurate and take only a few minutes to produce from start to finish.

![image1](https://github.com/user-attachments/assets/7a322c37-7c41-4ede-bb2b-9d280f5e3cf7)

Figure 10.1: Reference Image for Ki-67 Slide

![image28](https://github.com/user-attachments/assets/aac62c60-c920-499f-afff-b2b86b7f775c)

Figure 10.2: GC & Mantle Annotation Predictions on Ki-67 Slide

![image11](https://github.com/user-attachments/assets/85906f12-9d32-484f-b36a-efadb9b92e22)

Figure 10.3: LZ & DZ Annotation Predictions on Ki-67 Slide

![image19](https://github.com/user-attachments/assets/a0155b51-a19b-46d9-8c78-66ef792ee071)

Figure 10.4: Tonsil & Appendix Annotation Predictions on Ki-67 Slide

# Cell Segmentation
Figures 11.1-11.2 show one example result of cell segmentation with InstanSeg, and cell classification performed with a Groovy script on the InstanSeg-detected cells. The positive cells were classified in red and negative cells in blue.

![image6](https://github.com/user-attachments/assets/835021d4-3e03-4646-886a-5e5f3699ca97)

Figure 11.1: Zoomed-Out Reference Image

![image15](https://github.com/user-attachments/assets/fe34bcfb-336b-4d9d-81ee-5ae5d0130644)
![image5](https://github.com/user-attachments/assets/1517d13a-d440-4ef6-b779-574d18a52d9e)

Figure 11.2: Zoomed-In GC & Mantle Cell Classification - Outlined (left) vs. Filled (right)

# Cell Data

Figure 12 shows the DAB value average for each slide in the dataset provided by both hospitals. Each point represents one slide. Each slide is represented at most three times: once for the LZ region, and once for the DZ region, and once for the mantle region. 
Figure 13 shows the cell positivity within each region in a slide, using a DAB threshold of 0.15. In a similar fashion to figure 12, each point represents one slide. 

![image14](https://github.com/user-attachments/assets/d3d6b336-7ad9-4cc0-b968-06f439d446ad)

Figure 12: DAB Mean by Region and Hospital

![image13](https://github.com/user-attachments/assets/39055c7e-a40e-4aeb-b78a-fbd2321b9c37)

Figure 13: Positivity by Slide Regions for values across hospitals and regions
