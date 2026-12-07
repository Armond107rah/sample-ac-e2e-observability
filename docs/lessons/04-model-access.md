# 4. Read the error inside a successful Lambda invocation
1. Save the Lambda response to a file. Inspect the body with `python3 -m json.tool /tmp/ac-order-42-response.json`. The outer invocation returned 200 while the body reported stream_error from ConverseStream.
2. The first model error explicitly identified a legacy model unavailable to this account. Update the runtime model and matching inference-profile permissions together. Inspect the CDK diff before deploying. The lab moved to Claude Sonnet 4.6.
3. Read each subsequent error afresh. The new model required first-use details for Anthropic. After submission, the messages identified payment and then Marketplace subscription permissions. Updating a payment method addressed one prerequisite. It did not prove a model call could succeed.
4. Check which identity performs a direct test. A simulator result allowing Subscribe and ViewSubscriptions under the IAM user describes that policy evaluation. The deployed runtime uses a different identity, and account-level activation still matters.
5. Repeat the original order request after access becomes available. The response body containing Shipped closes the user-facing test. Record the outcome and UTC time so the invocation can be located in logs.

**Monitoring decision:** Count a response containing stream_error as a failed order lookup. A dashboard based only on successful Lambda invocations would miss this incident.
