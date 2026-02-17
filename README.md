# aws-stepfunctions-Stock-Trading-approval

Use Case - Implements a trade recommendation system requiring approval before execution.

Architecture Flow

Start
Lambda → Check stock price
Lambda → Generate Buy/Sell recommendation
Lambda → Route for approval (callback pattern)
Choice State → Buy / Sell / Reject
Execute:
Buy Stock (Lambda)
Sell Stock (Lambda)
Or Log Reject
Lambda → Report Result
End / Fail

Services Used

AWS Step Functions
AWS Lambda
Callback Pattern (Approval workflow)
Event-based triggers

<img width="499" height="407" alt="image" src="https://github.com/user-attachments/assets/3b68512f-218e-40b4-bb2c-0911bbf6a605" />
