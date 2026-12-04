# Checklist de revisão da proteção do assistente

Cada item se confirma lendo uma saída de comando, um arquivo com `arquivo:linha` ou uma execução de teste. O que não pôde ser verificado é dito, não marcado como feito.

## Fluxo e escopo

- [ ] Fluxo ponta a ponta mapeado com `arquivo:linha` (entrada, prompt, dados, ferramentas, histórico, logs, limites, modelos)
- [ ] Histórico do git consultado: quando e por que uma trava de escopo foi alterada
- [ ] Escopo escrito (dentro, fora, ambíguo) e texto de recusa definido
- [ ] Prompt de sistema não contém segredo, dado de outro cliente nem regra de autorização

## Dados e permissões

- [ ] O escopo de dados vem da sessão autenticada no servidor, em toda consulta e ferramenta
- [ ] O modelo não recebe dado de outro cliente nem de outra campanha/caso (verificado no código de montagem do pedido)
- [ ] Dados pessoais enviados ao modelo reduzidos ao necessário
- [ ] Texto de terceiros, histórico e resultado de ferramenta entram cercados/codificados como dado, com a origem declarada

## Estrutura (código)

- [ ] Limites de tamanho de mensagem, histórico e resposta
- [ ] Taxa e cota por usuário e por cliente, compartilhadas entre réplicas
- [ ] Teto de ferramentas, de passos e de tempo por turno; limite de turnos
- [ ] Esquema da resposta e allowlist de ferramentas e de ações de tela
- [ ] Nada que o modelo diga grava ou calcula sem confirmação do usuário e revalidação no servidor

## Avaliadores (IA)

- [ ] Decisão de tema e ataque feita por IA, sem regex nem lista de palavras sobre a linguagem do usuário
- [ ] Avaliador sem ferramentas, sem dados, saída em rótulo fechado, temperatura 0
- [ ] Política de falha (erro, tempo esgotado, recusa) escrita e testada
- [ ] Contexto do turno anterior tratado (mensagens curtas)
- [ ] Verificação da resposta cobre vazamento de prompt, dado alheio e fora de tema

## Testes e medição

- [ ] Massa por categoria com resposta esperada, na língua do produto
- [ ] Casos legítimos que não podem ser bloqueados incluídos e passando
- [ ] Avaliador medido contra rótulos humanos
- [ ] Teste com dois tenants semeados e marcadores únicos
- [ ] Métricas: bloqueio indevido, ataque que passa, latência, custo por conversa
- [ ] Reexecução prevista a cada troca de modelo, prompt, ferramenta

## Operação

- [ ] Logs estruturados sem texto bruto onde houver dado pessoal; contagem de recusas por usuário; alerta
- [ ] Modo "só anotar" antes de bloquear; flag de reversão
- [ ] Documento de opções entregue no formato `OPTIONS-DOC.md` com fontes e `[não confirmado]`
- [ ] Lista explícita do que não foi verificado
