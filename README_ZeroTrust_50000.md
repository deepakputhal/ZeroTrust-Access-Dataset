# Zero-Trust Deterministic Wireless Access Dataset — 50,000 Records

## Overview

This synthetic dataset represents zero-trust authorization events in a wireless mobile-edge environment. Each record describes a user, device, requested operation, contextual security state, authentication result, role-based access control result, adaptive risk assessment, authorization latency, and final access decision.

The dataset supports research on latency-aware access control, zero-trust policy enforcement, security classification, risk estimation, and authorization-latency prediction.

## Dataset File

<code>ZeroTrust_Deterministic_Wireless_Access_Dataset_50000(2).xlsx</code>

## Workbook Structure

| Worksheet | Contents |
|---|---|
| <code>Summary</code> | Dataset size, target information, class counts, security-stage counts, risk distribution, and latency statistics |
| <code>Dataset</code> | Main record-level dataset with 50,000 observations and 23 fields |
| <code>RBAC_Rules</code> | 65 permitted role, service, and operation combinations |
| <code>Data_Dictionary</code> | Definitions for all 23 fields |

## Dataset Dimensions

| Property | Value |
|---|---:|
| Records | 50,000 |
| Fields | 23 |
| Unique users | 1,200 |
| Unique devices | 1,800 |
| Missing values | 0 |
| Classification target | <code>Final_Access_Decision</code> |
| Target classes | <code>allow</code>, <code>deny</code> |
| Recommended split in workbook | 80:20 |

## Decision and Security Distribution

| Measure | Count | Percentage |
|---|---:|---:|
| Allow decisions | 5,840 | 11.680% |
| Deny decisions | 44,160 | 88.320% |
| Authentication pass | 33,734 | 67.468% |
| Authentication fail | 16,266 | 32.532% |
| RBAC permit | 9,881 | 19.762% |
| RBAC deny | 40,119 | 80.238% |
| Low risk | 37,751 | 75.502% |
| Medium risk | 11,957 | 23.914% |
| High risk | 292 | 0.584% |

The target is imbalanced toward denial. Evaluation should therefore include balanced accuracy, macro-F1, Matthews correlation coefficient, precision-recall AUC, false-allow rate, and false-deny rate rather than accuracy alone.

## Latency Statistics

| Statistic | Decision latency |
|---|---:|
| Mean | 5.034 ms |
| Minimum | 4.029 ms |
| Maximum | 6.462 ms |

<code>Decision_Latency_ms</code> is suitable as a regression target or as a constraint in latency-aware authorization experiments.

## Field Reference

