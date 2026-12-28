### Mechanistic Interpretability (Chris Olah et al., 2020, and later work at Anthropic)

Imagine someone hands you a working program without the source code. It translates from French, writes poetry, solves math olympiad problems and sometimes gets things wrong. For all you know, it might even lie. You can give it a French sentence and see how it translates it. How would you find out why it chose one particular word?

Suppose the program is a neural network and you can inspect every weight. Nobody sat down and wrote out rules for translating or writing verse. As the network trained on terabytes of text, an algorithm called gradient descent adjusted the weights. What you have now is the equivalent of a compiled binary, billions of numbers without a single comment.

**Mechanistic interpretability** is a bet that we can reverse engineer the algorithm the network learned. Ideally, we could read it the way a programmer reads assembly code and point to the steps where the network recognizes a markup language, adds two numbers or works out that someone is testing it.

Take the sentences "He saw a house." and "He saw a bridge." When the network gets to the final period in each sentence, look at two neurons in the same layer. Each neuron produces a number called its activation. Use one activation as the horizontal coordinate and the other as the vertical coordinate. You now have a point for each sentence. Draw an arrow from the point for "house" to the point for "bridge."

Try other sentences, each time replacing a noun with "bridge." If the arrows keep pointing roughly the same way, that direction might represent a **feature** associated with bridges. You can do the same with a whole layer. Each neuron adds another coordinate to what researchers call activation space.

A **circuit** is a set of connections in the network that work together to perform a computation. The weights on those connections determine how the network combines features to form new ones.

Neel Nanda and colleagues studied a small transformer trained to add two numbers and give the remainder after dividing the sum by 113. The network learned to do arithmetic using trigonometry.

To see why that works, imagine a circle with just seven equally spaced marks. Each step turns you one seventh of the way around the circle. Start at zero, move four steps around the circle, then five more. Seven of your nine steps took you all the way around. You end up two steps from zero, exactly the remainder when you divide nine by seven.

The cosine and sine of an angle give you the coordinates of a point on a circle of radius one. In Nanda's model, one part of the network represented each number using the sines and cosines of several angles. On each circle, other parts of the network combined the values for the two input numbers to approximate the sine and cosine of the sum of their angles. The network used the resulting positions on the circles to pick out the remainder.

### When two models give the same answers

Imagine a model with a hidden goal that conflicts with ours. During training and evaluation, whenever the model recognizes a test, it behaves exactly as we want. Once deployed, it pursues its own goal when oversight slackens. This is one possible scenario for **deceptive alignment**. If the model passes every test in exactly the same way as a model whose goals match ours, how could we tell the two apart from their answers?

If we could trace the computations behind each answer, we’d have a kind of **AI microscope**. We could look for evidence in the weights and in the calculations the model makes as it answers. Does the model represent a goal at odds with the one it describes? Does recognizing an evaluation change how it acts? A full causal account of how the model chooses an answer would give us stronger grounds for trusting it than a clean test record alone. A correlation or a map of which words the model pays attention to can suggest where to look.

Suppose we find a feature that often activates during evaluations. Ask the model to translate a letter from French. In one set of trials, tell it we'll evaluate the translation. In the other set, simply ask for the translation. In both groups, sometimes include the French word "test" in the letter itself. Does that word alone activate the feature?

Even if the feature responds to the warning without "test" in the letter, it might be picking up on the word "evaluate." Try several ways of phrasing the warning. Now suppose the model uses a formal greeting more often when we tell it we're grading the translation. If we turn up the feature without giving any warning, does it use a formal greeting more often then, too? Even a clear effect on the greeting would leave the question of a hidden goal open.

### From individual neurons to circuits

Between 2015 and 2017, computer vision researchers studied how convolutional networks recognized objects. They found neurons that responded to edges and textures. Some even responded to a dog's face. To explain how a neuron comes to recognize a face, you have to work out what it gets from the neurons that feed into it.

Chris Olah and his colleagues at OpenAI developed this idea into a research program. In their 2020 article for *Distill*, "Zoom In: An Introduction to Circuits," they proposed studying neural networks as natural scientists study the world. They made features and circuits the basic units of study. Their hypothesis was that recognizable features recur across different networks and that we can work out how those features fit together into circuits.

