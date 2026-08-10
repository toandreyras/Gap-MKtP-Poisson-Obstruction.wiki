The project presents a formal mathematical resolution to the complexity class equality problem (P ≠ NP, in the non-standard formulation $${EXP} \not\subseteq {NC}^1/\{poly}$$) by demonstrating a super-polynomial separation via a combinatorial barrier for the meta-computational problem of Levin's time-bounded Kolmogorov complexity (Gap-MKtP).
The theoretical framework of the proof overcomes classical cryptographic and logical barriers (Razborov–Rudich, Baker–Gill–Solovay, and Aaronson–Wigderson) through the synergy of algebraic-harmonic analysis and complexity magnification.

This system of equations is used to solve the problem:

$$
\begin{flalign}
& \mathcal Kt(x) = \min\limits_{M, a, t} \Big({\vert{}M\vert{} + \vert{}a\vert{} + \lceil \log_2 t \rceil \;\Big\vert{}\; M(a) = x \text{ in } t \text{ steps} \Big\)}, & \text{(1.1)} \\  
& \text {Gap-MKtP} {[s_1(N),s_2(N)]}(x) = \begin{cases} 1, & \text{if } Kt(x) \le s_1(N), \\ 
0, & \text{if } Kt(x) \ge s_2(N), \\ 
*, & \text{otherwise (gap promise)}, \end{cases} & \text{(1.2)} \\ 
& L_{U_2\oplus}^{\text{direct}}(\text{Gap-MKtP}) = \max\limits_{\mathcal{P} \in \Pi_m} \sum\limits_{i=1}^m \log_2 \big\vert{} \mathcal{S}_{V_i}(\text{Gap-MKtP}) \big\vert{} \le c_0 N \log_2 N \ll N^{1+\epsilon} & \text{(1.3)} \\
\end {flalign} 
$$
$$
\begin{flalign}
& \Phi_\oplus(f) = \max\limits_{\substack{V \subset \mathbb{F}_2^n \\ \text{codim}(V) = k}} \left\lbrace \log_2 \sum\limits_{\alpha \in V^\bot} \bigl| \widehat{f}(\alpha) \bigr| \right\rbrace, \quad k = \Theta(\log N), && \text{(1.4)} \\
& \Delta_{\text{adj}}(f) = \text{Ent}_{\text{Spec}}(f) - \log_2 \Phi_\oplus(f) = -\sum\limits_{\alpha \in \mathbb{F}_2^n} \widehat{f}(\alpha)^2 \log_2 \left( \widehat{f}(\alpha)^2 \right) - \log_2 \Phi_\oplus(f), && \text{(1.5)} \\
& \Phi_\oplus(\text{Gap-MKtP}) = \Omega(N^{1+\epsilon}) \implies \text{Gap-MKtP} \notin U_2\text{-Formula}\text{-}\oplus[N^{1+\epsilon}] \implies \text{EXP} \not\subseteq \text{NC}^1/\text{poly} \implies \mathbf{P \neq NP}, && \text{(1.6)} \\
& L_{U_2\oplus}(\text{Gap-MKtP}) = \Omega(N^{1+\epsilon}) \iff \left( \Phi_\oplus(\text{Gap-MKtP}) = \Omega(N^{1+\epsilon}) \;\lor\; \Delta_{\text{adj}}(\text{Gap-MKtP}) = \Omega(\log^2 N) \right), && \text{(1.7)} \\
\end {flalign} 
$$

#NPNproblem #MKtP #ClayMath

## Licensing
The source code and mathematical formulas in this repository are licensed under the MIT License. 
The text content is licensed under the CC BY-NC 4.0 License.
