## Evaluation Report

### Model Overview

This project classifies public Stack Overflow question posts into four labels:

* `debugging_question`
* `implementation_help`
* `conceptual_question`
* `tooling_setup`

The baseline model used a prompt-based classifier. The fine-tuned model used `distilbert-base-uncased`.

The default fine-tuning settings were 3 epochs, learning rate `2e-5`, and batch size 16. The initial 3-epoch run underfit the data: validation loss stayed close to the four-class random-loss baseline of `log(4) ≈ 1.386`, and the model collapsed toward predicting mostly `debugging_question`. Because of this, I increased the number of epochs to 15 while keeping the learning rate and batch size unchanged.

Final fine-tuning settings:

| Setting       |                     Value |
| ------------- | ------------------------: |
| Base model    | `distilbert-base-uncased` |
| Epochs        |                        15 |
| Learning rate |                    `2e-5` |
| Batch size    |                        16 |
| Test set size |                        30 |

### Overall Results

| Model                 | Accuracy |
| --------------------- | -------: |
| Prompt baseline       |    0.600 |
| Fine-tuned DistilBERT |    0.467 |

The fine-tuned model performed worse than the prompt baseline by about 13.3 percentage points. This does not mean the fine-tuning process failed to run, but it does show that the fine-tuned model did not learn the label boundaries as well as the prompt-based baseline. The most important issue is that the fine-tuned model over-predicted `debugging_question` and `implementation_help`, while failing to correctly identify any `tooling_setup` examples.

### Baseline Model Metrics

| Label                 | Precision | Recall | F1-score | Support |
| --------------------- | --------: | -----: | -------: | ------: |
| `debugging_question`  |      0.62 |   1.00 |     0.77 |      10 |
| `implementation_help` |      0.56 |   0.50 |     0.53 |      10 |
| `conceptual_question` |      0.60 |   0.50 |     0.55 |       6 |
| `tooling_setup`       |      0.00 |   0.00 |     0.00 |       4 |
| **Macro avg**         |      0.45 |   0.50 |     0.46 |      30 |
| **Weighted avg**      |      0.51 |   0.60 |     0.54 |      30 |

The baseline model performed best on `debugging_question`, where it found every true debugging example. However, it failed completely on `tooling_setup`, which suggests that the prompt-based model also struggled with posts about tools, setup, environment, and platform issues.

### Fine-Tuned Model Metrics

| Label                 | Precision | Recall | F1-score | Support |
| --------------------- | --------: | -----: | -------: | ------: |
| `debugging_question`  |      0.60 |   0.90 |     0.72 |      10 |
| `implementation_help` |      0.31 |   0.40 |     0.35 |      10 |
| `conceptual_question` |      0.50 |   0.17 |     0.25 |       6 |
| `tooling_setup`       |      0.00 |   0.00 |     0.00 |       4 |
| **Macro avg**         |      0.35 |   0.37 |     0.33 |      30 |
| **Weighted avg**      |      0.40 |   0.47 |     0.41 |      30 |

The fine-tuned model had lower overall accuracy and lower macro F1 than the baseline. Its strongest class was still `debugging_question`, with 0.90 recall. However, its precision for `debugging_question` was only 0.60, meaning many non-debugging posts were incorrectly pulled into that label. The model also failed to correctly classify any `tooling_setup` posts.

### Fine-Tuned Model Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True label \ Predicted label | `debugging_question` | `implementation_help` | `conceptual_question` | `tooling_setup` |
| ---------------------------- | -------------------: | --------------------: | --------------------: | --------------: |
| `debugging_question`         |                    9 |                     1 |                     0 |               0 |
| `implementation_help`        |                    6 |                     4 |                     0 |               0 |
| `conceptual_question`        |                    0 |                     5 |                     1 |               0 |
| `tooling_setup`              |                    0 |                     3 |                     1 |               0 |

The confusion matrix shows three major failure patterns:

