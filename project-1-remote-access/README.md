# Secure Remote Access Lab (AWS)

## Scenario
A user reported they could not SSH into a server.

## Steps Taken
- Verified instance status
- Checked security group rules
- Identified missing SSH rule

## Root Cause
Port 22 was not allowed in the security group

## Resolution
Added inbound SSH rule

## Result
Successful connection established

## Key Learnings
- Security groups control traffic at instance level
- Always validate networking before deeper debugging
