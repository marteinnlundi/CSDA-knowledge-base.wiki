# ILSpy (.NET Decompiler)

[ILSpy](https://github.com/icsharpcode/ILSpy) is an open-source decompiler for .NET assemblies — it turns compiled `.dll`/`.exe` files back into readable C# source, including class structure, field names, and method bodies.

## What it's for

Any .NET application ships as compiled Common Intermediate Language (CIL/IL), not raw C# — but that IL round-trips back to close-to-original C# far more cleanly than most other compiled languages do. ILSpy exploits that to let you read what a .NET binary actually does, without source access:

- Recovering hardcoded credentials or secrets left in a compiled application.
- Understanding the logic of a piece of .NET malware.
- Reviewing a closed-source .NET application for security issues.

The lecture's own example decompiles a login form and shows a hardcoded `globalUsername`/`globalPassword` pair compared directly against form input in plain C# — exactly the kind of embedded secret this tool is built to surface.

## See also

- [[Sysinternals Suite (PsExec, TCPView, AccessChk and More)]]
- [[Windows Privilege Escalation]]
- Reading: [[Week 07 - Windows Inside]]
