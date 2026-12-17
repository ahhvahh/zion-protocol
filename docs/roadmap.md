# Roadmap de pesquisa
Status inicial: documentação; implementação e experimentos pendentes.

- [x] Registrar motivação, hipótese, ameaças e referências.
- [ ] Escolher licença, política de contribuição e convenções de código.
- [x] Especificar primeiro laboratório com três agentes, logs e bloqueio temporário ([mvp-lab.md](mvp-lab.md)).
- [ ] Implementar registro bruto de frames, separação de logs e política de bloqueio configurável.
- [ ] Definir contrato versionado e gramática do MVP, limites de tamanho e regras de framing.
- [ ] Criar codecs simples (JSON, TLV, binário experimental), catálogo e testes de ida e volta.
- [ ] Implementar máquina de estados e registro de operações fictícias.
- [ ] Implementar sinais de reconhecimento e controles de sequência/expiração; medir colisões.
- [ ] Criar proxy adversarial exclusivamente local e instrumentação de métricas.
- [ ] Implementar comparadores com HMAC e TLS usando bibliotecas padrão.
- [ ] Executar piloto, pré-registrar critérios, replicar e publicar resultados.
- [ ] Investigar escalabilidade e evolução de confiança; só então avaliar IA.
- [ ] Revisão independente de segurança e relatório das limitações.

Não usar protocolos experimentais em produção. Não inserir segredos reais no GitHub. Não confundir número de combinações com segurança.
