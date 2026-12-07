# Supervisor incident report | AgentCore order lookup
**Owner:** Armond Holman · **Environment:** AWS lab, us-east-1 · **Disposition:** Functional recovery verified December 6, 2026.

## Impact and objective
The application initially failed to deploy. After deployment, the synthetic order lookup still failed because the agent could not use its model. The observed impact was limited to this lab. The recovery criterion was a correct answer for order 42 with evidence that the order tool executed.

| Finding | Decision | Evidence of recovery |
|---|---|---|
| Cognito rejected the original domain prefix. | Include the AWS account in the generated prefix to reduce collisions. | The template referenced AWS::AccountId and the domain later reached CREATE_COMPLETE. Prior domain ownership remains unknown. |
| Gateway creation failed on GetPolicyEngine. | Attach the permission through a separate policy and make gateway creation depend on it. | The synthesized gateway depended on the policy. Subsequent deployment succeeded. |
| Weather runtime crashed importing FastMCP from MCP 2.x. | Keep the v1 implementation and pin its tested SDK version. | MCP 1.30.0 started, advertised get_weather and returned Sunny. |
| A 200 response contained a model stream error. | Address the legacy model, first-use form and Marketplace access errors as each appeared. | After the account and model changes, the original order prompt returned Shipped. |

## Verification and remaining work
At 20:47:42 UTC the caller logged the prompt. At 20:47:46 UTC Orders logged dispatch to get_order_status under the same trace ID. The caller executed for 6,042.91 ms and Orders executed for 536.56 ms. A separate successful client run took 11.030 s. These observations verify recovery for the sampled requests. They do not establish a production latency percentile.

For the next release, add a container startup and tool discovery test before deployment. Add an application-level success check that rejects streamed model errors. Before lab closeout, record the final redeployed stack’s deletion status and inspect retained storage. The earlier teardown occurred before the application came back online.

[Project overview](../../README.md)
