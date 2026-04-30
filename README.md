<p align="center">
  <img src="https://skopx.com/logo-light.png" alt="Skopx" width="200" />
</p>

<h1 align="center">AI Glossary</h1>

<p align="center">
  <strong>Plain-English definitions for 200+ AI and analytics terms</strong>
</p>

<p align="center">
  <a href="https://skopx.com"><img src="https://img.shields.io/badge/Skopx-AI%20Analytics-6366f1" alt="Skopx" /></a>
  <a href="#a"><img src="https://img.shields.io/badge/Terms-200%2B-10b981" alt="Terms 200+" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License" /></a>
</p>

<p align="center"><em>From Skopx to the world.</em></p>

---

## Quick Navigation

[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) | [H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) | [O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) | [V](#v) | [W](#w) | [X](#x) | [Z](#z)

---

## A

**Accuracy** - The percentage of correct predictions a model makes out of all predictions. _Example: A spam filter that correctly classifies 95 out of 100 emails has 95% accuracy._

**Activation Function** - A mathematical function that determines whether a neuron in a neural network should "fire" (pass its signal forward). Common types include ReLU, sigmoid, and tanh.

**Active Learning** - A training approach where the model identifies which unlabeled examples would be most useful to learn from and asks a human to label those specific ones, reducing the total labeling effort.

**Adversarial Attack** - An attempt to fool an AI model by making small, carefully crafted changes to the input that humans would not notice but cause the model to make mistakes. _Example: Adding invisible noise to an image of a stop sign so a self-driving car reads it as a speed limit sign._

**Agentic AI** - AI systems that can take independent actions, make decisions, use tools, and complete multi-step tasks with minimal human supervision. _Example: An AI agent that can research a topic, write a report, and email it to your team._

**AI Agent** - A software program powered by an AI model that can perceive its environment, make decisions, and take actions to achieve a goal. Unlike a simple chatbot, agents can use tools, browse the web, write code, and chain multiple steps together.

**AI Alignment** - The field of research focused on ensuring AI systems behave in ways that match human intentions and values, especially as systems become more capable.

**AI Safety** - Research and engineering practices aimed at preventing AI systems from causing unintended harm, including robustness testing, alignment, and containment strategies.

**Algorithm** - A set of step-by-step instructions that a computer follows to solve a problem or complete a task. Machine learning algorithms learn patterns from data rather than following hardcoded rules.

**Annotation** - The process of labeling data so a machine learning model can learn from it. _Example: Drawing boxes around cars in photos and tagging them as "car" so a model learns to detect vehicles._

**API (Application Programming Interface)** - A set of rules that lets different software programs communicate with each other. AI services typically expose their capabilities through APIs. _Example: Sending a text prompt to Claude's API and receiving a generated response._

**Attention Mechanism** - A technique that lets a model focus on the most relevant parts of its input when producing output, similar to how humans pay attention to specific words when reading a sentence. The foundation of transformer architecture.

**Augmented Analytics** - Analytics tools that use AI and machine learning to automate data preparation, insight discovery, and explanation, making analysis accessible to non-technical users. _Example: Skopx automatically detecting a revenue trend anomaly and explaining the likely cause._

**Autoencoder** - A neural network that learns to compress data into a smaller representation and then reconstruct it. Useful for dimensionality reduction, denoising, and anomaly detection.

**AutoML** - Tools and techniques that automate the process of building machine learning models, from feature selection to hyperparameter tuning. _Example: Google AutoML, H2O.ai._

**Autonomous Agent** - An AI system that operates independently over extended periods, making decisions and taking actions without requiring human approval at each step.

**AWS Bedrock** - Amazon's managed service that provides access to multiple foundation models (Claude, Llama, Mistral, and others) through a unified API, simplifying enterprise AI deployment.

---

## B

**Backpropagation** - The core algorithm for training neural networks. It calculates how much each parameter contributed to the model's errors and adjusts them to improve performance, working backward from the output layer to the input layer.

**Batch Processing** - Processing a group of data items together rather than one at a time. In AI, this often means sending multiple prompts or inputs to a model simultaneously for efficiency.

**Batch Size** - The number of training examples a model processes before updating its parameters. Larger batches are more stable but use more memory. Smaller batches are noisier but can help the model generalize.

**Bayesian Optimization** - A strategy for finding the best hyperparameters for a model by building a probabilistic model of the objective function and intelligently choosing which settings to try next.

**Beam Search** - A decoding strategy that explores multiple candidate sequences in parallel and selects the one with the highest overall probability. More thorough than greedy decoding but slower.

**Benchmark** - A standardized test used to measure and compare AI model performance. _Example: MMLU tests general knowledge, HumanEval tests coding ability, GPQA tests graduate-level reasoning._

**BERT (Bidirectional Encoder Representations from Transformers)** - A Google model that reads text in both directions simultaneously (left-to-right and right-to-left) to understand context. Revolutionized NLP when released in 2018.

**Bias (in AI)** - Systematic errors in an AI system that lead to unfair outcomes, often reflecting biases present in training data or design choices. _Example: A hiring model that favors certain demographics because the training data contained historical hiring biases._

**Bias (in neural networks)** - A numerical value added to the weighted sum in a neuron that allows the model to better fit the data, separate from the concept of fairness-related bias.

**Business Intelligence (BI)** - Tools and practices for collecting, analyzing, and presenting business data to support decision-making. AI is transforming BI from dashboard-heavy to conversational. _Example: Skopx turns BI into a conversation instead of a dashboard._

---

## C

**Chain of Thought (CoT)** - A prompting technique where you ask an AI model to show its step-by-step reasoning process before giving a final answer, which typically improves accuracy on complex problems.

**Chatbot** - A software application that simulates conversation with human users. Modern chatbots powered by LLMs are far more capable than the rule-based chatbots of the past.

**Checkpoint** - A saved snapshot of a model's parameters at a specific point during training. Useful for resuming training after interruptions or selecting the best-performing version.

**Classification** - A machine learning task where the model assigns inputs to predefined categories. _Example: Classifying customer emails as "billing," "technical support," or "feature request."_

**Claude** - Anthropic's family of AI assistants, known for long context windows (up to 1M tokens), strong reasoning, safety focus, and tool use capabilities.

**Clustering** - A machine learning technique that groups similar data points together without predefined labels. _Example: Grouping customers by purchasing behavior to identify distinct segments._

**CNN (Convolutional Neural Network)** - A type of neural network designed for processing grid-like data such as images. Uses filters that slide across the input to detect features like edges, textures, and shapes.

**Completion** - The text that an AI model generates in response to a prompt. Also called a "response" or "generation."

**Computer Vision** - The field of AI focused on enabling machines to interpret and understand visual information from images and video. Applications include object detection, facial recognition, and medical imaging.

**Confabulation** - See Hallucination.

**Constitutional AI** - Anthropic's approach to AI safety where a model is trained to follow a set of principles (a "constitution") that guide its behavior, reducing harmful outputs without extensive human labeling.

**Context Window** - The maximum amount of text (measured in tokens) that a model can process in a single interaction. Larger context windows allow the model to work with longer documents. _Example: Claude's 1M token context window can process an entire codebase at once._

**Conversational AI** - AI systems designed for back-and-forth dialogue with humans. Ranges from simple FAQ bots to sophisticated assistants like ChatGPT and Claude.

**Conversational Analytics** - Using natural language conversation to explore and analyze data, instead of writing SQL queries or building dashboards. _Example: Asking Skopx "What was our churn rate last quarter compared to the one before?" and getting an instant answer with a chart._

**Cosine Similarity** - A mathematical measure of how similar two vectors are, based on the angle between them. Widely used in semantic search to find text passages with similar meaning.

**Cross-Validation** - A technique for evaluating model performance by splitting data into multiple subsets, training on some and testing on others, then averaging the results.

**CUDA** - NVIDIA's parallel computing platform that allows software to use GPU hardware for general-purpose processing. Essential for training and running large AI models.

**Curriculum Learning** - A training strategy where a model is exposed to data in a meaningful order (easy examples first, harder ones later), mimicking how humans learn.

---

## D

**Data Augmentation** - Techniques for artificially expanding a training dataset by creating modified versions of existing data. _Example: Rotating, cropping, or flipping images to create more training examples._

**Data Lake** - A large storage repository that holds raw data in its native format until it is needed for analysis. Unlike data warehouses, data lakes accept unstructured data.

**Data Lineage** - The complete record of where data came from, how it was transformed, and where it ended up. Critical for debugging AI outputs and regulatory compliance.

**Data Pipeline** - An automated series of steps that moves data from source systems through processing and into a destination for analysis or model training.

**Data Warehouse** - A structured database optimized for analytical queries, where data from multiple sources is cleaned, organized, and stored. _Example: Snowflake, BigQuery, Redshift._

**Decision Tree** - A model that makes predictions by following a tree-like series of yes/no questions about the input features. Easy to interpret but can overfit without constraints.

**Deep Learning** - A subset of machine learning that uses neural networks with many layers (hence "deep") to learn complex patterns. Powers most modern AI breakthroughs in vision, language, and speech.

**Diffusion Model** - A type of generative model that creates data (typically images) by starting with random noise and gradually refining it into coherent output. _Example: Stable Diffusion, DALL-E._

**Dimensionality Reduction** - Techniques for reducing the number of features in a dataset while preserving important information. Makes data easier to visualize and models faster to train.

**Distillation (Knowledge Distillation)** - Training a smaller "student" model to mimic the behavior of a larger "teacher" model, producing a more efficient model that retains much of the teacher's capability.

**Distributed Training** - Splitting model training across multiple GPUs or machines to handle larger models and datasets. Necessary for training foundation models.

**DORA Metrics** - Four key metrics for measuring software delivery performance: Deployment Frequency, Lead Time for Changes, Change Failure Rate, and Mean Time to Recovery. AI analytics tools like Skopx can track these across your tool stack.

**Dropout** - A training technique that randomly disables a percentage of neurons during each training step, forcing the network to be more robust and reducing overfitting.

**Dynamic Batching** - A serving optimization that groups incoming inference requests together to maximize GPU utilization, reducing per-request latency and cost.

---

## E

**Edge AI** - Running AI models directly on devices (phones, IoT sensors, cameras) rather than in the cloud. Reduces latency and keeps data local.

**Embedding** - A numerical representation of data (text, images, audio) as a list of numbers (vector) that captures its meaning. Similar items have similar embeddings. _Example: The embeddings for "dog" and "puppy" would be very close together in vector space._

**Encoder** - The part of a neural network that compresses input data into a dense representation. In transformers, the encoder processes the input sequence.

**Enterprise AI** - AI solutions designed for business use, with features like security, compliance, access controls, audit logging, and integration with existing systems.

**Epoch** - One complete pass through the entire training dataset during model training. Models are typically trained for multiple epochs.

**ETL (Extract, Transform, Load)** - The process of pulling data from source systems (extract), converting it into a useful format (transform), and storing it in a destination (load). AI can automate parts of this process.

**Evaluation Metrics** - Measurements used to assess model performance, such as accuracy, precision, recall, F1 score, BLEU, and perplexity.

**Explainability** - The ability to understand and describe why an AI model made a particular decision. Critical for high-stakes applications like healthcare and finance. Also called interpretability.

**Exponential Moving Average (EMA)** - A smoothing technique that gives more weight to recent values. Used in model training to maintain a stable running average of model weights for better generalization.

---

## F

**Feature** - An individual measurable property of the data used as input to a machine learning model. _Example: In a house price model, features might include square footage, number of bedrooms, and ZIP code._

**Feature Engineering** - The process of selecting, transforming, and creating input features to improve model performance. Often the most impactful part of building a traditional ML model.

**Feature Store** - A centralized repository for storing, managing, and serving machine learning features consistently across training and inference.

**Few-Shot Learning** - Providing a model with a small number of examples in the prompt to help it understand the desired task and output format. _Example: Showing Claude three examples of how to classify customer feedback before asking it to classify a new one._

**Fine-Tuning** - Taking a pre-trained model and training it further on a specific dataset to specialize its behavior for a particular task or domain. _Example: Fine-tuning a language model on legal documents to improve its performance on legal tasks._

**Foundation Model** - A large AI model trained on broad data that can be adapted to many different tasks. GPT-4, Claude, and Llama are foundation models.

**F1 Score** - The harmonic mean of precision and recall, providing a single metric that balances both. Useful when you need to account for both false positives and false negatives.

**Federated Learning** - A training approach where multiple devices or organizations collaboratively train a model without sharing their raw data, preserving privacy.

**Function Calling** - A capability where an AI model can generate structured requests to call external functions or APIs, enabling it to take actions in the real world. Also called tool use.

---

## G

**GAN (Generative Adversarial Network)** - A framework where two neural networks (a generator and a discriminator) compete: the generator creates fake data, and the discriminator tries to distinguish fake from real. This competition improves both networks.

**Generative AI** - AI systems that create new content (text, images, code, music, video) rather than just analyzing or classifying existing data. The defining technology trend of 2023-2026.

**GPT (Generative Pre-trained Transformer)** - OpenAI's family of language models. "Generative" means it creates text, "Pre-trained" means it learned from a large corpus, and "Transformer" refers to its architecture.

**GPU (Graphics Processing Unit)** - A processor originally designed for rendering graphics that turns out to be ideal for the parallel computations required by deep learning. NVIDIA GPUs dominate AI training.

**Gradient** - A mathematical concept representing the direction and magnitude of the steepest increase in a function. In training, models follow the negative gradient to minimize errors.

**Gradient Descent** - The optimization algorithm used to train neural networks by iteratively adjusting parameters in the direction that reduces the loss function. Variants include SGD, Adam, and AdamW.

**Graph Neural Network (GNN)** - A neural network designed to work with graph-structured data (nodes and edges), useful for social networks, molecular structures, and recommendation systems.

**Grounding** - Connecting an AI model's outputs to factual, verifiable information sources to reduce hallucinations. _Example: RAG grounds a model's answers in your company's documentation._

**Greedy Decoding** - A simple text generation strategy where the model always picks the single most probable next token. Fast but can produce repetitive or suboptimal text.

**Guardrails** - Rules, filters, and safety mechanisms that constrain an AI system's behavior to prevent harmful, off-topic, or policy-violating outputs.

---

## H

**Hallucination** - When an AI model generates information that sounds plausible but is factually incorrect or entirely fabricated. A fundamental challenge with current language models.

**Heuristic** - A practical rule of thumb or shortcut used to make decisions or solve problems quickly, even if the solution is not guaranteed to be optimal.

**Hidden Layer** - A layer of neurons in a neural network between the input and output layers. Deep networks have many hidden layers, each learning increasingly abstract representations.

**Hugging Face** - The leading open-source platform for sharing machine learning models, datasets, and tools. Often called the "GitHub of AI."

**Human-in-the-Loop (HITL)** - A system design where humans review, correct, or approve AI outputs before they are used. Balances automation with quality control.

**Hyperparameter** - A setting that controls how a model learns, set before training begins (unlike parameters, which are learned during training). _Example: Learning rate, batch size, number of layers._

**Hyperparameter Tuning** - The process of finding the best combination of hyperparameters for a model. Methods include grid search, random search, and Bayesian optimization.

---

## I

**Image Classification** - A computer vision task where a model assigns a category label to an entire image. _Example: Classifying a photo as "cat," "dog," or "bird."_

**In-Context Learning (ICL)** - A model's ability to learn new tasks from examples provided in the prompt, without any parameter updates or fine-tuning. A key capability of large language models.

**Inference** - The process of using a trained model to make predictions on new data. Distinct from training, which is the process of building the model. _Example: When you ask Claude a question, that is inference._

**Information Retrieval** - The science of finding relevant documents or passages from a large collection based on a query. Powers search engines and RAG systems.

**Instruction Tuning** - Fine-tuning a model to follow instructions in natural language, making it more useful as an assistant. _Example: Training a model to respond helpfully to "Summarize this article in three bullet points."_

**Integration** - Connecting two or more software systems so they can share data and functionality. AI integrations connect AI models to business tools. _Example: Skopx integrates with 47+ business tools to enable cross-platform analytics._

**Interpretability** - See Explainability.

---

## J

**JSON (JavaScript Object Notation)** - A lightweight data format used widely in APIs and AI applications for structuring inputs and outputs. Most AI APIs accept and return JSON.

**Jupyter Notebook** - An interactive computing environment popular in data science and AI research that combines code, visualizations, and text in a single document.

---

## K

**K-Means Clustering** - An algorithm that groups data points into K clusters by finding K central points and assigning each data point to the nearest center.

**Kernel** - In machine learning, a function that measures similarity between data points. In CNNs, a small matrix (filter) that slides across an image to detect features.

**Knowledge Base** - A structured repository of information that an AI system can reference to answer questions or provide context. _Example: A company wiki that an AI assistant searches before answering questions._

**Knowledge Distillation** - See Distillation.

**Knowledge Graph** - A structured representation of entities and their relationships, stored as a network of nodes and edges. Helps AI systems understand connections between concepts. _Example: "Anthropic (company) created Claude (product) which uses Transformers (architecture)."_

**KV Cache (Key-Value Cache)** - A memory optimization in transformer inference that stores previously computed attention keys and values so they do not need to be recomputed for each new token.

---

## L

**Label** - The correct answer or category assigned to a training example in supervised learning. _Example: In a sentiment dataset, the label for "I love this product!" would be "positive."_

**LangChain** - An open-source framework for building applications powered by language models, providing tools for chaining prompts, managing memory, and connecting to external data sources.

**Large Language Model (LLM)** - A neural network with billions of parameters trained on massive text datasets that can understand and generate human language. _Example: GPT-4, Claude, Llama, Gemini._

**Latency** - The time delay between sending a request to an AI system and receiving a response. Critical for real-time applications.

**Latent Space** - The compressed, abstract representation of data learned by a model. In image generation, manipulating points in latent space produces different images.

**Learning Rate** - A hyperparameter that controls how much a model's parameters change with each training step. Too high causes instability; too low causes slow learning.

**LLM (Large Language Model)** - See Large Language Model.

**LLMOps** - The practices and tools for deploying, monitoring, and managing large language model applications in production. An evolution of MLOps specific to LLMs.

**LoRA (Low-Rank Adaptation)** - An efficient fine-tuning technique that adds small trainable layers to a frozen pre-trained model, drastically reducing the compute and memory needed for customization.

**Loss Function** - A mathematical function that measures how far a model's predictions are from the correct answers. Training aims to minimize this value.

---

## M

**Machine Learning (ML)** - A branch of AI where systems learn patterns from data and improve their performance with experience, rather than being explicitly programmed with rules.

**MCP (Model Context Protocol)** - An open protocol that standardizes how AI models connect to external data sources and tools, enabling plug-and-play integration between models and services.

**Meta-Learning** - "Learning to learn." Training a model to quickly adapt to new tasks with minimal data, by exposing it to many different tasks during training.

**MLOps** - The set of practices for deploying, monitoring, and maintaining machine learning models in production. Combines ML, DevOps, and data engineering.

**Model** - In AI, a mathematical system that has been trained on data to make predictions or generate outputs. The "model" is the artifact produced by the training process.

**Model Card** - A document that describes a model's intended use, performance characteristics, limitations, and ethical considerations. A best practice for responsible AI.

**Model Context Protocol** - See MCP.

**Multimodal** - AI systems that can process and generate multiple types of data (text, images, audio, video) in a single model. _Example: GPT-4o can accept text and images as input and generate text and images as output._

**Multi-Agent System** - An architecture where multiple AI agents work together, each with specialized roles, to solve complex problems. _Example: One agent plans, another writes code, a third reviews it._

**Mixture of Experts (MoE)** - A model architecture that contains many specialized sub-networks ("experts") but only activates a few for each input, improving efficiency without sacrificing capacity.

---

## N

**Named Entity Recognition (NER)** - An NLP task that identifies and classifies named entities in text, such as people, organizations, locations, dates, and monetary values.

**Natural Language Processing (NLP)** - The field of AI focused on enabling computers to understand, interpret, and generate human language. Includes tasks like translation, summarization, and sentiment analysis.

**Natural Language Understanding (NLU)** - A subset of NLP focused specifically on comprehension, where the system extracts meaning, intent, and entities from human language input.

**Neural Network** - A computing system inspired by the human brain, consisting of interconnected nodes (neurons) organized in layers that process information. The foundation of deep learning.

**NLP** - See Natural Language Processing.

**Node** - A single processing unit in a neural network (also called a neuron). Each node receives inputs, applies weights and a function, and produces an output.

**Normalization** - Techniques for scaling data to a standard range, which helps models train more effectively. Includes min-max scaling, z-score normalization, and batch normalization.

**Nucleus Sampling (Top-p)** - A text generation strategy that samples from the smallest set of tokens whose cumulative probability exceeds a threshold p. Balances creativity and coherence.

---

## O

**Object Detection** - A computer vision task where a model identifies and locates objects within an image, drawing bounding boxes around each one and classifying them.

**One-Shot Learning** - Providing a model with just a single example to teach it a new task or concept.

**Open Source AI** - AI models and tools whose code and weights are publicly available for anyone to use, modify, and distribute. _Example: Llama, Mistral, Stable Diffusion._

**Optimizer** - The algorithm that updates a model's parameters during training to minimize the loss function. Common optimizers include Adam, AdamW, and SGD.

**Open Weights** - AI models where the trained parameters (weights) are publicly released, but the training code, data, or full methodology may not be. Distinct from fully open-source.

**Overfitting** - When a model performs well on training data but poorly on new, unseen data because it has memorized the training examples rather than learning general patterns. The most common failure mode in machine learning.

---

## P

**Parameter** - A value inside a model that is learned during training. In language models, parameters are the weights and biases of the neural network. _Example: GPT-4 is estimated to have over 1 trillion parameters._

**Perplexity** - A measurement of how well a language model predicts text. Lower perplexity means the model is less "surprised" by the text and better at predicting the next word.

**Pipeline** - A sequence of data processing or model inference steps chained together. In ML, a pipeline might include data loading, preprocessing, model inference, and post-processing.

**Pre-training** - The initial phase of training a foundation model on a large, general dataset to learn broad language patterns before it is fine-tuned for specific tasks.

**Precision** - The percentage of positive predictions that are actually correct. High precision means few false positives. _Example: If a spam filter flags 100 emails and 95 are actually spam, precision is 95%._

**Prompt** - The text input you give to an AI model to tell it what you want. The quality of the prompt heavily influences the quality of the output.

**Prompt Engineering** - The practice of crafting effective prompts to get the best possible output from AI models. Includes techniques like few-shot examples, chain-of-thought, and system prompts.

**Prompt Injection** - A security attack where malicious instructions are hidden in input text to manipulate an AI model into ignoring its original instructions.

**PyTorch** - Meta's open-source deep learning framework. The most popular library for AI research and increasingly for production. Known for its dynamic computation graph.

---

## Q

**Quantization** - Reducing the precision of a model's parameters (e.g., from 32-bit to 4-bit numbers) to make it smaller and faster while sacrificing minimal accuracy. Enables running large models on consumer hardware.

**Query** - A request for information from a database or AI system. In conversational analytics, queries are expressed in natural language. _Example: Asking Skopx "What was our best-performing campaign last month?"_

---

## R

**RAG (Retrieval Augmented Generation)** - A technique that improves AI responses by first searching a knowledge base for relevant information, then including that information in the prompt so the model can generate an informed answer. Reduces hallucinations and keeps responses grounded in facts.

**Random Forest** - An ensemble machine learning method that builds many decision trees and combines their predictions. Robust, accurate, and less prone to overfitting than a single tree.

**Reasoning** - An AI model's ability to think through problems logically, draw conclusions, and solve multi-step problems. Advanced reasoning is a key differentiator among modern models.

**Recall** - The percentage of actual positive cases that the model correctly identified. High recall means few false negatives. _Example: If there are 100 spam emails and the filter catches 90, recall is 90%._

**Recommendation System** - An AI system that suggests items to users based on their preferences, behavior, or similarity to other users. _Example: Netflix suggesting shows, Amazon suggesting products._

**Recurrent Neural Network (RNN)** - A neural network where connections between nodes form a directed cycle, allowing it to maintain a form of memory. Largely superseded by transformers for language tasks.

**Regression** - A machine learning task where the model predicts a continuous numerical value rather than a category. _Example: Predicting house prices or forecasting revenue._

**Regularization** - Techniques that prevent a model from overfitting by adding constraints or penalties during training. Includes L1/L2 regularization, dropout, and early stopping.

**Reinforcement Learning (RL)** - A training approach where a model learns by taking actions in an environment and receiving rewards or penalties. The model learns to maximize cumulative reward over time.

**Reinforcement Learning from Human Feedback (RLHF)** - A technique for aligning language models with human preferences by training a reward model on human comparisons and then optimizing the language model against that reward.

**Representation Learning** - The ability of a model to automatically discover useful representations of data, rather than relying on manually engineered features.

**Responsible AI** - Practices for developing and deploying AI systems that are fair, transparent, accountable, and beneficial. Includes bias testing, explainability, and impact assessment.

**Retrieval** - The process of searching for and fetching relevant information from a data store or knowledge base. A critical component of RAG pipelines.

**RNN (Recurrent Neural Network)** - See Recurrent Neural Network.

**Robotics Foundation Model** - A large model trained on diverse robotic manipulation and locomotion data, capable of controlling physical robots across different tasks and environments.

---

## S

**Sampling** - The process by which a model selects the next token during text generation. Different sampling strategies (greedy, top-k, top-p, temperature) control the randomness and creativity of outputs.

**Scaling Laws** - Research findings showing that model performance improves predictably as you increase model size, dataset size, and compute. Drives the push toward larger models.

**Self-Attention** - The mechanism in transformers where each token in a sequence attends to every other token to understand context and relationships. The core innovation that made modern LLMs possible.

**Self-Supervised Learning** - Training a model on unlabeled data by creating learning tasks from the data itself. _Example: Masking words in a sentence and training the model to predict them._

**Semantic Search** - Search that understands the meaning of a query rather than just matching keywords. Uses embeddings and vector similarity to find conceptually relevant results. _Example: Searching for "vehicle" and finding results about "cars," "trucks," and "SUVs."_

**Sentiment Analysis** - An NLP task that determines the emotional tone of text, typically classified as positive, negative, or neutral. _Example: Analyzing customer reviews to gauge product satisfaction._

**Sequence-to-Sequence (Seq2Seq)** - A model architecture that transforms one sequence into another. Used for translation, summarization, and code generation.

**SHAP (SHapley Additive exPlanations)** - A method for explaining individual model predictions by calculating the contribution of each feature, based on game theory.

**Sparse Model** - A model where most parameters are zero or inactive, making computation more efficient. Mixture of Experts models are a form of sparsity.

**Streaming** - Delivering AI model output incrementally as it is generated, rather than waiting for the complete response. Improves perceived latency for users.

**Structured Output** - Constraining an AI model's output to follow a specific format like JSON, XML, or a schema. Ensures outputs can be reliably parsed by downstream systems.

**Supervised Learning** - Training a model on labeled data where each input has a known correct output. The model learns to map inputs to outputs. _Example: Training on thousands of emails labeled "spam" or "not spam."_

**Synthetic Data** - Artificially generated data that mimics the statistical properties of real data. Used when real data is scarce, private, or biased.

**Speech-to-Text (STT)** - AI that converts spoken audio into written text. Also called automatic speech recognition (ASR). _Example: OpenAI Whisper._

**System Prompt** - Instructions given to an AI model that define its behavior, persona, constraints, and capabilities for a conversation. Not visible to the end user in most applications.

---

## T

**Temperature** - A parameter that controls the randomness of an AI model's output. Lower temperature (e.g., 0.1) produces more deterministic, focused responses. Higher temperature (e.g., 1.0) produces more creative, varied responses.

**Tensor** - A multi-dimensional array of numbers, the fundamental data structure used in deep learning frameworks. Scalars, vectors, and matrices are all special cases of tensors.

**TensorFlow** - Google's open-source machine learning framework. One of the two dominant deep learning libraries alongside PyTorch.

**Text-to-Image** - AI models that generate images from text descriptions. _Example: "A sunset over a mountain lake, watercolor style" produces a matching image._

**Text-to-Speech (TTS)** - AI that converts written text into natural-sounding spoken audio. _Example: ElevenLabs, OpenAI TTS._

**Token** - The basic unit of text that a language model processes. Roughly equivalent to 3/4 of a word in English. A sentence like "AI is transforming business" might be split into 5-6 tokens.

**Tokenizer** - The component that converts raw text into tokens (numbers) that a model can process. Different models use different tokenization strategies.

**Tool Use** - An AI model's ability to call external tools, APIs, and functions to extend its capabilities beyond text generation. _Example: A model using a calculator tool for math, or calling a database API to look up current data._

**TPU (Tensor Processing Unit)** - Google's custom chip designed specifically for machine learning workloads. An alternative to NVIDIA GPUs for AI training and inference.

**Training** - The process of teaching a machine learning model to perform a task by exposing it to data and adjusting its parameters to minimize errors.

**Training Data** - The dataset used to train a machine learning model. The quality, size, and diversity of training data directly impact model performance.

**Transfer Learning** - Using knowledge gained from training on one task to improve performance on a different but related task. The basis for fine-tuning pre-trained models.

**Transformer** - The neural network architecture that powers modern language models. Introduced in the 2017 paper "Attention Is All You Need." Uses self-attention to process sequences in parallel, enabling much faster training than RNNs.

**Top-k Sampling** - A text generation strategy where the model only considers the k most probable next tokens, then samples from that subset. Prevents very unlikely tokens from being selected.

**Turing Test** - A test proposed by Alan Turing in 1950 where a human evaluator judges whether they are conversing with a human or a machine. If the machine is indistinguishable, it "passes" the test.

---

## U

**Underfitting** - When a model is too simple to capture the patterns in the training data, resulting in poor performance on both training and test data. The opposite of overfitting.

**Unsupervised Learning** - Training a model on data without labels, letting it discover patterns, groupings, and structure on its own. _Example: Clustering customers by behavior without predefined segments._

**Upsampling** - Increasing the resolution or quantity of data, commonly used in image generation (making a low-resolution image high-resolution) or to address class imbalance in training data.

---

## V

**Validation Set** - A subset of data held out from training and used to evaluate model performance during development. Helps tune hyperparameters and detect overfitting.

**Variational Autoencoder (VAE)** - A generative model that learns a smooth, continuous latent space of the training data, enabling generation of new similar data by sampling from this space.

**Vector** - An ordered list of numbers that represents data in a way that captures its meaning or features. In AI, vectors (embeddings) encode text, images, and other data for mathematical comparison.

**Vector Database** - A specialized database designed to store and efficiently search high-dimensional vectors (embeddings). Essential for semantic search, RAG, and recommendation systems. _Example: Pinecone, Chroma, Weaviate._

**Vector Embedding** - See Embedding.

**Vision Language Model (VLM)** - A model that can understand both images and text, performing tasks like image captioning, visual question answering, and document analysis.

---

## W

**Weights** - The numerical values in a neural network that determine the strength of connections between neurons. Adjusted during training to improve model performance.

**Word Embedding** - A vector representation of a word that captures its semantic meaning based on context. Words used in similar contexts have similar embeddings. _Example: Word2Vec, GloVe._

**Webhook** - An HTTP callback that automatically sends data to a specified URL when an event occurs. Used to integrate AI systems with external services in real time. _Example: Slack sending a notification to your AI system when a new message is posted._

**Workflow Automation** - Using AI to automate multi-step business processes that previously required manual effort. _Example: Automatically categorizing support tickets, routing them to the right team, and drafting a response._

---

## X

**XAI (Explainable AI)** - AI systems designed to provide understandable explanations of their decisions and predictions. Important for trust, debugging, and regulatory compliance.

**XGBoost** - A popular and highly effective gradient boosting algorithm for structured/tabular data. Frequently wins machine learning competitions.

---

## Z

**Zero-Shot Learning** - A model's ability to perform a task it was never explicitly trained on, using only the instructions in the prompt with no examples. _Example: Asking Claude to translate text into a language it was not specifically fine-tuned for._

**Zero-Shot Classification** - Classifying text into categories that the model has never seen examples of, relying on the model's general understanding of language.

---

## Learn More with Skopx

Understanding AI terminology is just the first step. [Skopx](https://skopx.com) puts these concepts into practice by connecting your business tools to an AI-powered analytics platform.

### From Glossary to Action

| Term | How Skopx Uses It |
|---|---|
| **Conversational Analytics** | Ask questions about your data in plain English |
| **RAG** | Skopx retrieves context from your connected tools before generating answers |
| **Integration** | 47+ pre-built connections to tools like Slack, Jira, HubSpot, and more |
| **Embeddings** | Semantic search across all your connected data sources |
| **AI Agent** | Skopx acts as an autonomous analyst, proactively surfacing insights |
| **Tool Use** | Skopx calls your tools' APIs to fetch live data for every query |

### Keep Learning

- [Skopx Blog](https://skopx.com/resources?tab=blog) for practical AI and analytics guides
- [Skopx Resources](https://skopx.com/resources) for whitepapers and research
- [Skopx Integrations](https://skopx.com/integrations) to see supported tools

---

## About Skopx

[Skopx](https://skopx.com) is an AI-powered analytics platform that connects to your business tools and turns raw data into actionable insights through natural language conversation.

- [Website](https://skopx.com)
- [Integrations](https://skopx.com/integrations)
- [Resources](https://skopx.com/resources)
- [Blog](https://skopx.com/resources?tab=blog)
- [Documentation](https://skopx.com/docs)
- [Contact](https://skopx.com/contact)

---

## Contributing

Know a term we missed? Open a pull request. We aim to keep this glossary current as the AI field evolves.

When contributing:
- Keep definitions in plain English (no jargon to explain jargon)
- Include a practical example where helpful
- Maintain alphabetical order within each section

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
