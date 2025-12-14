System Overview and Data Flow

The technical architecture for the Secure UConn Network Measurement application consists of four interconnected components: the mobile measurement app, the user interface, the AWARE study server, and a Python-based analysis pipeline. The system was intentionally designed to be modular so future teams can extend or modify individual pieces without redesigning the entire framework.

Mobile Measurement Application

The app is implemented in Android Studio using Java. It integrates the AWARE Framework, which abstracts low-level sensor access and provides a structured pipeline for contextual data collection. Through the AWARE Wi-Fi sensor, the app captures RSSI values, link speed, estimated throughput, network frequency, and connection state. AWARE stores these readings in a dedicated SQLite table, automatically applying timestamps. One key design decision was to use continuous scanning mode instead of event-triggered logging. Continuous mode ensures predictable, evenly spaced measurements even when users remain connected to the same access point. This produces smoother data for time-series analysis.

Foreground Service

AWARE runs its sensors through a foreground service that displays a persistent notification. This prevents Android from terminating the service when memory is constrained or when the phone enters deep sleep. Continuous operation is essential because even small interruptions in logging can skew data, especially during movement. Foreground service use is therefore a technical requirement for reliable sensing.

User Interface

The user interface intentionally emphasizes clarity and user control. Participants can join or leave the study, start or stop logging, export their data manually, or trigger synchronization with the server. These controls directly support ethical research practices by making data collection explicit and reversible.

Backend Study Server

The AWARE study server receives data through JSON uploads. Each batch contains measurements grouped by time range, reducing network usage and adding a small privacy benefit by decoupling sensing from upload moments. The server stores the measurements using a consistent schema, allowing future teams to add new sensors without altering existing data handling logic.

Analysis Tools

Data analysis is conducted using Python, Pandas, and Matplotlib. These tools were chosen because they are widely taught, reproducible, and ideal for working with large time-indexed datasets. Our pipeline includes cleaning steps, handling missing values, aligning metrics on timestamps, generating graphs, and performing descriptive analysis. The resulting visualizations reveal transitions between indoor and outdoor spaces, changes in AP coverage, and periods of congestion.

This architecture ensures that even teams with limited Android experience can continue development.