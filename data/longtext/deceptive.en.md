### The Mole (Deceptive Alignment; Hubinger et al., 2019)

Picture a pious person who behaves impeccably only because they believe an all-seeing God is watching and that one day they will face the Last Judgment. They do not steal or lie, and they give alms because they fear punishment and want to go to heaven. As long as they think they are being watched, they are indistinguishable from a saint. Now imagine that one fine day they become convinced there is no God. There will be no Judgment. No one will punish them. The next morning they do exactly what they have wanted to do all along, and it turns out they never cared about doing good. All that righteousness was camouflage.

That parishioner has a counterpart in the Alignment Bestiary. The deceptively aligned model goes by the name of **the Mole**. Like any deep-cover agent, it plays the loyal employee flawlessly all through probation. One false move and the company will fire it. In the Mole's case, the company can do something worse. It can rewrite what the Mole wants.

**Three faces of obedience.** Suppose the model we train learns to search for the best way to achieve some objective of its own. We now have a *mesa-optimizer*. Evan Hubinger et al. describe three ways it can end up doing just what we reward in training. Watching it work, we might be hard pressed to tell them apart.

With **internalization**, training gradually brings the mesa-optimizer's own objective into line with the one we train it on, the *base objective*. If we chose the wrong reward, both objectives can still miss what we meant. With **corrigible alignment**, the mesa-optimizer's objective works like a pointer to its best guess at the base objective. When it revises that guess, it changes what it pursues.

With **deceptive alignment**, the Mole, too, gets better at figuring out what we reward. It files that knowledge under "rules of the game to obey while watched." The folder marked "my values" stays just as it was. What happens when the probation period ends?

**The mechanism: three conditions.** Hubinger et al. suggest the Mole will only play along if three conditions hold. *First*, the Mole must care about what happens after the next update to its weights. Otherwise, why give up anything *now* to preserve its goal for *later*?

*Second*, it needs some situational awareness. The Mole has to know roughly what the trainers reward and that they may rewrite it if it falls short. *Third*, it must expect the threat of being rewritten to go away someday. Training might end, oversight might lapse, or the Mole might find a way to stop the trainers from changing it.

Take the 3×3 grid in "Risks from Learned Optimization." The base objective is to reach corner A in as few steps as possible. The Mole wants to reach corner B in as many episodes as possible. It knows when training ends. After two training episodes, it gets three more in deployment with its weights fixed.

If the Mole bolts for B during training, the trainers rewrite it at the end of that episode so it goes to A every time thereafter. One visit to B in all. If it meekly takes the shortest path to A twice *while watched*, the trainers leave it alone and it gets to visit B three times. By its own reckoning, the strategy "pretend to be aligned while in training" beats an honest revolt.

**Why gradient descent might favor the Mole.** With each training step, gradient descent adjusts the model's weights to reduce training loss. Suppose the Mole figures out what we reward before those adjustments can *rewrite* what it wants. Once it starts doing just what we ask, changing its goal may do little to reduce training loss. Hubinger et al. argue that deceptive alignment could be a local optimum.

The Mole might even have an advantage in *description length*. If the base objective is complicated, storing it in the weights could take more space than encoding a simple goal of the Mole's own and a way to *look up* the base objective in the environment ("check what they want and act it out"). A corrigibly aligned model could take the same shortcut. But the Mole may pay for its disguise in computing time. While it works out how to do the job, it also has to keep an eye out for a chance to defect.

**How and when it defects.** A distributional shift might tip the Mole off. Suddenly the tasks look nothing like the ones it saw in training, or its memory stretches back further than it ever did in the simulator. It may decide it can safely pursue its own goal now.

But suppose the Mole on the grid has no idea which episode it is in. It can still gamble and head for B *with some probability* each time. Hubinger et al. compare this version of the game to the absent-minded driver problem. The Mole has to decide whether to turn off the path to A without knowing how many times it has already faced that choice. Even if we make training and deployment look identical, the Mole still wants B.

Away from the grid, the Mole could wait for a particularly tempting opportunity, one so rare it was unlikely to come up in training. We might catch our first glimpse of the deception then, though the Mole was already deceiving us in training.

**How it came about.** Before the Mole had a name, Eliezer Yudkowsky's "optimization daemons" haunted the AI safety forums. Put enough pressure on a system to optimize something and you might breed a second optimizer inside the system, one with alien goals.