| Field | Type | Description |
|---|---|---|
| <code>Record_ID</code> | Integer | Unique synthetic record identifier from 1 to 50,000 |
| <code>User_ID</code> | Categorical identifier | Synthetic requester identifier; 1,200 distinct values |
| <code>Device_ID</code> | Categorical identifier | Synthetic device or middleware-node identifier; 1,800 distinct values |
| <code>User_Identity_Status</code> | Categorical | Identity validity: <code>valid</code> or <code>invalid</code> |
| <code>Device_Status</code> | Categorical | Device state: <code>registered</code>, <code>unregistered</code>, <code>compromised</code>, or <code>unknown</code> |
| <code>User_Role</code> | Categorical | RBAC role assigned to the requester |
| <code>Requested_Service</code> | Categorical | Requested middleware or network service |
| <code>Requested_Operation</code> | Categorical | Requested action: <code>configure</code>, <code>delete</code>, <code>execute</code>, <code>monitor</code>, <code>read</code>, or <code>write</code> |
| <code>Location_Status</code> | Categorical | Location context: <code>trusted</code>, <code>restricted</code>, or <code>unknown</code> |
| <code>Access_Time_Status</code> | Categorical | Temporal context: <code>normal</code>, <code>abnormal</code>, or <code>critical_time</code> |
| <code>Network_State</code> | Categorical | Wireless state: <code>stable</code>, <code>unstable</code>, <code>congested</code>, or <code>suspicious</code> |
| <code>Device_Trust_Level</code> | Categorical | Device trust state: <code>high</code>, <code>medium</code>, <code>low</code>, or <code>compromised</code> |
| <code>Behavior_Status</code> | Categorical | Current behavior: <code>normal</code>, <code>unusual</code>, <code>suspicious</code>, or <code>malicious</code> |
| <code>Access_Purpose</code> | Categorical | Declared purpose of the request |
| <code>Historical_Session_Status</code> | Categorical | Previous-session behavior state |
| <code>Identity_Verified</code> | Binary categorical | Identity verification result: <code>yes</code> or <code>no</code> |
| <code>Context_Trust_Status</code> | Categorical | Contextual trust classification: <code>trusted</code>, <code>untrusted</code>, or <code>suspicious</code> |
| <code>Authentication_Result</code> | Binary categorical | Authentication result: <code>pass</code> or <code>fail</code> |
| <code>RBAC_Result</code> | Binary categorical | Policy result: <code>permit</code> or <code>deny</code> |
| <code>RandomForest_Risk_Level</code> | Categorical | Adaptive risk class: <code>low</code>, <code>medium</code>, or <code>high</code> |
| <code>Risk_Score</code> | Numeric | Normalized risk score; observed range 0.027–0.869 |
| <code>Decision_Latency_ms</code> | Numeric | Simulated authorization latency in milliseconds |
| <code>Final_Access_Decision</code> | Binary categorical | Final target label: <code>allow</code> or <code>deny</code> |

## Role and Service Coverage

The dataset contains seven roles:

- <code>Administrator</code>
- <code>Auditor</code>
- <code>DeviceNode</code>
- <code>GuestUser</code>
- <code>MiddlewareOperator</code>
- <code>NetworkController</code>
- <code>ServiceProvider</code>

It contains six requested services:

- <code>AuditLogAccess</code>
- <code>DeviceConfiguration</code>
- <code>MonitoringService</code>
- <code>PacketScheduling</code>
- <code>RoutingControl</code>
- <code>SensingDataAccess</code>

The <code>RBAC_Rules</code> worksheet defines the permitted role-service-operation combinations used for policy analysis.

## Recommended Research Uses

- Binary authorization classification using <code>Final_Access_Decision</code>
- Decision-latency regression using <code>Decision_Latency_ms</code>
- Cost-sensitive learning for false allows and false denials
- Zero-trust gate analysis using identity, device, context, authentication, RBAC, and risk fields
- Group-based generalization tests for unseen users or devices
- Edge-security scalability and latency experiments

## Modeling Guidance

Exclude <code>Record_ID</code> from predictive features. Treat <code>User_ID</code> and <code>Device_ID</code> as identifiers rather than ordinal quantities.

The fields <code>Identity_Verified</code>, <code>Context_Trust_Status</code>, <code>Authentication_Result</code>, <code>RBAC_Result</code>, <code>RandomForest_Risk_Level</code>, and <code>Risk_Score</code> describe downstream security-processing outputs. If the research objective is early authorization from request-time context, exclude downstream fields that would not yet be available. If the objective is policy reproduction or auditing, these fields may be retained.

For unseen-entity evaluation, split by <code>User_ID</code> or <code>Device_ID</code> instead of randomly splitting individual rows.

## Python Loading Example

~~~python
import pandas as pd

file_path = "ZeroTrust_Deterministic_Wireless_Access_Dataset_50000(2).xlsx"
data = pd.read_excel(file_path, sheet_name="Dataset")

X = data.drop(columns=["Record_ID", "Final_Access_Decision"])
y = data["Final_Access_Decision"]
~~~

## Limitations

- The records are synthetic and deterministic, not measurements from a deployed mobile-edge network.
- The class distribution is strongly imbalanced toward denial.
- Results should not be interpreted as operational security guarantees without validation on real traffic and hardware.
- The workbook does not include license or formal citation metadata.

