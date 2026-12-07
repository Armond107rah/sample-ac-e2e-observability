# 3. Recover a weather server that failed at startup
**Symptom:** Gateway tool discovery failed. To distinguish an access problem from an application failure, I inspected the runtime’s first startup messages.

1. List matching log groups in us-east-1. Several runs created similar names. Copy the full group for the failed runtime, including the generated suffix and DEFAULT. A placeholder name produced ResourceNotFoundException.
2. Query the period around the failure. At 22:22:34 UTC the traceback pointed to /app/weather.py line 3. The image had installed MCP 2.x and the source imported mcp.server.fastmcp.FastMCP, a v1 API.
3. Pin mcp==1.30.0 in app/mcp/requirements.txt and rebuild the image so the running process uses the dependency change. A successful package install alone would leave the original startup question unanswered.
4. Check for application startup complete. Connect with an MCP client, list tools, then call get_weather. Discovery returned get_weather, the tool error flag was False, and the response was Sunny.
5. Track the localhost:4317 exporter connection refusal separately. Local tool execution succeeded while log export failed. A successful tool call verifies functionality; exporter health needs its own check.

**Study prompt:** If the import works but discovery fails, inspect the endpoint path and client handshake before changing IAM. Identify which boundary produced the new evidence.
