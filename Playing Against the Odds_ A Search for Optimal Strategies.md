---
title: 'Playing Against the Odds: A Search for Optimal Strategies'

---

# Playing Against the Odds: A Search for Optimal Strategies

## An interesting game

Imagine a game played by 2 players, say Alice and Bob. Both of them are a team, they both win or both lose. Their goal is to coordinate their answers to win the game. However, once the game starts, they are placed in separate rooms and all communication is forbidden.

### Rules of the game

1. Alice and Bob decide a strategy before the game starts.
2. They enter separate rooms and they are each given a bit $x, y \in \{0, 1\}$ respectively.
3. They are not allowed to communicate and are supposed to give a bit $a, b \in \{0, 1\}$ as output respectively.
4. Alice and Bob win the game if their answers satisfy the condition:
$$
a \oplus b = x \cdot y
$$

We are interested in finding the optimal strategy for this game.

### Beyond this puzzle: Nonlocal games

This looks like a very simple game, but it is a part of a deeply studied area of mathematics and computer science. Such games are known as **nonlocal games**. Since Alice and Bob cannot communicate with each other, they cannot share their inputs and must rely on their pre-agreed strategy. We will try to find the best strategy for the game described above and calculate its success rate.

### The best payoff

What is the best Alice and Bob can do using classical strategies?
Since they can pre-agree on a strategy, the most powerful classical approach is a **deterministic strategy**. This means they decide on a fixed rule beforehand. Let's say Alice's rule is a function $A(x)$ that outputs her bit $a$, and Bob's rule is a function $B(y)$ that outputs his bit $b$.

We will try to find a perfect strategy in which they always win. We test all four possible scenarios:

1. **If $x=0, y=0$:** They need $A(0) \oplus B(0) = 0$, which simplifies to $A(0) = B(0)$.
2. **If $x=0, y=1$:** They need $A(0) \oplus B(1) = 0$, which simplifies to $A(0) = B(1)$.
3. **If $x=1, y=0$:** They need $A(1) \oplus B(0) = 0$, which simplifies to $A(1) = B(0)$.
4. **If $x=1, y=1$:** They need $A(1) \oplus B(1) = 1$, which simplifies to $A(1) \neq B(1)$.

In a perfect strategy, all 4 conditions must be true. The first 3 conditions imply that $A(1) = B(1)$, whereas the 4th condition is that $A(1) \neq B(1)$. This is a contradiction, so such a strategy is not possible.

Any strategy can win on at most 3 scenarios. The maximum winning probability can be:
$$
P_{\text{win}} = \frac{3}{4} = 75\%
$$

#### What if we use randomness?
They might also use a randomized strategy. For example, they might flip a coin to decide their outputs. This actually doesn't help them. A randomized strategy is simply a **convex combination** (a weighted average) of different deterministic strategies. Since *every* deterministic strategy fails at least one case, any weighted average of them can never exceed 75%. 

#### Can we achieve a 75% payoff?
Consider the strategy where Alice and Bob agree to completely ignore their inputs and **always output the bit \(0\)**.

1. **If $x=0, y=0$:** They output $a=0, b=0$. The condition is $0 \oplus 0 = 0 \cdot 0 \implies 0 = 0$. **(Win)**
2. **If $x=0, y=1$:** They output $a=0, b=0$. The condition is $0 \oplus 0 = 0 \cdot 1 \implies 0 = 0$. **(Win)**
3. **If $x=1, y=0$:** They output $a=0, b=0$. The condition is $0 \oplus 0 = 1 \cdot 0 \implies 0 = 0$. **(Win)**
4. **If $x=1, y=1$:** They output $a=0, b=0$. The condition is $0 \oplus 0 = 1 \cdot 1 \implies 0 = 1$. **(Lose)**

Therefore, the classical optimal payoff of the game is exactly:
$$
P_{\text{classical}} = \frac{3}{4} = 75\%
$$

#### Is this the best payoff of a strategy ever devised?
**Well, NO.**

## The CHSH Game: A Gateway to Quantum Information

It turns out that the exact game discussed above is famous. It is known as the **CHSH game**, named after physicists John Clauser, Michael Horne, Abner Shimony, and Richard Holt, who formulated it in 1969. 