1. `implementation_help` was often misclassified as `debugging_question`.
2. `conceptual_question` was usually misclassified as `implementation_help`.
3. `tooling_setup` was never predicted correctly.

The largest error direction was `implementation_help → debugging_question`, with 6 examples. This suggests that the model learned to associate programming-specific language, code snippets, file handling, and API usage with debugging even when the actual question was asking how to implement something.

The second major error direction was `conceptual_question → implementation_help`, with 5 examples. This suggests that the model had difficulty separating "how do I understand this concept?" from "how do I implement this behavior?" Many Stack Overflow posts use "how" language even when the main goal is explanation.

The third major failure was `tooling_setup`. All 4 true `tooling_setup` examples were misclassified, mostly as `implementation_help`. This suggests that the model did not learn a strong enough representation for posts about environments, platforms, testing tools, deployment constraints, or development setup.

### AI-Assisted Pattern Review

Before writing this analysis, I used an AI assistant to review the fine-tuned model's wrong predictions and identify common themes. The assistant suggested several patterns:

* Many `implementation_help` posts were misclassified as `debugging_question` when they mentioned code, file input/output, tokens, headers, or replacing one data format with another.
* Many `conceptual_question` posts were misclassified as `implementation_help` when their title started with "how" or asked about a technical process.
* `tooling_setup` examples were often broad, platform-related, or best-practice-oriented rather than simple installation/configuration posts, which made them harder to distinguish from implementation questions.
* Confidence scores for many wrong predictions were low, often around 0.33–0.51, suggesting that the model was uncertain rather than strongly wrong.

After re-reading the examples myself, I agreed with most of these patterns. However, I would not describe the errors as being caused mainly by post length or sarcasm. The wrong examples were not especially sarcastic, and both short and longer posts were misclassified. The stronger explanation is label-boundary ambiguity: Stack Overflow questions often combine code, conceptual reasoning, and environment details in the same post.

### Wrong Prediction Analysis

#### Example 1: C++ equivalence of Python code for HDF5

* True label: `implementation_help`
* Predicted label: `debugging_question`
* Confidence: 0.51

This post asks for the C++ equivalent of Python code for reading, writing, and creating an HDF5 file. The correct label is `implementation_help` because the user wants a concrete way to implement equivalent behavior in another language. The model likely predicted `debugging_question` because the post contains file handling logic, code-oriented wording, and conditions such as "if the .h5 file exists and if not." These cues may look like a broken-code scenario, even though the user is not mainly asking why an existing program failed.

This error shows that the model over-relies on surface-level code and file-operation language. To fix this, the training set would need more examples where users ask for translations, equivalents, or implementations involving code, without treating those posts as debugging.

#### Example 2: JavaScript Execution

* True label: `conceptual_question`
* Predicted label: `implementation_help`
* Confidence: 0.35

This post asks about how JavaScript execution works in the browser and in a MERN stack context. The correct label is `conceptual_question` because the user is trying to understand the role of JavaScript engines and execution environments. The model predicted `implementation_help`, probably because the post mentions a specific tech stack and uses practical web-development language.

This boundary is difficult because many conceptual Stack Overflow questions still use implementation-related vocabulary. The post is not asking for code, a feature, or a concrete build step; it is asking how a system works. The model did not reliably learn that distinction.

A possible fix would be to add more conceptual examples that mention real frameworks, languages, and runtime environments, so the model learns that practical technology names do not automatically imply `implementation_help`.

#### Example 3: How to visualize the convolution layer of a CNN?

* True label: `conceptual_question`
* Predicted label: `implementation_help`
* Confidence: 0.41

This post asks whether certain ways of visualizing CNN convolution filters are valid and how to interpret them. The title begins with "How to visualize," which sounds implementation-oriented, but the body asks whether the visualization approach makes sense. The correct label is `conceptual_question` because the main issue is understanding the meaning and validity of visualizing convolution filters, not just writing code to produce an image.

