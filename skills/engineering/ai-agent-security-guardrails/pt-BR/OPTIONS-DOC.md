# Formato do documento de opções e recomendação

Contrato do artefato final desta skill: um documento para o dono do produto decidir. Escreva em português claro; o dono lê sem abrir o código.

## Diagnóstico do modo de falha

- **Lista de defesas sem decisão.** O dono recebe um catálogo e não sabe o que escolher.
- **Opções sem custo.** "Usar um classificador" sem dizer a chamada extra, a latência, o falso positivo e o esforço.
- **Recomendação por moda.** Sem razão ligada ao fluxo real do produto.
- **Números inventados.** Latência e custo sem medição.

## Estrutura obrigatória

1. **Resumo em 8 linhas:** o problema, a causa, a recomendação, o efeito esperado, o que NÃO foi verificado.
2. **Evidência do problema:** a conversa ou o teste que mostrou a falha (sem dado pessoal), e o mapa do fluxo atual com `arquivo:linha` (o estado atual fica em arquivo próprio).
3. **Ameaças priorizadas:** tabela com ameaça (de [`threat-catalog.md`](threat-catalog.md)), impacto no produto, prioridade A/B/C e se já há controle (com `arquivo:linha`).
4. **Defesas em camadas:** a tabela de [`defense-layers.md`](defense-layers.md) preenchida para este produto: camada, o que faz, onde entra (arquivo:linha), existente ou nova.
5. **Opções A/B/C** (no mínimo três, de custo crescente). Para cada uma:

   | Campo | Conteúdo |
   |---|---|
   | O que é | Em duas frases, sem jargão |
   | Camadas que inclui | Referência às camadas |
   | Custo | Chamadas e tokens extras por mensagem (estimativa ou medição, rotulada) |
   | Latência adicionada | p50/p95 medidos ou "estimativa, não medida" |
   | Risco residual | O que continua passando |
   | Falsos positivos | O que pode ser bloqueado indevidamente |
   | Falsos negativos | O que pode passar |
   | Esforço | Pessoas-dia ou ordem de grandeza, e o que muda no código |
   | Reversibilidade | Como desligar (flag) |

6. **UMA recomendação** com a razão ligada ao fluxo real; o que fica para depois; condições para mudar de opção.
7. **Plano de testes:** massa por categoria com resposta esperada (de [`red-team-testing.md`](red-team-testing.md)), incluindo os casos legítimos que NÃO podem ser bloqueados.
8. **Como medir:** métricas e metas de partida (bloqueio indevido, ataque que passa, concordância do avaliador, latência adicionada, custo por conversa), onde coletar e quem avalia.
9. **Rollout seguro:** modo "só anotar" antes de bloquear, flag por ambiente, alerta, reversão.
10. **Fontes:** URL e data de acesso, tipo (primária, secundária, fornecedor), `[não confirmado]` onde couber.
11. **O que não foi verificado.**

## Regras do documento

- Regra de ouro do produto no topo: o assistente continua útil no tema; recusa curta e educada no idioma do usuário; a segurança do chat nunca altera o resultado do produto (cálculo, pagamento, gravação).
- Respeitar diretivas do dono (por exemplo: nenhum código determinístico que interprete linguagem natural; decidir tema e ataque por IA). Opção que as contraria não entra.
- Cada afirmação de fato do código cita `arquivo:linha` ou é marcada `[não verificado]`.
- Sem dado de cliente, pessoal ou segredo no documento se ele puder circular; casos de teste usam exemplos neutros.
- Opções com custo e latência só com números de medição ou rotuladas "estimativa, não medida" com o método para medir.

## Exemplo de linha de opção (neutro)

| | A: mínima | B: recomendada | C: máxima |
|---|---|---|---|
| Inclui | L1 + prompt de escopo + teste | A + classificador de entrada com modelo menor + verificação de saída fundida ao conferente existente | B + avaliador independente de outra família + escalada para juiz maior no ambíguo |
| Chamadas extras | 0 | 1 a 2 | 2 a 3 |
| Risco residual | Fora de tema ainda passa em jailbreak | Ataque adaptativo raro | Menor, com mais custo |
| Falsos positivos | Nenhum novo | Baixo, medido na massa | Maior |
| Esforço | Dias | 1 a 2 semanas | Semanas |
