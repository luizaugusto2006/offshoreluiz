# Plano Offshore TI/Telecom (Luiz)

Site estático de planejamento pessoal para transição/retorno à área de TI/Telecom com foco offshore.

## Conteúdo
- Passo a passo do registro básico no CRT/CFT (via SINCETI), usando o diploma Técnico em Telecomunicações.
- Nota sobre quando o CREA faz sentido (não prioritário para o objetivo básico).
- Plano de estudos completo de 4 semanas (redes, Windows/AD, hardware/racks, telecom, ITIL, segurança e preparação para vagas).
- Checklist de certificações (CBSP, T-HUET OPITO, NR-10, NR-37) e checklist de ações.

## Publicar no PythonAnywhere (conta: offshoreluiz)
1. Abra um console Bash no PythonAnywhere.
2. Clone o repo:
   ```bash
   git clone https://github.com/luizaugusto2006/offshoreluiz.git
   ```
3. Na aba **Web**, crie um app **Manual** (Python) ou use **Static files**.
4. Para site estático simples: em **Static files**, mapeie:
   - URL: `/`
   - Directory: `/home/offshoreluiz/offshoreluiz/`
5. Recarregue o app. O `index.html` será servido.

> Alternativa: servir via Flask simples apontando para esta pasta.
