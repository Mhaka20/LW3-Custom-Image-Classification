# LW3-Custom-Image-Classification Building a Custom Image Classifier with
TensorFlow Using Personal Image Datasets from Google Drive
# Google colab link :https://colab.research.google.com/drive/1MewRVGXtZPgMZB1iF4yX1IxLSZO5r7DW?usp=sharing



<br>
<br>
<br>
<br>


**Part 1: Preparing and Loading Custom Images from Google
Drive**


<img width="1919" height="913" alt="image" src="https://github.com/user-attachments/assets/f4427ac6-dc77-4bf7-942f-6da88725e523" />

<br>
<br>

**Step 2: Upload Dataset to Google Drive**
<img width="1919" height="912" alt="image" src="https://github.com/user-attachments/assets/b8866842-bfad-4dff-b4e8-4d6fe669da3f" />

<br>
<br>

**Step 3: Open Google Colab**
<img width="1909" height="861" alt="image" src="https://github.com/user-attachments/assets/389be0e7-d5c3-4494-a576-4cfd7cd494b1" />

<br>
<br>

**Step 4: Mount Google Drive in Colab**
<img width="1173" height="139" alt="image" src="https://github.com/user-attachments/assets/4fb32371-1104-4aa3-85d6-41df078c88bd" />

<br>
<br>

**Step 5: Define Dataset Path**
<img width="1160" height="148" alt="image" src="https://github.com/user-attachments/assets/c8ed4d6a-a925-4e94-aa3d-6d3bc9615144" />

<br>
<br>

**Step 6: Load Images Using TensorFlow**
<br>
<img width="699" height="548" alt="image" src="https://github.com/user-attachments/assets/65506318-caf7-4b75-84af-2438390a9645" />

<br>
<br>

**Step 7: View Class Names**
<img width="1760" height="117" alt="image" src="https://github.com/user-attachments/assets/800aef1a-0cb7-49b8-9dcc-cdf7e71b50f0" />


<br>
<br>

# Part 2: Training and Evaluating the Image Classification Model

<br>
<br>

**Step 1: Optimize Dataset Performance**

<br>
<img width="1799" height="97" alt="image" src="https://github.com/user-attachments/assets/850c26b8-0428-4e72-8e3d-f7d775ffe768" />

<br>
<br>

**Step 2: Build the CNN Model**
<img width="1796" height="481" alt="image" src="https://github.com/user-attachments/assets/1cca309f-67a1-4a51-affb-87c69a982448" />


<br>
<br>

**Step 3: Compile the Model**
<br>
<img width="728" height="169" alt="image" src="https://github.com/user-attachments/assets/16444de8-468a-4f5a-a397-cffffbdf8d5c" />

<br>
<br>

**Step 4: Train the Model**
<br>
<img width="1797" height="556" alt="image" src="https://github.com/user-attachments/assets/49c81c1c-7b7f-43e9-98f3-34fa40f568f9" />

<br>
<br>

**Step 5: Evaluate Model Performance**
<br>
<img width="1798" height="133" alt="image" src="https://github.com/user-attachments/assets/002792f3-9cd1-405e-ab89-691492f21730" />

<br>
<br>

**Step 6: Test with a New Image**
<br>
<img width="747" height="315" alt="image" src="https://github.com/user-attachments/assets/2037f92c-a9ed-4f6e-8d5d-17aaf84184b5" />


<br>
<br>


# Guide Questions (Student Reflection & Explanation)

**1. Dataset Preparation**

Q: How did you organize your dataset in Google Drive?
I created a main folder ImageDataset and placed each class of images in its own subfolder, which TensorFlow uses as labels.

Q: Why is folder structure important for TensorFlow image loading?
TensorFlow assigns labels based on subfolder names, so a proper structure ensures correct labeling and avoids errors.

**2. Model Training**

Q: What is the role of convolutional layers in image classification?
Convolutional layers extract features like edges and shapes, which are used by the model to classify images.

Q: Why do we split data into training and validation sets?
Training data teaches the model, while validation data checks performance on unseen images to detect overfitting.

**3. Performance Analysis**

Q: What accuracy did your model achieve?
Training accuracy reached ~99%, but validation accuracy stayed around 47%, showing overfitting.

Q: How did the number of images affect the model’s performance?
Having ~250 images per class was enough for training but limited, leading to overfitting and low validation accuracy.

**4. Critical Thinking**

Q: What challenges did you encounter while using your own dataset?
Challenges included varying image quality, slight class imbalance, slow Drive loading, and overfitting.

