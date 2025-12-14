Local Differential Privacy Design

Local Differential Privacy (LDP) provides strong data protection by transforming each measurement before transmission so that the server never receives raw sensitive data. The privacy guarantee states that an observer cannot confidently infer the user’s true value from the randomized version.

Noise Mechanisms

We explored two mechanisms relevant to this system. Geo-indistinguishability applies noise proportional to distance, enabling generalized regions rather than exact coordinates. Randomized response, historically used in sensitive surveys, selects among multiple plausible reports according to a distribution governed by ε (epsilon). These methods differ in structure but share the goal of making any single record nondeterministic.

Role of the Privacy Budget

The privacy budget represents how easily noisy data can be distinguished from true data. A smaller ε means greater uncertainty. Campus administrators do not require pinpoint accuracy; identifying broad areas of weak signal strength is often sufficient. Therefore, the system can tolerate moderate noise. Future teams will empirically evaluate ε ranges that preserve analytical utility while maximizing protection.

Industry Comparisons

Apple and Google use LDP to gather statistics such as emoji usage and browser telemetry without storing exact user behaviors. Their success demonstrates LDP’s practicality and scalability, supporting our choice of this privacy model.

LDP will eventually become a core component of the application once integrated fully next semester.
