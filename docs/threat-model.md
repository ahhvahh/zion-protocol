# Modelo de ameaças
## Ativos e fronteiras
Integridade das operações, autorização, identidade lógica, disponibilidade, estado da conversa e material privado do contrato. Rede não confiável. Escopo exclusivamente local/autorizado e dados sintéticos.

## Adversário C
1. Passivo: observa todo o tráfego e metadados.
2. Leitura retrospectiva: obtém texto claro após atraso (simular 24 h ou tempos reduzidos).
3. Leitura contemporânea: conhece mensagens anteriores e atuais, catálogo público, código e regras gerais; tenta prever o próximo estado.
4. Ativo: no proxy de laboratório, pode atrasar, repetir, descartar, alterar ou injetar mensagens e tentar retransmissão transparente. Não assumir que sinais ou contexto impedem relé.
5. Comprometimento: testar separadamente vazamento de catálogo privado, chave, contrato e estado do endpoint. Não alegar recuperação pós-comprometimento sem fonte de entropia independente e autenticada.

## Limites
Não há garantia de sigilo de dados públicos ou proteção contra análise de tráfego. Endereço IP é apenas atributo auxiliar. Uma mensagem semanticamente plausível pode ser fraudulenta. Mudança de formato não autentica por si só. Catálogo e sequência determinísticos podem ser inferidos. Desafios sem vínculo com a identidade e operação podem ser retransmitidos. Mais parsers podem ampliar superfície de bugs e negação de serviço.

## Controles
Negar por padrão, autorização de menor privilégio, limites de recursos, validação estrita, auditoria sem segredos, uso de autenticação criptográfica padronizada nos controles. Não testar em serviços de terceiros. Não usar em produção ou transações financeiras.