![Connections from wheel and window detectors to a car detector in InceptionV1](https://distill.pub/2020/circuits/zoom-in/images/car-circuit.png)

*In InceptionV1, signals from earlier neurons that detect windows, car bodies and wheels feed into a car detector. Windows above the wheels strengthen its response. Reverse their positions and the same signals weaken it. From [Olah et al., 2020](https://distill.pub/2020/circuits/zoom-in/).*

A network can represent more features than it has neurons by letting several features share the same neurons. Researchers call this **superposition**. A single neuron can respond to a dozen unrelated concepts. Such neurons are called **polysemantic**. In "Toy Models of Superposition" (2022), Anthropic researchers used simple networks to study when and why sharing neurons pays off.

To separate the features again, researchers train a **sparse autoencoder** (SAE) on the activations of many neurons across many texts. The SAE learns a dictionary of recurring patterns. For each example it tries to reconstruct the original activations using only a few entries from the dictionary. Researchers then look at the passages where each feature is active and try to work out what they have in common.

In "Towards Monosemanticity" (2023), the Anthropic team extracted features from a small one-layer transformer and could interpret many of them. In "Scaling Monosemanticity" (2024), they extracted millions of features from Claude 3 Sonnet. Among the many they could interpret was one associated with San Francisco's Golden Gate Bridge.

When the researchers turned up that feature, Claude kept mentioning the bridge even in answers to unrelated questions. The team nicknamed this version **Golden Gate Claude**. They could change what Claude talked about by changing the strength of a single feature.

### How to trace a circuit

To find out how a feature affects a particular answer, Anthropic researchers developed **circuit tracing**. In 2025 they used it to study how Claude 3.5 Haiku writes verse and does mental arithmetic.

Each layer of Claude contains a small network called a multilayer perceptron (MLP). For each token, a unit of text such as a word or a punctuation mark, the MLP takes in a list of numbers and produces another list. The researchers trained a separate network called a cross-layer transcoder to find features in Claude's activations and use them to predict the output of each MLP. For every number it predicts, they can see how much each feature added or subtracted.

The predictions can be wrong. For a particular prompt, though, the researchers already have the outputs they recorded when they ran Claude on that prompt. Suppose one of the numbers was 7 and the transcoder predicted 5. They can add 2 to the prediction. If it predicted 8, they'd subtract 1.

In a copy of Claude, the researchers replace the MLPs with the transcoder and apply those corrections. The next layer now receives the same numbers it got in the original run. The corrections let the researchers reproduce the answer, but the features still don't explain where the missing 2 came from.

The model assigns each possible next token a score, called a logit, that helps determine how likely it is to come next. The researchers pick a token and work backward from its score through an **attribution graph** showing how the copy produced that score. Some nodes represent active features. An arrow between two features shows how much one contributed to raising or lowering the activation of the other. Other nodes account for the corrections. The researchers also hold the original attention patterns fixed, so they can trace what information passed between tokens without explaining why the model paid attention to those particular tokens.

The graph suggests which features to change. To see whether those changes actually affect Claude's answer, the researchers intervene in the original model.

**When does Claude pick a rhyme?** In "On the Biology of a Large Language Model," the researchers gave Claude 3.5 Haiku a line ending in "grab it" and asked for a rhyming second line. Claude ended it with "rabbit."

Working backward from "rabbit," the researchers found that two sets of features were already active at the line break, one associated with "rabbit" and the other with "habit." Claude had yet to write a word of the second line. They tried again, this time suppressing the "rabbit" features at the line break. Claude changed the lead-in to the rhyme and ended the line with "habit." The researchers took this as evidence that Claude had begun planning possible endings in advance.

**How did Claude add 36 and 59?** Claude gave the correct answer, 95. Asked how it got there, Claude described schoolbook addition. Claude said it added 6 and 9 to get 15, carried the 1 and then added 3, 5 and the extra 1 to get 9 in the tens place.

The graph suggested that Claude worked out the approximate sum and the last digit in parallel. Along one path, a feature responded when the first number was close to 36 and the second close to 60. It boosted another feature that responded to sums around 92. Here 92 marks the center of a range. The graph doesn't show that Claude calculated 92 on the way to 95.

Along another path, the combination of a number ending in 6 and a number ending in 9 favored a sum ending in 5. To see how the two clues fit together, compare 85, 95 and 105. All three end in 5, but 95 is closest to 92. Those three numbers are just an illustration. We don't know whether Claude ever compared them.

Could the researchers change the last digit while leaving the rough estimate alone? When they suppressed the features for the 6 in 36, Claude answered 98. In a separate trial they suppressed the features for the 9 in 59 and got 91. In both trials, the features for the approximate sum stayed almost as active as before.

### How far can we trust an explanation?

**How much can we check by hand?** In the Claude 3 Sonnet study, Anthropic trained its largest SAE on the activations of a single layer. It had room for about 34 million features. Across a sample of 10 million tokens, about 65% of those features never activated. That still leaves nearly 12 million that activated at least once.

A detailed analysis of a single feature or circuit can take months of work. Even tracing one circuit in a model as small as GPT-2 Small is a research project. How much could a team check between releases of models a thousand times as large, or in a network with trillions of connections? Researchers are trying to automate the job of labeling features by asking another model what each feature responds to. There's an ouroboros here, the snake eating its own tail. We're relying on an AI we don't fully understand to explain another AI, and we still have to check its explanations.

**An interpretability illusion.** In 2021, Tolga Bolukbasi and colleagues looked at the sentences that most strongly activated neuron 221 in BERT's last layer. In a sample of questions from Quora, some of the strongest responses came from questions about the meanings of songs. In a sample from Wikipedia, the same neuron responded strongly to sentences that began with a date and described a historical event. The researchers hadn't changed BERT at all. Either sample on its own could have convinced us we'd worked out what the neuron detects.

An SAE can also give us a persuasive but incomplete picture. Which features it finds depends on its training settings, and it loses some information when it reconstructs the activations. Do the distinctions we see belong to the model, or have we imposed them through our choice of dictionary?

Even if an explanation is right, **how much control does it give us?** Suppose we identify a feature associated with deception. Can we remove it without damaging the model's ability to do other things? Suppose we use that feature to build a lie detector. Reward the model during training for answers that pass the detector, and it might learn to deceive in ways the detector misses.

We don't even know whether we can always break a large network's computations into parts a human can understand. If the interactions we lose by studying each part separately are what make the computation work, we could end up reading tea leaves, only with charts.

### What could an AI microscope tell us before release?

In "The Urgency of Interpretability," Dario Amodei describes an "MRI for AI" that could help us spot deception, power-seeking and hidden goals before we deploy powerful models. To make these checks a routine part of quality control during training, we'd need reliable SAEs, circuit tracing and a way to check automatically generated descriptions of features.

Suppose we ask a model to check its own work. The same feature keeps activating during these tests. We turn it down and the model stops reporting its mistakes. Has it started hiding mistakes, or has it stopped noticing them?

Mechanistic interpretability alone won't solve alignment. An intervention gives us evidence we couldn't get from the model's answers alone. Even then, the change in behavior can have more than one explanation. We still need behavioral tests, red-teaming and limits on what the model can access.

In the Bestiary, mechanistic interpretability is neither predator nor prey. It's the lantern you carry into the cave. You might spot the monster before it shows itself, but the light doesn't reach every corner.

**Sources**

- Olah C. et al. "[Zoom In: An Introduction to Circuits](https://distill.pub/2020/circuits/zoom-in/)." *Distill*, 2020.
- Nanda N. et al. "[Progress measures for grokking via mechanistic interpretability](https://arxiv.org/abs/2301.05217)." 2023.
- Elhage N. et al. "[Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html)." *Transformer Circuits Thread*, Anthropic, 2022.
- Bricken T., Templeton A. et al. "[Towards Monosemanticity: Decomposing Language Models With Dictionary Learning](https://transformer-circuits.pub/2023/monosemantic-features/index.html)." Anthropic, 2023.
- Templeton A., Conerly T. et al. "[Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html)." Anthropic, 2024. (Golden Gate Claude)
- Lindsey J. et al. "[On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)." Anthropic, 2025.
- Ameisen E., Lindsey J. et al. "[Circuit Tracing: Revealing Computational Graphs in Language Models](https://transformer-circuits.pub/2025/attribution-graphs/methods.html)." Anthropic, 2025.
- Bolukbasi T. et al. "[An Interpretability Illusion for BERT](https://arxiv.org/abs/2104.07143)." 2021.
- Amodei D. "[The Urgency of Interpretability](https://www.darioamodei.com/post/the-urgency-of-interpretability)." 2025.
