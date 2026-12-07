# 1. Establish a baseline
**Question:** Where does a user request enter, and which component owns the answer?

1. From the clone, run `git remote get-url origin` and `git branch --show-current`. The deployment work was on `fix/agentcore-deployment`. A comparable test starts with a known revision.
2. Read `local/invoke.py`, `app/agent/agent.py` and `app/fn_tool_orders/orders.py`. Follow the prompt into the agent, then follow the tool name to the handler. The agent generates the sentence the user reads. The Orders tool supplies the order information.
3. Run the project tests in the configured environment. Seven passed, including the Orders status test. That gave me a working local handler to compare with the deployment.
4. Define the acceptance test before changing AWS: ask for order 42, find Shipped in the response body, and locate the tool invocation in the logs.

**Interview question:** Why continue testing after pytest passed? The unit tests exercised application logic. The live request also depended on deployed IAM policies, model access, gateway routing and runtime startup. Each required evidence at its own boundary.
