# 2. Locate the first failed infrastructure resource
1. CDK failed to import aws_cdk when launched under a different Python interpreter. From the cdk directory, invoke the project through its configured environment. Use synthesis to test the interpreter and generated template before deployment.
2. Read the stack events chronologically. Later DELETE_COMPLETE events described rollback. The first CREATE_FAILED event identified the resource that stopped provisioning.
3. Cognito reported AlreadyExists for the domain. In cdk/modules/cognito_upool.py, include the account between the sanitized name and construct hash. Inspect the generated domain string for a reference to AWS::AccountId. On retry, the domain reached CREATE_COMPLETE.
4. A later deployment stopped on the gateway. The service identified the gateway role and denied GetPolicyEngine. Attach that grant in a separate GatewayReadPolicyEngine policy and make the gateway depend on it. Inspect the gateway’s DependsOn in the synthesized template. The lab check printed “Gateway waits for read policy: True.”
5. Recheck the failed resource after the next deployment. A completed domain followed by a failed gateway means the investigation has moved to a different dependency.

**Rule of thumb:** A policy in the final template answers what permissions should exist. A dependency in that template helps answer whether the permission is attached when the service first needs it.
