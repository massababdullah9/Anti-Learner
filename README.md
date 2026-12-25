# The Anti-Learner

**How much truth survives in a model trained to lie?**

A digit classifier that is punished for believing the right answer. It ends up wrong on every test digit, and a second network can still recover much of the truth from its outputs.

## How it works

The liar is trained with the loss `-log(1 - p_true)`, which grows as the model puts more probability on the correct digit. An *interrogator* network then learns to guess the true digit from the liar's output probabilities.

## Results

### Small digits (8×8, scikit-learn)

| Experiment | Result |
|---|---|
| Liar wrong on test digits | 100% |
| Interrogator recovers the truth | 92.0% |
| Five liars + interrogator | 95.1% |
| SVM on raw images (no liar) | 99.1% |
| Liar on odd digits, honest on even | 100% odd wrong, 99.5% even right |

The liar mostly answers **6** or **7**.

![The liar's favorite lies](favorite_lies.png)

### MNIST (28×28, CNN)

| Model | Answers everything | Answers ~95% | Answers ~89% |
|---|---|---|---|
| Honest CNN | 99.11% | 99.96% | 100% |
| Liar + interrogator | 92.36% | 94.99% | 96.83% |

Confidence thresholds were chosen on validation data, not on the test set.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook anti_learner.ipynb
```

TensorFlow is only needed for the MNIST cells.

## Try your own digit

Run the input cell and type a digit (0-9) or an image path. Draw one thick digit on a plain background for best results. The MNIST input cell at the end takes images only.

## Limitations

- Results come from a single random seed.
- The 100% figure applies only to the 88.7% of MNIST test images the honest CNN chose to answer.
- This is a small learning project, not a research claim.

## Author

Massab Abdullah · [GitHub](https://github.com/massababdullah9) · [LinkedIn](https://linkedin.com/in/MassabAbdullah)
