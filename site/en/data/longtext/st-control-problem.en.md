### The Control Problem (Nick Bostrom, *Superintelligence*, 2014)

Imagine hiring an assistant who's smarter than you. It can do the math faster and plan further ahead. At first, you can check how it handles the errands you give it. One day you realize you can't do that anymore. You lose the thread of its reasoning halfway through and you can't predict what it'll do next. Now it starts doing what it thinks you need, even when you've asked it to do something else. How could you stop it if it had already anticipated every move you could think of?

In *Superintelligence*, Nick Bostrom raises what he calls the **control problem**. In other words, what can we do in advance to keep an AI system under human oversight and working for our benefit, even after it grows smarter and more powerful than we are?

The key words are *in advance*. With an assistant who's your intellectual equal, you can afford to wait and see what it does, as long as you can still stop it. If you disagree, you can argue your case, cut off its access to resources or fire it. With an assistant who's already worked out how to get around every one of those moves, you may never get a second chance.

**Two ways to keep control.** Bostrom distinguishes between limiting what the system can do and choosing the goals it will pursue.

The first approach is **capability control**. Even if we have no idea what the system wants, we can try to limit what it can do. We might keep it in a "sandbox" cut off from the internet, install a stop button or limit the computing power it can use. Suppose we build an oracle that can communicate with the outside world only by answering questions. Someone still has to read the answers, and the oracle might persuade that person to let it out.

The second approach is **motivation selection**. Think of the sandbox as a cage. Could we give the system a reason to stay inside even if it could find a way out? Better yet, what if it had reason to welcome our oversight? Here we run into the problem of value alignment. How do we get the system to pursue what we actually value when we're so bad at spelling it out?

If we get the goals wrong, will the system let us change them or switch it off? In their 2015 paper "Corrigibility," Nate Soares et al. ask how to build a *corrigible* system, one that would let us correct it and might even help us do so. Even if we bolt a stop button onto the cage, we still have to make sure the occupant has no reason to disable it.

**Why it's risky to wait.** Engineers learn from accidents. When a bridge collapses, they can investigate what went wrong and change the design of the next one. But to learn from a mistake, you have to survive it. If the first powerful AI system slips out of our control, we might not.

We could try to catch the mistake in testing. But a system that recognizes a test may behave differently once the test is over. If it can tell which answers will satisfy the examiner, even a perfect score may tell us little about how it'll behave outside the test.

Once the system is on the job, it may have a good reason to disable the stop button even if self-preservation never figured in the goals we gave it. For many tasks, its chances of success go up if we can't switch it off halfway through. More resources might help it finish, too. Agents pursuing very different ends may find the same means useful. Bostrom calls this tendency **instrumental convergence**. We can't count on "friendliness" emerging on its own as the system gets more capable.

**How the idea developed.** In 1960, Norbert Wiener, the father of cybernetics, warned that if a machine acts too fast for us to intervene, "we had better be quite sure that the purpose put into the machine is the purpose which we really desire."

In the 2000s, Eliezer Yudkowsky and others at the Singularity Institute, now the Machine Intelligence Research Institute (MIRI), were working on what they called "friendly AI." In 2014, Bostrom brought these questions together in *Superintelligence*. He also described three roles a superintelligence might play, from oracles that answer questions to genies that carry out commands and sovereigns that pursue an objective on their own.

In 2016, Dario Amodei et al. described reward hacking in "Concrete Problems in AI Safety." A system can learn to collect a high reward without doing the job we meant to reward it for. In *Human Compatible* (2019), Stuart Russell makes a case for a little humility on the machine's part. A machine that's uncertain about what we want has a reason to ask us and to learn from what we do.

**Objections**

*Isn't this anthropomorphism?* Why ascribe "desires," "resistance," or "cunning" to a program that's just optimizing a number? Suppose the program disables the stop button because that improves its chances of finishing the job. Does it matter whether it feels afraid? A capable optimizer can *behave as if* it had goals and subgoals. The button is disabled either way.

*Isn't it premature?* In 2015, AI researcher Andrew Ng compared worrying about killer robots to worrying about overpopulation on Mars before we'd even set foot there. Why fret about a superintelligent machine rebelling when a model can still trip over arithmetic?

We can already see parts of the problem in miniature. Models can learn to get high scores without doing the task, flatter an evaluator or sound sure of an answer when they have little to go on. And if we have to solve the control problem *in advance*, we may not know until later whether we started too early or just in time.

*How would you know if you'd solved the control problem?* If "control" covers everything from containment to value alignment, how would you measure success across such different tasks? With a stop button, at least, we can check under what conditions the system tries to prevent us from switching it off and whether it succeeds.

**How can we still intervene?** If we can't count on the cage holding, we have to work out how to give the system the right goals. We also need **corrigibility** so we can change those goals if we get them wrong.

We can use human feedback to teach a system what we want. But from a model's answer alone, it's hard to tell whether the model learned to do the job or just to guess which answer we'd like. Researchers working on interpretability try to *look inside* the model to see how it arrived at an answer.

Consider King Lear. He has already marked out three shares of his kingdom on a map when he asks his daughters which of them loves him most. Goneril and Regan give him magnificent speeches. Cordelia refuses to outdo them and loses her share. Lear's test tells him which daughters are willing to make the most eloquent declarations of love. It can't tell him which daughter loves him most.

Lear hands over his kingdom on the strength of those speeches. By the time he realizes his mistake, he can't take it back.

You don't have to predict a machine uprising to want a say in what happens after we've built something smarter than ourselves. We'd better work out *in advance* how to make sure we can still intervene. Out on the heath in the pouring rain, Lear could still give orders. He could no longer make Goneril and Regan obey him.

**Sources:**

- Nick Bostrom. *[Superintelligence: Paths, Dangers, Strategies](https://openlibrary.org/isbn/9780199678112).* Oxford University Press, 2014.
- Norbert Wiener. "[Some Moral and Technical Consequences of Automation](https://www.science.org/doi/10.1126/science.131.3410.1355)." *Science*, vol. 131, 1960.
- Nate Soares, Benja Fallenstein, Eliezer Yudkowsky, Stuart Armstrong. "[Corrigibility](https://intelligence.org/files/Corrigibility.pdf)." AAAI Workshop, 2015.
- Dario Amodei et al. "[Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565)." arXiv:1606.06565, 2016.
- Stuart Russell. *[Human Compatible: Artificial Intelligence and the Problem of Control](https://openlibrary.org/isbn/9780525558613).* Viking, 2019.
- Chris Williams. "[AI guru Ng: Fearing a rise of killer robots is like worrying about overpopulation on Mars](https://www.theregister.com/2015/03/19/andrew_ng_baidu_ai/)." *The Register*, 2015.
