# 5. Prove which service handled the request
The CloudWatch Traces table showed two OK entries for the weather MCP runtime. I needed evidence specific to order 42.

1. Find the caller entry containing the exact order prompt. It was logged at 20:47:42.265 UTC. Copy its xray_trace_id.
2. Look for the same ID in the Orders Lambda log group. At 20:47:46.707 UTC the tool logged “Resolved tool name: get_order_status.” These two entries link the user prompt to the tool execution.
3. Within each Lambda’s own stream, match START and REPORT by its request ID. The functions have separate request IDs. The cross-service match came from the trace ID.
4. Read the saved body. The streamed pieces form a sentence stating that order 42 shipped. Use this alongside the tool evidence when declaring success.

| Observation | Duration | Interpretation |
|---|---:|---|
| Caller execution | 6,042.91 ms | Caller’s handler duration, including downstream work |
| Caller initialization | 1,441.70 ms | Startup reported separately |
| Orders execution | 536.56 ms | Nested tool execution |
| Orders initialization | 1,208.98 ms | Tool startup on this invocation |
| Repeat CLI run | 11.030 s | Client wall time on a different request |

Adding both handler durations would count overlapping work twice. Subtracting the first run’s durations from the repeat’s wall time would mix requests. For a future latency objective, collect equivalent client timings over a defined window and count incorrect answers and timeouts.
