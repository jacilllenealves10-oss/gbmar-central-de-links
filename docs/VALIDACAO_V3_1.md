# Validação GBMar IA v3.1 — 15/12/2026

Atualização de conteúdo sobre a v3 (commit `b33e319`), sem mudança de arquitetura: processamento local, sem clientes de rede e política `connect-src 'none'` preservados.

## Alterações

- Contingência do SEI de 09–12/10/2026 reescrita como registro histórico no cartão e na ficha.
- Site da STSGT atualizado para o estado atual da apresentação pública (frota e manutenção, processos e prazos e conversas da STC, com login nas áreas internas); previsão de 15/11/2026 retirada.
- Prime Frota: regras públicas de senha incorporadas (expiração em 2 meses, captcha após 3 tentativas inválidas, bloqueio automático após 7 tentativas incorretas e recuperação por código do cliente, usuário e e-mail cadastrado).
- Viaturas e embarcações, abastecimento e manutenção passaram de “Em breve” para destinos já publicados (painel da STSGT e Prime Frota). Diretrizes, NGA e contatos institucionais seguem em preparação, aguardando documento oficial autorizado.
- Busca principal com contagem de resultados e mensagem de nenhum resultado; data de atualização visível; versões de scripts e CSS em `v=3.1.0`.

## Resultados

- `node tests/assistant.test.cjs`: **88/88** verificações aprovadas.
- `node tests/quality.test.cjs`: **206/206** verificações aprovadas, incluindo 24 cenários de qualidade.
- `node tests/video.test.cjs`: conclusão, cancelamento, erro e limpeza de recursos aprovados com APIs simuladas; não comprova codecs reais.
- Links públicos principais reverificados em 15/12/2026: mapas, marés, CPRH, APAC, Prime, site da STSGT, SEI, BGE, Intranet, Mapa de Força institucional, ESE, SCA, SIGPAD, SOGo e SACBM/Online resolveram para os destinos esperados. Pastas e planilhas não foram abertas.

Este resultado se limita ao conjunto de teste e não mede precisão geral. Confirmação em aparelho físico, outros navegadores e codecs reais de vídeo continua necessária antes da publicação.
