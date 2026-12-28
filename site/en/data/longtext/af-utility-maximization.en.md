### Expected utility maximization (von Neumann and Morgenstern, 1947)

Give an agent a plum. It prefers an apple to a plum, a plum to a pear, and a pear to an apple. Suppose it's willing to pay a penny each time you offer to swap its fruit for one it likes better. It trades the plum for an apple, the apple for a pear and the pear for a plum. It's back where it started, holding the very same plum, three pennies poorer.

You can milk this agent for as long as it keeps paying. But it could stop paying and still prefer a pear to an apple. One argument in AI safety takes us from an agent smart enough to avoid trades like these to a superintelligence that won't let you turn it off. How much of that prediction follows from the mathematics of rational choice?

John von Neumann and Oskar Morgenstern proved a theorem about preferences over *lotteries* in an appendix to the second edition of *Theory of Games and Economic Behavior* (1947). A lottery specifies the possible outcomes and the probability of each. For now, suppose there are only finitely many outcomes. Even a guaranteed apple counts as a lottery. You get the apple with probability 1.

You can also draw lots to decide which lottery to play. To work out your chances of winning each prize, you have to account for both draws. Call the lotteries A, B and C, and write A ≽ B if the agent considers A at least as good as B. In a modern formulation, the von Neumann and Morgenstern (VNM) theorem requires four axioms.

- **Completeness.** Given any two lotteries, the agent prefers one or considers them equally good.
- **Transitivity.** If A ≽ B and B ≽ C, then A ≽ C. Our agent prefers the apple to the plum and the plum to the pear. By transitivity, the apple should be at least as good as the pear. The agent prefers the pear.
- **Continuity.** Suppose A ≽ B ≽ C. You play A with probability p and C with probability 1 − p. There's some value of p for which the agent likes this gamble just as much as B.
- **Independence.** In one gamble you play A with probability p and otherwise play C. In the other, you play B instead of A, with the same probability p. For any 0 < p ≤ 1, the agent considers the first gamble at least as good as the second *if and only if* A ≽ B.

If the preferences satisfy all four axioms, we can assign a number, the utility u(x), to each outcome x. The same scale works for every lottery over those outcomes. Multiply each outcome's utility by its probability and add up the products. That's the *expected utility* of lottery L, or EU(L). The agent considers L₁ at least as good as L₂ *if and only if* EU(L₁) ≥ EU(L₂).

We can change where zero falls and how big a unit is. That's all the freedom we have. Mathematicians call this uniqueness up to a positive affine transformation.

The agent chooses **as if** it were maximizing expected utility. Think of the utility function as a ledger we can draw up once we know the agent's preferences. Whether the agent itself ever calculates an expectation is a separate question.

**How expected utility theory came about**

How much would you pay to play the St. Petersburg game? Toss a fair coin until you get heads. If you get heads right away, you win $2. If you flip tails and then heads, you win $4. If you flip tails twice and then heads, you win $8. Each additional tail doubles the prize.

Try pricing the ticket at the expected payout. The $2 prize contributes $2 × ½ = $1 to the average. So do the next two prizes, since $4 × ¼ = $1 and $8 × ⅛ = $1. Every possible prize adds another dollar. With no limit on the number of tosses, the sum is infinite. By that reckoning, any finite price is worth paying, even if it costs you everything you've saved.

In 1738 Daniel Bernoulli proposed a solution to the St. Petersburg paradox. Suppose the utility of money grows as the logarithm of your wealth. If you have $100, another $100 doubles your wealth. If you have $400, the same $100 increases your wealth by only a quarter. In Bernoulli's model the first increase is worth more to you.

Suppose you can afford the ticket. Subtract its price from your savings and add the prize. Take the logarithm of what you now have. That's the utility of this outcome. Repeat the calculation for every possible prize. Multiply each logarithm by the probability of winning the corresponding prize, then add up the results to get the expected utility.

If we use logarithms to base 2, doubling your wealth adds one unit of utility. Doubling the *prize* can at most double your wealth, since you keep whatever money you had left after buying the ticket. So each extra tail adds at most one unit of utility.

Your chance of winning at least $4 is ½, the chance of starting with tails. To win at least $8, you need two tails in a row at the start (¼), and for $16 or more you need three (⅛). So the first doubling adds at most ½ a unit to your expected utility, the second at most ¼ and the third at most ⅛. Since ½ + ¼ + ⅛ + … = 1, your expected utility is at most one unit higher than it would be if the same ticket guaranteed you $2. In Bernoulli's model you buy the ticket if the expected utility of your wealth after the game exceeds the utility of your savings now.

Bernoulli chose a utility scale and used it to predict choices. Von Neumann and Morgenstern showed how to work backwards from preferences to a scale. That's what makes their theorem a *representation theorem*.

