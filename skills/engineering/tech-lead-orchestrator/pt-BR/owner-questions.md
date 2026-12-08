# owner-questions — Perguntar ao dono só quando estritamente necessário

## Diagnóstico do modo de falha

Três falhas. **Perguntar demais:** pergunta o que o código, a spec ou um padrão sensato respondiam, e transforma o dono em gargalo. **Perguntar mal:** manda um rótulo ("a decisão B5", "a regra do cartão") sem dizer o que é, em que momento da jornada aparece nem o que muda com cada resposta; o dono responde no escuro ou volta a pedir contexto. **Não perguntar:** inventa regra de negócio, escolhe escopo ou aceita risco que só ele podia aceitar, e o erro aparece na entrega. Uma quarta: perguntar pelo canal errado (o pedido veio de uma mensageria e a pergunta fica numa nota que ninguém abriu).

## Regra central

**Pergunte pouco, pelo canal de onde o pedido veio, no formato da skill `ask-with-context` (dependência hard desta skill), com recomendação sua, e nunca deixe o trabalho parado esperando.**

## Portão — a pergunta deve existir

Leve ao dono apenas se **todas** forem verdadeiras:

1. Código, spec, ADR, tracker, histórico e documentação oficial não respondem.
2. É decisão de **produto, prioridade, escopo, custo, prazo, política ou risco** que cabe a ele — não de implementação (isso é seu).
3. Não existe padrão sensato que você possa adotar, registrar como suposição reversível e deixar o dono rever depois.
4. Errar custa retrabalho relevante, dinheiro, exposição de dado ou comportamento de negócio errado.

Faltando uma, decida, registre na spec (suposição com "se falsa: o que muda") e siga. Decisão de alto impacto que só ele resolve e que tem vários ramos pode merecer `grill-me`, se instalada; lembre-se de que isso ocupa o tempo dele, então só quando o portão passa e o custo do erro justifica.

Também vão ao dono, mesmo sem dúvida: ação com efeito externo (push, PR, deploy, mensagem a terceiros, escrita em tracker), adiar achado Crítico ou Alto, e mudança de escopo que a spec aprovada não cobre.

## Como perguntar

1. **Antes de escrever, recarregue `ask-with-context`** e aplique-a. Cada pergunta se entende sozinha: o que é, em que ponto da jornada aparece (quem, em que tela ou momento, o que acontece antes e depois), exemplo concreto do que a pessoa final vê, como está hoje e por que a dúvida surgiu, opções com custo e efeito, **a sua recomendação** com a razão, o que você faz com cada resposta, o que fica bloqueado e o que você não verificou. A resposta dele deve caber em uma palavra.
2. **Uma decisão por vez** por padrão. Junte até três só quando forem bloqueantes, independentes e necessárias antes de lançar a fase seguinte; as que não bloqueiam vão depois, também completas.
3. **Cite o que ele já disse**, com as palavras dele, e como isso se liga à dúvida.
4. **Verifique os fatos antes de descrevê-los.** Leia o código ou o documento; marque inferência como inferência.
5. **Questione a premissa antes de enviar:** a pergunta deveria existir? A fonte já responde? Se um subagente propôs a pergunta, confira o texto original dele.

## Por onde perguntar

- **Pelo mesmo canal e sessão onde o pedido chegou.** Se veio por uma mensageria, a pergunta volta por ela (use a ferramenta de resposta daquele canal, no limite de tamanho e formato dele: texto curto, sem tabela larga, mas autossuficiente); se veio no chat da sessão, no chat; se veio de um ticket, no ticket. Não abra um canal novo, e não deixe a pergunta só em arquivo.
- **Escrita em canal externo** (mensagem a outra pessoa, comentário em tracker) segue a regra de efeito externo: só com autorização; responder ao dono pelo canal em que ele pediu é parte do pedido.
- **Tech Lead como subagente:** ele não fala com o dono; devolve a pergunta completa, já no formato de `ask-with-context`, ao agente principal, que a envia pelo canal de origem e traz a resposta de volta (continuação do subagente ou novo briefing com a decisão citada).
- **Subagente de fatia:** devolve a dúvida a você; você aplica o portão e, se passar, pergunta ao dono. Subagente nunca pergunta ao dono diretamente.

## Enquanto espera

- Marque no ledger o que está bloqueado e **continue o que não depende** da resposta; a conversa e o resto do trabalho seguem.
- Se a resposta for reversível e o custo de esperar for alto, avance pela sua recomendação **marcada como suposição**, avise o dono no mesmo envio ("se você não responder, sigo com A") e deixe fácil desfazer.
- Se for irreversível ou de efeito externo, **não avance** sem a resposta.
- Resposta que muda a spec: atualize a spec e o briefing comum, reenvie aos subagentes em andamento a decisão **com as palavras do dono**, e revise o que já foi feito contra ela.

## Relatar pendências no fim

No relatório final e ao fechar um turno longo, traga as decisões e riscos pendentes **completos**, não uma lista de títulos, no mesmo formato.

## Checklist antes de enviar

- [ ] O portão foi aplicado: a pergunta existe mesmo e não tem resposta na fonte
- [ ] Autossuficiente (jornada, exemplo, opções, recomendação, efeito de cada resposta, o que não verifiquei)
- [ ] Vai pelo canal e sessão de origem, no formato que ele comporta
- [ ] Uma decisão (ou até três bloqueantes independentes)
- [ ] O que não depende da resposta continua andando
