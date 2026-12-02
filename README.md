# EXP 5 – COMPARING PROMPTING TECHNIQUES THROUGH ENGINEERING PROBLEM-SOLVING SCENARIOS

## AIM

To compare different prompting techniques and evaluate their effectiveness in solving a real-world engineering problem using AI. The responses are evaluated based on **relevance, accuracy, completeness, clarity, feasibility, and usefulness**.

## AI TOOLS REQUIRED

- ChatGPT
- Google Colab
- Python

---

# EXPERIMENT OVERVIEW

In this experiment, an engineering problem is selected and the same problem is given to an AI system using different prompting techniques.

The responses generated using different prompts are compared based on:

- Relevance
- Accuracy
- Completeness
- Clarity
- Feasibility
- Usefulness

The objective is to analyse how different prompting techniques affect the quality of AI-generated solutions.

---

# PROJECT TITLE

## SMART CROP DISEASE DETECTION USING COMPUTER VISION

---

# PROBLEM STATEMENT

Farmers often identify crop diseases manually by observing the leaves. Manual identification can be time-consuming and may lead to incorrect disease detection.

The proposed system uses **Computer Vision and Machine Learning** to identify crop diseases from leaf images. The system takes an image of a crop leaf as input and predicts whether the leaf is healthy or affected by a particular disease.

---

# SELECTED ENGINEERING SCENARIO

A farmer captures an image of a crop leaf using a smartphone. The image is processed by a computer vision system. A trained machine learning model analyses the image and identifies the possible disease.

### Main Objectives

- Detect crop diseases from leaf images.
- Reduce manual inspection time.
- Improve early disease identification.
- Provide a simple and easy-to-use solution for farmers.
- Support better crop management.

---

# EXPERIMENT PROCEDURE

### STEP 1 – SELECT THE ENGINEERING PROBLEM

The selected engineering problem is **crop disease detection using computer vision**.

### STEP 2 – WRITE THE BASE PROMPT

Create a simple prompt that describes the problem without using advanced prompting techniques.

### STEP 3 – APPLY DIFFERENT PROMPTING TECHNIQUES

The same problem is rewritten using different prompting techniques.

### STEP 4 – RUN EXPERIMENTS

Enter each prompt into ChatGPT and record the generated response.

### STEP 5 – EVALUATE RESPONSES

Compare the responses based on:

- Quality
- Accuracy
- Relevance
- Depth
- Clarity
- Feasibility

### STEP 6 – IDENTIFY THE BEST PROMPT

Select the prompting technique that provides the most useful and complete solution.

---

# 1. BASE / NAÏVE PROMPT

### Prompt

> How can I detect crop diseases using computer vision?

### AI-GENERATED OUTPUT

Crop diseases can be detected using computer vision by collecting leaf images, preprocessing the images, extracting useful features, and training a machine learning or deep learning model. The trained model can then classify new leaf images as healthy or diseased.

### Evaluation

The prompt is simple but does not provide details about the required model, dataset, preprocessing steps, or expected output.

---

# 2. STRAIGHTFORWARD PROMPTING

### Prompt

> Suggest a complete method to detect crop diseases from leaf images using computer vision. Include image preprocessing, model selection, training, testing, and prediction.

### AI-GENERATED OUTPUT

A crop disease detection system can be developed using the following steps:

1. Collect a dataset of healthy and diseased crop leaf images.
2. Resize and normalize the images.
3. Split the dataset into training and testing sets.
4. Use a CNN-based deep learning model for classification.
5. Train the model using the training images.
6. Test the model using unseen images.
7. Calculate accuracy and other performance metrics.
8. Use the trained model to predict diseases from new leaf images.

### Evaluation

The straightforward prompt provides a more focused response than the naïve prompt because it clearly specifies the required steps.

---

# 3. ROLE-BASED / PERSONA PROMPTING

### Prompt

> Act as a Machine Learning Engineer. Design a crop disease detection system using computer vision for farmers. Explain the dataset requirements, preprocessing, model selection, training process, evaluation metrics, and deployment approach in a simple and practical manner.

### AI-GENERATED OUTPUT

As a Machine Learning Engineer, the system should use a labelled crop leaf image dataset containing healthy and diseased images. Images should be resized and normalized before training.

A CNN or transfer learning model such as MobileNet or EfficientNet can be used for classification. The dataset should be divided into training, validation, and testing sets.

The model can be evaluated using accuracy, precision, recall, and F1-score. After successful testing, the model can be deployed as a web or mobile application where farmers upload leaf images for disease prediction.

### Evaluation

Persona prompting produces a more professional and practical solution because the AI is instructed to respond from the perspective of a Machine Learning Engineer.

---

# 4. FEW-SHOT PROMPTING

### Prompt