The model likely focused on the phrase "how to visualize" and treated it as a request for a concrete method. This is a labeling boundary that requires reading beyond the title. To improve this, the dataset needs more examples where a "how to" title actually leads into a conceptual explanation question.

#### Example 4: Best Practices for Testing Aadhaar OTP Verification in Automation Frameworks

* True label: `tooling_setup`
* Predicted label: `implementation_help`
* Confidence: 0.33

This post asks about testing Aadhaar OTP verification inside an automation framework. The correct label is `tooling_setup` because the main issue is test environment design, verification workflow, and automation framework constraints. The model predicted `implementation_help`, likely because the post uses phrases like "developing automation test coverage," which sound like building a feature.

This error shows that `tooling_setup` is a weak class in the current model. The model may not have seen enough examples where tooling and environment questions do not mention obvious keywords like "install," "dependency," "VS Code," or "Docker." To improve this, I would add more `tooling_setup` examples involving testing frameworks, app store guidelines, platform constraints, CI/CD, authentication setup, and production tool choices.

#### Example 5: Will my Capacitor WebView social media app be rejected under Guideline 4.2.2?

* True label: `tooling_setup`
* Predicted label: `implementation_help`
* Confidence: 0.38

This post asks whether a Capacitor WebView social media app would be rejected under an App Store guideline. The correct label is `tooling_setup` because the main issue concerns platform rules, deployment, and app review constraints rather than code behavior. The model predicted `implementation_help`, probably because the post describes app features such as offline support, haptics, push notifications, camera, and multiple languages.

This is a hard case because the post lists implemented features, but the user is not asking how to build those features. The user is asking about deployment and platform acceptance. This suggests that the label definition for `tooling_setup` may need more examples involving deployment and platform policy, not just installation and configuration.

### Sample Classifications

| Post | True Label | Predicted Label | Confidence | Correct? |
|---|---|---|---:|---|
| In a php program, I include some echo "javascript"... | `debugging_question` | `debugging_question` | 0.44 | Yes |
| How to manually activate confetti effect in an... | `implementation_help` | `implementation_help` | 0.39 | Yes |
| Why this Open3D compute_transformation produce... | `debugging_question` | `debugging_question` | 0.41 | Yes |
| C++ equivalence of Python code for HDF5... | `implementation_help` | `debugging_question` | 0.51 | No |
| JavaScript Execution... | `conceptual_question` | `implementation_help` | 0.35 | No |

The first correct prediction is reasonable because the post describes a PHP program with JavaScript output that is not behaving as expected, which matches the `debugging_question` definition. The second correct prediction is also reasonable because the user asks how to manually activate a confetti effect, which is a concrete implementation request.

### Reflection: What the Model Captured vs. What I Intended

My intended label system separates Stack Overflow questions by the type of help being requested:

* fixing broken code,
* implementing a concrete behavior,
* understanding a concept,
* or setting up tools/environments/platforms.

The fine-tuned model partially captured this structure, but mostly for the easiest distinction: `debugging_question`. It learned that posts with error-like, code-heavy, or failure-oriented language often belong to debugging. However, it overgeneralized that pattern and misclassified many `implementation_help` examples as debugging.

The model also treated many explanation-oriented questions as `implementation_help`. This suggests that it learned surface patterns such as "how to," framework names, and technical nouns, but did not fully learn the deeper distinction between asking for an explanation and asking for a concrete implementation.

The weakest class was `tooling_setup`. The model did not predict this label correctly at all in the final test set. One likely reason is that `tooling_setup` is a broad class. It includes installation, configuration, environment issues, authentication setup, testing tools, deployment, and platform constraints. Some of these look like implementation questions, while others look like debugging questions. With only 27 examples in the full dataset and 4 in the test set, the model did not get enough signal to learn this category reliably.