Q: How can data augmentation improve your model?
It creates variations of images (flip, rotate, zoom) to increase diversity, reduce overfitting, and improve generalization.

**5. Application**

Q: Suggest a real-world application for your trained model.
It can identify plant species from photos for gardening, agriculture, or environmental monitoring.

Q: How can this system be integrated into a mobile or web application?
Use TensorFlow Lite for mobile apps or TensorFlow.js for web apps to make predictions on uploaded images in real-time.



# Part 3: Visualizing Training Results & Detecting Overfitting

**Step 1: Plot Training vs Validation Accuracy and Loss**
<img width="916" height="723" alt="image" src="https://github.com/user-attachments/assets/7106851f-7fb1-4b19-a884-d35c1c5d1773" />

<br>
<br>

# Part 4: Applying Data Augmentation

**Step 1: Create Data Augmentation Layer**
<br>
<img width="350" height="128" alt="image" src="https://github.com/user-attachments/assets/eea66a0e-5b25-45f8-b298-f168fc48785b" />

<br>
<br>


**Step 2: Visualize Augmented Images**
<br>
<img width="631" height="694" alt="image" src="https://github.com/user-attachments/assets/419a1fd4-222f-4397-a748-e7fd36902034" />

<br>
<br>

# Part 5: Reducing Overfitting Using Dropout

**Step 1: Build an improved CNN Model**
<br>
<img width="811" height="449" alt="image" src="https://github.com/user-attachments/assets/b038ef5d-d18e-4259-8ccf-d3cd76150fcc" />

<br>
<br>

# Part 6: Compile and Train the Improved Model

**Step 1: Compile Model**
<br>
<img width="780" height="205" alt="image" src="https://github.com/user-attachments/assets/64fdecca-d3b2-463d-a016-57118a12d46e" />

<br>
<br>

**Step 2: Train Model**
<br>
<img width="1076" height="665" alt="image" src="https://github.com/user-attachments/assets/c5333027-f073-4a87-94e0-c291551fe632" />

<br>
<br>

**Step 3: Visualize Improved Training Results**
<br>
<img width="955" height="752" alt="image" src="https://github.com/user-attachments/assets/6201d814-18d1-48a0-97b5-9df84e865b3e" />


# Part 7: Predict on New Data

<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/fe5220f4-7a2d-429a-8f15-8a5dc16833b0" />

# Part 8: Save and Reuse the Model

**Step 1: Save Model to Google Drive**
<img width="1200" height="544" alt="image" src="https://github.com/user-attachments/assets/767cba04-daee-49a6-bb45-6e1ef2dd42ba" />

 <br>
<br>

**Step 2: Load Saved Model**
 <br>
 <img width="1010" height="180" alt="image" src="https://github.com/user-attachments/assets/e90f26b2-b94d-49bd-bc8f-2bea6776f7db" />



# Guide Questions (Student Explanation & Reflection)


**1. What signs indicated overfitting in your first model?**
Overfitting was indicated by the training accuracy being much higher than the validation accuracy and the training loss continuing to decrease while validation loss fluctuated or stopped improving.

**2. How did data augmentation affect validation accuracy?**
Data augmentation helped slightly improve validation accuracy and made the model more robust by exposing it to varied versions of the training images, though it also slowed down the initial learning.

**3. What is the purpose of dropout layers?**
Dropout layers randomly deactivate neurons during training, which prevents the model from relying too heavily on specific features and reduces overfitting, helping it generalize better to new data.

**4. Why does data augmentation improve generalization?**
Data augmentation creates new variations of images, allowing the model to learn features that are invariant to transformations like rotation, flipping, or zooming, which makes it more capable of handling unseen data.

**5. Compare accuracy before and after improvements.**
Before improvements, validation accuracy was around 44%, but after adding data augmentation and dropout, accuracy increased and the model generalized better, showing higher and more stable validation performance.

**6. Which technique contributed most to improvement?**
Transfer learning or using a pre-trained model typically contributes the most improvement because it allows the model to leverage learned features from large datasets, which is more effective than training a small CNN from scratch.

**7. Why is saving the model important?**
Saving the model preserves the trained weights and architecture so it can be reloaded later without retraining, which is essential for deployment and repeated experiments.

**8. How can this model be deployed in a real-world system?**
This model can be deployed in a mobile or web application to classify images in real-time, for example in plant species identification apps, by loading the saved model and using it to make predictions on new user-uploaded images.
