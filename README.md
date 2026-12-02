# Generative and Explainable AI — Lab Assignments

**Sandeep Prajapati** | Roll No. **23SCSE1180207**

| | |
|---|---|
| **University** | Galgotias University — School of Artificial Intelligence |
| **Course** | Generative and Explainable AI (R1UD702B) |
| **Program** | B.Tech. (AIML), Semester 7, Section 33 |
| **Academic Year** | 2026-27 |
| **Submitted To** | Uppili Raja |
| **Submission** | December 2026 |
| **GitHub Repository** | [https://github.com/simplysandeepp/GenaiLab](https://github.com/simplysandeepp/GenaiLab) |

All 12 notebooks are fully executed — every output, table and plot is saved inside the `.ipynb` files.

## Index

| Lab | Title | Solution Notebook |
|---|---|---|
| 01 | [Data Wrangling & Exploratory Data Analysis](#lab-01) | [`23SCSE1180207_SandeepPrajapati_Lab01_DataWrangling_EDA.ipynb`](23SCSE1180207_SandeepPrajapati_Lab01_DataWrangling_EDA.ipynb) |
| 02 | [Data Wrangling & EDA on the Titanic Dataset](#lab-02) | [`23SCSE1180207_SandeepPrajapati_Lab02_Titanic_EDA.ipynb`](23SCSE1180207_SandeepPrajapati_Lab02_Titanic_EDA.ipynb) |
| 03 | [Data Wrangling & EDA on the Iris Dataset](#lab-03) | [`23SCSE1180207_SandeepPrajapati_Lab03_Iris_EDA.ipynb`](23SCSE1180207_SandeepPrajapati_Lab03_Iris_EDA.ipynb) |
| 04 | [Generative Adversarial Networks (GAN)](#lab-04) | [`23SCSE1180207_SandeepPrajapati_Lab04_Basic_GAN.ipynb`](23SCSE1180207_SandeepPrajapati_Lab04_Basic_GAN.ipynb) |
| 05 | [GAN Architecture and Model Inspection](#lab-05) | [`23SCSE1180207_SandeepPrajapati_Lab05_GAN_Architecture.ipynb`](23SCSE1180207_SandeepPrajapati_Lab05_GAN_Architecture.ipynb) |
| 06 | [GAN Loss Functions and Training Analysis](#lab-06) | [`23SCSE1180207_SandeepPrajapati_Lab06_GAN_Loss_Training.ipynb`](23SCSE1180207_SandeepPrajapati_Lab06_GAN_Loss_Training.ipynb) |
| 07 | [Conditional Generative Adversarial Networks (cGAN)](#lab-07) | [`23SCSE1180207_SandeepPrajapati_Lab07_Conditional_GAN.ipynb`](23SCSE1180207_SandeepPrajapati_Lab07_Conditional_GAN.ipynb) |
| 08 | [StyleGAN and Modern GAN Variants](#lab-08) | [`23SCSE1180207_SandeepPrajapati_Lab08_StyleGAN.ipynb`](23SCSE1180207_SandeepPrajapati_Lab08_StyleGAN.ipynb) |
| 09 | [Diffusion Models (DDPM, Stable Diffusion)](#lab-09) | [`23SCSE1180207_SandeepPrajapati_Lab09_Diffusion_DDPM.ipynb`](23SCSE1180207_SandeepPrajapati_Lab09_Diffusion_DDPM.ipynb) |
| 10 | [LIME for Model Explanation (Text Classification)](#lab-10) | [`23SCSE1180207_SandeepPrajapati_Lab10_LIME_Explanation.ipynb`](23SCSE1180207_SandeepPrajapati_Lab10_LIME_Explanation.ipynb) |
| 11 | [Fine-Tuning a Transformer on a Custom Dataset](#lab-11) | [`23SCSE1180207_SandeepPrajapati_Lab11_FineTuning_Transformer.ipynb`](23SCSE1180207_SandeepPrajapati_Lab11_FineTuning_Transformer.ipynb) |
| 12 | [Text Generation using Pre-trained GPT (HuggingFace)](#lab-12) | [`23SCSE1180207_SandeepPrajapati_Lab12_GPT_TextGeneration.ipynb`](23SCSE1180207_SandeepPrajapati_Lab12_GPT_TextGeneration.ipynb) |

---

## Lab 01

### Data Wrangling & Exploratory Data Analysis

**Topic:** Handling Missing Values, Duplicates and Univariate EDA on a Student Records Dataset

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab01_DataWrangling_EDA.ipynb`](23SCSE1180207_SandeepPrajapati_Lab01_DataWrangling_EDA.ipynb)

#### Question 1: Identify Data Quality Issues   *(3 Marks)*

**Tasks**
1. Identify missing values in the dataset.
2. Display the count of missing values column-wise.
3. Identify duplicate records.

#### Question 2: Handle Missing Values & Duplicates   *(5 Marks)*

**Tasks**
1. Fill missing numerical values using **mean imputation**.
2. Remove duplicate records based on `Student_ID`.
3. Print the final cleaned dataset.

#### Question 3: Univariate EDA   *(2 Marks)*

**Task — Numerical Analysis**
1. Plot a **Histogram of Marks**.
2. Plot a **Boxplot of Age**.


---

## Lab 02

### Data Wrangling & EDA on the Titanic Dataset

**Topic:** Data Quality Assessment, Cleaning, Survival Statistics and Visual EDA of Titanic Passengers

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab02_Titanic_EDA.ipynb`](23SCSE1180207_SandeepPrajapati_Lab02_Titanic_EDA.ipynb)

#### Question 1: Identify Data Quality Issues   *(3 Marks)*

**Tasks**
1. Load the Titanic dataset using Pandas.
2. Display the first 10 and last 5 records.
3. Display the dataset shape, column names and data types.
4. Identify and display column-wise missing values.
5. Check and report duplicate records.

#### Question 2: Handle Missing Values & Duplicates   *(5 Marks)*

**Tasks**
1. Handle missing values in `Age` using mean or median imputation.
2. Handle missing values in `Embarked` using the mode.
3. Remove duplicate records, if any.
4. Calculate: average age, average fare, number of survivors and non-survivors.
5. Find the survival rate for male and female passengers.

#### Question 3: Univariate EDA   *(2 Marks)*

**Task — Numerical Analysis**
1. Plot a histogram of passenger ages.
2. Create a bar chart showing survivors vs. non-survivors.
3. Create a bar chart comparing survival counts by gender.
4. Give two meaningful observations from the plots.


---

## Lab 03

### Data Wrangling & EDA on the Iris Dataset

**Topic:** Data Quality Checks, Statistical Analysis, Group-wise Aggregation and Visual EDA of Iris Flowers

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab03_Iris_EDA.ipynb`](23SCSE1180207_SandeepPrajapati_Lab03_Iris_EDA.ipynb)

#### Question 1: Identify Data Quality Issues   *(3 Marks)*

**Tasks**
1. Load the Iris dataset into a Pandas DataFrame.
2. Display the first 10 records.
3. Display the shape and statistical summary using appropriate Pandas functions.
4. Check the data types of all columns.
5. Identify missing and duplicate records.

#### Question 2: Statistical & Group-wise Analysis   *(5 Marks)*

**Tasks**
1. Calculate the mean, median, minimum and maximum of each numerical feature.
2. Group the dataset according to species.
3. Calculate the average `sepal_length` and `petal_length` for each species.
4. Identify the species having the highest average petal length.
5. Filter and display flowers having `petal_length > 5.0`.

#### Question 3: Univariate EDA   *(2 Marks)*

**Task — Numerical Analysis**
1. Plot a histogram of petal length.
2. Create a boxplot comparing petal length across species.
3. Create a scatter plot of sepal length vs. petal length.
4. Write two meaningful observations based on the visualisations.


---

## Lab 04

### Generative Adversarial Networks (GAN)

**Topic:** Implementing and Training a Basic GAN to Generate Handwritten Digits (MNIST)

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab04_Basic_GAN.ipynb`](23SCSE1180207_SandeepPrajapati_Lab04_Basic_GAN.ipynb)

#### Question 1: Generate Random Noise and Fake Images   *(3 Marks)*

**Tasks**
1. Create a random noise vector using PyTorch with a suitable latent dimension.
2. Define a Generator model that takes the random noise as input and generates a 28 × 28 grayscale image.
3. Generate and display 16 fake images in a 4 × 4 grid.

#### Question 2: Implement and Train a Basic GAN   *(5 Marks)*

**Tasks**
1. Train the Generator and Discriminator using **Binary Cross Entropy (BCELoss)** and the **Adam** optimiser.
2. Train the GAN for **at least 10 epochs**.

#### Question 3: Generate Synthetic Images and Visualize Training   *(2 Marks)*

**Task — Image Generation and Analysis**
1. Display the generated images in a 4 × 4 grid.
2. Plot the Generator and Discriminator loss curves using Matplotlib.


---

## Lab 05

### GAN Architecture and Model Inspection

**Topic:** Implementing, Inspecting and Forward-Pass Testing of Generator and Discriminator Networks

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab05_GAN_Architecture.ipynb`](23SCSE1180207_SandeepPrajapati_Lab05_GAN_Architecture.ipynb)

#### Question 1: Implement and Inspect Generator Architecture   *(3 Marks)*

**Tasks**
1. Create a Generator network using PyTorch with a latent noise vector of size **100** as input.
2. Use suitable layers such as **Linear, ReLU** to transform the noise vector into a 28 × 28 grayscale image.
3. Print the number of trainable parameters in the Generator and display the output tensor shape for a batch of 16 random noise vectors.

#### Question 2: Implement and Test Discriminator Architecture   *(5 Marks)*

**Tasks**
1. Create a Discriminator network that accepts 28 × 28 grayscale images as input and produces a single probability value.
2. Pass a batch of 16 real MNIST images through the Discriminator and display the output tensor shape.
3. Display the Discriminator outputs for both real images and generated images.

#### Question 3: Perform End-to-End GAN Architecture Testing   *(2 Marks)*

**Tasks**
1. Display the input and output shapes at each stage: **Noise → Generator → Generated Image → Discriminator → Output**.
2. Display one batch of generated images in a 4 × 4 grid.


---

## Lab 06

### GAN Loss Functions and Training Analysis

**Topic:** Implementing BCE-based GAN Losses, Monitoring Training and Analysing Stability / Mode Collapse

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab06_GAN_Loss_Training.ipynb`](23SCSE1180207_SandeepPrajapati_Lab06_GAN_Loss_Training.ipynb)

#### Question 1: Implement GAN Loss Functions   *(3 Marks)*

**Tasks**
1. Implement Binary Cross Entropy (BCELoss) in PyTorch for calculating the Discriminator loss for real and generated samples.
2. Calculate the Generator loss using the Discriminator's prediction on generated images.
3. Display the calculated Generator loss and Discriminator loss for a training batch.

#### Question 2: Train GAN and Monitor Losses   *(5 Marks)*

**Tasks**
1. Train the GAN on MNIST for at least 10 epochs using the implemented loss functions.
2. Record the Generator loss and Discriminator loss after each epoch.
3. Plot the Generator loss and Discriminator loss against the number of epochs using Matplotlib.

#### Question 3: Analyse GAN Training Challenges   *(2 Marks)*

**Task — Training Analysis**
1. Use the recorded Generator and Discriminator losses to identify whether the training is stable or unstable.
2. Calculate and display the average Generator and Discriminator loss over the final 3 epochs.


---

## Lab 07

### Conditional Generative Adversarial Networks (cGAN)

**Topic:** Label-Conditioned Generation of Handwritten Digits with a Conditional GAN

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab07_Conditional_GAN.ipynb`](23SCSE1180207_SandeepPrajapati_Lab07_Conditional_GAN.ipynb)

#### Question 1: Implement Conditional GAN Architecture and Loss   *(3 Marks)*

**Tasks**
1. Implement a label-conditioned Generator that combines a noise vector with an embedded class label to produce a digit image belonging to that class.
2. Implement a label-conditioned Discriminator that takes an image together with its class label and predicts real/fake using BCELoss.
3. Display the calculated Generator loss and Discriminator loss for a single conditioned training batch.

#### Question 2: Train Conditional GAN and Monitor Losses   *(5 Marks)*

**Tasks**
1. Train the cGAN on MNIST for at least 10 epochs, conditioning on digit labels 0–9.
2. Record the Generator loss and Discriminator loss after each epoch.
3. Plot the Generator loss and Discriminator loss against the number of epochs using Matplotlib.
4. Generate and display a grid of images for a chosen digit label (e.g. label = 7) after training.

#### Question 3: Analyse Conditional Generation Quality   *(2 Marks)*

**Task — Training Analysis**
1. Use the recorded losses to identify whether training is stable or unstable, and calculate the average loss over the final 3 epochs.
2. Generate samples for at least three different class labels and visually assess whether the Generator produces label-consistent digits.


---

## Lab 08

### StyleGAN and Modern GAN Variants

**Topic:** Mapping Network, AdaIN Style Modulation, Style Mixing and Comparison with a Vanilla GAN

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab08_StyleGAN.ipynb`](23SCSE1180207_SandeepPrajapati_Lab08_StyleGAN.ipynb)

#### Question 1: Implement Style-Based Generator Components   *(3 Marks)*

**Tasks**
1. Implement a Mapping Network that transforms a latent noise vector $z$ into an intermediate latent vector $w$ using a small fully-connected network.
2. Implement an Adaptive Instance Normalization (AdaIN) layer and use it to inject the style vector $w$ into a convolutional synthesis block of the Generator.
3. Display the output shape of the synthesis block and the Discriminator's BCELoss for real and generated samples on a training batch.

#### Question 2: Train the Style-Based GAN and Monitor Losses   *(5 Marks)*

**Tasks**
1. Train the style-based Generator (Mapping Network + AdaIN synthesis blocks) against a standard Discriminator on MNIST for at least 10 epochs.
2. Record the Generator loss and Discriminator loss after each epoch.
3. Plot the Generator loss and Discriminator loss against the number of epochs using Matplotlib.
4. Perform style mixing or latent (w-space) interpolation between two latent vectors and display the resulting sample grid.

#### Question 3: Analyse Style-Based GAN Behaviour   *(2 Marks)*

**Task — Training Analysis**
1. Use the recorded losses to identify whether training is stable or unstable, and calculate the average Generator/Discriminator loss over the final 3 epochs.
2. Compare the diversity/quality of samples from the style-based Generator with a vanilla GAN generator, and note one improvement introduced by modern GAN variants (e.g. WGAN-GP, StyleGAN2) over the vanilla GAN loss formulation.


---

## Lab 09

### Diffusion Models (DDPM, Stable Diffusion)

**Topic:** Forward Noising, Noise-Prediction Training and Reverse Sampling with a DDPM on MNIST

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab09_Diffusion_DDPM.ipynb`](23SCSE1180207_SandeepPrajapati_Lab09_Diffusion_DDPM.ipynb)

#### Question 1: Implement the Diffusion Forward and Reverse Process   *(3 Marks)*

**Tasks**
1. Implement a beta schedule and the forward diffusion process $q(x_t \mid x_0)$ that adds Gaussian noise to an image over $t$ timesteps.
2. Implement a simple noise-prediction network (a small U-Net/CNN) and calculate the training loss as the MSE between the true noise and the predicted noise.
3. Display the noise-prediction loss for a single training batch.

#### Question 2: Train the DDPM and Monitor Losses   *(5 Marks)*

**Tasks**
1. Train the noise-prediction network on MNIST for at least 10 epochs using the forward diffusion process from Q1.
2. Record the average training loss after each epoch.
3. Plot the training loss against the number of epochs using Matplotlib.
4. Implement the reverse sampling loop (denoising from pure noise to an image) and display a grid of generated samples after training.

#### Question 3: Analyse Diffusion Training Behaviour   *(2 Marks)*

**Task — Training Analysis**
1. Use the recorded loss values to identify whether training is stable or unstable, and calculate the average training loss over the final 3 epochs.
2. Compare samples generated at an early epoch versus the final epoch, and briefly note one difference between the trained DDPM and a pretrained text-to-image Stable Diffusion model.


---

## Lab 10

### LIME for Model Explanation (Text Classification)

**Topic:** Explaining a TF-IDF + Logistic Regression Text Classifier with LIME on 20 Newsgroups

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab10_LIME_Explanation.ipynb`](23SCSE1180207_SandeepPrajapati_Lab10_LIME_Explanation.ipynb)

#### Question 1: Train a Text Classifier   *(3 Marks)*

**Tasks**
1. Load the data, display the number of documents per class and print the first 300 characters of one sample document.
2. Build a pipeline of `TfidfVectorizer` and `LogisticRegression`, train it on the training set and report the test accuracy.
3. Display `predict_proba` for three test documents (two correctly classified and one misclassified, if available) together with their true labels.

#### Question 2: Apply LIME and Visualize Local Explanations   *(5 Marks)*

**Tasks**
1. Create a `LimeTextExplainer` with the class names and generate explanations (`num_features = 10`, `num_samples = 1000`) for three test documents.
2. For each explained document, print the predicted class with its probability and a table of the top 5 words pushing towards and away from the predicted class, with their weights.
3. Visualise the explanations of at least two documents as horizontal bar charts (`as_pyplot_figure`) with titles, and show one explanation with the words highlighted in the text.

#### Question 3: Analyse the Explanations   *(2 Marks)*

**Task — Explanation Analysis**
1. Compare the LIME top words for one document with the global logistic-regression coefficients of the same words, and state whether they agree.
2. Run LIME twice on the same document with `num_samples = 200` and `5000`, report whether the top-5 words change, and state two limitations of LIME.


---

## Lab 11

### Fine-Tuning a Transformer on a Custom Dataset

**Topic:** Fine-Tuning DistilBERT for IMDB Sentiment Classification with the HuggingFace Trainer

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab11_FineTuning_Transformer.ipynb`](23SCSE1180207_SandeepPrajapati_Lab11_FineTuning_Transformer.ipynb)

#### Question 1: Prepare the Dataset and Model   *(3 Marks)*

**Tasks**
1. Display the number of samples and class distribution of the training and test subsets (table or bar chart) and print two sample reviews with their labels.
2. Tokenise the data with padding and truncation (`max_length = 128`) and display `input_ids` and `attention_mask` for one example.
3. Load `AutoModelForSequenceClassification` (`num_labels = 2`) and print the total number of parameters and the number of trainable parameters.

#### Question 2: Fine-Tune the Transformer and Evaluate   *(5 Marks)*

**Tasks**
1. Fine-tune for at least 3 epochs with the HuggingFace Trainer (learning rate 2e-5, batch size 16), evaluating on the test subset after every epoch.
2. Record the training loss and validation loss after each epoch and plot both curves.
3. Compute accuracy and F1-score on the test subset and display the confusion matrix.
4. Write five new sentences (positive, negative and one ambiguous) and display the predicted label with confidence.

#### Question 3: Analyse the Fine-Tuned Model   *(2 Marks)*

**Task — Model Analysis**
1. Evaluate the model before fine-tuning (randomly initialised classification head), report its accuracy, and calculate the improvement after fine-tuning.
2. Display three misclassified test examples, give one likely reason for each error, and suggest one way to improve the model.


---

## Lab 12

### Text Generation using Pre-trained GPT (HuggingFace)

**Topic:** Decoding Strategies, Temperature and Prompt Engineering with GPT-2

**Solution:** [`23SCSE1180207_SandeepPrajapati_Lab12_GPT_TextGeneration.ipynb`](23SCSE1180207_SandeepPrajapati_Lab12_GPT_TextGeneration.ipynb)

#### Question 1: Load GPT-2 and Generate Text   *(3 Marks)*

**Tasks**
1. Load the GPT-2 tokenizer and model, then print the vocabulary size and the number of model parameters.
2. Tokenise the first prompt and display the token IDs and the decoded tokens.
3. Generate a 50-token continuation using greedy decoding and display the prompt, the generated text and the number of new tokens.

#### Question 2: Decoding Strategies and Prompt Experiments   *(5 Marks)*

**Tasks**
1. Generate text for all four prompts using greedy, beam search (`num_beams=5, no_repeat_ngram_size=2`) and sampling (`do_sample=True, temperature=0.7, top_k=50, top_p=0.9`); present the outputs in a table.
2. For one prompt, generate outputs at temperature 0.3, 0.7 and 1.2 with the same seed and compare them.
3. Rewrite one prompt in three styles (plain completion, instruction style and few-shot with two examples) and compare.
4. Compute distinct-2 for each generated text and plot the average per decoding strategy as a bar chart.

#### Question 3: Analyse the Generated Text   *(2 Marks)*

**Task — Output Analysis**
1. Using outputs and distinct-2 scores, state which strategy gave the most repetitive and the most diverse text, and which temperature gave the best balance between coherence and creativity.
2. Identify one factual error or incoherent sentence, explain why a language model may produce it, and give one precaution.

---

## How to Run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn torch torchvision lime transformers datasets evaluate accelerate
jupyter notebook
```
Labs 04–09 and 11 train neural networks, so a GPU (Google Colab → Runtime → T4 GPU) or an Apple Silicon (MPS) Mac is recommended. Datasets (MNIST, Titanic, Iris, 20 Newsgroups, IMDB) and pre-trained models (DistilBERT, GPT-2) are downloaded automatically.
