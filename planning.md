# Planning

## Community

I chose Stack Overflow programming questions as my online community. This community is a good fit because it is active, public, text-heavy, and contains many different types of technical discourse. Stack Overflow posts are not all asking for the same kind of help: some users need broken code fixed, some need help implementing a feature, some ask conceptual questions, and others are dealing with tools, packages, environments, or configuration.

## Labels

I will use four labels:

1. `debugging_question`: The post describes broken code, an error message, unexpected behavior, or a failed attempt and asks how to fix it.

   * Example: “AttributeError: 'NormalizedLandmark' object has no attribute 'landmark'”
   * Example: “Python socket recv timeout hangs”

2. `implementation_help`: The post asks how to build a specific feature, write code for a task, transform data, or implement a desired behavior.

   * Example: “How do I generate random words from two different lists and combine them into one search?”
   * Example: “How to generate unique slug in Django without a race condition?”

3. `conceptual_question`: The post asks how or why a programming concept, language feature, API behavior, algorithm, or system works.

   * Example: “Why does modifying a list parameter affect the original list, but reassigning the parameter does not?”
   * Example: “Why does every React project need its own node_modules folder instead of sharing a common one across multiple projects?”

4. `tooling_setup`: The post asks about installation, dependencies, configuration, IDEs, environments, authentication setup, build tools, or deployment.

   * Example: “How to correctly install numpy/scipy with openBLAS backend via conda?”
   * Example: “VS Code using wrong Python interpreter (3.14.5) and throwing ModuleNotFoundError No module named pyttsx3 despite installing it in Python 3.13”

## Hard Edge Cases

The hardest edge case will be the boundary between `debugging_question` and `tooling_setup`. Many setup problems appear as error messages, such as missing packages, broken credentials, or incorrect environment paths. I will handle this by focusing on the main fix the post needs: if the solution would mainly change program logic, I will label it `debugging_question`; if the solution would mainly change packages, credentials, environment settings, installation steps, or configuration, I will label it `tooling_setup`.

Another possible edge case is `conceptual_question` vs. `implementation_help`. If the user mainly wants an explanation of how or why something works, I will label it `conceptual_question`. If the user mainly wants a concrete code pattern or method to complete a task, I will label it `implementation_help`.

## Data Collection Plan

I collected candidate examples from public Stack Overflow questions using the Stack Exchange API. I used question titles and bodies from common programming tags such as Python and JavaScript. I collected 500 candidate posts and will manually annotate at least 200 examples.

My target is roughly 40–60 examples per label, but I will not require the dataset to be perfectly balanced because the natural distribution of Stack Overflow questions may not be equal. If one label is underrepresented after 200 annotations, I will collect additional examples using targeted searches or tags related to that label. For example, if `tooling_setup` is too small, I can search for questions involving installation, dependencies, Conda, pip, Docker, VS Code, or configuration. If `conceptual_question` is small but still present, I will keep it as long as no single label dominates the dataset.

## Evaluation Metrics

I will use accuracy, macro F1-score, per-label precision and recall, and a confusion matrix. Accuracy is useful as a general summary, but it is not enough because the label distribution may be uneven. Macro F1 is important because it gives equal weight to each label and prevents the model from looking good only by predicting the most common class. Per-label precision and recall will show which types of questions the model handles well or poorly. The confusion matrix will help identify specific label pairs that the model confuses, such as `debugging_question` vs. `tooling_setup`.

## Definition of Success

For this project, I would consider the classifier successful if it reaches at least 70% accuracy and a macro F1-score of at least 0.65 on held-out test data. I would also want no major label to have extremely poor recall, because a model that ignores one category would not be useful even if its overall accuracy is acceptable.

For deployment in a real community tool, I would want stronger performance: at least 80% accuracy, macro F1 of at least 0.75, and no label with recall below 0.60. A real tool would not need to be perfect, but it should reliably separate debugging, implementation, conceptual, and tooling/setup questions well enough to support routing, search, or recommendation features.

## AI Tool Plan

### Label Stress-Testing

I will use an AI tool to test whether my label definitions are clear before annotating all 200 examples. I will give the AI my four label definitions and ask it to generate 5–10 ambiguous Stack Overflow-style posts that sit between two labels. If I cannot classify those examples consistently, I will revise the definitions or add clearer decision rules before continuing annotation.

### Annotation Assistance

I will use an LLM to pre-label a small batch of examples, but I will manually review every label before using it in the final dataset. If I use AI pre-labeling, I will track it with an `ai_suggested_label` column and keep my final decision in a separate `human_label` or `label` column. This will let me disclose which examples were AI-assisted while making sure the final annotations are still human-reviewed.

### Failure Analysis

After training and evaluating the classifier, I will give the AI a list of wrong predictions and ask it to identify patterns in the errors. I will look for repeated confusions, such as tooling errors being classified as debugging questions or implementation questions being classified as conceptual questions. I will verify these patterns myself by checking the original posts and the confusion matrix before using them in my final write-up.
