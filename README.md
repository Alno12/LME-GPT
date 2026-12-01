# LME-GPT v0.2

Assistente independente de documentação CEAF/PR. Não é um sistema oficial nem aprova solicitações. Não consulta a API Celepar. A aplicação é estática; dados clínicos e anexos são mantidos em memória; perfis e catálogo ficam no navegador. PDFs baixados são arquivos locais, trate-os como dados sensíveis. Use somente em dispositivo autorizado.

## Uso
1. Em Catálogo, importe um JSON autorizado no formato retornado pelo portal (lista de registros com medicamento, cid, desc_cid, pcdt, codigo_procedimento e documentos, incluindo as flags nova, renovacao e adequacao). Informe a fonte e data da consulta. Exporte backups sem dados de pacientes.
2. Em Perfis, cadastre profissionais. CNES das USF Jardim Zeballos (7826117) e Vila Alta (2783576) conferidos no DATASUS. Verifique dados de vínculo individual.
3. Em Solicitação, adicione até cinco apresentações do mesmo CID e PCDT, com posologia e quantidades dos três meses; revise requisitos, exames e critérios clínicos.
4. Em Modelos PDF, importe modelos oficiais locais e associe seus campos de texto aos dados. PDFs sem campos devem ser preenchidos à parte. Não mescle PDFs assinados digitalmente. Mapeamento precisa de conferência visual; não existe garantia de aprovação nem de compatibilidade com todo PDF.
5. Gere a impressão de minutas ou o PDF unificado. Revise antes de assinar. Limpe a sessão depois do atendimento.

## Build
Node 22, `npm install`, `npm test`, `npm run build`. Netlify: branch main, build `npm run build`, publish `dist`. A dependência pdf-lib está fixada em 1.17.1 e é servida pelo próprio site, sem CDN. Sem variáveis de ambiente. Em atualizações, feche todas as abas do app e reabra para permitir a troca do service worker. O catálogo não é distribuído no repositório; importar localmente e respeitar condições de reutilização. Não coloque dados pessoais, tokens, senhas ou PDFs de pacientes no GitHub.

## Fontes
- Portal: https://api.saude.pr.gov.br/governo-digital/farmacia/consulta
- Formulário nacional: https://www.gov.br/saude/pt-br/composicao/sectics/daf/publicacoes/lme.pdf/view
- CNES: https://cnes2.datasus.gov.br/Mod_Conjunto.asp?VCo_Unidade=4108807826117 e https://cnes2.datasus.gov.br/Mod_Conjunto.asp?VCo_Unidade=4108802783576
