# Project 11: Self-Healing Observability and Automated Remediation — Implementation Plan

> **Working order:** Prerequisites → Infrastructure → Application → Load Balancer → Monitoring → Alarms → Notifications → Log Analysis → Automation → Testing → Documentation & Cleanup.
> **Rule:** Test each step before moving to the next. Prefix all AWS resources with `grp08-`.

---

## Step 0: Prerequisites & Cost/Security Guardrails
- [ ] Confirm AWS region (e.g., `us-east-1`) and use one member's AWS account.
- [ ] Set an **AWS Budget alert** (e.g., \$5–\$10 threshold) before creating any resources.
- [ ] Never commit `.pem` keys, `.env` files, or AWS credentials to Git.

---

## Step 1: Prepare the AWS Infrastructure
- [ ] Create a custom VPC: `grp08-vpc` (e.g., `10.0.0.0/16`, DNS hostnames enabled).
- [ ] Create two **public subnets** across **two Availability Zones** (required by ALB):
  - `grp08-public-subnet-1` (e.g., `10.0.1.0/24`, AZ `a`)
  - `grp08-public-subnet-2` (e.g., `10.0.2.0/24`, AZ `b`)
- [ ] Create and attach an Internet Gateway (`grp08-igw`) and configure the public route table (`grp08-public-rt`) with `0.0.0.0/0 -> grp08-igw`.
- [ ] Create two Security Groups:
  - `grp08-alb-sg`: Inbound HTTP `80` from `0.0.0.0/0`.
  - `grp08-ec2-sg`: Inbound app port (e.g., `5000` or `80`) **only from `grp08-alb-sg`** (not open to the internet). Prefer SSM Session Manager over SSH; if SSH is used, restrict to your IP only.
- [ ] Create an IAM Role for EC2 (`grp08-ec2-role`) with:
  - `CloudWatchAgentServerPolicy` (metrics + logs)
  - `AmazonSSMManagedInstanceCore` (allows Lambda to run remote remediation commands via SSM without SSH keys)

---

## Step 2: Deploy the Application on EC2
- [ ] Prepare a lightweight backend app (e.g., Python Flask/FastAPI) with:
  - `GET /health` → returns `200 OK` for ALB health checks.
  - `GET /` and `GET /api/work` → normal responses with structured JSON logging (`timestamp`, `level`, `method`, `path`, `status`, `latency_ms`).
  - Controlled failure endpoints/modes (e.g., `/fail/error` returning `500`, `/fail/slow` adding delay, or process crash/CPU stress script) for Step 9.
- [ ] Launch one EC2 instance (`grp08-app-ec2`, e.g., `t2.micro` or `t3.micro`) in `grp08-public-subnet-1` with `grp08-ec2-role` and `grp08-ec2-sg`.
- [ ] Run the app as a `systemd` service (`grp08-app.service`) so it starts on boot and can be cleanly restarted during remediation.
- [ ] Verify the app responds locally on EC2 (`curl localhost:5000/health`).

---

## Step 3: Configure Application Load Balancer (ALB)
- [ ] Create Target Group `grp08-tg` (Instance target type, HTTP, app port, health check path `/health`, interval `10s–15s`, healthy/unhealthy threshold `2`).
- [ ] Register `grp08-app-ec2` in `grp08-tg`.
- [ ] Create Application Load Balancer `grp08-alb` (Internet-facing, attached to both public subnets and `grp08-alb-sg`).
- [ ] Add HTTP `:80` listener forwarding to `grp08-tg`.
- [ ] Verify target status is **Healthy** and the app is accessible via the ALB DNS name.

---

## Step 4: Configure CloudWatch Monitoring & Four Golden Signals Dashboard
- [ ] Install and configure **CloudWatch Agent** on `grp08-app-ec2`:
  - Collect **system saturation metrics**: `mem_used_percent`, `disk_used_percent` (`CWAgent` namespace).
  - Stream application logs (e.g., `/var/log/grp08-app.log`) to CloudWatch Log Group `/grp08/app`.
- [ ] Create CloudWatch Dashboard `grp08-golden-signals` covering the **Four Golden Signals**:
  1. **Latency:** `AWS/ApplicationELB` → `TargetResponseTime` (p50, p95, p99).
  2. **Traffic:** `AWS/ApplicationELB` → `RequestCount`.
  3. **Errors:** `AWS/ApplicationELB` → `HTTPCode_Target_5XX_Count` & `UnHealthyHostCount`.
  4. **Saturation:** `AWS/EC2` → `CPUUtilization` + `CWAgent` → `mem_used_percent`, `disk_used_percent`.

