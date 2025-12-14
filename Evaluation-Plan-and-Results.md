Evaluation Plan and Results

Evaluation was conducted to ensure system stability, data reliability, and user comfort.


In addition to validating the basic sensing pipeline, we conducted a more structured evaluation to understand how well the system captured the dynamic conditions of campus Wi-Fi. We segmented the collected data into location contexts—academic buildings, outdoor transitions, residential zones, and high-traffic student areas—and compared how metrics behaved across these environments. This allowed us to verify that the app responded sensitively to environmental changes rather than generating uniform or artificially flat readings.
We also examined the consistency of measurement frequency under different device states, such as when the phone was locked, running multiple apps, or placed in a backpack. The foreground service proved reliable in all situations, which is important for real-world deployments where users may not actively monitor the app. Finally, we evaluated the completeness of exported CSV files to ensure no data loss occurred during batch uploads. These evaluations collectively demonstrated that the prototype is technically sound and capable of supporting a larger-scale study once privacy protections are fully implemented.

Data-Collection Reliability

Testing involved walking through buildings, hallways, outdoor walkways, and dining areas while logging continuously. We observed consistent intervals between measurements, no service interruptions, and accurate logs. Timestamps aligned properly with expected device movement patterns.

Visualization-Based Validation

Python plots revealed transitions consistent with physical environments. RSSI declined when entering concrete-rich buildings. Throughput dipped during high-traffic periods. Link speed increased in areas with denser access-point deployments. These patterns confirmed that the sensing pipeline reflects real-world network behavior.

Battery and UX Observations

Device battery drop was moderate and acceptable. The foreground notification communicated activity clearly. These results indicate that the system is suitable for real-world deployment once privacy protections are fully implemented.
