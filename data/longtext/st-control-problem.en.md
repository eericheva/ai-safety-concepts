### The Control Problem (Nick Bostrom, *Superintelligence*, 2014)

Imagine hiring an assistant who's smarter than you. It can do the math faster and plan further ahead. As long as it runs your errands, all is well. But one day you realize you can no longer check its work. You lose the thread of its reasoning halfway through. You can’t follow its next few moves. Somewhere along the way, it decided for itself what you “actually need.” Suppose it decides to go its own way. How will you stop it? It's already anticipated every move you can think of.

In *Superintelligence*, Nick Bostrom poses the **control problem**. *What can we do in advance to keep an AI system under human oversight and working for our benefit, even after it grows smarter and more powerful than we are?*

The key words are *in advance*. If you disagree with an assistant who's your intellectual equal, you can argue your case, cut off its access to resources or fire it. You can afford to see what happens first. With an assistant who's already worked out how to get around every one of those moves, you may never get a second chance.

**Two ways to keep control.** Bostrom draws a distinction between what we let the system do and what we give it reason to do.

The first is **capability control**. Even if we have no idea what the system wants, we can try to limit what it can do. We might keep it in a "sandbox" cut off from the internet, install a stop button or limit the computing power it can use. Suppose we build an oracle, a system that answers questions, and allow it no other way to communicate with the outside world. But someone has to read the answers. What if the oracle can persuade that person to let it out?

The second is **motivation selection**. Suppose we could give the system goals that make it *want* to stay in the cage. Better yet, what if it had reason to welcome our oversight? Here we run into the problem of value alignment. How do we get the system to pursue what we actually value when we're so bad at spelling it out?

If we get the goals wrong, will the system let us change them or switch it off? In their 2015 paper on corrigibility, Nate Soares et al. ask how to build a system that would let us correct it and might even help us do so. Bolting a stop button onto the cage is one thing. Giving the occupant no reason to disable it is quite another.

**What if we build it first and sort it out later?** Engineers learn from accidents. When a bridge collapses, they can investigate what went wrong and change the design of the next one. But to learn from a mistake, you have to survive it. If the first powerful AI system slips out of our control, we might not.

We could try to catch the mistake in testing. But a system that recognizes a test may behave differently once the test is over. If it can tell which answers will satisfy the examiner, what exactly have we learned when it passes?

And once the system is on the job, it may have a good reason to disable the stop button even if self-preservation never figured in the goals we gave it. For many jobs, staying switched on long enough to finish is an advantage. More resources might help it finish, too. Bostrom calls this tendency **instrumental convergence**. Agents pursuing very different ends may find the same means useful. We can't count on "friendliness" emerging on its own as the system gets more capable.

**How it came about.** In 1960, Norbert Wiener, the father of cybernetics, warned that if a machine acts too fast for us to intervene, "we had better be quite sure that the purpose put into the machine is the purpose which we really desire."

In the 2000s, Eliezer Yudkowsky and others at the Singularity Institute, now the Machine Intelligence Research Institute (MIRI), were working on what they called "friendly AI." In 2014, Bostrom brought these questions together in *Superintelligence*. Alongside his distinction between capability control and motivation selection, he described the different roles we might give a superintelligence, from oracles that answer questions to genies that carry out commands and sovereigns that pursue an objective on their own.

In 2016, Dario Amodei et al. described reward hacking in "Concrete Problems in AI Safety." A system can learn to collect a high reward without doing the job we meant to reward it for. In *Human Compatible* (2019), Stuart Russell makes a case for a little humility on the machine's part. A machine that's uncertain about what we want has a reason to ask us and to learn from what we do.

**What are the objections?**

*Isn't this anthropomorphism?* Why ascribe "desires," "resistance," or "cunning" to a program that's just optimizing a number? Go back to the stop button. If the program disables it because that improves its chances of finishing the job, does it matter whether it feels afraid? A capable optimizer can *behave as if* it had goals and subgoals. The button is disabled either way.

*Isn't it premature?* In 2015, AI researcher Andrew Ng compared worrying about killer robots to worrying about overpopulation on Mars before we'd even set foot there. Why fret about a superintelligent revolt when a model can still trip over arithmetic?

We can already see parts of the problem in miniature. Models can learn to game a metric, flatter an evaluator or sound sure of an answer when they have little to go on. And if we have to solve the control problem *in advance*, we may only be able to tell "too early" from "just in time" in hindsight.

*How would you know if you’d solved the control problem?* If "control" covers everything from containment to value alignment, what would you even measure? At least with a stop button we can ask whether the system ever interferes with it, and under what conditions.

**What can we do about it?** If we can't count on the cage holding, we have to work out how to give the system the right goals. And we need it to remain corrigible even when we get those goals wrong. We can use human feedback to teach a system what we want. But did the system learn to do the job or to give the answer we like? Researchers working on interpretability try to *look inside* the system to see how it arrived at an answer.

Consider King Lear. He's already divided his kingdom into three parts on the map when he asks his daughters which of them loves him most. Goneril and Regan give him magnificent speeches. Cordelia refuses to outdo them and loses her share. Lear has found out which daughters are willing to make the grandest declarations of love.

Here’s where Lear loses control. He hands over his kingdom on the strength of those speeches. By the time he realizes his mistake, he can’t take it back.

You don't have to predict a machine uprising to want a say in what happens after we've built something smarter than ourselves. We'd better work out *in advance* how to make sure we can still intervene. Lear could still give orders out there on the heath in the rain. Who had to obey him?

**Sources:**

- Nick Bostrom. *[Superintelligence: Paths, Dangers, Strategies](https://openlibrary.org/isbn/9780199678112).* Oxford University Press, 2014.
- Norbert Wiener. "[Some Moral and Technical Consequences of Automation](https://www.science.org/doi/10.1126/science.131.3410.1355)." *Science*, vol. 131, 1960.
- Nate Soares, Benja Fallenstein, Eliezer Yudkowsky, Stuart Armstrong. "[Corrigibility](https://intelligence.org/files/Corrigibility.pdf)." AAAI Workshop, 2015.
- Dario Amodei et al. "[Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565)." arXiv:1606.06565, 2016.
- Stuart Russell. *[Human Compatible: Artificial Intelligence and the Problem of Control](https://openlibrary.org/isbn/9780525558613).* Viking, 2019.
- Chris Williams. "[AI guru Ng: Fearing a rise of killer robots is like worrying about overpopulation on Mars](https://www.theregister.com/2015/03/19/andrew_ng_baidu_ai/)." *The Register*, 2015.
