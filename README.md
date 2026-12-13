# Transformers in Action

For Task 3, I worked through Part 1 of Nicole Koenigstein’s *Transformers in Action*. I used a small translation example to see how context changes attention weights, then built an encoder and decoder forward pass in NumPy. Each notebook includes my notes, saved outputs, and a worked exercise.

## Part 1 · Foundations of modern transformer models

| Chapter | Notebook | What I did |
| --- | --- | --- |
| 01 | [The need for transformers](Chapter_01_the_need_for_transformers.ipynb) | Compared recurrent and transformer approaches to translation. I tested how two attention queries change the preferred translation of an ambiguous word. |
| 02 | [A deeper look into transformers](Chapter_02_a_deeper_look_into_transformers.ipynb) | Implemented sinusoidal positions, scaled dot-product attention, multiple heads, and a position-wise feedforward network. I changed the last decoder input and checked that the earlier outputs stayed fixed under causal masking. |

## How I ran the notebooks

I ran both notebooks on a CPU using Python 3.9.13. The examples use NumPy and Matplotlib. They run without model downloads or API keys once the Python packages are installed.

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

Open a notebook from the table and run the cells from top to bottom. A quick check is Chapter 2’s final exercise, which prints “Decoder prefix is unchanged.”

## Sources and attribution

<p align="center">
  <img src="assets/transformers-in-action-cover.png" alt="Cover of Transformers in Action by Nicole Koenigstein" width="440">
  <br>
  <em>Cover design by Marija Tudor. Manning Publications, ©2026.</em>
</p>

I followed the book’s chapter sequence and cited the relevant pages in each notebook. I used AI assistance to develop the reproductions, draft the explanations, and check the code. [Manning book page](https://www.manning.com/books/transformers-in-action) · [Author’s companion examples](https://github.com/Nicolepcx/Transformers-in-Action)

I used the examples below for the numbered notebook layout and the linked chapter table. [Grokking Deep Learning example](https://github.com/farrelrassya/GrokkingDeepLearning) · [Transformers in Action assignment example](https://github.com/farrelrassya/Transformers-in-action) · [Scikit-learn Cookbook example](https://github.com/ReLyf47/scikit-learn-cookbook)
