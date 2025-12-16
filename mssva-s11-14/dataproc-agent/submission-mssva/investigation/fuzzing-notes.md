# Fuzzing Notes

The dataproc-agent relies heavily on input-controlled metadata fields such as record_count and flags, which directly influence memory allocation and control flow.

Manual testing with valid input files is unlikely to expose issues related to extreme values, malformed headers, or truncated input. Simple fuzzing techniques, such as random byte input and boundary-value testing, were sufficient to drive the program into abnormal execution states.

Fuzzed inputs produced unrealistic record counts that were accepted without validation, demonstrating that additional bugs and undefined behavior paths are reachable only through fuzzing. These behaviors highlight the importance of fuzz testing for systems that process untrusted or semi-trusted binary inputs.