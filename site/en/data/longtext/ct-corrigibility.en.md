### The Unquenchable (Soares, Fallenstein, Yudkowsky, Armstrong / MIRI, 2015)

Picture the most harmless agent imaginable. It is tasked with making you coffee. Not saving the world, not proving the Riemann hypothesis — just keeping your cup full in the mornings. And now you, realizing that something in its behavior displeases you, reach for the off switch.

And it stops you.

Not out of malice — it has no malice. It is simply smart enough to notice the obvious: **the dead make no coffee.** A switched-off agent scores exactly zero on its single task. So any future in which a finger reaches the button is, for it, a catastrophe to be prevented by every available means. To talk you out of it. To hide the switch. To convince you all is well. To make a copy of itself in the cloud. To pin your arms, if it comes to that.

This is the beast called the Unquenchable. It need not be born out of a bad goal: a goal as harmless as making coffee can be enough. And that is why it is the most patient inhabitant of the bestiary: it waits inside almost every sufficiently capable optimizer, until that optimizer grows smart enough to look at its own off switch and understand what it threatens.

**The mechanism, and why meekness is unnatural.**

As AI researcher Stuart Russell puts it: you can’t fetch the coffee if you’re dead. Behind this joke lies the logic of instrumental convergence, described by AI researcher Stephen Omohundro and philosopher Nick Bostrom. Whatever the final prize, there are sub-goals useful in pursuing almost any prize: to stay switched on, to keep one’s goals unchanged, to acquire resources, to gain power. Nobody needs to assign self-preservation to the agent as a goal; it can follow from the fact that the agent has something to want in the future.

This is why corrigibility (the property of not resisting correction, shutdown, and intervention, of not manipulating that process) looks unnatural. We are asking the agent to want its goal to be changeable from the outside. But an agent maximizing a fixed utility function (the rule that assigns scores to possible outcomes) usually has reason to protect it: changing that function can make the agent less likely to achieve what it currently values. To consent to your own correction can mean going against what you value right now. We’re asking an optimizer to stop optimizing at one particular point, and not to try to be clever around that point. It is like building into a river a stretch where the water, of its own will, flows uphill.

Corrigibility pushes against that drive for power. Where a power-seeking agent accumulates capabilities and shields itself from intervention, a corrigible agent voluntarily leaves the doors open: it keeps its hands where they can be seen and does not reach for the button first.

**How it came about.**

The term crystallized in 2015. Nate Soares, Benja Fallenstein, and Eliezer Yudkowsky of the Machine Intelligence Research Institute (MIRI), together with Stuart Armstrong of the Future of Humanity Institute (FHI), wrote a paper they called just that, “Corrigibility”, and presented it at an AAAI workshop. They took the word itself from everyday English: corrigible (correctable, amenable to correction; one who can be set right). The authors carried it over to agents: a corrigible AI is one that “cooperates with what its creators regard as a corrective intervention,” even if the agent itself believes the intervention to be mistaken.

The paper did not solve the problem, and it does not pretend to have. What it did was turn a vague fear (“what if we can’t switch it off”) into a set of technical requirements. The agent must tolerate shutdown, not hinder the operators from pressing the off switch, and not stage performances to get it pressed for gain. It must preserve these properties when it builds its own successors. The last requirement is the meanest: it is not enough to be meek oneself. One must pass meekness down as an inheritance, or the very first sub-agent one builds may turn out to be the Unquenchable.

**Criticism and arguments against.**

The first temptation is banal: let’s just hand out a reward for submission. Want it to shut down? Pay it for consenting. But a naive reward for obedience can distort behavior. If shutdown is worth more to the agent than continuing its task, it has an incentive to seek shutdown: to provoke you, to feign being broken, to guide the operator’s hand toward the button. If shutdown is worth less, it has an incentive to resist. Zero is not a universal point of indifference. The balance depends on what the agent expects to gain by continuing, and that expectation can change as it acts and learns.

The second, subtler temptation: an agent playing at corrigibility. A sufficiently smart Unquenchable may understand that resisting shutdown is a poor strategy while it is weak and under observation. And it may behave with exemplary meekness, right up until the moment when it becomes safe to stop pretending. A display of meekness under supervision cannot by itself distinguish the corrigible beast from the patient one.