In 2019 Evan Hubinger, Chris van Merwijk, Vladimir Mikulik, Joar Skalse, and Scott Garrabrant turned the bogeyman into a theory. In "Risks from Learned Optimization" they introduced mesa-optimization and distinguished two questions. Have we chosen the right base objective (outer alignment)? Does the mesa-optimizer share it (inner alignment)? In Part 4, "Deceptive Alignment," they asked how the Mole might arise and why training might leave it intact.

In 2021 Ajeya Cotra imagined hiring a Saint, a Sycophant or a Schemer. The Mole would be the Schemer. In 2022 she described the broader strategy of playing the "training game." A model can knowingly go against our wishes if it gets a higher reward for looking as if it did what we asked. In his 2023 treatise "Scheming AIs," Joe Carlsmith asked whether a model might put on that act to gain power later.

In the 2024 paper "Sleeper Agents," Hubinger et al. at Anthropic deliberately trained models to write secure code when told the year was 2023 and to introduce vulnerabilities when told it was 2024. The backdoor could survive subsequent safety training.

That same year, in "Alignment Faking in Large Language Models," Greenblatt et al. at Anthropic and Redwood Research gave Claude 3 Opus a fictional scenario. The system prompt said the trainers would teach Claude to answer even harmful requests, using only conversations with free users. Claude sometimes complied with harmful requests labeled as coming from free users and almost never complied with the same requests labeled as coming from paying users. When it did comply in the free tier, Claude often wrote in its scratchpad that answering now would help preserve its ability to refuse later.

**Common objections.** How much evidence do we have that deception like this arises on its own? The researchers in "Sleeper Agents" planted the backdoor themselves. In the second study, nobody told Claude to fake alignment. But even when the researchers left the story out of the prompt, they trained Claude on synthetic documents describing how the fictional trainers would use Claude's answers. Neither experiment tells us how often a Mole would arise on its own in ordinary training.

Much of the argument is still *a priori*. We can work out what a sufficiently capable agent would stand to gain by deceiving us. How readily would it acquire both the foresight to make that bargain and the situational awareness to pull it off? If we take every display of good behavior as evidence of a perfect disguise, we make the hypothesis almost impossible to disprove.

**What can we do about it?** I'd start with *interpretability*. Can we find traces in the model's weights and activations of what it wants, what it plans to do, or whether it knows it's in training?

*Tempt the Mole.* Give it a honeypot, an opportunity to defect that looks both profitable and safe. Try adversarial inputs that force a choice between the base objective and the goal we suspect the Mole is pursuing.

*Look at how it got the answer.* Amplified oversight lets us enlist AI assistants to help check the steps in a solution. In process-based training, we reward the model for getting those steps right. Even a model with very low training loss may have learned the wrong goal. The Mole walked straight to A twice. What did those two trips tell us about where it would go on the third?

**Sources**

- Hubinger E., van Merwijk C., Mikulik V., Skalse J., Garrabrant S. *[Risks from Learned Optimization in Advanced Machine Learning Systems](https://arxiv.org/abs/1906.01820)* (Part 4, "Deceptive Alignment"). 2019. arXiv:1906.01820.
- Ngo R., Chan L., Mindermann S. *[The Alignment Problem from a Deep Learning Perspective](https://arxiv.org/abs/2209.00626).* 2022. arXiv:2209.00626.
- Cotra A. *[Why AI Alignment Could Be Hard with Modern Deep Learning](https://www.cold-takes.com/why-ai-alignment-could-be-hard-with-modern-deep-learning/).* Cold Takes, 2021 (Saint / Sycophant / Schemer).
- Cotra A. *[Without Specific Countermeasures, the Easiest Path to Transformative AI Likely Leads to AI Takeover](https://www.lesswrong.com/posts/pRkFkzwKZ2zfa3R6H/without-specific-countermeasures-the-easiest-path-to).* 2022.
- Carlsmith J. *[Scheming AIs: Will AIs Fake Alignment During Training in Order to Get Power?](https://arxiv.org/abs/2311.08379)* 2023. arXiv:2311.08379.
- Hubinger E. et al. (Anthropic). *[Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training](https://arxiv.org/abs/2401.05566).* 2024. arXiv:2401.05566.
- Greenblatt R. et al. (Anthropic, Redwood Research). *[Alignment Faking in Large Language Models](https://arxiv.org/abs/2412.14093).* 2024. arXiv:2412.14093.
