# SOC Labs — Pietro Urias Martins

Write-ups de investigações de alertas em ambiente de SOC simulado (Tier 1), com foco em triagem, análise de logs, threat intelligence e resposta a incidentes.

## LetsDefend — SOC Monitoring

| Data | Alerta | Tipo | Severidade | Dificuldade | Veredito | Playbook |
|---|---|---|---|---|---|---|
| 27/04/2026 | [SOC338 – Lumma Stealer – DLL Side-Loading via Click Fix Phishing](letsdefend/SOC338-lumma-stealer-clickfix-phishing.md) | Data Leakage | Critical | Medium | True Positive | 100% |
| 06/05/2026 | [SOC257 – VPN Connection Detected from Unauthorized Country](letsdefend/SOC257-vpn-unauthorized-country.md) | Unauthorized Access | Low | Easy | True Positive | 100% |

## Habilidades praticadas

- Análise de phishing (remetente, URLs no corpo do e-mail)
- Log Management: logs de firewall, VPN, Exchange e Network Action
- Análise de autenticação e MFA (OTP)
- Threat intelligence: AbuseIPDB, VirusTotal, LetsDefend TI
- Mapeamento MITRE ATT&CK
- Playbooks de resposta a incidentes: triagem, contenção, erradicação

> Ambiente de treinamento: todos os usuários, hosts e IPs internos são fictícios da plataforma LetsDefend. Indicadores maliciosos aparecem "defanged" (`[.]`).