For decades, some people argued that there were "hidden variables" that determined the outcomes of experiments. The CHSH game provided a concrete, mathematically testable way to prove that the universe cannot be described by classical local hidden variables. This game is not just a historical curiosity; it is a foundational tool in modern physics and mathematics:

*   **Nobel Prize:** In 2022, John Clauser was [awarded the Nobel Prize in Physics](https://www.nobelprize.org/prizes/physics/2022/press-release/) for his work experimentally testing the CHSH inequalities.
*   **Quantum Cryptography:** The CHSH game is the basis for [Device-Independent Quantum Key Distribution](https://ietresearch.onlinelibrary.wiley.com/doi/full/10.1049/qtc2.70030). If Alice and Bob play this game and win more than \(75\%\) of the time, they can certify non-classical correlations and guarantee that their communication channel is secure from eavesdroppers.
*   **Mathematics:** It is a cornerstone of **Quantum Information Theory** and is deeply connected to **Operator Algebras**, where we study the [norms of operators on Hilbert spaces](https://arxiv.org/abs/1512.00419).

### How do we break the 75% ceiling?
We need Alice and Bob to share a resource that is non-classical. First, some useful quantum principles are explained in brief:

#### 1. Entanglement: A Shared Wavefunction

In classical physics, two objects can be correlated, but each has its own independent state. In quantum mechanics, two particles can be **entangled**. This means they are described by a single, shared wavefunction that **cannot be factored** into the product of the individual wavefunctions of each particle. 

The particles lose their individual identities and behave as one unified system, even when separated by a large distance. Measuring one particle instantly gives you some information about the other also.

*   **For a concise explanation:** [Quantum Entanglement – Wikipedia](https://en.wikipedia.org/wiki/Quantum_entanglement) or [NASA Science: What is Quantum Entanglement?](https://science.nasa.gov/what-is-quantum-entanglement/)

#### 2. Measurement: Choosing an Angle
Unlike a classical bit, which is just a 0 or 1, a quantum state can be measured along different **bases** (think of them as different angles on a dial). 

There is no fixed outcome of measurement along a dial; it returns 1 with a certain probability and 0 the remaining times. The probability of getting the outcomes depends on the **angle** between the state being measured and the basis vector. This is where the trigonometric function appears.

The probability of getting a certain outcome is given by the **Born rule**, which states that the probability is the square of the inner product between the state being measured and the basis vector. For a qubit, this inner product is the cosine of the angle $\theta$ between the two vectors, so the probability becomes $\cos^2(\theta)$.

For a concise, math-oriented explanation of this probability rule, see the [Born rule on Wikipedia](https://en.wikipedia.org/wiki/Born_rule).

In the CHSH game, Alice and Bob will use these angle choices to maximize their winning probability.

### Breaking the Ceiling with Angles

Now how exactly do Alice and Bob use angles to beat the 75% classical limit?

#### Step 1: The Correlation Formula
Suppose Alice and Bob share an entangled state. Quantum mechanics tells us that if Alice measures her qubit at angle $a$ and Bob measures his at angle $b$, the **correlation** $E(a,b)$ between their outputs (where outputs are $+1$ or $-1$) is given by the cosine of the difference between their angles:
$$
E(a,b) = \cos(a - b)
$$
If they measure at the exact same angle, $E = \cos(0) = 1$ (perfectly correlated). If they measure at a $90^\circ$ difference, $E = \cos(90^\circ) = 0$ (completely random).

#### Step 2: The Winning Probability Formula
Instead of outputs $a, b \in \{0, 1\}$, let's use $A, B \in \{+1, -1\}$, where $0 \to +1$ and $1 \to -1$. The winning condition for the game, $a \oplus b = x \cdot y$, can now be written as a simple product:
$$
A \cdot B = (-1)^{x \cdot y}
$$
If they win, $A \cdot B = (-1)^{x \cdot y}$, so the quantity $(-1)^{x \cdot y} A B$ equals $+1$. If they lose, it equals $-1$.

The mathematical "reward" for a single round gives $1$ if they win and $0$ if they lose. This is calculated by the expression:
$$
\text{Reward} = \frac{1 + (-1)^{x \cdot y} A B}{2}
$$

Inputs $x$ and $y$ are given uniformly at random. Therefore, the total probability of winning $P$ is the average of this reward over all 4 possible inputs:
$$
P = \frac{1}{4} \sum_{x,y \in \{0,1\}} \frac{1 + (-1)^{x \cdot y} \langle A_x B_y \rangle}{2}
$$
$\langle A_x B_y \rangle$ is the **expected correlation** between their answers, which we called $E(a_x, b_y)$ above.

Now, we will expand this sum for the four cases: $(x,y) = (0,0), (0,1), (1,0), (1,1)$.
*   For $(0,0)$: $(-1)^0 = 1$, giving $E(a_0, b_0)$
*   For $(0,1)$: $(-1)^0 = 1$, giving $E(a_0, b_1)$
*   For $(1,0)$: $(-1)^0 = 1$, giving $E(a_1, b_0)$
*   For $(1,1)$: $(-1)^1 = -1$, giving $-E(a_1, b_1)$

There is minus sign on the last term. Expanding the sum and factoring out the $\frac{1}{2}$ from the numerator and the $\frac{1}{4}$ outside gives:
$$
P = \frac{1}{8} \Big( (1 + E(a_0, b_0)) + (1 + E(a_0, b_1)) + (1 + E(a_1, b_0)) + (1 - E(a_1, b_1)) \Big)
$$
$$
P = \frac{1}{2} + \frac{1}{8} \Big( E(a_0, b_0) + E(a_0, b_1) + E(a_1, b_0) - E(a_1, b_1) \Big)
$$

#### Step 3: Deriving the Optimal Angles

The correlation $E(a,b) = \cos(a-b)$ can be seen as the dot product of two unit vectors on a circle: $E = \vec{a} \cdot \vec{b}$. Look at the sum inside our probability formula that we want to maximize:
$$
S = E(a_0, b_0) + E(a_0, b_1) + E(a_1, b_0) - E(a_1, b_1)
$$
We can group these terms by Alice's vectors:
$$
S = \vec{a_0} \cdot (\vec{b_0} + \vec{b_1}) + \vec{a_1} \cdot (\vec{b_0} - \vec{b_1})
$$

By the **Cauchy-Schwarz inequality**, the dot product is maximized when the vectors point in the exact same direction. So, Alice should choose $\vec{a_0}$ to point in the direction of $(\vec{b_0} + \vec{b_1})$, and $\vec{a_1}$ in the direction of $(\vec{b_0} - \vec{b_1})$.

If she does this, the maximum value of $S$ is simply the sum of the lengths of Bob's combined vectors:
$$
S_{\text{max}} = \|\vec{b_0} + \vec{b_1}\| + \|\vec{b_0} - \vec{b_1}\|
$$

Now, let the angle between Bob's vectors $\vec{b_0}$ and $\vec{b_1}$ be $\theta$. Since they are unit vectors, we can use the law of cosines:
*   $\|\vec{b_0} + \vec{b_1}\| = \sqrt{2 + 2\cos\theta} = 2\cos(\theta/2)$
*   $\|\vec{b_0} - \vec{b_1}\| = \sqrt{2 - 2\cos\theta} = 2\sin(\theta/2)$

So, the sum becomes:
$$
S_{\text{max}} = 2\cos(\theta/2) + 2\sin(\theta/2)
$$
Using the identity $\cos x + \sin x = \sqrt{2}\sin(x + 45^\circ)$, this is maximized when $\theta/2 = 45^\circ$, meaning $\theta = 90^\circ$. 

Thus, Bob should choose his angles to be $90^\circ$ apart. The standard choice is:
*   Bob chooses $b_0 = 45^\circ$ and $b_1 = -45^\circ$.

Alice chooses her optimal vectors:
*   $\vec{b_0} + \vec{b_1}$ points at $0^\circ$, so Alice chooses $a_0 = 0^\circ$.
*   $\vec{b_0} - \vec{b_1}$ points at $90^\circ$, so Alice chooses $a_1 = 90^\circ$.

Put these optimal angles into $E = \cos(a-b)$:
1. $E(a_0, b_0) = \cos(0^\circ - 45^\circ) = \cos(-45^\circ) = \frac{1}{\sqrt{2}}$
2. $E(a_0, b_1) = \cos(0^\circ - (-45^\circ)) = \cos(45^\circ) = \frac{1}{\sqrt{2}}$
3. $E(a_1, b_0) = \cos(90^\circ - 45^\circ) = \cos(45^\circ) = \frac{1}{\sqrt{2}}$
4. $E(a_1, b_1) = \cos(90^\circ - (-45^\circ)) = \cos(135^\circ) = -\frac{1}{\sqrt{2}}$

#### Step 4: Calculating the Maximum Probability
Putting these back into the probability formula:
$$
P = \frac{1}{2} + \frac{1}{8} \left( \frac{1}{\sqrt{2}} + \frac{1}{\sqrt{2}} + \frac{1}{\sqrt{2}} - \left(-\frac{1}{\sqrt{2}}\right) \right)
$$
$$
P = \frac{1}{2} + \frac{1}{8} \left( \frac{4}{\sqrt{2}} \right) = \frac{1}{2} + \frac{1}{2\sqrt{2}}
$$

Rationalizing the denominator:
$$
P = \frac{1}{2} + \frac{\sqrt{2}}{4} = \frac{2 + \sqrt{2}}{4}
$$

#### Step 5: The Tsirelson Bound – The Quantum Limit

From our optimal choice of measurement angles, we obtained:
$$
S_{\max} = 2\sqrt{2}
$$

The winning probability is related to the CHSH expression by (Mentioned Above):
$$
P_{\text{win}} = \frac{1}{2} + \frac{S}{8}
$$

Putting the maximum value of $S$, we get:
$$
\begin{aligned}
P_{\text{win}}^{Q}
&= \frac{1}{2} + \frac{2\sqrt{2}}{8} \\[6pt]
&= \frac{1}{2} + \frac{\sqrt{2}}{4} \\[6pt]
&= \frac{2+\sqrt{2}}{4}
\end{aligned}
$$

This gives us a winning probability of approximately $85.36\%$, beating the classical limit of $75\%$.

But is this the best that quantum mechanics can possibly achieve?

The answer is yes. The **Tsirelson bound**, named after physicist Boris Tsirelson, states that for any quantum strategy, the CHSH expression satisfies:
$$
\boxed{|S| \leq 2\sqrt{2}}
$$
The proof of the Tsirelson bound is not covered here. For a detailed proof, see [Tsirelson's original 1980 paper, "Quantum Generalizations of Bell's Inequality"](https://doi.org/10.1007/BF00417500).

Thus, no quantum strategy can achieve a higher winning probability in the CHSH game than:
$$
\boxed{
P_{\text{win}}^{Q,\max}
= \frac{2+\sqrt{2}}{4}
\approx 85.36\%
}
$$

Our choice of measurement angles achieves this upper bound, which means the strategy we constructed is the optimal among all quantum strategies.

**An interesting observation:** Classical strategies are restricted to a maximum CHSH value of $2$, whereas quantum mechanics allows a value of $2\sqrt{2}$. This gap is the result of quantum nonlocality that makes the CHSH game very remarkable.

## Related Readings

- [Bell's Theorem](https://plato.stanford.edu/entries/bell-theorem/) — Stanford Encyclopedia of Philosophy
- [Bell Nonlocality](https://doi.org/10.1103/RevModPhys.86.419) — Brunner et al.
- [Quantum Generalizations of Bell's Inequality](https://doi.org/10.1007/BF00417500) — B. S. Tsirelson (1980)
- [Connection between Bell Nonlocality and Bayesian Game Theory](https://doi.org/10.1038/ncomms3057) — Brunner and Linden
- [Nonlocal Games](https://groups.uni-paderborn.de/fg-qi/courses/UPB_INTRO_QUANTUM/S2020/notes/Lecture%205%20-%20Non-local%20games.pdf) — Lecture Notes
- [CHSH Inequality and Tsirelson's Bound](https://qm.qft.org/foundations/chsh-inequality/) — A mathematical derivation
- [CHSH Game - IBM Quantum Platform](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/entanglement-in-action/chsh-game) — A remarkable article