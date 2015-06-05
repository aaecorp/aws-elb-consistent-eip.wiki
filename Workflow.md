## EIP Attachment Workflow
1. Upon a scale-out event of your ASG (Auto-Scaling Group) new instances are added as necessary. The EIP remains unaffected and in-use.
2. Upon a scale-in event of your ASG, when instances are terminated, the script will assist you by ensuring the EIP continues to be attached to a healthy, active EC2 instance. The `termination` ASG notification will create a message in the SQS queue.
3. The SQS polling script, which checks for messages every `N` seconds/minutes, when it discovers the message waiting for pickup, triggers the secondary script.
4. Finally, the fixed-ip script examines the ELB for healthy (remaining) instances and reattaches the EIP if necessary. After completion it both removes the SQS message and sends a Pushover notification via `curl`.
