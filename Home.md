# Problem statement

Consider a stream of integers drawn one at a time. Within a 3 integer window, which sequence is more likely to occur first, 111 or 123? Follow on question are:
* What about 121?
* Other considerations?

# Immediate wrong answer

The immediate answer is to reason that there are $\frac{1}{10}$ choices for the first position, and similarly $\frac{1}{10}$ for positions 2 and 3. Sine the draws are _independent_, then these outcomes are equally likely with probability $\frac{1}{10}^3$. The issue lies in the independence assumption. While it is true that each draw does not affect the values of the next draw, they are correlated by treating them as a sequence. When drawn simultaneously (3 at a time), the drawing is done from the $\frac{1}{10}^3$ probability space, and the "they should be the same" answer is correct, however as a sequence we need to appeal to [Markov chains](https://en.wikipedia.org/wiki/Markov_chain).


# Markov chains to the rescue.

When drawing digits sequentially, 123 has a slight advantage over 111 because of the ability to transition back to an intermediate state. Consider the Markov chains, in the 11 mid state of the 111 sequence, there is only once digit that will give you a complete sequence (namely 1). In the 123 case when you reach 12, if you get a one, you have only regressed a single step as opposed to starting from the None state. Mutating the problem a little bit, you can see that 121 should have the same property as 111 but it does not, when you check in simulation the 121 case looks more like the 123 case. The 121 case is interesting, it's breaks the symmetry but at the front. The have seen a 1 case has a 1/10 probability of not going all the way back to None. It's only the 3 sequences that will fail linearly. The markov chains are drawn below

```mermaid
      graph TD
      
      subgraph one-two-one
          None -->|9/10| None
          12 -->|9/10| None
          1 -->|8/10| None 
          None -->|1/10| 1
          1 -->|1/10| 1 
          1 -->|1/10| 12
          12 -->|1/10| 121
           
      end

      subgraph one-two-three
          n1(none) -->|9/10| n1
          b -->|8/10| n1
          a -->|8/10| n1
          n1 -->|1/10| a[1]
          a -->|1/10| a
          b -->|1/10| a
          a -->|1/10| b[12]
          b -->|1/10| c[123]    
      end
   
      subgraph one-one-one
          n2(none) -->|9/10| n2
          d -->|9/10| n2
          e -->|9/10| n2
          n2 -->|1/10| d[1]
          d -->|1/10| e[11]
          e -->|1/10| f[111]    
      end
```

# the code

Since no one trusts the math, the code in this repo is written to simulate the problem. The conops is as follows:
1. one_run_seq will draw integers until the target sequence is observed. It tracks how many times it had to sample to get the target
1. get_data will do one_run_seq RUNS 

number of times for each of the 3 contingencies
1. qunatile stats will be logged using numpy to compute the quantiles
1. histograms for the 3 cases will be drawn using matplotlib

After the code is run, the user can visually observe a shift in the mass for the cases that have a recovery path (ie. 121 and 123). An example run looks like:
| ![Figure_1](https://github.com/ssugrim-kryptowire/markovExample/assets/134432720/d1e21b69-5fae-4357-af82-c8ed174d3077) |
| :--: |
| Distribution of observation probability mass over 10,000 runs for each case. Note how in the 123 vs 111 case, the 123 distribution has slightly more mass to the left (the blue that peeks out above the brown). The same is true for the 121 vs 111 case, but slightly less so because 121 has fewer recovery transitions. This can also be seen in the bar charts where the 121 and 123 medians are slightly lower.| 
