

1. Introduction

Sampling is the process of drawing random values from probability distributions. It allows AI models to generate outputs, estimate probabilities and explore possible outcomes.

2. Uniform Sampling

Every value within a range has an equal chance of being selected.

U\sim Uniform(0,1)EU=0.5,\quad Var(U)=\frac{1}{12}

Example:

X=2+(10-2)(0.5)=6

3. Inverse CDF Sampling

Converts uniform random values into samples from another distribution.

X=F^{-1}(U)

For exponential sampling:

x=\frac{-\ln(1-u)}{\lambda}

4. Rejection Sampling

Generates candidate samples and accepts or rejects them based on their probability.

P(accept)=\frac{p(x)}{Mq(x)}

It becomes inefficient in high dimensions.

5. Importance Sampling

Uses samples from another distribution and adjusts them with importance weights.

w(x)=\frac{p(x)}{q(x)}

Useful in reinforcement learning, especially PPO.

6. Monte Carlo Estimation

Uses random samples to approximate mathematical expectations.

Ef(X)\approx\frac{1}{N}\sum_{i=1}^{N}f(x_i)

For estimating π:

\pi\approx4\times\frac{\text{Points inside circle}}{\text{Total points}}

More samples generally improve accuracy.

7. MCMC and Gibbs Sampling

MCMC explores complex distributions using Markov chains. Metropolis-Hastings accepts or rejects proposed samples.

Gibbs sampling updates one variable at a time using conditional distributions.

8. Sampling in LLMs

Temperature controls randomness:

P_i=\frac{e^{z_i/T}}{\sum_j e^{z_j/T}}

* T less than 1: More predictable.
* T = 1: Normal distribution.
* T greater than 1: More random.

Top-k keeps a fixed number of likely tokens, while top-p keeps tokens based on cumulative probability.

9. Reparameterization Trick

Used in VAEs to allow gradients through sampling.

z=\mu+\sigma\epsilon

Where .

Gradients:

\frac{\partial z}{\partial\mu}=1,\quad
\frac{\partial z}{\partial\sigma}=\epsilon

10. Gumbel-Softmax and Stratified Sampling

* Gumbel-Softmax makes categorical sampling differentiable.
* Stratified sampling divides a range into sections to improve sample coverage and reduce variance.

11. Connection to Diffusion Models

Diffusion models start with random noise and gradually remove it through repeated denoising and sampling steps to generate images.

Key Takeaway

Sampling connects probability theory to practical AI. It powers text generation, image generation, reinforcement learning and statistical estimation. Understanding sampling helps explain how generative AI models make decisions and produce outputs.
