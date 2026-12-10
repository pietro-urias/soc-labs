# SOC257 – VPN Connection Detected from Unauthorized Country

**Veredito:** True Positive · **Severidade:** Low · **Dificuldade:** Easy · **Playbook:** 35 pts (100%)

## Resumo
Tentativa de acesso à VPN a partir de um IP externo malicioso no Vietnã, com a senha correta da usuária, bloqueada pelo MFA (OTP). A conta foi classificada como comprometida.

## Dados do alerta
- **EventID:** 225 · **Tipo:** Unauthorized Access
- **Horário do evento:** 13/02/2024 02:04 (UTC+3)
- **Usuária:** monica@letsdefend.io · **Hostname de destino:** Monica
- **Origem:** `113.161.158[.]12` (Vietnã, rede externa) → **Destino:** `33.33.33.33` (`hxxps://vpn-letsdefend[.]io`)

## Investigação
1. **Log do firewall (02:01):** requisição de monica@letsdefend.io para o portal VPN a partir de `113.161.158[.]12`, com HTTP 200. A senha estava correta e o OTP foi enviado.
2. **Ação registrada:** "Incorrect OTP Code". O atacante não tinha acesso ao canal do OTP (e-mail ou SMS).
3. **Nova tentativa** um minuto depois, de novo com OTP incorreto.
4. **Reputação do IP:** malicioso no AbuseIPDB, VirusTotal e LetsDefend TI, com histórico de Brute Force, Web Attack e atividade maliciosa.

## Conclusão e resposta
- True Positive para "conexão VPN". Se a regra fosse "login VPN", seria False Positive, porque o login não se concretizou.
- Nenhum sistema crítico afetado e nenhum dado sensível em risco: o MFA impediu o acesso.
- Sem necessidade de isolar o dispositivo. A conta foi classificada como comprometida, porque a senha foi digitada corretamente.

## IOCs
| Tipo | Valor |
|---|---|
| IP de origem | `113.161.158[.]12` |

## MITRE ATT&CK
| Técnica | Nome |
|---|---|
| T1595 | Active Scanning |
| T1133 | External Remote Services |
| T1621 | Multi-Factor Authentication Request Generation |
