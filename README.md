# detecting-overfitting-in-decision-trees
A case study on how tree depth affects training and validation accuracy.
# Detecting Overfitting in Decision Trees

How deep should a decision tree grow? I explored this question for the Detection section of my COSC 2P08 group poster at Brock University. I used a published experiment to see whether a deeper tree’s gains in training accuracy carried over to examples it hadn’t seen.

## What the results showed

In Alissia Rugină’s experiment, validation accuracy peaked at depth 5. By depth 8, the tree was getting more training examples right and fewer validation examples right.

| Tree depth | Training accuracy | Validation accuracy | Gap |
| --- | ---: | ---: | ---: |
| 5 | 81% | 67% | 14 percentage points |
| 8 | 91% | 64% | 27 percentage points |

*Approximate values read from [Rugină (2023), TU Delft thesis, Figure 4](https://repository.tudelft.nl/file/File_b021c050-e003-4b45-a505-67fedd17d3e2#page=6). The gap is training accuracy minus validation accuracy.*

The extra depth gained about 10 percentage points on the training set and lost about 3 on the validation set. That’s the pattern I looked for as evidence of overfitting. The deeper tree fit the examples it learned from more closely, but its predictions on held-out examples got worse.

## Which depth would I choose?

Depth 5 scored highest on validation, but depth 3 was already close. I’d compare both depths across the same cross-validation folds to see whether the difference holds up. If their scores were similar, I’d choose the shallower tree and evaluate it on a separate test set.

## My contribution

I researched how to detect overfitting, selected the published figure, and calculated how much the accuracy gap widened. I presented that analysis in class and assembled and revised the group’s final poster in Canva.