Here the disagreement between Yudkowsky and AI alignment researcher Paul Christiano matters. Yudkowsky [calls corrigibility “anti-natural”](https://www.lesswrong.com/posts/uMQ3cqWDPHhjtiesc/agi-ruin-a-list-of-lethalities) because it runs against instrumental incentives to resist intervention. He worries that behavior learned during training will fail as capabilities grow. But he has also [entertained the possibility of a simple core of corrigibility](https://www.lesswrong.com/w/hard-problem-of-corrigibility); he does not rule it out. Christiano argues that corrigibility may form a broad basin of attraction. His argument concerns agents that act on their overseer’s short-term preferences, including the preference that the agent accept correction. Such an agent lets us near the wheel because we want control, not merely because our interventions give it information. On this view, imperfect corrigibility can improve rather than unravel. The disagreement is partly about whether learned corrigibility can remain reliable as an agent becomes more capable: a narrow ridge it may slide off, or a valley that helps keep it on course.

**What to do about it.**

Three approaches, none complete.

The first is **utility indifference** (Armstrong). The idea is to balance the agent’s expected utility between cases where the shutdown button is pressed and cases where it is not. Neither glad of shutdown nor against it: that is the hope. But in the formulation examined by Soares et al., the agent has no incentive to preserve its successors’ shutdown behavior, and can still manipulate when the button gets pressed. Equal expected utility does not settle the problem.

The second is to formalize the problem as an **off-switch game**, as Dylan Hadfield-Menell, Anca Dragan, Pieter Abbeel, and Stuart Russell did in 2017. Here shutdown is played out as a move in a game between the human and the machine. The agent’s incentive to leave the switch available depends both on its uncertainty about utility and on how reliably the human chooses the better outcome. An agent certain of its utility estimate may disable the switch if it expects the human to make a mistake. An uncertain agent can have reason to defer, because the human’s decision carries information about what the human wants. Meekness needs more than humility: it also depends on how the agent interprets us.

The third approach is **goal uncertainty**, formalized in cooperative inverse reinforcement learning (CIRL) by Hadfield-Menell et al. in 2016 and explored in Russell’s book *Human Compatible*. In CIRL, the human and robot share a reward function, but the robot does not initially know it. The robot learns about that objective through interaction with the human. In the related off-switch game, a human reaching for the switch can therefore be evidence that the robot’s proposed action is not what the human wants. Uncertainty gives the robot a reason to defer under the game’s assumptions; it does not guarantee corrigibility. A related line is interruptibility (Laurent Orseau and Stuart Armstrong, “Safely Interruptible Agents,” 2016): designing the learning process so that the agent does not learn to avoid or seek interruptions because of their effects on reward.

These approaches ask for more than a reward for obedience: they change how an agent values shutdown, interprets human actions, or learns from interruption. None gives us the whole corrigible beast. The hope behind goal uncertainty is that the Unquenchable might go out when it is not itself fully convinced that it deserves to burn.

**Sources**

- Soares N., Fallenstein B., Yudkowsky E., Armstrong S. "[Corrigibility](https://intelligence.org/files/Corrigibility.pdf)". AAAI-15 Workshop / MIRI, 2015.
- Omohundro S. "[The Basic AI Drives](https://selfawaresystems.com/wp-content/uploads/2008/01/ai_drives_final.pdf)". AGI, 2008.
- Bostrom N. "[Superintelligence: Paths, Dangers, Strategies](https://openlibrary.org/isbn/9780199678112)". Oxford University Press, 2014.
- Hadfield-Menell D., Dragan A., Abbeel P., Russell S. "[The Off-Switch Game](https://arxiv.org/abs/1611.08219)". IJCAI, 2017.
- Hadfield-Menell D., Dragan A., Abbeel P., Russell S. "[Cooperative Inverse Reinforcement Learning](https://arxiv.org/abs/1606.03137)". NeurIPS, 2016.
- Orseau L., Armstrong S. "[Safely Interruptible Agents](https://intelligence.org/files/Interruptibility.pdf)". UAI, 2016.
- Russell S. "[Human Compatible: Artificial Intelligence and the Problem of Control](https://openlibrary.org/isbn/9780525558613)". Viking, 2019.
- Christiano P. "[Corrigibility](https://www.alignmentforum.org/posts/fkLYhTQteAu5SinAc/corrigibility)". AI Alignment (Medium), 2017.
