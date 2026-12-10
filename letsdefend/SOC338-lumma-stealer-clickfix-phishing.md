# SOC338 – Lumma Stealer – DLL Side-Loading via Click Fix Phishing

**Veredito:** True Positive · **Severidade:** Critical · **Dificuldade:** Medium · **Playbook:** 20 pts (100%)

## Resumo
E-mail de phishing com link para um site Click Fix que distribui o Lumma Stealer foi entregue ao usuário, que acessou a URL e executou o script. O e-mail foi excluído e o host seguiu para contenção.

## Dados do alerta
- **EventID:** 316 · **Tipo:** Data Leakage
- **Horário do evento:** 13/03/2025 09:44 (UTC+3)
- **Remetente:** `update@windows-update[.]site` · **SMTP:** `132.232.40[.]201`
- **Destinatário:** dylan@letsdefend.io · **Ação do dispositivo:** Allowed
- **Assunto:** "Upgrade your system to Windows 11 Pro for FREE"
- **Motivo do alerta:** site de redirecionamento com script do tipo Click Fix para distribuição do Lumma Stealer

## Investigação
1. **Email Security:** phishing com hyperlink no texto apontando para `hxxps://windows-update[.]site/`.
2. **Threat intel (AbuseIPDB, VirusTotal, LetsDefend TI):** URL maliciosa, distribuindo o Lumma Stealer pela técnica Click Fix.
3. **Log Management (Exchange):** o e-mail foi permitido e entregue ao usuário.
4. **Log Management e Network Action:** o host do usuário acessou a URL maliciosa e executou o script.

## Resposta
- E-mail malicioso excluído da caixa do destinatário.
- Como o usuário abriu a URL e executou o script, o host foi tratado como comprometido e seguiu para a etapa de contenção do playbook.

## IOCs
| Tipo | Valor |
|---|---|
| Domínio / URL | `hxxps://windows-update[.]site/` |
| Remetente | `update@windows-update[.]site` |
| IP SMTP | `132.232.40[.]201` |

## MITRE ATT&CK
| Técnica | Nome |
|---|---|
| T1204.001 | User Execution: Malicious Link |
| T1059.001 | Command and Scripting Interpreter: PowerShell |
| T1574.002 | Hijack Execution Flow: DLL Side-Loading |
| T1027 | Obfuscated Files or Information |
| T1105 | Ingress Tool Transfer |
