# Prompt 02: constraints

**Task:** text summarisation

## Weak prompt (before)
```
summarize the text below
In deep learning, the transformer is a family of artificial neural network architectures based on the multi-head attention mechanism, in which input data such as text, images, or audio is converted to a sequence of numerical representations called tokens, and each token is converted into a vector through an embedding layer.[1] At each layer, each token is then contextualized within the scope of the context window with other (unmasked) tokens via a parallel multi-head attention mechanism, allowing the signal for key tokens to be amplified and less important tokens to be diminished. Because self-attention is permutation-equivariant, transformers typically add static or learned positional encodings to capture token order.[1] Causal masking also provides an implicit positional signal.[2]

Because transformers do not process tokens one at a time, their computations can be parallelized across sequence positions during training more readily than those of recurrent neural networks like long short-term memory (LSTM).[3] Later variations have been widely adopted for training large language models (LLMs) on large (language) datasets.[citation needed ]

The original version of the transformer architecture was proposed in the 2017 paper "Attention Is All You Need" by researchers at Google.[1] The predecessors of transformers were developed as an improvement over previous architectures for machine translation,[4][5] but have found many applications since. They are used in large-scale natural language processing, computer vision (vision transformers), reinforcement learning,[6] audio,[7] multimodal learning, robotics,[8] and playing chess.[9] It has also led to the development of pre-trained systems, such as generative pre-trained transformers (GPTs).[10]


```

## Improved prompt (after)
```
summarize the text below
- Maximum 60 words
- Excatly 3 bullet points
- no technical jargoons
- do not add facts that are not in text
In deep learning, the transformer is a family of artificial neural network architectures based on the multi-head attention mechanism, in which input data such as text, images, or audio is converted to a sequence of numerical representations called tokens, and each token is converted into a vector through an embedding layer.[1] At each layer, each token is then contextualized within the scope of the context window with other (unmasked) tokens via a parallel multi-head attention mechanism, allowing the signal for key tokens to be amplified and less important tokens to be diminished. Because self-attention is permutation-equivariant, transformers typically add static or learned positional encodings to capture token order.[1] Causal masking also provides an implicit positional signal.[2]

Because transformers do not process tokens one at a time, their computations can be parallelized across sequence positions during training more readily than those of recurrent neural networks like long short-term memory (LSTM).[3] Later variations have been widely adopted for training large language models (LLMs) on large (language) datasets.[citation needed ]

The original version of the transformer architecture was proposed in the 2017 paper "Attention Is All You Need" by researchers at Google.[1] The predecessors of transformers were developed as an improvement over previous architectures for machine translation,[4][5] but have found many applications since. They are used in large-scale natural language processing, computer vision (vision transformers), reinforcement learning,[6] audio,[7] multimodal learning, robotics,[8] and playing chess.[9] It has also led to the development of pre-trained systems, such as generative pre-trained transformers (GPTs).[10]
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before | 5 |  5 | 5 | 5 |
| ChatGPT | after | 5 | 5 | 5 | 5 |
| Gemini | before |  5| 5 | 3 | 5 |
| Gemini | after |  5|  4| 3 |  5|
| Claude | before | 5 |  5| 3 | 5 |
| Claude | after |  5|  4|  4|  5|
| Copilot | before | 5 |  5|  3|  4|
| Copilot | after |  5| 5 |  5|4  |

## Failure observed
before prompt engineering ,it has lot of technical jargoons.
after the prompt engineering,it has not generated any technical terms

## Change made
Improved this to constrained prompt
## Result after change
Improved 

## Honest conclusion
chatgpt followed the improved prompt
