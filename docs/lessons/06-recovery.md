# 6. Verify recovery and close out
1. Retest the weather component independently. Record three fields: the tool list, the tool error flag and the returned text. The lab produced get_weather, False and Sunny.
2. Retest the deployed order journey. Use the same order ID and prompt that previously failed. Inspect both the body and tool logs. Record the outcome before teardown so an interviewer can follow the evidence later.
3. Separate confirmed actions from follow-up. The first application stack was destroyed and the application was subsequently redeployed. Check the latest stack instance before reporting final teardown.
4. When ready to remove the lab application, verify the account with `aws sts get-caller-identity`. In the repo’s cdk directory run `AWS_REGION=us-east-1 uv run --env-file .env npx --yes --package aws-cdk@2 cdk destroy ac-oauth-demo`. Review the target before confirming.
5. Check the latest application stack for DELETE_COMPLETE. Keep CDKToolkit for future deployments. Inspect retained logs and bootstrap assets when reviewing residual storage and charges.

**K2 interview answer:** “My unit tests passed, but the live agent still couldn’t answer an order query. I used CloudFormation events to isolate provisioning failures and a CloudWatch traceback to pinpoint an incompatible MCP dependency. After repairing the runtime, I found a separate model-access error inside an HTTP 200. To verify recovery, I ran the original lookup, checked that the user saw Shipped, and matched the caller’s trace ID to the order tool’s logs. That changed how I define success for a dependency-heavy service.”

[Supervisor report](../audit/README.md)
