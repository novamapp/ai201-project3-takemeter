# TakeMeter — README.md
---

## Community:

__*What community did you choose and why?*__ 

The Boys. It has enough diversity in terms of praise, criticism, and apathy. The labels that I chose relate to sentiment analysis, aiming to determine the commenter's attitude toward the post's topic as it relates to *The Boys* community. Sentiments of interest are:

* positive
* criticizing
* neutral
* backhand

The hardest label to categorize was "backhand" because it sometimes requires context to understand if the commenter is making a backhanded or sarcastic comment, or offering a genuine compliment.

Example:

     "She was excellent. Very good at showing emotion and internal struggle with her expressions, unlike some others in the show."

__*Why is this community a good fit for a classification task*__

The fandom is large enough and opinions differ enough.

__— *what makes the discourse varied enough to be interesting?*__

The topics are vast, spanning in-universe discourse, suggestions on changing the plot, and discussions regarding both characters and actors.

---

## Labels:

__*What are your 2–4 labels?*__


* **positive**:
     * This is a post that expresses a favorable sentiment or offers a compliment toward *The Boys* and its related subjects.
     * Examples:
          * > "I saw deleted scenes with them in Neuman's office and their chemistry is off the walls crazy, their banter was so natural and cute"


          * > "Him And Chase Crawford as The Deep were some of the best performances I've ever seen!"






* **criticizing**:
     * This is a post that expresses disapproval, critiques, or complains about *The Boys* and its related subjects.
     * Examples:
          * > "I hate when this shit was played for laughs when he wanted to save that lobster."


          * > "The corniest lines ever spoken in 5 years."






* **neutral**:
     * This is a post that neither compliments nor complains, but rather contributes to the discourse or provides objective context and information.
     * Examples:
          * > "He fly,  fell asleep and talk  in front  of Starlight and butcher. Pretty sure they know it's not their good old black noir"


          * > "Its bits like this that make it hard to believe he imagined their voices"






* **backhand**:
     * This is a post that appears to be complimentary on the surface but contains underlying negativity or criticism.
     * Examples:
          * > "The Deep had amazing powerful moments in Season 1 and 2. But just like with Homelander any attempt to turn him into complex (dare i say even tragic) character was thrown out of the window."


          * > "She’s an awful person but an amazing villain."



---

## Data Collection:

* My data was collected from the comments of posts on the subreddit r/TheBoys, a subreddit dedicated to discussions surrounding the community of the comic-turned-TV series, *The Boys*.

* There are an equal number of comments retrieved for each of my four labels with a $\pm$ 3% margin. This is mostly because examples are not purely positive or criticizing.

* I tracked the balance of examples as I collected them. Each of the four labels made up 25% of the data, with a $\pm$ 3% margin. During collection, when I noticed a deviation from this expectation, I shifted to collecting examples specifically for underrepresented labels.

---

## Evaluation Report

### Performance Summary

* **Baseline Accuracy:** 70.00% (`0.70`) 


* **Fine-Tuned Accuracy:** 26.67% (`0.2667`) 


* **Improvement:** -43.33% (`-0.4333`) 


* **Test Set Size:** 30 examples 


* **Model Base:** `distilbert-base-uncased` 



### Per-Class Metrics Summary

Given that the fine-tuned model completely missed predicting the `positive` class (0 instances predicted) and collapsed into a tight distribution of probabilities across the other three classes, the per-class breakdown reveals a severe drop in precision and recall compared to the baseline:

* **positive:** 0% Precision / 0% Recall (The model completely zeroed out this column).
* **neutral:** Highest recall out of the classes (5 out of 8 true instances caught), but deeply flooded with false positives from every other category.
* **criticizing / backhand:** The boundaries between these two completely collapsed, resulting in heavy cross-contamination.

### Confusion Matrix

ASCII-style version:

```text
                  Predicted Label
               +------+------+------+------+
               | pos  | crit | neut | back |
        +------+------+------+------+------+
      t | pos  |  0   |  4   |  4   |  0   |
      r  +------+------+------+------+------+
      u | crit |  0   |  1   |  4   |  2   |
      e  +------+------+------+------+------+
        | neut |  0   |  2   |  5   |  1   |
      l  +------+------+------+------+------+
      b | back |  0   |  3   |  2   |  2   |
        +------+------+------+------+------+

```

Alternatively, Markdown table:

| True Label ↓ \ Predicted Label → | positive | criticizing | neutral | backhand |
| --- | --- | --- | --- | --- |
| **positive** | 0 | 4 | 4 | 0 |
| **neutral** | 0 | 2 | 5 | 1 |
| **criticizing** | 0 | 1 | 4 | 2 |
| **backhand** | 0 | 3 | 2 | 2 |

Confusion matrix image link: [here](/images/confusion_matrix.png)

### Analysis

#### 1. Label Confusion & Directional Patterns

The most glaring error pattern is the model's absolute inability to predict the `positive` label, yielding a total of 0 predictions. Instead, true `positive` examples were split evenly between `criticizing` (4) and `neutral` (4). 

Furthermore, there is a massive breakdown along the `criticizing` $\rightarrow$ `neutral` and `criticizing` $\rightarrow$ `backhand` boundaries. The model effectively defaulted to predicting `neutral` or `criticizing` for almost everything, muddying the nuanced edges of fandom discourse.

