# 2-ai-coding
Generative AI Foundations
A beginner-level Jupyter Notebook exploring Generative AI concepts using the Hugging Face Transformers library. The notebook introduces text generation with GPT-2 and demonstrates the basic idea of tokenizing text into model-readable tokens.
Project Overview
This project is a hands-on introduction to working with pre-trained language models through the Hugging Face transformers library. It demonstrates how to load a text-generation pipeline, provide a prompt, generate continuation text, and inspect how text is tokenized.
Concepts Covered
- Text generation: Using a pre-trained GPT-2 model to continue a text prompt.
- Hugging Face pipeline: Using the text-generation pipeline interface.
- Language model exploration: An initial attempt to load an instruction-tuned model.
- Tokenization: Exploring token IDs and their corresponding token strings.
Technologies Used
Technology	Purpose
Python	Programming language
Jupyter Notebook	Interactive development environment
Hugging Face Transformers	Loading and running pre-trained language models
GPT-2	Text-generation model
Hugging Face Tokenizers	Converting text into tokens and token IDs
Project Files
.
└── Genai_foundations.ipynb
Requirements
Install the main Python dependencies:
pip install transformers torch
A Jupyter environment is also required to open and run the notebook:
pip install notebook
jupyter notebook
The first model run may download model files from Hugging Face, so an internet connection is needed. Model downloads can require additional disk space and memory.
How to Run
1. Download or clone this repository.
2. Install the dependencies listed above.
3. Open Genai_foundations.ipynb in Jupyter Notebook or Google Colab.
4. Run the notebook cells in order.
5. Review the generated text and tokenization results.
Text Generation Example
The notebook loads GPT-2 and sends it the prompt:
from transformers import pipeline

gen = pipeline("text-generation", model="gpt2")

out = gen(
    "Artificial Intelligence is",
    max_new_tokens=100,
    do_sample=True
)

print(out[0]["generated_text"])
The model generates a continuation of the supplied prompt. Because text generation is probabilistic, the output may vary between runs.
Tokenization
The notebook also explores tokenization: the process of converting text into token IDs that a language model can process.

The intended workflow is:
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("gpt2")

text = "Generative AI is Amazing!"
token_ids = tokenizer.encode(text)

print(token_ids)
print(tokenizer.convert_ids_to_tokens(token_ids))
Current Implementation Notes
This notebook is a learning exercise and some cells need correction before all demonstrations can run successfully:
- The instruction-tuned model pipeline cell uses an incorrect argument (mode) and an invalid/incomplete model reference. The intended model should be supplied using the model argument.
- The tokenizer cell contains a typo and does not correctly initialize AutoTokenizer.
- The tokenizer import is missing in the notebook.
The GPT-2 text-generation example is the main working demonstration recorded in the notebook. The instruction-tuned model and tokenizer sections should be corrected and tested before being described as completed features.
Learning Outcomes
After working through this notebook, a learner can begin to understand:
- How to use a pre-trained language model through Transformers.
- How a text-generation pipeline accepts a prompt and produces generated text.
- Why tokenization is necessary for language models.
- How text can be represented as token IDs and token strings.
Future Improvements
- Correct and complete the instruction-tuned model example.
- Complete and test the tokenizer demonstration.
- Compare outputs from different pre-trained language models.
- Experiment with generation settings such as max_new_tokens and sampling.
- Add examples of prompt engineering and responsible AI use.
Author
Sri Prasanna Venkatesh

GitHub: https://github.com/sriprasanna08112006-hue
License
No license is specified in the current notebook. Add a license if you intend to permit others to reuse or distribute this project.
