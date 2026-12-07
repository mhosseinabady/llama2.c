## The results of running llama2.c
(base) mohammad@alienware:~/ws/llm-fpga/llama2.c$ ./run ./stories15M.bin 
One day, a little boy named Tim went to the park. He was eager to play with his friends. They played on the swings and the slide. They were very happy.
Then, Tim saw a big shadow on the ground. He was scared. He ran to his friend, Sam. "Sam, look!" Tim said. "There's a big shadow over there!"
Sam looked and saw it too. He was not scared anymore. "It's just a tree," Sam said. They all laughed and played more games in the park. They had a fun day at the park.
achieved tok/s: 80.459770


 MATMUL PROFILE ===

| matrix | time | percentage | number of calls|
| ----------| ------| ------|------------|
| WQ:| 0.0501 s| 3.26%| calls=762| 
| WK:| 0.0506 s|     3.30%|   calls=762| 
| WV:|      0.0507 s|     3.30%|   calls=762| 
| WO:|      0.0501 s|     3.26%|   calls=762| 
| W1:|      0.1331 s|     8.67%|   calls=762| 
| W2:|      0.1439 s|     9.38%|   calls=762| 
| W3:|      0.1334 s|     8.69%|   calls=762| 
| WCLS:|    0.9229 s|    60.13%|   calls=127| 

TOTAL MATMUL: 1.5348 s

**Important**: These percentages represent the distribution of time spent in the profiled matrix multiplications, not the total inference execution time.
## Three important observations
**Observation 1: WCLS is the largest bottleneck**

WCLS accounts for approximately 60% of the measured matrix multiplication time.

WCLS performs the final projection from the hidden representation to vocabulary logits:

<p align="center"> 

$$logits = W_{cls}x$$
</p>

This operation calculates a score for every token in the vocabulary.

Notice that WCLS was called only 127 times, compared with 762 calls for each of the other operations.

Despite fewer calls, WCLS consumed considerably more time.

This suggests that the final vocabulary projection is computationally expensive.

Observation 2: Feedforward operations are significant

Combining W1, W2 and W3:

TFFN=0.1331+0.1439+0.1334T_{FFN}=0.1331+0.1439+0.1334TFFN​=0.1331+0.1439+0.1334 TFFN=0.4104 s\boxed{T_{FFN}=0.4104\text{ s}}TFFN​=0.4104 s​

This represents approximately 26.74% of the profiled matrix multiplication time.

These operations are particularly interesting for FPGA acceleration because they involve large matrix-vector multiplications.

Observation 3: Attention projections are relatively inexpensive

Combining WQ, WK, WV and WO:

TAttentionProj=0.2015 sT_{AttentionProj}=0.2015\text{ s}TAttentionProj​=0.2015 s

Approximately 13.13% of the profiled matrix multiplication time.

However, this does not include the complete attention computation, such as attention scores, softmax and weighted value accumulation.