Suppose you'd be equally happy taking $40 for sure or tossing a fair coin for $100 on heads and nothing on tails. Set the utility of $100 to 1 and that of $0 to 0. The gamble's expected utility is ½ × 1 + ½ × 0 = 0.5. Since the two options are equally good to you, $40 must also have a utility of 0.5 on your scale. The average payout on the coin toss is $50.

With a fair coin, we know the odds. How could I work out what odds you'd give for rain tomorrow? In 1954 Leonard Savage showed how, under certain conditions, we can infer *subjective probabilities* from preferences between bets. In this Bayesian model of rational choice, you maximize *subjective expected utility*.

One bet pays $100 if it rains tomorrow. The other pays $100 if you draw a gold ball. Both pay nothing otherwise. Three of the ten balls are gold, and you think you're equally likely to draw any of the ten balls. That gives you a 30% chance of winning the second bet. If you don't care about the weather itself and the bets are equally attractive to you, then in Savage's model you put the chance of rain at 30% too.

![Bernoulli's utility curve, a choice between $40 and a coin toss, and two bets on rain and a gold ball.](https://raw.githubusercontent.com/eericheva/ai-safety-concepts/b07c9fff24a3baa32e4e349bf479744be14a89d7/assets/methods/post-1417/utility-1.png)

*The taller white step on the left shows why an extra $100 adds more utility when you have $100 than when you have $400.*

**Why one robot disables the off switch and another lets you use it**

In "Coherent decisions imply consistent utilities", Eliezer Yudkowsky of the Machine Intelligence Research Institute (MIRI) argues that a sufficiently capable agent's decisions should increasingly fit a single utility function. The idea is that training, selection or the agent's own efforts to correct its mistakes could weed out inconsistencies that cost it money.

The fruit trades are a *money pump*. A *Dutch book* is a set of bets the agent will take one by one even though together they guarantee a loss. Suppose the agent pays 60 cents to bet on heads and another 60 cents to bet on tails, both on the same toss. Only one bet pays out. Whichever way the coin lands, the agent gets $1 back on its $1.20 and loses 20 cents.

*Coherence arguments* start from the cost of such inconsistencies. But suppose our agent has already spent two pennies trading the plum for the apple and the apple for the pear. It can keep the pear and refuse to spend another penny. It may still prefer the plum to the pear, the pear to the apple and the apple to the plum. The agent has stopped losing money, yet its preferences still violate transitivity.

Now suppose we do have two robots that maximize expected utility. You ask each in turn to bring you coffee, then reach for the off switch. Both know exactly what each action will lead to. Robot A cares more about delivering the coffee. It disables the switch and brings you coffee. Robot B gives priority to letting you interrupt it. You turn it off and get no coffee.

![The three paid fruit trades and the two robots' opposite choices when you reach for the off switch.](https://raw.githubusercontent.com/eericheva/ai-safety-concepts/b07c9fff24a3baa32e4e349bf479744be14a89d7/assets/methods/post-1417/utility-2.png)

*For each robot, the outcome it prefers has utility 1 and the other has utility 0.*

In "The Basic AI Drives" (2008), Stephen Omohundro gives the example of a chess program. The chess program can win more games if it stays on. Robot A has to stay on to deliver the coffee. When different goals give agents the same intermediate goal, that's *instrumental convergence*. Omohundro argues that for a wide range of goals it can also pay to preserve the original goal, improve one's abilities and acquire resources and power.

This is how the rational agent becomes an AI safety bogeyman. If smarter agents come to maximize expected utility, and staying on and acquiring resources helps them achieve their goals, a superintelligence might well stop you from switching it off. How do you keep an agent willing to accept human correction, including shutdown, even when that gets in the way of its task? That's part of the *corrigibility* problem.

**Where the argument runs into trouble**

*How people choose.* In Maurice Allais's paradox (1953), one of 100 tickets is drawn at random. The first option pays $1 million on every ticket. The second pays $1 million on tickets 1 through 89, $5 million on 90 through 99 and nothing on ticket 100. Many people prefer the guaranteed million.

Now tickets 1 through 89 pay nothing under either option. Everything else stays the same. You have 11 chances in 100 of winning $1 million with the first option and 10 in 100 of winning $5 million with the second. Many people who preferred the first option now prefer the second. Independence rules out this reversal because only the prize common to both options has changed. Some people stand by both choices even after the conflict is pointed out.

Language models can violate independence too. In [Mengxin Wang's test of text-davinci-003](https://mlanthology.org/neuripsw/2023/wang2023neuripsw-simple/), both the model and the human participants violated the independence axiom. When the riskier option offered a chance of a larger gain, people were more willing to take that risk than the model was.

In Daniel Ellsberg's paradox (1961), two urns contain only red and black balls. Half the balls in the first urn are red. Nobody tells you the proportions in the second. Many people prefer to draw from the first urn whether they win for drawing red or for drawing black.

This *ambiguity aversion* poses a problem for Savage's model. If you strictly prefer the first urn for red because you put the chance of red in the second below half, you must put the chance of black there above half. You should prefer the second urn for black. No single pair of probabilities for red and black in that urn explains both strict preferences.

*How should a rational agent choose?* You can defend the axioms as rules for how agents *ought* to choose. Someone who breaks them may be vulnerable to a money pump. In practice, someone else has to spot the inconsistency and offer all the trades in the right order. Leaving some choices unresolved might cost very little. If two options are incomparable to you, why would you pay to swap one for the other? And even if an ideal agent would be coherent, why should a real agent learn to be?

*Does coherence imply a goal?* I think Rohin Shah makes the strongest objection in "Coherence arguments do not entail goal-directed behavior" (2018). Suppose an outcome is the entire history of the universe, including what the agent does at each moment. You can fit a utility function to *any* behavior. Imagine an agent that twitches constantly or always chooses an action whose name begins with A. Give the highest utility to precisely those histories in which the agent behaves that way.

With that much freedom to define outcomes, the agent's actions alone can't tell you whether its preferences violate the VNM axioms. Coherence alone can't distinguish harmless twitching from the relentless pursuit of a dangerous goal. To predict instrumental convergence you need an *extra premise* about what the agent values. For example, you might restrict attention to goals defined over particular features of the world and show why acquiring resources, making copies of itself or staying on longer would help the agent achieve many of them.

*What if preferences are incomplete?* In "There Are No Coherence Theorems" (2023), Elliott Thornley challenges the claim that avoiding dominated strategies forces you to maximize expected utility. A strategy is dominated if another does at least as well in every situation and better in at least one. The VNM theorem already *assumes* completeness. It doesn't show how to exploit an agent that leaves some options unranked. The money pump arguments Thornley examines for the other three axioms also assume completeness.

In "The Shutdown Problem: Incomplete Preferences as a Solution" (2024), Thornley describes an agent for which outcomes with different shutdown times are *incomparable*. It neither prefers one to the other nor considers them equally good. No single VNM utility scale can represent that distinction. Thornley wants the agent to be *neutral* about when it shuts down, unwilling to pay to hasten or delay it.

Suppose you might turn the agent off after one minute or two. Trying to disable the switch takes ten seconds and increases the chance of getting a second minute, without guaranteeing it. For a given shutdown time, the agent values each second of work equally. The agent compares the options separately for each shutdown time, even though what it does affects how likely you are to turn it off after one minute or two.

If you turn it off after a minute, it gets 60 seconds of work done by leaving the switch alone and 50 by trying to disable it. After two minutes, the comparison is 120 seconds against 110. The agent never compares 110 seconds of work after trying to disable the switch with 60 seconds of work after leaving it alone. Those outcomes involve different shutdown times.

Under Thornley's *Timestep Dominance* rule, the agent leaves the switch alone if doing so gives it at least as much expected total utility for every possible shutdown time and more for at least one. If disabling the switch costs nothing and every comparison ends in a tie, this rule alone leaves the choice open.

**What can the VNM theorem predict?**

An expected utility maximizer is a useful worst case to consider when someone proposes giving an AI a goal and an off switch. The theorem leaves open whether training will produce such an agent and what it will value. As Shah points out, predicting coherence still wouldn't tell us what goal, if any, the agent would pursue. Could we keep an agent corrigible by deliberately leaving some outcomes incomparable, as Thornley suggests?

I'd like the agent to stop paying for trades that leave it with the same plum. Does that mean it has to want me to wait longer before switching it off?

**Sources.**

- John von Neumann, Oskar Morgenstern. *[Theory of Games and Economic Behavior](https://press.princeton.edu/books/paperback/9780691130613/theory-of-games-and-economic-behavior)* (2nd ed., 1947).
- Maurice Allais. "[Le comportement de l'homme rationnel devant le risque](https://www.jstor.org/stable/1907921)" // *Econometrica*, 1953.
- Daniel Ellsberg. "[Risk, Ambiguity, and the Savage Axioms](https://www.jstor.org/stable/1884324)" // *Quarterly Journal of Economics*, 1961.
- Stephen M. Omohundro. "[The Basic AI Drives](https://selfawaresystems.com/wp-content/uploads/2008/01/ai_drives_final.pdf)", 2008.
- Rohin Shah. "[Coherence arguments do not entail goal-directed behavior](https://www.lesswrong.com/posts/NxF5G6CJiof6cemTw/coherence-arguments-do-not-entail-goal-directed-behavior)", AI Alignment Forum, 2018.
- Elliott Thornley. "[There Are No Coherence Theorems](https://www.alignmentforum.org/posts/yCuzmCsE86BTu9PfA/there-are-no-coherence-theorems)", 2023. "[The Shutdown Problem: Incomplete Preferences as a Solution](https://philarchive.org/rec/THOTSP-8)", 2024.
