# DeepEval LLM Evaluation

This repository demonstrates how to evaluate Large Language Models (LLMs) using the [DeepEval](https://github.com/confident-ai/deepeval) framework. It includes a basic Python script that tests the validity and correctness of an LLM's response.

## Overview

The core of this repository is `test_app.py`, which is configured to perform automated evaluations on LLM outputs using DeepEval's `GEval` metric.

Specifically, it defines a **Correctness** metric that:
- Compares the `actual_output` (the generated response from your LLM) against the `expected_output` (the ideal or ground-truth response).
- Uses LLM-as-a-judge under the hood (powered by OpenAI) to evaluate if the actual output covers the necessary criteria.
- Applies a strict evaluation threshold of `0.5`, passing tests only when the model's output meets the expected standard.

## Prerequisites

Before running the evaluation, you must have your environment set up and the necessary API keys configured.

1. **Install Dependencies**
   Ensure you have installed the DeepEval package:
   ```bash
   pip install deepeval
   ```

2. **Set OpenAI API Key**
   Because the `GEval` metric uses OpenAI's GPT models as an evaluator, you must provide your OpenAI API key in the environment before running the test:
   ```bash
   export OPENAI_API_KEY="your-api-key-here"
   ```
   *Alternatively, you can create a `.env` file in the root directory containing your key, which will be automatically loaded.*

## Running the Evaluation

To execute the test case outlined in `test_app.py`, you can run the following command directly:

```bash
python test_app.py
```

### Alternatively, using DeepEval CLI
If you prefer to use the built-in DeepEval testing orchestration (which resembles `pytest` and provides beautiful terminal outputs), run:

```bash
deepeval test test_app.py
```

## How It Works

1. **Test Case Definition**: A generic medical query (`I have a persistent cough and fever. Should I be worried?`) is provided along with a ground truth response.
2. **Actual Output Input**: The `actual_output` parameter in the `LLMTestCase` is passed the LLM's generated answer. For your own application, replace this mocked string with the live or collected output from your system.
3. **Evaluation Execution**: DeepEval runs the input through the generic Correctness metric and prints out the evaluation summary (Pass/Fail, score, and reasoning).
