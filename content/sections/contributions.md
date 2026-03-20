The primary contributions of this work are summarized as follows:

**[1]** We characterize error propagation and the subsequent formation of false consensus within LLM-MAS as a system-level security risk. To quantify this risk, we propose a process-oriented propagation abstraction with unified state variables and coverage metrics, enabling the transition from local deviations to collective consensus to be tracked at the system level.
   
**[2]** We identify three categories of endogenous vulnerabilities through a systematic analysis of mainstream LLM-MAS frameworks and diverse topologies: cascade amplification of minor errors, topological fragility, and consensus inertia during multi-round collaboration.

**[3]** We instantiate a directed consensus corruption strategy that follows the proposed propagation mechanism. The results show that attackers can exploit confirmation and context reuse in collaborative workflows to spread errors by injecting only a minimal number of seeds at limited cost, substantially increasing the probability of convergence to a targeted false consensus.

**[4]** We introduce a lineage-graph-based governance mechanism for the detection and intervention of information flow. The method tracks propagation paths and intervenes on demand to suppress error diffusion and the solidification of consensus while preserving information integrity, and we evaluate the trade-off between safety gains and overhead costs.
