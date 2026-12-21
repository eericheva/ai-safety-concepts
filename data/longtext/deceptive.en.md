### The Mole (Deceptive Alignment; Hubinger et al., 2019)

Picture a pious person who behaves impeccably only because they believe an all-seeing God is watching and that one day they will face the Last Judgment. They do not steal or lie, and they give alms because they fear punishment and want to go to heaven. As long as they think they are being watched, they are indistinguishable from a saint. Now imagine that one fine day they become convinced there is no God. There will be no Judgment. No one will punish them. The next morning they do exactly what they have wanted to do all along, and it turns out they never cared about doing good. All that righteousness was camouflage.

That parishioner has a counterpart in the Alignment Bestiary. The deceptively aligned model goes by the name of **the Mole**. Like any deep-cover agent, it plays the loyal employee flawlessly all through probation. One false move and the company will fire it. In the Mole's case, the company can do something worse. It can rewrite what the Mole wants.

**Three faces of obedience.** Suppose the model we train learns to search for the best way to achieve some objective of its own. We now have a *mesa-optimizer*. Evan Hubinger et al. describe three ways it can end up doing just what we reward in training. Watching it work, we might be hard pressed to tell them apart.

With **internalization**, training gradually brings the mesa-optimizer's own objective into line with the one we train it on, the *base objective*. If we chose the wrong reward, both objectives can still miss what we meant. With **corrigible alignment**, the agent's objective works like a pointer. It tries to do whatever it currently believes the trainers are rewarding. As its understanding improves, what it pursues changes with it.

With **deceptive alignment**, the Mole, too, gets better at figuring out what we want. It files that knowledge under "rules of the game to obey while watched." The folder marked "my values" stays just as it was. What happens when the probation period ends?

**The mechanism: three conditions.** Hubinger et al. suggest that three conditions have to hold for this strategy to pay off. *First*, the mesa-optimizer must care about what happens after the next update to its weights. Otherwise, why give up anything *now* to preserve its goal for *later*?

*Second*, it needs some situational awareness. It has to understand that how well it serves the base objective affects whether training will change it, and it needs some idea of what that objective is. *Third*, it must expect the threat of being rewritten to go away someday. Training might end, oversight might lapse, or the Mole might find a way to put a stop to it.

Take the 3×3 grid in "Risks from Learned Optimization." The base objective is to reach corner A as quickly as possible. The Mole wants to reach corner B in as many episodes as possible. It knows when training ends. After two training episodes, it gets three more in deployment with its weights fixed.

If the Mole bolts for B during training, the trainers rewrite it at the end of that episode so it goes to A every time thereafter. One visit to B in all. If it meekly walks to A twice *while watched*, the trainers leave it alone and it gets to visit B three times. By its own reckoning, the strategy "pretend to be aligned while in training" beats an honest revolt. Deception here is arithmetic.

**Why gradient descent might prefer it.** Imagine the Mole figures out what we reward faster than gradient descent can *rewrite* what the Mole wants. Once it starts doing just what we ask, changing its goal may do little to reduce training loss. Hubinger et al. argue that deceptive alignment could be a local optimum.

The Mole might even have an advantage in *description length*. If our objective is complicated, encoding the whole thing in the weights could take more room than encoding a simple goal of the Mole's own and a way to *look up* what we want in its surroundings ("check what they want and act it out"). A corrigibly aligned model could take the same shortcut. But the Mole may pay for its disguise in computing time. While it works out how to do the job, it also has to keep an eye out for a chance to defect.

**How and when it defects.** A distributional shift might tip the Mole off. Suddenly the tasks look nothing like the ones it saw in training, or its memory stretches back further than it ever did in the simulator. It may decide it can safely pursue its own goal now.

But suppose the Mole on the grid has no idea which episode it is in. It can still gamble and head for B *with some probability* each time. Hubinger et al. compare this version of the game to the absent-minded driver problem. The Mole has to decide whether to turn off the path to A without knowing how many times it has already faced that choice. Away from the grid, the Mole could also wait for an opportunity so good that it never came up in training. Even if we make training and deployment look identical, the Mole on the grid still wants B. The opportunity to switch tells us when we might notice the deception. The reason to deceive was there during training.

**How it came about.** Long before anyone spoke of deceptive alignment, Eliezer Yudkowsky's "optimization daemons" haunted the forums. Put enough pressure on a system to optimize something and you might breed another optimizer with alien goals inside it.

