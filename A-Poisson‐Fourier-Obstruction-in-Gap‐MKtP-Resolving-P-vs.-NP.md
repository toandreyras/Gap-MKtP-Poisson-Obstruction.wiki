### UPD: The pre-proof is hereby withdrawn as false.

This project establishes a formal mathematical separation of computational complexity classes (the non-uniform $P \neq NP$ separation, asymptotically stated as $\text{EXP} \not\subseteq \text{NC}^1/\text{poly}$) via Hardness Magnification applied to the meta-computational promise problem of Levin's time-bounded Kolmogorov complexity ($\text{Gap-MKtP}$).
Classical combinatorial lower-bound techniques are fundamentally restricted by a subfunction entropy deficit, yielding a trivial barrier of O($N \log N$). To overcome this obstruction, we introduce the Affine Wiener-Nechiporuk Spectral Lift ($\Phi_\oplus$) alongside a novel Probabilistic Spectral Shrinkage Lemma. By explicitly unpacking affine projections via the Boolean Poisson-Fourier Phase Shift Law, we map the dual subspace $\text{Im}(A^T)$ and phase modulators $(-1)^{\gamma \cdot x_0}$ to rigorously track Fourier coefficient aliasing.
We resolve the epistemic non-injectivity problem (kernel semantic collapse) by constructing a Galois-adjoint functor pair ($\mathcal{F} \dashv \mathcal{G}$), where destructive interference (phase cancellation) is explicitly quantified by an adjoint spectral gap ($\Delta_{\text{adj}}$) derived from Fourier-Entropy-Influence inequalities. We prove that the expected survival of this gap under random affine restrictions, $`\mathbb{E}_{A,b} [\max(\Phi \oplus X, \Delta_{\text{adj}})] = \Omega(N^{1+\epsilon})`$, triggers a magnification phase transition. This framework rigorously bypasses the Razborov-Rudich Natural Proofs barrier, as well as relativization and algebrization obstacles.
Beyond structural complexity, our equations formally guarantee the existence of infinitely-often one-way functions ($\text{io-OWF}$) and provide an exact linear-algebraic metric for evaluating the resilience of symmetric cryptographic primitives against spectral cryptanalysis.

This system of equations is used to solve the problem:

$$
\begin{aligned}
& Kt(x) = \min\limits_{M, a, t} \{ |M| + |a| + \lceil \log_2 t \rceil \mid M(a) = x \text{ in } t \text{ steps} \} && (1.1)\\  
& \text{Gap-MKtP}_{s_1(N), s_2(N)} = \begin{cases} 
1, & \text{if } Kt(x) \le s_1(N), \\ 
0, & \text{if} Kt(x) \ge s_2(N), \\ 
*, & \text{otherwise(gap promise)}, 
\end{cases} &&\text(1.2)\\
& L_{U_2\oplus}^{\text{direct}}(\text{Gap-MKtP}) = \max_{\mathcal{P} \in \Pi_m} \sum_{i=1}^m \log_2 \left| \mathcal{S}_{V_i}(\text{Gap-MKtP}) \right| \le c_0 N \log_2 N \ll N^{1+\epsilon} &&\text(1.3)\\
& \text{Let } V(A, b) = \{ x \in \mathbb{F}_2^n \mid A x = b \}, \quad \text{Im}(A^T) = V^\bot, \quad \text{rank}(A) = k &&\text(1.4a)\\
& \widehat{f|_V}(\alpha) = 2^{-k} \sum_{\gamma \in \text{Im}(A^T)} \widehat{f}(\alpha \oplus \gamma) (-1)^{\gamma \cdot x_0} \quad \text{(Normalized poisson shift)} &&\text(1.4b)\\
&\Pr_{\alpha \sim \mathbb{F}_2^n} \left[ \left| \widehat{\text{Gap-MKtP}}(\alpha) \right| \ge \frac{\delta}{2^{n/2}} \right] \ge 1 - e^{-\Omega(n^\epsilon)} \quad \text{(Fourier anti-concentration)} &&\text(1.4c)\\
&\Phi_\oplus(f|_V) = \log_2 \sum_{\alpha \in \mathbb{F}_2^n / \text{Im}(A^T)} \left| \widehat{f|_V}(\alpha) \right| &&\text(1.4d)\\
& \text{Let } \mathcal{E}_V = \sum_{\alpha} \widehat{f|_V}(\alpha)^2. \quad H_{\text{spec}}(f|_V) = -\sum_{\alpha} \left( \frac{\widehat{f|_V}(\alpha)^2}{\mathcal{E}_V} \right) \log_2 \left( \frac{\widehat{f|_V}(\alpha)^2}{\mathcal{E}_V} \right) &&\text(1.5a)\\
&\Delta_{\text{adj}}(f|_V) = H_{\text{spec}}(f|_V) - \Phi_\oplus(f|_V) \quad \text{(Adjoint spectral gap)} &&\text(1.5b)\\
&\mathbb{E}_{V(A,b)} \left[ \max \left( \Phi_\oplus(f|_V), \Delta_{\text{adj}}(f|_V) \right) \right] \le \mathcal{O}(2^{-\Gamma k}) \cdot L_{U_2\oplus}(f) \quad \text{(Spectral shrinkage)} &&\text(1.6)\\
& \max_{V} \left( \Phi_\oplus(\text{Gap-MKtP}|_V) \right) = \Omega(N^{1+\epsilon}) \implies \text{Gap-MKtP} \notin U_2\text{-Formula-}\oplus[N^{1+\epsilon}] \implies \\
& \implies \text{EXP} \not\subseteq \text{NC}^1/\text{poly} \implies \mathbf{P \neq NP} &&\text(1.7)\\
& L_{U_2\oplus}(\text{Gap-MKtP}) = \Omega(N^{1+\epsilon}) \iff \\
& \iff \Pr_{V(A,b)} \left[ \Phi_\oplus(\text{Gap-MKtP}|_V) = \Omega(N^{1+\epsilon}) \lor \Delta_{\text{adj}}(\text{Gap-MKtP}|_V) = \Omega(\log^2 N) \right] \ge \mu &&\text(1.8)\\
\end{aligned}
$$


#PvsNPproblem⁠ #GapMKtP⁠ #HardnessMagnification⁠ #⁠PoissonFourierPhaseShift⁠ #⁠SpectralShrinkageLemm #PNPproblem #MKtP #ClayMath

## Licensing
The source code and mathematical formulas in this repository are licensed under the MIT License. 
The text content is licensed under the CC BY-NC 4.0 License.
