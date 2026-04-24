# Debugging Report - KIET AI Debug Challenge

This document summarizes the bugs identified and the fixes implemented to transform a broken chatbot into a functional, robust AI assistant.

## Phase 1: Core ML Logic & Architecture Fixes

| Bug ID | Issue | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Bug 2** | Vocabulary is empty | `preprocess()` only accepted tokens that were digits (`tok.isdigit()`). | Changed to `tok.isalnum()` to accept letters and numbers. |
| **Bug 3** | Zero-vector inputs | `_one_hot()` was setting the active index to `0.0` instead of `1.0`. | Corrected value to `1.0`. |
| **Bug 4** | Wrong gradients | The `tanh` derivative used `(1 + tanh^2)` instead of `(1 - tanh^2)`. | Corrected to `(1.0 - hs**2)`. |
| **Bug 5** | Inference refusal | `CONFIDENCE_THRESHOLD` was set to `0.95`, which is too high for a small RNN. | Lowered to `0.4`. |
| **Bug 1** | Slow convergence | `LEARNING_RATE` of `0.005` was too low for the given epoch count. | Increased to `0.01`. |

## Phase 2: Environment & Compatibility Fixes

### Terminal Encoding Issue
- **Problem**: Encountered `UnicodeEncodeError` and display artifacts (like `â—`) on Windows.
- **Fix**: 
    - Updated `chatbot.py` to use `encoding="utf-8"` when reading `intents.json`.
    - Replaced non-ASCII characters (em dashes, progress bar symbols) with ASCII equivalents (`-`, `#`).

### Missing Dependencies
- **Problem**: `nltk` was missing from the environment.
- **Fix**: Installed `nltk` and verified `numpy`/`scikit-learn` availability.

## Phase 3: NLP & Robustness Optimizations

### Stop Words Filtering
- **Problem**: Common words like "the", "is", "what" were dominating the sequence, causing "noisy" predictions for unknown phrases.
- **Fix**: Integrated NLTK's `stopwords` corpus into the `preprocess` function to focus training and inference on keywords.

### Pattern Expansion
- **Problem**: Bot failed on British spelling (e.g., "favourite colour") or minor phrasing variations.
- **Fix**: 
    - Added British spelling variants for the `favorite` intent.
    - Expanded the `time` intent to include variants like "what is today".

## Conclusion
The model now converges to **~96-100% accuracy** within 100-600 epochs and handles conversational variations with much higher reliability.