---

## Step 5: Configure CloudWatch Alarms
- [ ] Create alarms with **1-minute period** (for fast MTTD) and **1–2 evaluation periods**:
  - `grp08-alarm-high-5xx`: `HTTPCode_Target_5XX_Count >= 5` in 1 min.
  - `grp08-alarm-unhealthy-host`: `UnHealthyHostCount >= 1` in 1 min.
  - `grp08-alarm-high-latency`: `TargetResponseTime (p95) > 2s` in 1 min (optional/bonus).
  - `grp08-alarm-high-cpu`: `CPUUtilization > 80%` for 2 mins.
- [ ] Test alarm state transitions (`OK` → `ALARM` → `OK`) using `aws cloudwatch set-alarm-state` or real load/errors.

---

## Step 6: Configure SNS Notifications
- [ ] Create SNS Topic `grp08-alerts-topic`.
- [ ] Subscribe your email address and confirm the subscription.
- [ ] Attach `grp08-alerts-topic` as the alarm action on all `grp08-alarm-*` alarms.
- [ ] Verify email notifications arrive on `ALARM` (and `OK` if configured).

---

## Step 7: Configure CloudWatch Logs Insights
- [ ] Run Logs Insights queries against `/grp08/app` to:
  - Count errors by status code / endpoint.
  - Identify top slow requests (`latency_ms > 1000`).
  - Trace root cause of injected failures (e.g., unhandled exception message or crashing endpoint).
- [ ] Save the exact queries in `submission/project-11-self-healing-observability/code/` and capture screenshot evidence.

---

## Step 8: Implement Automated Remediation (EventBridge + Lambda)
- [ ] Create IAM Role `grp08-lambda-remediation-role` with permissions for:
  - CloudWatch Logs (`AWSLambdaBasicExecutionRole`)
  - SSM Run Command (`ssm:SendCommand`, `ssm:GetCommandInvocation`) scoped to `grp08-app-ec2` (and/or `ec2:RebootInstances`, `ec2:DescribeInstances`)
  - Optional: `sns:Publish` to notify when remediation runs.
- [ ] Create Lambda function `grp08-remediate-fn` (Python):
  - Parses the EventBridge CloudWatch Alarm event (`detail.alarmName`, `detail.state.value`).
  - Acts only when `state == "ALARM"` (idempotent).
  - Triggers remediation (e.g., sends `sudo systemctl restart grp08-app` via SSM Run Command, or reboots EC2 if instance/agent is unresponsive).
  - Logs action and publishes remediation status to `grp08-alerts-topic`.
- [ ] Create EventBridge Rule `grp08-alarm-remediation-rule`:
  - Event source: `aws.cloudwatch`, detail-type: `CloudWatch Alarm State Change`, `state.value`: `["ALARM"]`, `alarmName`: `[{"prefix": "grp08-alarm-"}]`.
  - Target: `grp08-remediate-fn`.

---

## Step 9: Failure Injection & Recovery Testing (MTTD / MTTR)
- [ ] Inject a real failure (e.g., stop `grp08-app.service` or trigger continuous 500 errors).
- [ ] Record exact UTC timestamps:
  - $T_0$: Failure injected
  - $T_1$: CloudWatch Alarm enters `ALARM` state → **MTTD = $T_1 - T_0$**
  - $T_2$: Lambda remediates & ALB target returns `Healthy` / HTTP `200` → **MTTR = $T_2 - T_0$**
- [ ] Verify SNS email received, EventBridge triggered Lambda, Lambda logs show remediation, and Logs Insights shows the root cause.

---

## Step 10: Documentation, Defend It, & Cleanup
- [ ] Save architecture diagram to `submission/project-11-self-healing-observability/diagrams/architecture.png`.
- [ ] Save screenshots (`req-01-...png` through `req-05-...png`, plus `cleanup-...png`) to `submission/project-11-self-healing-observability/screenshots/` (blur AWS Account ID & emails).
- [ ] Save app code, `systemd` unit, CloudWatch Agent config, Lambda code, EventBridge pattern, and Logs Insights queries to `submission/project-11-self-healing-observability/code/`.
- [ ] Complete `submission/project-11-self-healing-observability/REPORT.md` including the **Defend It** answer (*"Which kinds of failure should never be auto-remediated, and why?"*).
- [ ] Delete all AWS resources (`grp08-*`) and capture cleanup screenshots.
- [ ] Commit and push on branch `project-11-self-healing`, then open a PR into `main`.
