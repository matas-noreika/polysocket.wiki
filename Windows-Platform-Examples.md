## Why Windows is Different

Windows sockets require:
- Explicit initialization (WSAStartup)
- Explicit cleanup (WSACleanup)
- Different headers (winsock2.h)

That's why POSIX code cannot be reused directly.

Examples: TODO
