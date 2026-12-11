# Zero-Trust Deterministic Wireless Access Dataset — 1,000,000 Records

## Overview

This workbook is the expanded version of the 50,000-record Zero-Trust Deterministic Wireless Access Dataset. It contains 1,000,000 authorization records while preserving the original 23 fields, categorical values, security-stage relationships, access-decision balance, risk distribution, and latency distribution.

The dataset is intended for scalability testing, large-volume data pipelines, model-training benchmarks, and latency-aware zero-trust authorization experiments.

## Dataset File

<code>ZeroTrust_Deterministic_Wireless_Access_Dataset_1000000.xlsx</code>

## Workbook Structure

| Worksheet | Contents |
|---|---|
| <code>Summary</code> | Updated million-record counts, target information, security-stage counts, risk distribution, and latency statistics |
| <code>Dataset</code> | Main dataset with 1,000,000 observations and 23 fields |
| <code>RBAC_Rules</code> | Original 65 permitted role, service, and operation combinations |
| <code>Data_Dictionary</code> | Original definitions for all 23 fields |

The <code>Dataset</code> worksheet uses 1,000,001 Excel rows including the header, which is below Excel's 1,048,576-row worksheet limit.

## Dataset Dimensions

| Property | Value |
|---|---:|
| Records | 1,000,000 |
| Fields | 23 |
| Unique record identifiers | 1,000,000 |
| Unique users | 1,200 |
| Unique devices | 1,800 |
| Missing values | 0 |
| Classification target | <code>Final_Access_Decision</code> |
| Target classes | <code>allow</code>, <code>deny</code> |
| Recommended split in workbook | 80:20 |

## Expansion Method

Each of the 50,000 source observations was replicated 20 times. Only <code>Record_ID</code> was reassigned, producing a sequential unique identifier from 1 to 1,000,000. All other values in a replicated group remain unchanged.

The corresponding source-row group can be reconstructed as:

~~~text
Source_Row_Group = floor((Record_ID - 1) / 20) + 1
~~~

This deterministic method preserves the exact original marginal distributions and joint feature relationships. It increases processing volume but does not add new statistical diversity.

## Decision and Security Distribution

| Measure | Count | Percentage |
|---|---:|---:|
| Allow decisions | 116,800 | 11.680% |
| Deny decisions | 883,200 | 88.320% |
| Authentication pass | 674,680 | 67.468% |
| Authentication fail | 325,320 | 32.532% |
| RBAC permit | 197,620 | 19.762% |
| RBAC deny | 802,380 | 80.238% |
| Low risk | 755,020 | 75.502% |
| Medium risk | 239,140 | 23.914% |
| High risk | 5,840 | 0.584% |

The target remains imbalanced toward denial. Evaluation should include balanced accuracy, macro-F1, Matthews correlation coefficient, precision-recall AUC, false-allow rate, and false-deny rate rather than accuracy alone.

## Latency Statistics

| Statistic | Decision latency |
|---|---:|
| Mean | 5.034 ms |
| Minimum | 4.029 ms |
| Maximum | 6.462 ms |

The expansion preserves every original latency observation 20 times, so the latency distribution is unchanged.

## Field Reference

| Field | Type | Description |
|---|---|---|
| <code>Record_ID</code> | Integer | Unique expanded record identifier from 1 to 1,000,000 |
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

The dataset retains the original seven roles:

- <code>Administrator</code>
- <code>Auditor</code>
- <code>DeviceNode</code>
- <code>GuestUser</code>
- <code>MiddlewareOperator</code>
- <code>NetworkController</code>
- <code>ServiceProvider</code>

It retains the original six requested services:

- <code>AuditLogAccess</code>
- <code>DeviceConfiguration</code>
- <code>MonitoringService</code>
- <code>PacketScheduling</code>
- <code>RoutingControl</code>
- <code>SensingDataAccess</code>

The <code>RBAC_Rules</code> worksheet defines the permitted role-service-operation combinations used for policy analysis.

## Recommended Research Uses

- Large-volume authorization-pipeline testing
- Memory, storage, loading-time, and preprocessing benchmarks
- Binary authorization classification using <code>Final_Access_Decision</code>
- Decision-latency regression using <code>Decision_Latency_ms</code>
- Cost-sensitive learning for false allows and false denials
- Zero-trust gate analysis using identity, device, context, authentication, RBAC, and risk fields
- Edge-security throughput and scalability experiments

## Critical Split Requirement

Do not use an unconstrained random row-level split for model validation. Replicated observations can otherwise appear in both training and testing partitions, producing leakage and overly optimistic metrics.

Use one of the following:

- Group by the reconstructed <code>Source_Row_Group</code>.
- Group by <code>User_ID</code> for unseen-user evaluation.
- Group by <code>Device_ID</code> for unseen-device evaluation.
- Deduplicate the feature rows before estimating statistical generalization.

## Modeling Guidance

Exclude <code>Record_ID</code> from predictive features. Treat <code>User_ID</code> and <code>Device_ID</code> as identifiers rather than ordinal quantities.

The fields <code>Identity_Verified</code>, <code>Context_Trust_Status</code>, <code>Authentication_Result</code>, <code>RBAC_Result</code>, <code>RandomForest_Risk_Level</code>, and <code>Risk_Score</code> describe downstream security-processing outputs. If the research objective is early authorization from request-time context, exclude downstream fields that would not yet be available. If the objective is policy reproduction or auditing, these fields may be retained.

Because this dataset expands computational scale rather than information diversity, it is appropriate for system scalability tests. The original 50,000-record dataset is the more direct source for estimating statistical generalization.

## Memory-Efficient Python Loading Example

~~~python
from openpyxl import load_workbook

file_path = "ZeroTrust_Deterministic_Wireless_Access_Dataset_1000000.xlsx"
workbook = load_workbook(file_path, read_only=True, data_only=True)
worksheet = workbook["Dataset"]

header = [cell.value for cell in next(worksheet.iter_rows(max_row=1))]

for row in worksheet.iter_rows(min_row=2, values_only=True):
    record = dict(zip(header, row))
    # Process one record without loading the full worksheet into memory.

workbook.close()
~~~

## Limitations

- The million-record dataset contains 20 deterministic copies of each original feature row.
- The additional records do not create new users, devices, categorical combinations, risk values, or latency values.
- The records are synthetic and are not measurements from a deployed mobile-edge network.
- The class distribution is strongly imbalanced toward denial.
- Results should not be interpreted as operational security guarantees without validation on real traffic and hardware.
- The workbook does not include license or formal citation metadata.

