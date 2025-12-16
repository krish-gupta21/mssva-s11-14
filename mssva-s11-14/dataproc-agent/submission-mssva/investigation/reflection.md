# Reflection

This investigation demonstrated how security-relevant issues often arise from implicit assumptions and design decisions rather than isolated coding errors. Broken trust in input metadata, unclear memory ownership, and insufficient telemetry allowed failures to remain undetected during normal execution.

Instrumentation and sanitizers proved essential for understanding internal behavior and exposing silent failures. The exercise reinforced the importance of validating assumptions, defining ownership contracts, and designing systems with visibility and failure awareness in mind.