> Example 1:  
> Input: Leaf image with healthy appearance  
> Output: Healthy leaf
>
> Example 2:  
> Input: Leaf image showing disease symptoms  
> Output: Diseased leaf
>
> Example 3:  
> Input: Leaf image showing fungal infection  
> Output: Fungal disease
>
> Now design a machine learning approach that can classify crop leaf images into healthy and diseased categories.

### AI-GENERATED OUTPUT

A supervised image classification model can be trained using labelled leaf images.

The dataset should contain examples of healthy leaves and different disease categories. The images should be preprocessed and divided into training, validation, and testing sets.

A CNN model can learn visual patterns from the training images and classify new leaf images into the appropriate category.

### Evaluation

Few-shot prompting gives examples to the AI and helps it understand the expected input-output format.

---

# 5. CHAIN-OF-THOUGHT / STEP-BY-STEP PROMPTING

### Prompt

> Explain how to develop a crop disease detection system from beginning to end. Organize the solution into sequential stages: data collection, preprocessing, model development, training, testing, evaluation, and deployment.

### AI-GENERATED OUTPUT

### Step 1 – Data Collection

Collect images of healthy and diseased crop leaves.

### Step 2 – Data Preprocessing

Resize images, normalize pixel values, remove poor-quality images, and apply suitable augmentation techniques.

### Step 3 – Dataset Preparation

Divide the dataset into training, validation, and testing datasets.

### Step 4 – Model Development

Select a CNN or transfer learning model for image classification.

### Step 5 – Training

Train the model using labelled leaf images.

### Step 6 – Testing

Test the trained model using images that were not used during training.

### Step 7 – Evaluation

Evaluate the model using accuracy, precision, recall, and F1-score.

### Step 8 – Deployment

Deploy the model through a web or mobile application where users can upload leaf images for prediction.

### Evaluation

Step-by-step prompting provides a structured solution and is useful for complex engineering problems.

---

# 6. COMPARATIVE PROMPTING

### Prompt

> Compare CNN, MobileNet, and EfficientNet for crop disease detection using leaf images. Compare them based on accuracy, computational requirements, training complexity, and suitability for mobile deployment.

### AI-GENERATED OUTPUT

| Model | Accuracy Potential | Computation | Training Complexity | Mobile Suitability |
|---|---|---|---|---|
| CNN | High | Medium to High | Medium | Medium |
| MobileNet | High | Low | Low | High |
| EfficientNet | Very High | Medium | Medium | High |

### Evaluation

Comparative prompting helps select a suitable model by clearly showing the differences between available approaches.

---

# 7. CONSTRAINT-BASED PROMPTING

### Prompt

> Design a crop disease detection system using computer vision with the following constraints: use a publicly available image dataset, use Python, keep the model lightweight, support mobile deployment, and provide accuracy, precision, recall, and F1-score as evaluation metrics.

### AI-GENERATED OUTPUT

A lightweight transfer learning model such as MobileNet can be selected because it provides good performance with relatively low computational requirements.

The system can be implemented using Python and a publicly available crop leaf dataset. Images can be resized and normalized before training. Data augmentation can improve model generalization.

The final model can be converted into a mobile-compatible format and used in a smartphone application.

### Evaluation

Constraint-based prompting produces a solution that considers practical project requirements and limitations.

---

# COMPARISON OF PROMPTING TECHNIQUES

| Prompting Technique | Clarity | Accuracy | Depth | Feasibility | Usefulness |
|---|---:|---:|---:|---:|---:|
| Naïve Prompt | 3/5 | 3/5 | 2/5 | 3/5 | 3/5 |
| Straightforward | 5/5 | 4/5 | 4/5 | 4/5 | 5/5 |
| Persona | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| Few-Shot | 4/5 | 4/5 | 4/5 | 4/5 | 4/5 |
| Step-by-Step | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| Comparative | 5/5 | 4/5 | 5/5 | 5/5 | 5/5 |
| Constraint-Based | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |

---

# ANALYSIS AND OBSERVATIONS

The experiment shows that the quality of an AI-generated response depends strongly on the clarity and structure of the prompt.

The **naïve prompt** produced a general answer because it contained very little information about the expected solution.

The **straightforward prompt** produced a more focused answer by clearly specifying the required stages.

The **persona prompt** produced an expert-oriented response with practical recommendations.

The **few-shot prompt** helped the AI understand the expected input-output format.

The **step-by-step prompt** generated a structured solution that was easier to follow.

The **comparative prompt** was useful for selecting between different machine learning models.

The **constraint-based prompt** produced a practical solution by considering project limitations such as computational resources and mobile deployment.

---

# DOES A CLEAR PROMPT PROVIDE BETTER RESULTS?

Yes. In this experiment, prompts containing clear instructions, context, constraints, examples, or expected output formats generally produced more relevant and useful responses than the naïve prompt.