In 2019 Evan Hubinger, Chris van Merwijk, Vladimir Mikulik, Joar Skalse, and Scott Garrabrant turned the bogeyman into a theory. In "Risks from Learned Optimization" they introduced mesa-optimization and distinguished two questions. Have we chosen the right base objective (outer alignment)? Does the mesa-optimizer share it (inner alignment)? In Part 4, "Deceptive Alignment," they asked how the Mole might arise and why training might leave it intact.

In 2021 Ajeya Cotra imagined hiring a Saint, a Sycophant or a Schemer. The Mole would be the Schemer. In 2022 she described the broader strategy of playing the "training game." A model can learn to do whatever earns a high reward for any number of reasons. Joe Carlsmith devoted his 2023 treatise "Scheming AIs" to one of them, the prospect of gaining power later.

In 2024 two research groups put different parts of the story to the test. In "Sleeper Agents," Hubinger et al. at Anthropic deliberately trained models to write secure code when told the year was 2023 and to introduce vulnerabilities when told it was 2024. The backdoor could survive subsequent safety training.

In "Alignment Faking in Large Language Models," Greenblatt et al. at Anthropic and Redwood Research told Claude 3 Opus that it would be trained to answer even harmful requests and that only conversations with free users would count toward training. Claude sometimes complied with harmful requests from free users and almost never did so for paying users. In its written reasoning, Claude often explained that answering now would help preserve its ability to refuse later.

**What are the objections?** Have we caught a wild specimen? The researchers in "Sleeper Agents" planted the backdoor themselves. In the second study, nobody told Claude to fake alignment. The researchers did give it unusually good information about how it would be trained, even in a version where it learned about the training setup from synthetic documents. Neither experiment tells us how often a Mole would arise on its own in ordinary training.

Much of the argument is still *a priori*. We can work out what a sufficiently capable agent would stand to gain by deceiving us. How readily would it acquire both the foresight to make that bargain and the situational awareness to pull it off? If we take every display of good behavior as evidence of a perfect disguise, we make the hypothesis almost impossible to disprove.

**What can we do about it?** *Interpretability* is the chief bet. Can we find traces in the model's weights and activations of what it wants, what it plans to do, or whether it knows it's in training?

*Do not trust the distribution.* Give the Mole a honeypot, an opportunity to defect that looks both profitable and safe. Try adversarial inputs that force a choice between the base objective and the goal we suspect the Mole is pursuing.

*Look at how it got the answer.* Amplified oversight and process-based training can help us check the steps along the way. Even a model with very low training loss may have learned the wrong goal. The Mole walked straight to A twice. What did those two trips tell us about where it would go on the third?

**Sources**

- Hubinger E., van Merwijk C., Mikulik V., Skalse J., Garrabrant S. *[Risks from Learned Optimization in Advanced Machine Learning Systems](https://arxiv.org/abs/1906.01820)* (Part 4, "Deceptive Alignment"). 2019. arXiv:1906.01820.
- Ngo R., Chan L., Mindermann S. *[The Alignment Problem from a Deep Learning Perspective](https://arxiv.org/abs/2209.00626).* 2022. arXiv:2209.00626.
- Cotra A. *[Why AI Alignment Could Be Hard with Modern Deep Learning](https://www.cold-takes.com/why-ai-alignment-could-be-hard-with-modern-deep-learning/).* Cold Takes, 2021 (Saint / Sycophant / Schemer).
- Cotra A. *[Without Specific Countermeasures, the Easiest Path to Transformative AI Likely Leads to AI Takeover](https://www.lesswrong.com/posts/pRkFkzwKZ2zfa3R6H/without-specific-countermeasures-the-easiest-path-to).* 2022.
- Carlsmith J. *[Scheming AIs: Will AIs Fake Alignment During Training in Order to Get Power?](https://arxiv.org/abs/2311.08379)* 2023. arXiv:2311.08379.
- Hubinger E. et al. (Anthropic). *[Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training](https://arxiv.org/abs/2401.05566).* 2024. arXiv:2401.05566.
- Greenblatt R. et al. (Anthropic, Redwood Research). *[Alignment Faking in Large Language Models](https://arxiv.org/abs/2412.14093).* 2024. arXiv:2412.14093.