#### 2. Why the Boundary is Hard

Fandom communication relies heavily on idiom, sarcasm, and domain-specific entities. For example, expressions like "aging like wine" or "that cosplay is sick" use words that have negative literal values ("aging", "sick") but highly positive semantic intentions. 

Additionally, the boundary between `criticizing` and `backhand` is difficult because both contain explicit negativity. A `backhand` comment like *"Kripke really wasted some talented acting..."* contains praise ("talented acting") embedded inside a structural insult, causing the model to flip a coin on which token to prioritize.

#### 3. Labeling vs. Prompting/Data Problem

This is primarily a **data distribution and prompt framing problem**, combined with a hyperparameter issue during the fine-tuning process. Because the confidence scores are clustered flatly between $0.26$ and $0.27$ across both right and wrong predictions, the model didn't learn a strong decision boundary at all; it essentially underfit or experienced gradient flattening during fine-tuning on the small dataset, defaulting to near-uniform probabilities across the 4 classes ($\approx 0.25$ each).

#### 4. Necessary Adjustments to Fix the Model

* **Dataset Scale and Balance:** The training data requires a much larger footprint than 30 test elements to capture the structural nuances of backhanded compliments vs. direct criticisms.
* **Hard Negative Injection:** Explicitly adding slang dictionaries or examples where negative keywords carry positive intent (e.g., "this show is wicked good", "insane performance") during training.
* **Fine-Tuning Calibration:** Readjusting the learning rate, adding a classification dropout layer, or training for more epochs to help the model pull away from the uniform $0.26$ confidence trap.

---

## Sample Classifications


| Text | True Label | Predicted Label (Confidence) | Analysis / Explanation |
| --- | --- | --- | --- |
| "Aging like wine" | positive | criticizing (0.26) | **Analysis of Failure:** This phrase is an idiom. The classifier likely evaluated the tokens literally—interpreting "aging" as a negative physical decline rather than a cultural metaphor for improving over time. |
| "The irony of certain fans thinking Stormfront was cool and right and not knowing her actor was both Jewish and liberal. I don't think you can get more on point for media illiteracy than this meme." | positive | criticizing (0.26) | **Analysis of Failure:** To realize this is a positive comment, the system must recognize that the user is celebrating a clever meta-irony and validating the show's layered writing/casting choices. The model instead flagged highly negative terms like "Stormfront" (a literal Nazi character), "irony", and "media illiteracy," assuming the user was attacking the show itself. |
| "He can't possibly have done a worse job than Voglebaum. Even neglect would be better." | backhand | neutral (0.27) | **Analysis of Failure:** Identifying this as backhanded requires deep in-universe tracking. The text presents a negative scenario ("neglect") as a backhanded preference or comparative positive over another character's actions ("Voglebaum"). The model completely missed the undercurrent of the comparative insult and flattened it to a passive statement of fact (`neutral`). |
| "Without a worthy adversary, victory means nothing." | neutral | neutral (0.27) | **Why the Prediction is Reasonable:** This sentence represents a successful classification because it states a generic philosophical trope. It contains no slang, no polarizing emotional descriptors, and no specific actor/character critiques, making its classification as an objective, text-level structural observation (`neutral`) straightforward. |

---

## Reflection

My original intent was to capture the emotional intent of commenters—specifically tracking the subtle community dynamic where fans praise elements of a show while complaining about its direction (the `backhand` class).

However, the model instead captured superficial token alignments. Rather than establishing an interpretive boundary for sentiment, it overfit heavily to literal keyword valences. It missed the sarcastic framework entirely and grouped sentences primarily by how objective or direct they sounded textually. This resulted in a massive gap where any positive comment utilizing informal syntax or gritty keywords was aggressively dragged into the `criticizing` or `neutral` zones.

---

## Spec Reflection

* **Guidance from Spec:** The specification's strict mandate to account for per-class metrics (Precision, Recall, F1) beyond simple macro-accuracy heavily guided my architecture review. It prevented me from assuming the model was functioning uniformly, forcing me to map out the confusion matrix and discover that the `positive` class was entirely unpredicted.
* **Divergence from Spec:** My implementation diverged when it came to sample distribution boundaries. While I intended to maintain a strict $\pm$ 3% margin across all four classes during the collection phase, the sheer overlap of sarcasm on Reddit meant my initial evaluation pool drifted during manual classification, as edge cases proved far more ambiguous in practice than the tidy categorical boxes the spec assumed.

---

## AI Usage

* **Instance 1 (Data Exploration & Tracking):** I directed Gemini to assist me with structuring my annotation tracking inside Excel. The AI provided step-by-step guidance on implementing formulas to compute real-time sample counts and walked me through generating a dynamic pie chart to monitor label distributions across my dataset to catch underrepresented classes early.

* **Instance 2 (Model Fine-Tuning):** I utilized Groq to write and review the baseline classifier training loop. I directed the LLM to optimize the training scripts for `distilbert-base-uncased`. I modified its output by overriding its default learning rate and epoch parameters to better fit my restricted sample size.


* **Instance 3 (Metrics Interpretation):** I fed the raw evaluation JSON files and text prediction files into Gemini, directing it to help diagnose common semantic patterns behind the misclassifications. I curated its high-level observations into the final analysis section of this report.

---