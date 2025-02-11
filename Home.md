## Problem Statement:
With changing weather conditions, users often struggle to decide what to wear based on the temperature, humidity, and other factors. Additionally, managing a personal wardrobe and selecting clothing combinations can be time-consuming.

To solve this, we need to develop a Weather-Oriented Clothing Recommendation System 

## Technologies you plan to use:

* **Machine Learning Models:**
* **Support Vector Machines (SVM):** Used for multi-class classification to recognize clothing attributes.
* **Latent SVM:** Used for clothing recommendation by learning dependencies between attributes and weather conditions.
* **Deep Learning:**
* **Convolutional Neural Networks (CNN):** Specifically, an AlexNet-based model fine-tuned on the Weather-to-Garment (WoG) dataset to extract features from clothing images.
* **Fully Convolutional Network (FCN)**: Used for semantic segmentation to remove the influence of background in images.
* **Computer Vision Techniques:**
* **Human Body Detection:** Utilized for detecting and extracting clothing from images.
* **Feature Extraction: **CNNs extract 4096-D feature vectors from images for clothing recommendation.
* **Clothing Attribute Recognition:** Uses machine learning techniques to classify clothing based on attributes like color, pattern, material, etc.
* **Dataset & Data Processing:**
* **Weather-to-Garment (WoG) Dataset:** A custom dataset collected from microblogs, containing labeled clothing images tagged with weather categories.
* **Attribute Annotation: **The dataset includes 11 attributes per image annotated by multiple evaluators.
* **Weather Categorization:** Weather conditions are categorized based on the China Meteorological Administration's classification.
* **Evaluation Metrics & Techniques:**
* **Normalized Discounted Cumulative Gain (NDCG):** Used to evaluate the ranking performance of clothing recommendations.
* **Cross-Validation (K-Fold):** Used for optimizing the SVM parameters.
* Pairing Rules Mining: Uses co-occurrence statistics to determine dependencies between clothing attributes.

## Team Member Names:
Shloka, Parth, Riya, Cristian

## Team Leader:
Riya