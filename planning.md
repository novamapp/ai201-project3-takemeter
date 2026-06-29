# TakeMeter — planning.md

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







### Hard edge cases:

__*What type of post will be genuinely ambiguous between two labels?*__

Sometimes the sentiment of the comment is based on context, and sometimes it relies on my interpretation of whether they are complimenting the subject or actually delivering a sarcastic insult.

Examples:

> "I love how he always has the most deadpan expression in pictures. He seems like such a chill dude"

* positive, but could be considered backhand because of the reference to the deadpan expression.

"Awesome cosplay. Thankful you got past the security metal detector eventually."

* positive, but could be considered backhand because the context of the post involved an individual with multiple piercings, meaning this could be a backhanded dig at their piercings.

__*How will you handle it when you encounter it during annotation?*__

I will make a best guess based on the surrounding comments. I am unsure if this will have a negative effect on my model, as the model will not have access to the context of surrounding comments. It will simply be making a best guess based on similar comments.

---

## Data collection plan:

__*Where will you collect examples?*__

* My data will be collected from the comments of posts on the subreddit r/TheBoys, a subreddit dedicated to discussions surrounding the community of the comic-turned-TV series, *The Boys*.

__*How many per label?*__

* Ideally, there should be an equal number of comments retrieved for each of my four labels, but I will allow for a $\pm$ 3% margin. This is mostly because I predict that it may be complicated to find examples that are purely positive or criticizing.

__*What will you do if a label is underrepresented after 200 examples?*__

* I will keep track of the balance of my examples as I collect them. Each of the four labels should ideally make up 25% of the data, with a $\pm$ 3% margin. During collection, if I notice a deviation from this expectation, I will shift my focus to collecting examples specifically for the underrepresented label.

---

## Classification Prompt

<blockquote>
You are classifying posts from the online fan community for the TV show "The Boys".
Assign each post to exactly one of the following categories.

positive: This is a post that expresses a favorable sentiment or offers a compliment toward The Boys and its related subjects.
Example: "I saw deleted scenes with them in Neuman's office and their chemistry is off the walls crazy, their banter was so natural and cute"

criticizing: This is a post that expresses disapproval, critiques, or complains about The Boys and its related subjects.
Example: "I hate when this shit was played for laughs when he wanted to save that lobster."

neutral: This is a post that neither compliments nor complains, but rather contributes to the discourse or provides objective context and information.
Example: "Its bits like this that make it hard to believe he imagined their voices"

backhand: This is a post that appears to be complimentary on the surface but contains underlying negativity or criticism.
Example: "She’s an awful person but an amazing villain."

Respond with ONLY the label name.
Do not explain your reasoning.

Valid labels:
positive
criticizing
neutral
backhand
</blockquote>

---

## Evaluation metrics:

__*Which metrics will you use to evaluate your model and why are those the right ones for this specific task? (Accuracy alone is not enough — explain what else you need and why.)*__

I am going to use accuracy, the standard metrics outlined in the assignment definition (precision, recall, and F1-score), as well as a bird's-eye view provided by a Confusion Matrix.

---

## Definition of success:

__*What performance would make this classifier genuinely useful? What would you accept as "good enough" for deployment in a real community tool?*__

If someone were making a random guess across the four labels, they would have a 25% chance of choosing the correct label. Therefore, at a minimum, the classifier must perform better than random chance. 

Of course, a deployment-level tool should perform significantly better. Sentiment analysis is especially difficult because context matters; thus, a classifier capable of achieving at least 60% accuracy without contextual augmentation or other external assistance is, in my opinion, "good enough."

---

## AI Tool Plan

The AI tool I will use most frequently is Gemini.

* I will use AI to assist with Excel, which is the tool I used to organize my dataset, calculate sample counts, and track sample distributions across labels.
* I will use AI (specifically Groq) to help fine-tune the baseline classifier.
* I will use AI to better understand the resulting evaluation metrics and to help identify and analyze patterns.
* I will use AI to organize my written thoughts and assist in building an outline of my findings.

---