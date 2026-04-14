# Phishing and Spam Message Detector

A machine learning model that classifies SMS messages as spam (malicious) or ham (legitimate) using natural language processing and a Naive Bayes classifier. Includes an interactive demo where you can paste any message and receive an instant classification.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]([https://colab.research.google.com](https://colab.research.google.com/github/JamesNegri/phishing-spam-detector/blob/main/spam_detector.ipynb))

---

## Why I Built This

I am currently transitioning into cybersecurity, targeting SOC Analyst and IT support roles. I wanted to build something technically meaningful and directly relevant to the work a SOC analyst does every day. Spam and phishing detection is a real problem that security professionals deal with constantly, and understanding how detection models work at a foundational level makes me a better analyst. I know not just that a tool flagged something, but why it did, and why it might miss something.

---

## How I Built This

I built this project step by step using Claude (claude.ai) as a guided learning tool. Rather than having the AI write the code for me, I used it the way I would use a senior colleague or tutor. Claude asked me questions, I reasoned through the concepts, and I wrote the code myself. Every line in this project I can explain, because I arrived at it through my own thinking first.

This approach was intentional. My goal was not to produce a finished project quickly. My goal was to actually understand what I was building and why each decision was made. That distinction matters to me.

---

## How It Works

**Cell 1: Imports**

All necessary libraries are loaded upfront. Pandas handles data manipulation, NLTK provides the stop words list, and scikit-learn provides the vectorizer, model, and evaluation metrics.

**Cell 2: Load Data**

The model is trained on a real SMS spam dataset containing 5,572 messages labeled as either spam or ham. The dataset is loaded directly from a public GitHub repository using Pandas.

**Cell 3: Preprocessing**

Raw text is not useful to a machine learning model. Each message goes through a cleaning pipeline that removes stop words (common words like "the", "a", "is" that carry no signal), converts all text to lowercase so "Call" and "call" are treated as the same word, and strips punctuation so "free!!!" becomes "free". Stop word removal happens before lowercasing and punctuation removal, which preserves the integrity of contractions like "she's" before they get altered.

**Cell 4: Apply Preprocessing**

The cleaning function is applied to every row in the dataset using Pandas, producing a new cleaned_message column alongside the original for comparison.

**Cell 5: Train/Test Split**

The dataset is split 80% for training and 20% for testing. The model never sees the test data during training, which ensures the evaluation reflects how well it generalizes to new messages rather than how well it memorized the training data. This distinction matters in real security contexts where models face threats they have never encountered before.

**Cell 6: TF-IDF Vectorization**

Machine learning models only understand numbers. TF-IDF (Term Frequency-Inverse Document Frequency) converts each message into a row of numerical scores. Words that appear frequently in a specific message but rarely across the whole dataset receive a higher score. This means words like "win" or "call" that appear constantly in spam but rarely in legitimate messages get weighted heavily, while common words that appear everywhere carry little weight. The vectorizer is fit only on training data to prevent data leakage into the test set.

**Cell 7: Train the Model**

A Multinomial Naive Bayes classifier is trained on the TF-IDF matrix. Naive Bayes works by building statistical probability profiles for each label. It learns how likely each word is to appear in spam versus ham, and at prediction time it asks which label makes the combination of words in a new message most probable. Despite its simplicity, Naive Bayes has been a cornerstone of real spam filters for decades.

**Cell 8: Evaluate the Model**

The model is evaluated against the 20% of data it never saw during training using four metrics.

**Cell 9: Interactive Demo**

Paste any message into the input prompt and receive an instant SPAM or HAM classification running through the same pipeline as the trained model.

---

## Results

| Metric | Score |
|---|---|
| Accuracy | 96.86% |
| Precision | 100% |
| Recall | 76.51% |
| F1 Score | 86.69% |

**What these numbers mean in plain English:**

Accuracy means the model correctly classifies about 97 out of every 100 messages. Precision at 100% means every single message the model flagged as spam actually was spam, with zero false positives and no legitimate messages incorrectly blocked. Recall at 76.5% means the model caught about 3 out of every 4 spam messages, with roughly 1 in 4 slipping through undetected.

**Security context:**

Precision and recall represent two different failure modes with different real world consequences. A false positive, meaning a legitimate message flagged as spam, impacts availability, a core principle of the CIA triad, because people cannot access communications they need. A false negative, meaning spam that slips through, can be catastrophic if it is a phishing attempt leading to credential theft, ransomware, or a data breach. This tradeoff is a risk management decision that varies by organization. The current model prioritizes precision, making it conservative about flagging messages. This model is also one layer of defense. In a real security stack, defense in depth means user training, endpoint detection, and network monitoring serve as additional backstops when the filter misses something.

---

## What I Would Improve

The recall score of 76.5% means roughly 1 in 4 spam messages currently slips through. Before accepting that tradeoff I would explore incorporating more training data to give the model more spam examples to learn from, adjusting the decision threshold to make the model more aggressive about flagging suspicious messages, and testing alternative algorithms like Logistic Regression or Random Forest which sometimes outperform Naive Bayes on text classification tasks.

---

## Technologies Used

Python, Pandas, NLTK, scikit-learn, Google Colab

---

## How to Run It

Click the Open in Colab badge at the top of this README, or download the .ipynb file and upload it to colab.research.google.com. No local installation is required. All dependencies are pre-installed in the Colab environment. Run each cell in order from top to bottom. When you reach Cell 9, paste any message into the prompt to test the model yourself.
