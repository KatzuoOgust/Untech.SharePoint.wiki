```cs
using Untech.SharePoint.Common.Diagnostics;
Logger.Instance.Endpoints[typeof(DebuggerLoggingEndpoint)] = new DebuggerLoggingEndpoint();
```