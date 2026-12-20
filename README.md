# Integrador de Documentos + Lua

Aplicação web Node.js para organizar documentos e preparar fluxos de trabalho com Lua.

## Execução

- Node.js 20+
- `npm install`
- `npm start`

O servidor expõe a interface em `/` e a verificação de saúde em `/api/health`.

## Recursos e limites desta versão

A interface de edição, temas, estrutura, salvamento local, slides e exportação HTML funcionam sem chave de API. Recursos de IA dependem de configuração segura de `OPENAI_API_KEY` no ambiente do servidor. Não coloque chaves no código-fonte.

A geração de vídeo ainda não está integrada nesta versão.
