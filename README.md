# Markov Chain Language Model Lab

A browser-based experiment with character or word tokenization, context lengths,
and temperature sampling. Training counts which tokens follow each context in
the supplied text; generation samples from those counts.

## Run the lab

Open `index.html` in a modern browser. No installation, build step, or server is
required. The lab runs locally without external dependencies.

1. Enter training text and choose character or word tokenization.
2. Choose the context length and temperature.
3. Choose **Output Length (tokens)** and click **Generate Full Text**, or use
   **Step +1 Token** to inspect individual choices.
4. Inspect the final step's context and candidate probabilities below the output.

The output length includes the randomly selected starting context. For example,
a target of 20 with context length 2 produces 2 starting tokens and 18 sampled
tokens, for 20 total. Tokens follow the selected tokenization mode. The first
single-step action initializes the context and samples one additional token;
subsequent steps each append one token.

## Corrections made

### 1. Display corpus tokens as text

Previously, the probability chart interpolated tokens into an `innerHTML` string.
Markup and quotes in pasted training text could change the chart's HTML or
introduce executable event handlers.

`renderViz()` now creates elements with `document.createElement()`, writes token
labels through `textContent`, and sets tooltips with the `title` property.
Percentages and bar widths are assigned through text and style properties.
`replaceChildren()` installs the completed rows in one operation. A token such as
`<em>token</em>` now appears literally, including its angle brackets.

### 2. Clear displayed results when retraining

Previously, a corpus, tokenization, or context-length change cleared the internal
token list but left the previous output and probability chart visible.

The shared `resetOutput()` function now clears the token list, output, context
label, and chart together. Retraining displays an explanatory placeholder; the
Reset button uses the same function. This also clears stale results when the new
corpus is empty or too short. Temperature and output-length changes do not retrain
or clear the current output.

### 3. Include the starting context in the output length

Previously, generation sampled the requested number of tokens after adding the
starting context, so a request for 20 tokens with context length 2 produced 22.

`generateFullText()` now stops when the complete token list reaches the requested
length. The control is labeled **Output Length (tokens)** and explicitly says
that the starting context is included. Its minimum of 20 exceeds the largest
supported context length of 8, so initialization cannot overshoot the target.
If the corpus cannot train a model, generation produces no output.

### 4. Render full generation once

Previously, full generation called the single-step handler repeatedly, rebuilding
the displayed output and chart after every sampled token.

`advanceModel()` now updates model state and returns the sampled token's context
and distribution without changing the DOM. `stepOnce()` advances and renders one
step. `generateFullText()` advances until the target length, then calls
`renderOutput()` once. The chart still shows the final sampled token's
distribution, and full generation avoids intermediate DOM rebuilding.

Code comments explain these decisions beside the affected functions. These
corrections preserve the existing tokenizer, transition counts, temperature
formula, and random-context fallback behavior.

## Verification

With Node.js installed, run the dependency-free regression checks from the
project directory:

```sh
node --test tests/lab.test.cjs
```

The checks execute the actual script from `index.html` against a small DOM test
double. They cover literal handling of markup and quotes, reset behavior after
model changes, exact output lengths in both tokenization modes, invalid corpora,
single-step behavior, and one final display update during full generation.
They do not simulate browser layout or execute an HTML parser.

For a browser smoke check:

1. Generate text, then change the corpus, mode, or context length. Confirm that
   the old output and chart disappear, including when the new corpus is too short.
2. In word mode, use context length 2 and output length 20. Confirm that full
   generation produces 20 whitespace-separated tokens; then step once and confirm
   that it produces 21.
3. Use word mode with context length 1 and the corpus
   `<em>token</em> <em>token</em> <em>token</em>`. Generate output and confirm that the
   chart displays `<em>token</em>` literally rather than as italic text.
4. Click Reset Output and confirm that the output and context label are empty
   and the chart says "Output cleared."