Overall, the model captured some surface-level programming signals but missed several intent-level distinctions. The task depends heavily on understanding what kind of answer the user wants, not only what technical topic appears in the post.

### What I Would Change Next

If I continued improving the project, I would make four changes.

First, I would add more examples for `tooling_setup`, especially posts about deployment, authentication configuration, testing frameworks, IDE/interpreter problems, CI/CD, package versions, and platform rules. The current model did not learn that class reliably.

Second, I would add more hard examples for the `implementation_help` vs. `debugging_question` boundary. In particular, I would include more posts where the user shows code but is asking how to build or translate something, not how to fix a failure.

Third, I would add more hard examples for the `conceptual_question` vs. `implementation_help` boundary. Many conceptual questions use "how" language, so the model needs examples where "how" means "how does this work?" rather than "how do I implement this?"

Fourth, I would consider using class weighting or oversampling for minority labels. `tooling_setup` has fewer examples than the other classes, and the model's zero recall on that class suggests that it needs stronger training signal.

### Spec Reflection

One way the project specification helped was by requiring both a baseline model and a fine-tuned model. Without the baseline, the fine-tuned model's 0.467 accuracy might look acceptable in isolation. The baseline comparison showed that the prompt-based classifier was actually stronger overall, which made the fine-tuned model's weaknesses easier to diagnose.

One way my implementation diverged from the original default setup was the number of training epochs. The notebook default was 3 epochs, but the 3-epoch run underfit the dataset and produced poor predictions. I increased the number of epochs to 15 while keeping the learning rate and batch size unchanged. I made this change because the early training loss and validation loss were still close to random four-class performance, and the model had not learned a useful decision boundary.

### AI Usage

I used AI assistance in two main ways.

First, I used an AI assistant during annotation. I provided the label definitions and decision rules, then asked the assistant to pre-label the Stack Overflow posts. I reviewed the labels afterward, especially uncertain cases such as debugging vs. tooling setup and conceptual vs. implementation help. I did not treat the AI labels as automatically correct; I used them as a starting point and corrected labels where the main intent of the question was different from the AI suggestion.

Second, I used an AI assistant to analyze wrong predictions after fine-tuning. I pasted misclassified examples and asked the assistant to identify common patterns. It suggested that the model was confusing implementation posts with debugging posts, conceptual posts with implementation posts, and tooling/setup posts with implementation posts. I verified these patterns by re-reading the examples myself. I accepted the label-confusion patterns, but I did not find strong evidence that sarcasm or post length was a major cause of errors.

I also used AI assistance to draft parts of this README. I edited the content to match my actual experiment results and removed or changed claims that were not supported by my metrics.

 that the hardest part of the annotation task was not recognizing programming topics, but deciding the main kind of help the user wanted.

### Confidence Calibration

I also reviewed the fine-tuned model's confidence scores to see whether they were meaningful. Overall, the model was not highly confident. Many predictions, including both correct and incorrect ones, had confidence scores between about 0.33 and 0.51.

Example predictions:

| Example                                               | True Label            | Predicted Label       | Confidence | Correct? |
| ----------------------------------------------------- | --------------------- | --------------------- | ---------: | -------- |
| In a PHP program, I include some echo "javascript"... | `debugging_question`  | `debugging_question`  |       0.44 | Yes      |
| How to manually activate confetti effect in an...     | `implementation_help` | `implementation_help` |       0.39 | Yes      |
| Why this Open3D `compute_transformation` produce...   | `debugging_question`  | `debugging_question`  |       0.41 | Yes      |
| C++ equivalence of Python code for HDF5...            | `implementation_help` | `debugging_question`  |       0.51 | No       |
| JavaScript Execution...                               | `conceptual_question` | `implementation_help` |       0.35 | No       |

