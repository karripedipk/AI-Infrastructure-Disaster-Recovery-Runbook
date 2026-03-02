# AI-Infrastructure-Disaster-Recovery-Runbook
AI Infrastructure Disaster Recovery Runbook

**System:** Azure AI Platform  
**Primary Region:** East US  
**DR Region:** Central US  
**Owner:** AI Infrastructure Team  
**Last Updated:** YYYY-MM-DD  

---

# 1. Incident Declaration

## Trigger Conditions

- Azure regional outage
- 5xx error rate > 5%
- OpenAI 429 rate limit spike
- AI Search latency > 3x baseline
- MCP tool failure spike

## Actions

- [ ] Declare SEV-1
- [ ] Open incident bridge
- [ ] Assign roles (IC, Infra Lead, Scribe)
- [ ] Freeze deployments

---

# 2. Scope Assessment

| Component | Status |
|------------|--------|
| Azure OpenAI | ☐ |
| AI Search | ☐ |
| MCP | ☐ |
| SQL/Cosmos | ☐ |
| ADLS | ☐ |

Decision:
- [ ] Activate DR

---

# 3. Activate DR Infrastructure

```bash
terraform apply -var="region=centralus"