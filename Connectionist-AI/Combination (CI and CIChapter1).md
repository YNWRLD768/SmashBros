## Contents

1. [Chapter 1: What Is Artificial Intelligence (AI)?](#chapter-1-what-is-artificial-intelligence-ai)
   - [AI Technologies Include](#ai-technologies-include)
   - [Fundamental Components of AI](#fundamental-components-of-ai)
   - [Types of AI by Capability](#types-of-ai-by-capability)
   - [Types of AI by Functionality](#types-of-ai-by-functionality)
   - [Stages of LLM Training](#stages-of-llm-training)
2. [Chapter 2: Machine Learning Methods](#chapter-2-machine-learning-methods)
   - [Supervised Learning](#supervised-learning)
   - [Unsupervised Learning](#unsupervised-learning)
3. [Chapter 3: Machine Learning, Deep Learning, and Neural Networks](#chapter-3-machine-learning-deep-learning-and-neural-networks)
   - [Deep Learning and Key Subfields](#deep-learning-and-key-subfields)
   - [Neural Networks](#neural-networks)
4. [Chapter 4: Connectionist AI — Learning Patterns from Examples](#chapter-4-connectionist-ai--learning-patterns-from-examples)
   - [1. Chapter Introduction: The Harbor-17 Images](#1-chapter-introduction-the-harbor-17-images)
   - [2. What Is Connectionist AI?](#2-what-is-connectionist-ai)
   - [3. Artificial Neurons](#3-artificial-neurons)
   - [4. Neural Network Structure](#4-neural-network-structure)
   - [5. Training Versus Inference](#5-training-versus-inference)
   - [6. How Data Structures Connect to Neural Networks](#6-how-data-structures-connect-to-neural-networks)
   - [7. Prediction Errors and Limitations](#7-prediction-errors-and-limitations)
   - [8. Activity B: Evaluate an AI Lead](#8-activity-b-evaluate-an-ai-lead)
   - [9. End-of-Chapter Review](#9-end-of-chapter-review)
   - [10. References](#10-references)
   
# Chapter 1: What Is Artificial Intelligence (AI)?

Artificial intelligence (AI) is technology that enables computers and machines to simulate human learning, comprehension, problem solving, decision making, creativity, and autonomy.

Applications and devices equipped with AI can see and identify objects. They can understand and respond to human language. They can learn from new information and experience. They can make detailed recommendations to users and experts. They can act independently, replacing the need for human intelligence or intervention (a classic example being a self-driving car).

Most AI researchers, practitioners, and AI-related headlines focus heavily on breakthroughs in generative AI (gen AI), a technology that can create original text, images, video, and other content. To fully understand generative AI, it helps to first understand the technologies on which generative AI tools are built: machine learning (ML) and deep learning.

We have all used AI and seen how powerful it can be, but do we really know what it consists of? Below, we will break down the core ideas behind it.

## AI Technologies Include

- Autonomous vehicles
- Biometrics
- Chatbots
- Facial and voice recognition
- Image generation
- Digital assistants
- Generative AI tools
- GPS navigation
- Personalized marketing, and many more

![AI applications thumbnail](../assets/mmexport1792743985589.jpg)

## Fundamental Components of AI

- **Data:** AI systems learn and make decisions based on data, and they require large quantities of information to train effectively, especially for machine learning (ML) models.
- **Algorithms:** Algorithms are the sets of rules or procedures AI systems use to process data and make decisions. Machine learning algorithms, for instance, learn and make predictions and decisions without explicit programming.
- **Computing Power:** AI algorithms often need significant computing resources to process large quantities of data and run complex calculations.

As we have seen above, AI needs data to learn and make decisions or answer prompts. There are multiple ways to train AI, and we will look at the main approaches below. First, it helps to see what training AI actually means by comparing how an AI learns with how a child learns:

| AI | A Child |
| --- | --- |
| *Given a massive amount of data to recognize patterns and remember* | *Exposed to an environment of people, language, and materials* |
| *Adjusts parameters based on performance and error feedback* | *Given feedback and reinforcement as they learn what works* |

Modern large language models (LLMs), such as ChatGPT, use reinforcement learning from human feedback (RLHF) to train a reward model, which is then used to guide the language model.

In short, we try to shape an untrained model's parameters using human preference signals (for example, which image looks more like a cat, or which response is more helpful and polite). This automates and scales feedback to train large models closer to what people intend.

AI training is the computational process of teaching an AI model to recognize patterns and logic within data. It transforms raw information—like text, code, or images—into learned representations, enabling the AI to perform tasks it was not explicitly programmed for, such as reasoning, problem solving, and content generation.

### Types of AI by Capability

AI models vary in capability, and researchers often classify them into three levels:

#### 1. Narrow AI (Weak AI)

Narrow AI, or Artificial Narrow Intelligence (ANI), refers to systems designed to perform specific tasks or solve particular problems within a defined scope—they cannot think or make decisions outside those boundaries. Unlike humans, who can transfer intelligence across many different situations, Narrow AI operates under set constraints without general cognitive abilities.

A familiar example is a recommendation system that suggests videos you might want to watch.

#### 2. General AI (Strong AI)

Unlike Narrow AI, Artificial General Intelligence (AGI) would possess the ability to reason and apply knowledge across a wide range of unfamiliar tasks and situations.

General AI is still a theoretical concept and has not been built yet.

#### 3. Superintelligent AI

Superintelligence describes a level of intelligence that surpasses human intelligence across most domains and complex problems.

This category is also hypothetical.

### Types of AI by Functionality

We can also classify AI based on how it handles memory and interaction:

#### 1. Reactive Machines

Reactive machines are the most basic form of AI. These systems respond to specific inputs with predetermined outputs without storing past experiences or learning from history over time. They react in real time, making them useful for straightforward tasks.

Search and retrieval systems in simple form are a common example.

#### 2. Limited Memory AI

Unlike reactive machines, limited memory AI can store and use recent information or past data to make decisions and improve over time.

Self-driving cars fall into this category as they track nearby vehicles, lane lines, and recent movement.

#### 3. Theory of Mind AI

Theory of Mind AI is a research area aimed at understanding human cues, intentions, and emotions.

For example, if someone yells at a navigation app out of frustration, it still gives standard routing instructions rather than offering emotional support, though conversational systems continue to improve in tone and context awareness.

#### 4. Self-Aware AI

Self-aware AI is a hypothetical stage often seen in science fiction in which a system possesses consciousness and self-awareness.

### Stages of LLM Training

Training modern AI models—especially large language models—typically involves three main stages:

#### 1. Pre-Training Phase

Pre-training is the initial, large-scale learning phase in which a model is trained on massive, general-purpose datasets—such as text, images, audio, or video—to learn broad patterns and representations. This phase relies heavily on machine learning techniques and distributed computing systems.

At this stage, the AI builds foundational capabilities, such as understanding language patterns, recognizing visual features, and spotting relationships in data. It is resource-intensive and typically done once to create a general base model.

A core capability developed here is next-token prediction, where the model predicts the next token (word piece or character) in a sequence.

#### 2. Post-Training Phase

Post-training is the refinement stage where a pre-trained model is adapted for specific tasks, behaviors, or domains through techniques like fine-tuning and instruction tuning.

During post-training, the model is trained on targeted examples and prompts to improve instruction following, domain terminology (such as healthcare, law, or finance), and safety alignment.

If pre-training is like building broad foundational knowledge, post-training is more like specialized job training.

#### 3. Reinforcement Learning from Human Feedback (RLHF)

In RLHF, human reviewers rank different model responses. A reward model learns from these rankings to score outputs, helping guide the model toward responses that are more accurate, helpful, and safe.

---

# Chapter 2: Machine Learning Methods

When training AI models, there are several major machine learning paradigms. Below is a look at supervised learning and unsupervised learning.

## Supervised Learning

Supervised learning is a machine learning technique where an algorithm is trained on **labeled data**—examples that pair an input with a known target output or label (much like a flashcard that pairs a picture with its name).

The model learns a mapping from inputs $x$ to outputs $y$, often written as $y = f(x)$. During training, it compares its predictions against the ground-truth labels and adjusts its internal parameters to reduce error. Once trained, it uses those learned patterns to predict outputs on new, unseen data—a capability called **generalization**.

### Main Types of Supervised Learning

#### 1. Classification

Classification predicts discrete category labels (such as "spam" vs. "not spam," or "cat" vs. "dog").

- **Binary classification** chooses between two classes (for example, yes/no or pass/fail).
- **Multi-class classification** chooses among three or more classes (for example, identifying vehicle types).

Common uses include spam detection, image recognition, and automated sorting.

#### 2. Regression

Regression models relationships between input variables and a **continuous numerical output**—predicting a quantity or value rather than a discrete category.

Examples include estimating house prices, temperatures, or salaries.

### Common Supervised Learning Algorithms

#### 1. Linear and Logistic Regression

- **Linear regression** models a continuous numerical output using a linear relationship (such as a straight line in two dimensions).
- **Logistic regression** is used for classification tasks (commonly binary) and outputs probabilities mapped along an S-shaped (sigmoid) curve.

#### 2. Decision Trees and Random Forests

A **decision tree** is a single tree-like model that splits data based on feature thresholds until it reaches a leaf node with a prediction. Decision trees are easy to visualize and interpret, though a single deep tree can easily overfit the training data.

![Decision tree diagram](../assets/Drawn/Connectionist%20AI/01.png)

A **random forest** is an ensemble of many decision trees trained together and combined (for example, by majority vote or averaging). Instead of relying on one tree, it aggregates predictions across many trees to improve generalization and reduce overfitting.

![Random forest diagram](../assets/Drawn/Connectionist%20AI/02.png)

- **Bootstrapping (Bagging):** Each tree is trained on a random sample of rows drawn with replacement from the training dataset.
- **Feature Randomness:** When splitting a node, each tree considers only a random subset of features rather than every feature.

#### 3. Support Vector Machines (SVMs)

An SVM separates classes of data in a feature space by finding a decision boundary (a **hyperplane**—a line in 2D, a plane in 3D, or a higher-dimensional boundary) that maximizes the gap between classes.

- **Hyperplane:** The decision boundary that divides classes in feature space.
- **Support Vectors:** The data points closest to the hyperplane; moving or removing them can shift the boundary.
- **Margin:** The distance between the hyperplane and the nearest support vectors. SVMs aim for a wide margin to help the model generalize to unseen data.

#### 4. K-Nearest Neighbors (KNN)

KNN is a distance-based algorithm that assumes similar data points sit close together in feature space. To make a prediction for a new point, it measures distance to stored training examples, finds the $k$ nearest neighbors, and combines their labels (such as taking a majority vote).

![K-nearest neighbors example](<../assets/images (1).png>)

#### 5. Gradient Boosting

Gradient boosting builds an ensemble of weak models (often small decision trees) sequentially, where each new model is trained to correct errors (such as residual errors) left by the previous models combined.

## Unsupervised Learning

Unsupervised learning finds patterns, groupings, or structure in **unlabeled data** without predefined target labels.

Instead of comparing predictions to answer keys, the algorithm analyzes feature similarities, distances, or distributions in the dataset itself.

### Common Unsupervised Learning Techniques

#### 1. Clustering

Clustering groups similar data points together into clusters so items within a cluster are more similar to each other than to items in other clusters.

It is useful for exploring data structure and segmenting items when labels are not available.

![Clustering data example](../assets/Clustering_Data.png)

#### 2. Association Rule Learning

Association learning discovers "if-then" relationships or co-occurrence patterns in large datasets—for example, noticing that customers who buy a certain item frequently buy another related item as well.

![Association-based learning example](../assets/mmexport1792743999844.jpg)

Recommendation and retail systems often use co-occurrence patterns to suggest related items based on what a user is currently viewing or buying.

#### 3. Dimensionality Reduction

Dimensionality reduction reduces the number of input features (variables) in a dataset while preserving as much useful information as possible.

It can reduce noise, lower storage and computation costs, make high-dimensional data easier to visualize, and help spot unusual points or anomalies.

![Dimensionality reduction illustration](../assets/lda.jpeg)

While unsupervised learning can uncover useful structure without manual labeling, models can still pick up noisy patterns or spurious correlations in the data if not evaluated carefully.

---

# Chapter 3: Machine Learning, Deep Learning, and Neural Networks

One helpful way to view AI is as a set of overlapping and nested concepts developed over decades: AI as the broad goal of smart behavior in machines, **machine learning** as learning patterns from data rather than hard-coding every rule, and **deep learning** as machine learning using multi-layered neural networks.

The core idea of machine learning is that training a model on representative data allows it to **generalize**—making accurate predictions or decisions on new data it encounters in real-world use. Once a model is trained and deployed to run on new inputs, that operational step is called **inference**.

## Deep Learning and Key Subfields

### Deep Learning

Deep learning is a specialized branch of machine learning that uses **artificial neural networks with multiple layers** ("deep" refers to having multiple hidden layers) to learn hierarchical representations directly from data, often reducing the need for manual feature engineering on complex inputs like images, audio, and text.

### Natural Language Processing (NLP)

Natural language processing focuses on helping computers process, understand, analyze, and generate human language—enabling tasks like translation, text classification, summarization, and conversational assistants.

![Smart speaker / voice assistant](../assets/smartspeakers-2048px-echospot.jpg)

## Neural Networks

An **artificial neural network** is a model made of interconnected units called **neurons** arranged in layers that transform numerical inputs into outputs using learned **weights** and **biases**.

![Neural network diagram](../assets/62dc0501-8dda-4bd7-9ba9-fa1a9b8c7cb4-l.jpg)

Neural networks take loose inspiration from biological nervous systems, where connected neurons pass signals, though artificial neurons are mathematical functions rather than biological cells.

In a simplified text example like spam filtering, an email's features (such as word counts or token patterns) pass through layers of neurons. Early layers can pick up basic word signals, while deeper layers combine them into higher-level patterns that help score whether a message looks like spam or legitimate mail.

### Weights and Biases

- **Weights:** Numerical multipliers that control how strongly an input or connection affects a neuron's weighted sum.
- **Biases:** Additional parameters that shift a neuron's activation threshold, allowing it to activate more or less easily.

![Weights illustration](../assets/0_8whNUtmL6VIueydp.png)

![Biases illustration](../assets/68d15da9135586b01fd081ef_ee4f3802.png)

During training, the network adjusts its weights and biases to reduce prediction errors. Because models learn complex numerical combinations across many parameters, their internal decisions can sometimes be hard to interpret—even when they perform well on a task.

### Network Layers

- **Input Layer:** Receives the initial numerical features representing the input data.
- **Hidden Layers:** Intermediate layers of neurons between the input and output layers that transform representations step by step.
- **Output Layer:** Produces the network's final output (such as a class score or prediction).

Adding more layers and parameters increases model capacity—allowing networks to learn more complex functions—but also increases compute requirements and the risk of overfitting if data or regularization is insufficient.

### Core Training Steps

Training a neural network typically repeats three core steps across batches of data:

#### 1. Forward Propagation

Input data moves forward from the input layer, through hidden layers, to the output layer:

1. **Weighted Sum (Linear Step):** Each neuron multiplies its inputs by their weights, sums them, and adds a bias.
2. **Activation Function:** A function—such as **ReLU**, **Sigmoid**, or **Tanh**—transforms the sum, introducing non-linearity so the network can learn complex patterns rather than only linear combinations.

| Activation Function | Typical Behavior |
| --- | --- |
| **ReLU** | Outputs $x$ if $x > 0$, and $0$ otherwise; fast and widely used in hidden layers. |
| **Sigmoid** | Squashes real values smoothly into $(0, 1)$, useful for probabilities or binary outputs. |
| **Tanh** | Squashes real values smoothly into $(-1, 1)$, centered around zero. |

#### 2. Loss Calculation

A **loss function** (or cost function) measures how far the network's predicted output ($\hat{y}$) is from the true target output ($y$). Training aims to minimize this loss.

#### 3. Backpropagation

**Backpropagation** uses calculus (the chain rule) to propagate error signals backward through the network from the output layer toward the input layer, computing gradients so an optimizer (like gradient descent) can update weights and biases to lower the loss.

### Common Neural Network Architectures

- **Convolutional Neural Networks (CNNs):** Designed for grid-structured data like images, using convolutional filters to detect local features (edges, textures, shapes) and build higher-level visual representations.
- **Recurrent Neural Networks (RNNs):** Designed for sequential data, using recurrent connections to carry information across steps in a sequence.
- **Transformers:** A modern sequence architecture that uses self-attention mechanisms to model relationships across tokens in parallel, forming the backbone of most modern LLMs.

### How Deep Learning Scales in Practice

- **Hierarchical Feature Learning:** Lower layers capture simple, local features, while deeper layers combine them into more abstract concepts.
- **Hardware Acceleration:** Training deep networks requires massive numbers of matrix and tensor operations, so **GPUs** and specialized AI accelerators are widely used to run parallel computations much faster than standard CPUs alone.

---

# Chapter 4: Connectionist AI — Learning Patterns from Examples

**Where this chapter fits.** In the data structures and algorithms material, we saw how to **organize** records and **search** or traverse them efficiently. This chapter asks a different question: what happens when a computer **learns a pattern** from examples to make a prediction, and how should a human analyst treat that output?

> **Central question:** How can analysts organize case information, search it efficiently, and assess patterns identified by AI without mistaking predictions for verified evidence?

## Contents

1. [Chapter Introduction: The Harbor-17 Images](#1-chapter-introduction-the-harbor-17-images)
2. [What Is Connectionist AI?](#2-what-is-connectionist-ai)
3. [Artificial Neurons](#3-artificial-neurons)
4. [Neural Network Structure](#4-neural-network-structure)
5. [Training Versus Inference](#5-training-versus-inference)
6. [How Data Structures Connect to Neural Networks](#6-how-data-structures-connect-to-neural-networks)
7. [Prediction Errors and Limitations](#7-prediction-errors-and-limitations)
8. [Activity B: Evaluate an AI Lead](#8-activity-b-evaluate-an-ai-lead)
9. [End-of-Chapter Review](#9-end-of-chapter-review)
10. [References](#10-references)

---

## 1. Chapter Introduction: The Harbor-17 Images

In a fictional FBI field office, an analyst receives an AI-prioritized image list and must decide what its scores actually mean.

Imagine a fictional case called **Harbor-17**. Analysts have collected 40,000 photographs from roadside cameras near an invented warehouse district. Someone has asked: *"Which of these images show a truck?"*

Using data structures like a hash table keyed by image ID helps organize and retrieve records quickly once you know which ID you want. But organizing 40,000 images does not tell us what is inside each photo. Reviewing all 40,000 by hand would be slow, so a classifier could help **prioritize** images for human review.

One option is to write fixed rules by hand: *"If the vehicle is longer than 6 meters and has a boxy rear, call it a truck."* That works for some vehicles and misses others—pickup trucks can be short, and delivery vans can have boxy rears. Real-world vehicles often break simple hand-written rules.

Another option is to train a model on many examples labeled **"truck"** or **"not truck"** so it **learns patterns from examples** rather than relying solely on hand-crafted rules. That is the core idea of **connectionist AI**.

Even when a model works well, its output is a prediction—not established proof. A result like **"truck, score 0.88"** is a signal to investigate, not a verified fact. The rest of this chapter shows how neural predictions are computed, where errors come from, and why human verification is essential.

**Learning goals.** After this chapter, you should be able to explain:

- What connectionist AI is and how it differs from fixed-rule programs
- How artificial neurons and layers produce a prediction, including a small calculation
- The difference between training and inference
- How arrays and matrices store inputs and weights
- What false positives and false negatives are, and how unrepresentative training data causes errors
- Why a model prediction is a lead to check, not verified evidence

---

## 2. What Is Connectionist AI?

**Connectionist AI** is an approach in which a system learns patterns using many simple numerical units—called **artificial neurons**—connected in networks. Much of what the model learns is stored in numerical **weights** and other parameters rather than explicit if-then rules written by hand.

The approach is **loosely inspired** by biological neural networks, where connected cells pass signals. In practice, an artificial neuron is a mathematical function applied to numbers, not a biological cell.

### Fixed Rules Versus Learned Patterns

| Aspect | Fixed-Rule Program | Connectionist (Neural Network) Program |
| --- | --- | --- |
| Where decision rules come from | Explicitly written by a programmer | Learned as parameter values from training examples |
| Harbor-17 example | `if length > 6 m and boxy_rear: "truck"` | A model trained on labeled vehicle examples |
| Strength | Transparent and easy to trace step by step | Can capture complex patterns hard to write as explicit rules |
| Limitation | Breaks on edge cases the author did not code for | Can be hard to interpret and may fail on data unlike its training set |

### Neural Networks Still Rely on Algorithms

A neural network is not magic. Formally, the **neural network is a model** (a parameterized mathematical structure), while **algorithms** are the procedures used to train its parameters and compute predictions. Programmers define the architecture and training/inference algorithms, and training adjusts numerical parameters such as weights.

> **Check yourself.** A colleague says, *"Neural networks do not use algorithms because they learn their own rules."*  
> **Answer:** Incorrect. Algorithms run the training updates and forward calculations. Training learns parameter values within a defined model and algorithm; it does not replace programmed computation.

---

## 3. Artificial Neurons

### Parts of an Artificial Neuron

An **artificial neuron** takes numerical inputs, combines them, and produces an output value:

- **Input / Feature:** A numerical value describing an aspect of the example (for instance, a score from $0$ to $1$ for how boxy the rear of a vehicle looks). Here we use two pre-computed toy features for simple arithmetic; real vision models learn features from raw pixel data.
- **Weight:** A number controlling how much an input influences the neuron's combined value. In a simple threshold setup, a larger positive weight pushes the combined value higher when the input is positive, while a negative weight lowers it.
- **Weighted Sum:** The sum obtained by multiplying each input by its corresponding weight and adding the products together.
- **Activation:** A rule or function that converts the weighted sum into the neuron's output. In this toy example, we use a step **threshold**: output $1$ if the weighted sum is at least the threshold, and $0$ otherwise.

### Worked Example: Single Threshold Neuron

Suppose a single neuron outputs $1$ ("truck-like") or $0$ ("not truck-like") using two inputs:

- $x_1$ = boxy-rear score ($0$ to $1$)
- $x_2$ = relative size score ($0$ to $1$)

Suppose the weights are $w_1 = 2$ and $w_2 = 1$, and the threshold is $1.5$ (all toy values for illustration).

**Image A:** $x_1 = 0.8$, $x_2 = 0.6$

$$\text{weighted sum} = (2 \times 0.8) + (1 \times 0.6) = 1.6 + 0.6 = 2.2$$

Since $2.2 \ge 1.5$, the neuron outputs **$1$ ("truck-like")**.

**Image B:** $x_1 = 0.2$, $x_2 = 0.3$

$$\text{weighted sum} = (2 \times 0.2) + (1 \times 0.3) = 0.4 + 0.3 = 0.7$$

Since $0.7 < 1.5$, the neuron outputs **$0$ ("not truck-like")**.

Here, $x_1$ has a higher weight ($2$) than $x_2$ ($1$), so boxiness has a stronger effect on the weighted sum. Changing weights changes outputs—which is why *learning* in a neural network centers on finding effective weights.

![Single artificial neuron threshold example](../assets/Threshold%20Neuron%20Truck%20Classification.png)

### Note on Bias vs. Data Bias

Some textbooks write the threshold condition as $\text{weighted sum} + \text{bias} \ge 0$. A threshold of $1.5$ is mathematically equivalent to a bias parameter of $-1.5$ under that rule. Note that this **bias parameter** is an arithmetic term inside a neuron—different from **bias in training data** (skewed or unrepresentative data), which we discuss in Section 7.

### Artificial Neuron vs. Biological Neuron

A biological neuron is a complex living cell with biochemical and structural processes far richer than basic arithmetic. An artificial neuron borrows the high-level intuition of combining multiple inputs to produce an output, not a literal simulation of a living cell.

![Artificial neuron versus biological neuron](../assets/1SgJPlfKHwL-qis-aL19Fyg.png)

> **Check yourself.** In the example above, if $w_1$ changes from $2$ to $0.5$ while $w_2 = 1$ and the threshold stays $1.5$, what happens to Image A ($x_1 = 0.8, x_2 = 0.6$)?  
> **Answer:** The weighted sum becomes $(0.5 \times 0.8) + (1 \times 0.6) = 0.4 + 0.6 = 1.0$. Since $1.0 < 1.5$, the output changes from $1$ to $0$.

---

## 4. Neural Network Structure

A single neuron has limited decision power. A **neural network** organizes many neurons into **layers**:

- **Input Layer:** Receives the input numbers for an example and passes them forward.
- **Hidden Layer(s):** Intermediate layers of neurons between the input and output layers. They are called "hidden" because they are internal calculations rather than raw inputs or final outputs.
- **Output Layer:** Produces the network's final output.

Passing data from the input layer through hidden layers to the output layer is called a **forward pass**.

### Worked Example: Small Two-Hidden-Neuron Network

Let us test Image A ($x_1 = 0.8, x_2 = 0.6$) on a small network with two hidden neurons and one output neuron. The descriptive names below are purely teaching labels for this toy example.

| Neuron | Teaching Role Label | Weights | Threshold | Weighted Sum | Output |
| --- | --- | --- | --- | --- | --- |
| Hidden A | Boxiness-and-size weighted signal | $2, 1$ | $1.5$ | $(2 \times 0.8) + (1 \times 0.6) = 2.2$ | $1$ |
| Hidden B | Boxiness-minus-size signal | $1, -1$ | $0.5$ | $(1 \times 0.8) - (1 \times 0.6) = 0.2$ | $0$ |
| Output | Combined truck decision | $1, -1$ | $0.5$ | $(1 \times 1) + (-1 \times 0) = 1.0$ | $1$ |

The output neuron takes the outputs of Hidden A and Hidden B as its inputs. For Image A, Hidden A outputs $1$ and Hidden B outputs $0$, giving a weighted sum of $1.0 \ge 0.5$ at the output neuron, so the final output is **$1$ ("truck-like")**.

![Two-hidden-neuron network diagram](../assets/3b09a48e222fd65457006931b5a771aa487ffb09d42d6a015b026cf9342c4539.png)

### Second Forward Pass: When Both Hidden Neurons Activate

Now test **Image C** with toy features $x_1 = 0.8$ and $x_2 = 0.2$, keeping the exact same weights and thresholds:

| Stage | Calculation | Output |
| --- | --- | --- |
| Hidden A | $(2 \times 0.8) + (1 \times 0.2) = 1.8 \ge 1.5$ | $1$ |
| Hidden B | $(1 \times 0.8) - (1 \times 0.2) = 0.6 \ge 0.5$ | $1$ |
| Output neuron | $(1 \times 1) + (-1 \times 1) = 0.0 < 0.5$ | $0$ ("not truck-like") |

Here both hidden neurons output $1$, and the negative weight ($-1$) on Hidden B's output pulls the output neuron's sum down to $0.0 < 0.5$, producing $0$. This toy example illustrates how multiple units and weights interact—it is not a real-world vehicle classifier.

### Binary Outputs vs. Continuous Scores

Our toy neurons use a hard threshold to output $0$ or $1$. Many practical classifiers instead output continuous scores (such as probabilities or logits) before applying a decision rule. A score like `0.88` in Activity B comes from a score-producing classifier and is not automatically a calibrated real-world probability.

### Why Layers Matter (and What They Don't Guarantee)

Hidden layers let a network combine features in stages. However, in real neural networks, individual hidden neurons rarely correspond to neat, human-named concepts like the toy labels above; what a trained network actually relies on requires empirical testing and evaluation.

> **Check yourself.** Which layer produces the network's final prediction?  
> **Answer:** The output layer.

---

## 5. Training Versus Inference

Distinguishing **training** from **inference** helps clarify when a model's parameters change and when they stay fixed.

### Training: Adjusting Parameters from Examples

In **supervised learning**, **training** adjusts model parameters (such as weights) using **labeled examples**—inputs paired with reference labels (such as "truck" or "not truck").

![Supervised learning training overview](../assets/Supervised%20Learning%20Infographic.png)

A basic training loop follows four steps:

1. **Predict:** Pass a training example through the model to get a prediction.
2. **Compare:** Compare the prediction against the reference label to measure error.
3. **Adjust:** Update model parameters using feedback from the error to reduce mistakes.
4. **Repeat:** Iterate across many examples and passes.

Updating weights to fix one example can sometimes worsen another example, which is why models train across diverse examples and check overall performance.

#### Toy Weight-Update Illustration

Take our single neuron ($w_1 = 2$, $w_2 = 1$, threshold $1.5$) on a toy delivery-van example with $x_1 = 0.9$, $x_2 = 0.4$, and reference label **$0$ ("not truck")**:

$$\text{weighted sum} = (2 \times 0.9) + (1 \times 0.4) = 1.8 + 0.4 = 2.2 \ge 1.5 \rightarrow \text{predicted } 1$$

Using a simple toy perceptron-style rule where $\text{error} = \text{predicted} - \text{target} = 1 - 0 = 1$ and learning rate $\eta = 1$:

$$w_{\text{new}} = w_{\text{old}} - \eta \cdot \text{error} \cdot x$$

$$w_{1,\text{new}} = 2 - (1 \times 1 \times 0.9) = 1.1$$

$$w_{2,\text{new}} = 1 - (1 \times 1 \times 0.4) = 0.6$$

Re-checking the van example: $(1.1 \times 0.9) + (0.6 \times 0.4) = 0.99 + 0.24 = 1.23 < 1.5 \rightarrow 0$. However, if we then re-test Image A ($x_1 = 0.8, x_2 = 0.6$), its sum becomes $(1.1 \times 0.8) + (0.6 \times 0.6) = 0.88 + 0.36 = 1.24 < 1.5$, flipping Image A to $0$. Real deep networks use gradient-based optimization over mini-batches rather than single-step hand updates.

![Training feedback loop diagram](../assets/5f4453abc19d0783adc4968c1c47158f2546268f145001e51b00fd1e17cdb48d.png)

### Inference: Applying Fixed Parameters to New Inputs

**Inference** uses *already trained* parameters to generate predictions on **new inputs**. During standard inference, reference labels are not required and model weights are not updated.

Suppose a trained neuron has weights $w_1 = 1.8$ and $w_2 = 1.2$ and threshold $1.5$, and a new image arrives with $x_1 = 0.7$ and $x_2 = 0.9$:

$$\text{weighted sum} = (1.8 \times 0.7) + (1.2 \times 0.9) = 1.26 + 1.08 = 2.34 \ge 1.5 \rightarrow 1$$

### Training vs. Inference Comparison

| Aspect | Training | Inference |
| --- | --- | --- |
| Goal | Learn effective parameter values | Make predictions on new inputs using learned parameters |
| Inputs / labels | Uses training data (with labels in supervised learning) | Takes new inputs; labels not needed for prediction |
| Parameter updates | Yes (weights/biases are updated) | No (parameters remain fixed during standard inference) |
| Harbor-17 analogy | Learning patterns from a labeled training set | Scoring new incoming camera images |
| Compute profile | Typically heavier and slower | Typically faster per example |

### Evaluating Generalization and Overfitting

A model that memorizes training examples without performing well on unseen data suffers from **overfitting**. To test **generalization**, we evaluate the model on **held-out examples** not used to update weights—ideally covering varied real-world conditions (such as different lighting or angles). Small toy tables like Activity B are teaching exercises, not full benchmarks of real-world reliability.

> **Check yourself.** Why isn't testing a classifier only on its training images enough?  
> **Answer:** A model can fit quirks of the training examples and fail on new inputs. Held-out data helps test whether it generalizes.

> **Misconception:** *"The neural network keeps updating its weights every time I run a prediction on a new image."*  
> **Reality:** Standard inference uses fixed weights. Changing weights requires a separate training or fine-tuning process.

> **Check yourself.** An analyst runs a finished classifier on an unlabeled photo and gets a prediction. Is that training or inference?  
> **Answer:** Inference—no label is used and no weights are updated.

---

## 6. How Data Structures Connect to Neural Networks

Neural networks operate on numbers, and data structures provide organized ways to store and access those numbers.

### Arrays and Matrices

- An **array** is an ordered sequence of elements, such as a feature vector $[0.8, 0.6]$.
- A **matrix** is a two-dimensional grid of values arranged in rows and columns. A small grayscale image can be viewed as a grid of pixel intensity values (for example, $0$ to $255$) or flattened into a one-dimensional array.

```text
3x3 grayscale example (0 = black, 255 = white):

  [ 12  200  198 ]
  [ 15  210  205 ]   -> flattened array: [12, 200, 198, 15, 210, 205, 10, 14, 11]
  [ 10   14   11 ]
```

### Matching Input Dimensions and Weight Shapes

When a model takes two pre-measured features $[0.8, 0.6]$ into two hidden neurons with weights $[2, 1]$ and $[1, -1]$, we can organize the two weight vectors into a $2 \times 2$ matrix:

$$\text{Input vector: } \begin{bmatrix} 0.8 & 0.6 \end{bmatrix}, \quad \text{Weights: } \begin{bmatrix} 2 & 1 \\ 1 & -1 \end{bmatrix}$$

- Hidden A weighted sum: $(2 \times 0.8) + (1 \times 0.6) = 2.2$
- Hidden B weighted sum: $(1 \times 0.8) + (-1 \times 0.6) = 0.2$

If a neuron instead took $9$ raw pixel values directly as inputs, it would need $9$ weights per neuron (a $2 \times 9$ weight matrix for two neurons). Dimensions must align so each input matches its corresponding weight.

![Pixel values and feature arrays](../assets/ba8c24c1feec2e64cee5977ce00316c5d4af54ba9c7f17b4a94bba8c52d767a7.png)

### How Data Structures and Algorithms Fit Alongside AI

| Tool / Concept | Role in a Workflow | Does It Classify Image Content? |
| --- | --- | --- |
| **Arrays / matrices** | Storing feature vectors, pixel grids, and weight parameters | Stores the numerical data computed by the model |
| **Hash table** | Fast lookup of records by key (such as image ID) | No (retrieves records by key, does not interpret images) |
| **Graph** | Representing entities and links (such as cameras, locations, or events) | No |
| **BFS / DFS** | Traversing connected nodes/edges in a graph | No |

In a typical data pipeline, you might **organize** records, **search/retrieve** or traverse them, **predict** patterns with a trained model, and **verify** findings independently. Each step has a distinct purpose.

### End-to-End Toy Workflow Example (Record `D-01`)

| Step | Action | Key Concept |
| --- | --- | --- |
| 1. Retrieve | Look up record `D-01` by ID | Hash table lookup |
| 2. Represent | Extract/supply features `[0.8, 0.6]` | Array / feature vector |
| 3. Compute | Calculate hidden sums ($2.2$ and $0.2$) and activations ($1$ and $0$) | Weights, activation, and layers |
| 4. Predict | Output layer produces `1` ("truck-like") | Inference with fixed weights |
| 5. Verify | Human reviewer inspects the source image and context | Independent verification |

> **Check yourself.** Can Breadth-First Search (BFS) determine whether an image shows a truck?  
> **Answer:** No. BFS traverses graph connections; it does not analyze visual pixels to classify objects.

---

## 7. Prediction Errors and Limitations

For a binary classifier where "truck" is the **positive** class and "not truck" is the **negative** class, predictions fall into four outcomes:

| | Actually Positive (Truck) | Actually Negative (Not Truck) |
| --- | --- | --- |
| **Predicted Positive ("truck")** | **True Positive (TP)** (correct) | **False Positive (FP)** (incorrectly flagged as truck) |
| **Predicted Negative ("not truck")** | **False Negative (FN)** (truck missed) | **True Negative (TN)** (correct) |

- **False Positive:** Predicting positive when the actual label is negative (for example, calling a van a truck). This can waste review time or point to the wrong item.
- **False Negative:** Predicting negative when the actual label is positive (for example, missing an actual truck). A relevant item can be overlooked.

Adjusting a decision threshold often trades off false positives against false negatives—lowering the threshold to catch more positives can increase false positives, while raising it can reduce false positives at the cost of more false negatives.

### Unrepresentative Training Data and Bias

If a classifier is trained only on clear daytime images from one fixed camera angle, it may struggle on dark nighttime photos, bad weather, or unfamiliar angles—causing missed detections (false negatives) or other errors. Overall accuracy can also look deceptively high if an evaluation set rarely includes difficult or underrepresented cases.

> **Two Meanings of "Bias":**
> - **Data / sampling bias:** Skewed or unrepresentative training data that causes systematic performance gaps across conditions or groups.
> - **Bias parameter:** A numerical offset added inside a neuron's calculation (equivalent to shifting a threshold).

### Confidence Scores Are Not Guarantees

A model score such as `0.88` is an internal model output, not automatically a calibrated real-world probability that the prediction is right. High scores can still occur on wrong predictions, especially when inputs differ from the training distribution.

### Why Independent Verification Matters

A model prediction indicates a pattern match to learned features—it is not proof of what happened in the real world.

**Basic Verification Checklist:**

- [ ] **Source check:** Confirm the original image and record ID match the prediction.
- [ ] **Context & metadata:** Check timestamps, location details, and metadata while keeping potential inaccuracies or missing fields in mind.
- [ ] **Corroboration:** Look for independent supporting or conflicting evidence rather than relying on one signal.
- [ ] **Human judgment:** Have a qualified reviewer inspect the actual evidence and note uncertainty.

> **Check yourself.** A model trained only on daytime photos misses a truck at night. Is that a false positive or a false negative, and why?  
> **Answer:** A false negative (an actual truck predicted as "not truck"), caused by training data that did not represent nighttime conditions.

---

## 8. Activity B: Evaluate an AI Lead

**Scenario:** In the fictional Harbor-17 exercise, a classifier flagged roadside images as "truck" or "not truck" with an accompanying score for the predicted class. Below is a small eight-image test table with known reference labels ("Verified actual") for practice.

| Image ID | Model Prediction | Score (Predicted Class) | Verified Actual |
| --- | --- | --- | --- |
| V-01 | truck | 0.91 | truck |
| V-02 | truck | 0.88 | delivery van |
| V-03 | not truck | 0.79 | car |
| V-04 | not truck | 0.65 | truck |
| V-05 | truck | 0.72 | truck |
| V-06 | not truck | 0.93 | car |
| V-07 | truck | 0.55 | car |
| V-08 | not truck | 0.60 | car |

### Worked Example: Image V-02

1. **Read prediction:** Model predicts `"truck"` with score `0.88`.
2. **Check reference label:** Verified actual is `"delivery van"` (not a truck, so negative).
3. **Classify outcome:** Predicted positive (`"truck"`) when actually negative $\rightarrow$ **False Positive**.
4. **Assess score:** Even a relatively high score (`0.88`) can be wrong (for instance, a boxy van can share visual traits with trucks).
5. **Action:** Treat as a prompt to inspect the image, not proof of a truck.

### Practice Questions

**Q1.** Classify V-01, V-04, and V-07 as True Positive, False Positive, True Negative, or False Negative.

**Q2.** Count the total True Positives, False Positives, True Negatives, and False Negatives across all eight images.

**Q3.** What fraction (and percentage) of the eight predictions match the verified actual labels?

**Q4.** Image V-06 has a score of `0.93` for `"not truck"`. Why is it risky to treat `0.93` as a guaranteed $93\%$ real-world certainty and skip looking at the image?

**Q5.** If nearly all training and test examples in this exercise were taken in daylight, what risk arises when deploying on nighttime images, and which error type should you watch closely?

**Q6.** Image V-05 is a True Positive. Why does a correct `"truck"` prediction on that image still not prove involvement in a specific event?

**Optional Q7 (Precision).** Among all images predicted as `"truck"`, what fraction were actually trucks?

**Optional Q8 (Recall).** Among all images that were actually trucks, what fraction did the model predict as `"truck"`?

### Answer Key

**A1.**
- **V-01:** Predicted `"truck"`, actually `"truck"` $\rightarrow$ **True Positive**.
- **V-04:** Predicted `"not truck"`, actually `"truck"` $\rightarrow$ **False Negative**.
- **V-07:** Predicted `"truck"`, actually `"car"` $\rightarrow$ **False Positive**.

**A2.**

| Outcome | Images | Count |
| --- | --- | --- |
| True Positive (TP) | V-01, V-05 | $2$ |
| False Positive (FP) | V-02, V-07 | $2$ |
| True Negative (TN) | V-03, V-06, V-08 | $3$ |
| False Negative (FN) | V-04 | $1$ |

Total = $2 + 2 + 3 + 1 = 8$.

**A3.** Correct predictions = $\text{TP} + \text{TN} = 2 + 3 = 5$ out of $8$, or $\frac{5}{8} = 62.5\%$.

**A4.** A model score is not automatically a calibrated real-world probability, and high scores can still be wrong (as seen with V-02 at `0.88`). Scores should guide review rather than replace checking the evidence.

**A5.** Nighttime lighting and lower visibility differ from daytime training images, which can degrade reliability and increase **false negatives** (missed trucks) as well as other errors. A mostly daytime test set can mask nighttime performance drops.

**A6.** Identifying a vehicle type in an image does not by itself establish timing, context, or involvement in any real-world event; source details, metadata, and independent evidence still require verification.

**Optional A7.** The model predicted `"truck"` on $4$ images (V-01, V-02, V-05, V-07), and $2$ were actual trucks (V-01, V-05), giving precision $= \frac{2}{4} = 50\%$.

**Optional A8.** There were $3$ actual trucks (V-01, V-04, V-05), and the model predicted `"truck"` on $2$ of them (V-01, V-05), giving recall $= \frac{2}{3} \approx 66.7\%$.

---

## 9. End-of-Chapter Review

### Key Takeaways

- **Connectionist AI** learns patterns across connected artificial neurons using numerical parameters like weights.
- **Artificial neurons** compute weighted combinations of inputs and apply activation rules; they are loosely inspired by biology rather than literal biological cells.
- **Layers** enable multi-step feature combinations during a **forward pass** from input to output.
- **Training** updates parameters using examples and error feedback; **inference** applies fixed parameters to new inputs.
- **Arrays and matrices** store numerical inputs, features, and weights; data structures like hash tables and graphs support organization and lookup/traversal rather than image classification.
- **False positives** and **false negatives** arise naturally in classification, especially when training data is unrepresentative.
- Model outputs are **leads**, not verified proof, until independently checked.

### Quick Glossary

- **Activation:** Function or rule that maps a neuron's combined input to an output.
- **Bias (parameter):** Offset term inside a neuron calculation (equivalent to shifting a threshold).
- **Bias (data):** Skewed or unrepresentative training data leading to uneven performance.
- **Confidence / model score:** A numerical output from a model; not automatically a calibrated probability.
- **False negative (FN):** Actual positive predicted as negative.
- **False positive (FP):** Actual negative predicted as positive.
- **Forward pass:** Computing outputs layer by layer from input to output.
- **Generalization:** Performing well on unseen data drawn from target conditions, not just training data.
- **Held-out data:** Examples set aside from training updates to evaluate generalization.
- **Inference:** Running a trained model on new inputs with fixed parameters.
- **Overfitting:** Fitting training data too closely (including noise/quirks) at the expense of generalization.
- **Precision:** $\frac{\text{TP}}{\text{TP} + \text{FP}}$ — fraction of positive predictions that are actually positive.
- **Recall:** $\frac{\text{TP}}{\text{TP} + \text{FN}}$ — fraction of actual positives that are predicted positive.
- **Training:** Adjusting model parameters using data and feedback.
- **Weight:** Multiplier controlling how strongly an input affects a neuron.

### Review Questions

1. **How does a learned neural model differ from a fixed-rule program?**  
   A fixed-rule program relies on rules explicitly coded by a programmer, whereas a neural model learns numerical parameter values from training examples within a defined model and algorithm.
2. **What distinguishes training from inference?**  
   Training updates model parameters using data and error feedback; inference uses fixed parameters to predict on new inputs.
3. **In the single-neuron example ($w_1 = 2, w_2 = 1$, threshold $1.5$), what is the output for $x_1 = 0.5, x_2 = 0.4$?**  
   The weighted sum is $(2 \times 0.5) + (1 \times 0.4) = 1.4 < 1.5$, so the output is $0$.
4. **Why might a model perform well on a test set yet struggle in real deployment?**  
   Deployment inputs may differ from the training and test data (such as lighting, angles, or domain shifts), hurting generalization.
5. **Why shouldn't a high score like `0.88` be treated as proof of an event?**  
   It is a model prediction about image features, not a verified fact or guaranteed probability, and requires independent verification.

### Common Pitfalls to Watch For

1. Treating neural networks as literal human brains rather than mathematical models.
2. Assuming neural networks don't use algorithms.
3. Assuming a model updates its weights during normal inference on new inputs.
4. Treating a high model score as guaranteed accuracy.
5. Confusing record lookup/graph traversal (hash tables, BFS/DFS) with visual classification.
6. Assuming more data automatically eliminates sampling bias or guarantees fairness.
7. Treating an unverified model prediction as established evidence.

---

## 10. References

- Google for Developers, *Machine Learning Crash Course*: [Neural networks: Nodes and hidden layers](https://developers.google.com/machine-learning/crash-course/neural-networks/nodes-hidden-layers)
- Google for Developers, *Machine Learning Crash Course*: [Neural networks: Activation functions](https://developers.google.com/machine-learning/crash-course/neural-networks/activation-functions)
- Google for Developers, *Machine Learning Crash Course*: [Classification: Accuracy, recall, precision, and related metrics](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)
- Google for Developers, *Machine Learning Crash Course*: [Overfitting](https://developers.google.com/machine-learning/crash-course/overfitting/overfitting)
- Brookshear, J. G., & Brylow, D., *Computer Science: An Overview*.
- Russell, S., & Norvig, P., *Artificial Intelligence: A Modern Approach*.