This suggests that the confidence scores were only weakly useful. The model did not produce many high-confidence predictions, so I could not meaningfully test whether a 90% confident prediction was usually correct. Also, some wrong predictions had confidence scores similar to correct predictions. For example, one incorrect `implementation_help → debugging_question` prediction had confidence 0.51, while several correct predictions were around 0.39–0.44.

Because of this, I would not treat the confidence score as a reliable probability of correctness. It is better interpreted as a rough uncertainty signal: the model was generally uncertain across the task, which matches the evaluation results and the confusion matrix. The low confidence scores suggest that the model did not learn sharp boundaries between the four labels.

### Error Pattern Analysis

The fine-tuned model made 16 wrong predictions out of 30 test examples. The errors were not random. They followed several systematic patterns.

#### Pattern 1: `implementation_help` was often misclassified as `debugging_question`

The largest error pattern was `implementation_help → debugging_question`. In the confusion matrix, 6 out of 10 true `implementation_help` examples were predicted as `debugging_question`.

This happened when implementation posts included code, file handling, API usage, tokens, headers, or data-format conversion. For example, the HDF5 example asked for the C++ equivalent of Python code, which should be `implementation_help`, but the model predicted `debugging_question`. The likely reason is that the model associated code-heavy wording and file-operation logic with debugging, even when the user was asking how to build or translate something.

This boundary is hard because many implementation questions include partial code or describe an attempted approach. The key distinction is the user's intent: if the user asks how to create, convert, or implement something, it should remain `implementation_help` unless the main focus is fixing a failure.

#### Pattern 2: `conceptual_question` was often misclassified as `implementation_help`

Another major pattern was `conceptual_question → implementation_help`. In the confusion matrix, 5 out of 6 true `conceptual_question` examples were predicted as `implementation_help`.

This happened when conceptual posts used practical wording such as "how," mentioned a real tech stack, or discussed a concrete technology. For example, the JavaScript Execution post asked how JavaScript execution works in browsers and MERN applications. The correct label is `conceptual_question`, but the model predicted `implementation_help`.

This shows that the model often treated "how" as a signal for implementation. However, in this label system, "how does this work?" should be conceptual, while "how do I build this?" should be implementation. The model did not reliably separate those two meanings.

#### Pattern 3: `tooling_setup` was not learned well

The weakest class was `tooling_setup`. The fine-tuned model did not correctly predict any of the 4 true `tooling_setup` examples in the test set. These examples were mostly misclassified as `implementation_help`, with one misclassified as `conceptual_question`.

This suggests that `tooling_setup` was underrepresented or too broad for the model to learn well. The label includes installation, dependencies, configuration, IDEs, environments, authentication setup, build tools, deployment, testing frameworks, and platform rules. Some of those posts look like implementation questions because they describe building or testing an application, while others look like debugging questions because they involve failures or errors.

For example, the Aadhaar OTP testing post was labeled `tooling_setup` because it focused on automation testing constraints, but the model predicted `implementation_help`. Similarly, the Capacitor WebView App Store guideline post was about deployment and platform approval, but the model predicted `implementation_help`.

To improve this, I would add more `tooling_setup` examples, especially examples involving testing frameworks, app store rules, CI/CD, authentication setup, package versions, and deployment constraints. I would also add more edge-case examples where a post contains code or feature descriptions but the main issue is actually setup, environment, or platform behavior.

#### Summary of Error Patterns

Overall, the model captured some surface-level programming signals but struggled with intent-level distinctions. It learned that code-heavy or failure-like posts often indicate `debugging_question`, but it over-applied that pattern. It also learned that "how" questions often involve implementation, but it missed cases where "how" meant conceptual explanation. Finally, it did not learn `tooling_setup` strongly enough, likely because the class is broad and had fewer examples.

The main fix would not be simply changing hyperparameters. The dataset needs more hard boundary examples, especially:

* implementation questions that contain code but are not debugging,
* conceptual questions that use practical framework language,
* tooling/setup questions that do not contain obvious installation or dependency keywords.
