# Quick Reference Card - EcoWave Appendices

## 📊 Key Metrics at a Glance

| Metric | Value | Source |
|--------|-------|--------|
| Total Investment | €3.8M | Appendix A |
| Total ALE (Pre-ISP) | €4.78M | Appendix A |
| Risk Reduction | 78% | Appendix A |
| Year 1 Net Benefit | €3.17M | Appendix A |
| 3-Year NPV (@5%) | €6.85M | Appendix A |
| Implementation Duration | 12 months | Appendix B |
| Target RTO | <48 hours | Appendix C |
| Baseline MTTD | 4 hours | Appendix D |
| Target MTTD | <1 hour | Appendix D |
| Security Maturity Gap | 133% | Appendix D |
| High-Risk Vendors | 7 total | Appendix F |
| Phishing Baseline (Green Peak) | 40% | Appendix G |
| Phishing Target | <15% | Appendix G |

## 🎯 Top 5 Risks by ALE (Appendix A)

1. **R-002**: Operational Downtime >48hr (€2.4M ALE) - Critical
2. **R-001**: Ransomware SCADA (€1.2M ALE) - Critical
3. **R-003**: Regulatory Penalties NIS2/GDPR (€900K ALE) - Critical
4. **R-004**: Intellectual Property Theft (€600K ALE) - High
5. **R-005**: Phishing Attacks 40% Click Rate (€270K ALE) - High

**Total Pre-ISP ALE: €4.78M | Post-ISP: €1.16M | Reduction: 78%**

## 📅 Critical Milestones (Appendix B)

| Milestone | Target | Phase |
|-----------|--------|-------|
| Asset Inventory Complete | Week 8 | Phase 1 |
| Critical Patches Applied | Week 12 | Phase 1 |
| Phase 1 Validation | Month 3 | Phase 1 |
| Network Segmentation Live | Week 24 | Phase 2 |
| SIEM Fully Operational | Week 24 | Phase 2 |
| Phase 2 Validation | Month 6 | Phase 2 |
| IEC 62443 Certification | Month 11 | Phase 3 |
| Final Security Validation | Month 12 | Phase 3 |

## 🏗️ Architecture States (Appendix C)

### Current State
- **EcoWave**: Tier 3.5/5, ISO 27001, MFA, EDR, SIEM
- **Green Peak**: Tier 1.5/5, No MFA, Basic AV, Legacy SCADA
- **Gap**: 133% security maturity differential

### Interim State (Phase 2)
- Green Peak isolated in quarantine zone
- One-way data diode for OT monitoring
- Enhanced monitoring on all Green Peak systems
- Limited connectivity via secure gateway

### Target State (Phase 3)
- Unified Zero Trust architecture
- IEC 62443 SL-3 compliance
- 5 security zones (Zone 0-4)
- IT/OT boundary with unidirectional gateway
- 24/7 SOC monitoring

## 📋 Compliance Status (Appendix D)

| Framework | EcoWave | Green Peak | Target |
|-----------|---------|------------|--------|
| ISO 27001 | ✅ Certified | ❌ None | ✅ Unified |
| IEC 62443 | ⚠️ SL-2 | ❌ None | ✅ SL-3 |
| GDPR | ✅ Compliant | ⚠️ Partial | ✅ Full |
| NIS2 | ⚠️ In Progress | ❌ None | ✅ Full |
| NIST CSF | ✅ Tier 3.5 | ❌ Tier 1.5 | ✅ Tier 4 |

## 👥 Key Roles (Appendix E)

| Role | Primary Responsibility |
|------|----------------------|
| CISO | Security strategy & oversight |
| IT Manager (Jordan Lee) | IT operations & CSIRT lead |
| OT Manager | SCADA security & IEC 62443 |
| SOC Lead | 24/7 monitoring & incident response |
| Compliance Officer | Regulatory adherence & audits |
| CEO | Policy approval & budget |
| Board | Ultimate cyber risk accountability |

## 🔍 Vendor Risk Tiers (Appendix F)

### Tier 1 - Critical (7 vendors)
- **Risk Level**: 7.0-10.0
- **Assessment**: Quarterly
- **Requirements**: SOC 2, ISO 27001, pen tests, €5M+ insurance

### Tier 2 - Significant (15 vendors)
- **Risk Level**: 4.0-6.9
- **Assessment**: Semi-annual
- **Requirements**: Security questionnaire, €1M+ insurance

### Tier 3 - Standard (42 vendors)
- **Risk Level**: <4.0
- **Assessment**: Annual
- **Requirements**: NDA, basic attestation

## 🚨 Incident Escalation (Appendix F)

