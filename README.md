# Transformers in Action

For Task 3, I worked through Chapters 1–4 of Nicole Koenigstein’s *Transformers in Action*. I started with attention and built an encoder and decoder forward pass in NumPy. In Part 2, I trained small PyTorch models and compared ways to decode and prompt for text. Each notebook includes my notes, saved outputs, and a worked exercise.

## Part 1 · Foundations of modern transformer models

| Chapter | Notebook | What I did |
| --- | --- | --- |
| 01 | [The need for transformers](Chapter_01_the_need_for_transformers.ipynb) | Compared recurrent and transformer approaches to translation. I tested how two attention queries change the preferred translation of an ambiguous word. |
| 02 | [A deeper look into transformers](Chapter_02_a_deeper_look_into_transformers.ipynb) | Implemented sinusoidal positions, scaled dot-product attention, multiple heads, and a position-wise feedforward network. I changed the last decoder input and checked that the earlier outputs stayed fixed under causal masking. |

## Part 2 · Generative transformers

| Chapter | Notebook | What I did |
| --- | --- | --- |
| 03 | [Model families and architecture variants](Chapter_03_model_families_and_architecture_variants.ipynb) | Learned subword merges, trained a causal decoder and a bidirectional masked-token encoder on a small corpus, and used the encoder for similarity search. I also checked how expert capacity affected sparse routing. |
| 04 | [Text generation strategies and prompting techniques](Chapter_04_text_generation_and_prompting.ipynb) | Compared greedy and beam search, then tested top-k, top-p, and temperature sampling. I tried few-shot examples and checked a structured route answer with a local evaluator. |

## How I ran the notebooks

I ran the four notebooks on a CPU using Python 3.9.13. The examples use NumPy and Matplotlib, and Chapter 3 also uses PyTorch. Once the Python packages are installed, the notebooks run without model downloads or API keys.

~~~bash
git clone https://github.com/Iqou/Transformers-in-Action.git
cd Transformers-in-Action
python -m venv .venv
~~~

On Windows, run these commands in PowerShell.

~~~powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
~~~

On macOS or Linux, use the environment’s Python executable.

~~~bash
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m notebook
~~~

Open a notebook from the table and run the cells from top to bottom. Chapter 2’s final exercise prints “Decoder prefix is unchanged.” In Chapter 4, beam search finds “walk home” with a sequence probability of about 0.369.

## Sources and attribution

<p align="center">
  <img src="assets/transformers-in-action-cover.png" alt="Cover of Transformers in Action by Nicole Koenigstein" width="440">
  <br>
  <em>Cover design by Marija Tudor. Manning Publications, ©2026.</em>
</p>

I followed the book’s chapter sequence and cited the relevant pages in each notebook. I used AI assistance to develop the reproductions, draft the explanations, and check the code. [Manning book page](https://www.manning.com/books/transformers-in-action) · [Author’s companion examples](https://github.com/Nicolepcx/Transformers-in-Action)

I used the examples below for the numbered notebook layout and the linked chapter table. [Grokking Deep Learning example](https://github.com/farrelrassya/GrokkingDeepLearning) · [Transformers in Action assignment example](https://github.com/farrelrassya/Transformers-in-action) · [Scikit-learn Cookbook example](https://github.com/ReLyf47/scikit-learn-cookbook)
