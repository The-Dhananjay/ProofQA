# Security boundaries

ProofQA is a local developer tool. Never publish its audit server or live evidence to the internet. Only test systems you own or are authorized to test. No credential handling or mutation endpoints are supported. Treat collected responses as potentially sensitive; they remain local. 

The pinned Irys MCP dependency currently has an unresolved transitive Zod advisory GHSA-mrhx-c7xc-m3w5. ProofQA bounds requests, check counts and payload sizes, invokes a limited set of MCP operations over local stdio, and supplies no arbitrary third-party tool arguments. This limits exposure, not a complete fix. Do not deploy publicly. Update when an upstream-compatible patch is available. Please report vulnerabilities through GitHub private vulnerability reporting if enabled; do not include secrets or real customer evidence in public issues.
