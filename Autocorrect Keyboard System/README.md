# Autocorrect Keyboard System

A Python-based autocorrect system that detects misspelled words in text and suggests corrections in real time, using the `pyspellchecker` library.

## How it works

The system uses edit-distance and word-frequency based spell checking (no machine learning model, no GPU needed). For each word in the input:
1. Check if it exists in the dictionary
2. If not, find the closest known word by frequency-weighted edit distance
3. Return the correction (or top suggestions, if you want options instead of a single fix)

## Installation

```bash
pip install -r requirements.txt
```

## Usage

Run the main script and type text directly:

```bash
python autocorrect_keyboard.py
```

```
Original:  I havv a speling mistke in this sentnce
Corrected: I have a spelling mistake in this sentence

Enter text: foure
Corrected: four
Enter text: exit
```

You can also use the functions directly in your own code:

```python
from autocorrect_keyboard import autocorrect_text, get_suggestions, check_text

autocorrect_text("I havv a speling mistke")
# -> "I have a spelling mistake"

get_suggestions("speling")
# -> ['spieling', 'spewing', 'seeling']
```

## Evaluation

Accuracy was tested against a real-world misspelling dataset (Peter Norvig's spelling error corpus, sourced from children's handwriting samples):

```bash
python evaluate_autocorrect.py
```

**Result: 35% accuracy (105/300 test cases)**

This dataset is a genuinely hard benchmark — many typos are severe, multi-letter distortions (e.g. `"fuore"` for `"four"`, `"haing"` for `"hanging"`), which is much harder than typical single-letter typing mistakes. The evaluation is included to demonstrate rigorous testing rather than cherry-picked examples.

## Known limitations

- No context awareness — corrections are based purely on edit distance and word frequency, not sentence meaning. E.g. `"ooold"` corrects to `"would"` (a common word close in spelling) rather than `"old"`.
- Single-word corrections only — doesn't catch real-word errors (e.g. "there" vs "their" used incorrectly).

## Project structure

```
autocorrect-keyboard-system/
├── autocorrect_keyboard.py           # main script
├── evaluate_autocorrect.py           # evaluation script
├── autocorrect_keyboard_system.ipynb # notebook version
├── data/
│   └── spell-errors.txt              # test dataset for evaluation
├── requirements.txt
└── README.md
```