| Severity | Examples | Notification | Time |
|----------|----------|--------------|------|
| P1 - Critical | Ransomware, SCADA breach | CISO (immediate), CEO (15 min), Board (1 hr) | Immediate |
| P2 - High | Malware, DDoS, privilege escalation | CISO (30 min), CEO (2 hrs) | 30 minutes |
| P3 - Medium | Phishing success, policy violation | SOC Lead (1 hr), CISO (4 hrs) | 2 hours |
| P4 - Low | Suspicious activity | SOC Lead (daily report) | 24 hours |

## 📈 Top 10 KPIs (Appendix D)

### Strategic
1. Security Maturity (NIST CSF): 3.25/5 → 4.0/5 (Quarterly)
2. NIS2 Compliance: 75% → 100% (Annual)
3. 3-Year NPV: €6.85M @ 5% discount rate

### Operational
4. Mean Time to Detect (MTTD): 4hr → <1hr (Daily)
5. Recovery Time Objective (RTO): 72hr → <48hr (Quarterly)
6. Phishing Click Rate: 40% → <15% (Monthly)
7. Patch Compliance: 70% → 100% (Bi-Annual)

### Tactical
8. Training Completion: 60% → 95% (Monthly)
9. MFA Coverage: Target 100% (Weekly)
10. EDR Deployment: Target 100% (Weekly)

## 🔐 IEC 62443 Zones (Appendix C)

| Zone | Security Level | Systems | Access |
|------|---------------|---------|--------|
| Zone 0 | SL-3 High | RTUs, PLCs, Sensors | Physical only |
| Zone 1 | SL-3 High | SCADA, HMI, Engineering | MFA, JIT |
| Zone 2 | SL-2 Medium | Historians, Asset Mgmt | SSO |
| Zone 3 | SL-2 Medium | DMZ, Remote Access | Firewall, VPN |
| Zone 4 | SL-1 Low | Corporate IT | Standard |

## 📞 Emergency Contacts (Appendix F)

| Role | Contact | Escalation |
|------|---------|------------|
| CSIRT Lead | csirt@ecowave.eu | 24/7 |
| CISO | ciso@ecowave.eu | 15 min (P1) |
| SOC | soc@ecowave.eu | 24/7 |
| CEO | ceo@ecowave.eu | 15 min (P1) |
| External IR | emergency@ir-firm.com | 1 hour |

## 📝 Historical Incidents (Appendix F)

1. **2023-Q2**: Lost tablet (Green Peak) - VPN data exposure
2. **2023-Q3**: Excessive privilege grant (EcoWave) - No damage
3. **2024-Q1**: Contractor rootkit (EcoWave) - Quarantined
4. **2024-Q2**: Phishing campaign (Green Peak) - 18% click rate

## 🎯 Phase Objectives (Appendix B)

### Phase 1: Stabilization (M1-3)
- Asset discovery & inventory
- Critical vulnerability patching
- MFA rollout (Green Peak)
- Security awareness training

### Phase 2: Integration (M4-6)
- Network segmentation
- DMZ implementation
- SIEM integration
- EDR deployment
- Backup system upgrade

### Phase 3: Optimization (M7-12)
- Zero Trust architecture
- IEC 62443 compliance
- CSIRT establishment
- Vendor risk program
- Penetration testing

## 💰 Financial Breakdown (Appendix A)

| Category | Amount | % of Total |
|----------|--------|------------|
| CapEx (Infrastructure) | €1.45M | 38% |
| Training & Awareness | €1.2M | 32% |
| OpEx Software Licenses | €680K | 18% |
| Personnel (2 FTEs) | €470K | 12% |
| Compliance Audits | €300K | 8% |
| Vendor Assessments | €300K | 8% |
| **Total Investment** | **€3.8M** | **116%*** |

*Note: Some categories overlap (e.g., training includes software licenses)

## 🎓 Quick Tips for Presentation

1. **Start with the problem**: 133% security maturity gap
2. **Show the solution**: 3-phase implementation
3. **Prove the value**: 83.2% ROI, €2.94M loss avoided
4. **Demonstrate compliance**: ISO 27001, IEC 62443, GDPR, NIS2
5. **Highlight governance**: Clear RACI, escalation procedures
6. **Address risks**: 10 quantified risks with mitigation

## 📚 Appendix Cross-References

When discussing:
- **Risks** → Reference Appendix A (heat map, scores)
- **Timeline** → Reference Appendix B (Gantt chart, milestones)
- **Architecture** → Reference Appendix C (diagrams, zones)
- **Metrics** → Reference Appendix D (KPIs, maturity)
- **Governance** → Reference Appendix E (RACI, committees)
- **Vendors** → Reference Appendix F (assessments, tiers)

---

**Print this page for quick reference during presentations or viva!**
