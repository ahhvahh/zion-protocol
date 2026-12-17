# E se quebrar a criptografia não fosse suficiente?

*De Matrix à biologia: uma hipótese para a comunicação entre agentes cibernéticos.*

![Dois agentes legítimos comunicam-se enquanto um terceiro tenta interferir.](imagens/cover-widescreen.svg)

## O incômodo começou em Matrix

Recentemente, ao rever Matrix (1999), uma questão voltou a me incomodar. Como uma civilização de máquinas inteligentes, conectadas e trabalhando em conjunto encontrava tanta dificuldade para identificar os humanos que acessavam seu ambiente digital?

Como os humanos conseguiam comunicar-se entre suas naves, entrar na Matrix e manter suas operações? Por que os agentes precisavam investigar indivíduos, reconhecer comportamentos e perseguir intrusos?

O filme não explica os protocolos de comunicação utilizados. Ele menciona códigos de acesso ao computador central de Zion, e a continuação, Matrix Reloaded (2003), revela que as máquinas conheciam a cidade. Não pretendo explicar o roteiro nem afirmar que aquele universo dispensava criptografia. O que me interessa é o questionamento que a ficção despertou.

E se a capacidade de reconhecer quem participa de uma comunicação fosse tão importante quanto esconder seu conteúdo?

## O futuro da criptografia

A segunda inquietação veio dos avanços computacionais e da preocupação com o futuro da segurança criptográfica.

Em 13 de agosto de 2024, o NIST publicou três padrões de criptografia pós-quântica: ML-KEM (FIPS 203), ML-DSA (FIPS 204) e SLH-DSA (FIPS 205). A migração já mobiliza pesquisadores e empresas. Não significa que toda criptografia atual esteja prestes a falhar: o risco depende do algoritmo, dos recursos do adversário e da implementação.

Proponho um exercício de reflexão: imagine um cenário em que a proteção criptográfica de determinada comunicação pudesse ser comprometida em 24 horas.

Seria possível preservar a capacidade de distinguir interlocutores legítimos e impedir comandos fraudulentos, mesmo depois que um adversário conseguisse ler o tráfego anterior?

Confidencialidade, autenticidade, integridade e autorização são propriedades distintas. Perder uma não implica necessariamente perder todas.

## O que a biologia pode ensinar?

Quando escuto o canto de um pássaro ou os sons de uma baleia, tenho acesso ao sinal, mas não necessariamente compreendo seu significado. Na natureza, a identidade pode estar associada a padrões aprendidos desde os primeiros estágios da vida, às relações sociais e ao contexto em que os sinais são emitidos.

**Cachalotes: dialetos e contexto.** Pesquisas publicadas na PNAS em 2022 identificaram sinais acústicos associados à identidade cultural de clãs de cachalotes. Seus filhotes aprendem repertórios de cliques, chamados codas, por aprendizagem social. Em 2024, pesquisadores do MIT e do Project CETI demonstraram, em Nature Communications, que essas codas apresentam estrutura combinatória: ritmo e andamento combinam-se com variações temporais e ornamentações dependentes do contexto. Ainda não conhecemos o significado de grande parte dessas vocalizações. O interessante para nossa hipótese é a existência de um repertório estruturado, compartilhado e contextual.

**Golfinhos: assinaturas aprendidas.** Golfinhos-nariz-de-garrafa desenvolvem assobios individuais nos primeiros meses de vida, influenciados pelo ambiente social. Experimentos publicados na PNAS em 2013 indicaram que esses sinais aprendidos podem ser utilizados para se dirigir a indivíduos específicos. Uma identidade vocal pode persistir independentemente de características físicas da voz.

**Cabras e elefantes: memória e reconhecimento social.** Em 2012, estudos com cabras mostraram que os chamados dos filhotes são influenciados pelo grupo em que crescem e que as mães reconhecem vocalizações da prole mesmo muitos meses após o desmame. Em 2024, pesquisadores identificaram evidências de vocalizações de elefantes africanos direcionadas a destinatários específicos, análogas a nomes. Não se demonstrou que esses nomes sejam ensinados aos filhotes de uma forma equivalente à linguagem humana.

**Pássaros: uma senha aprendida antes do nascimento.** Em 2012, um estudo com Malurus cyaneus mostrou que filhotes aprendem elementos do chamado materno ainda no ovo. A semelhança vocal auxilia os pais a distinguir seus filhotes de aves parasitas. O sistema imunológico oferece outra analogia, distinta do aprendizado vocal, de reconhecimento e adaptação a ameaças.

Esses exemplos não demonstram a existência de criptografia animal. Eles mostram que reconhecer um indivíduo ou grupo pode depender de sinais aprendidos, memória e contexto, sem que esses sinais sejam necessariamente secretos.

## Ocultismo e tradições iniciáticas: reconhecimento pelo conhecimento

Uma outra inspiração vem do ocultismo, entendido aqui em seu sentido histórico e cultural de tradições esotéricas e conhecimentos reservados. A maçonaria, examinada por essa perspectiva, oferece uma analogia particularmente interessante, sem que toda a instituição se reduza ao ocultismo.

Em um capítulo de 2016 do Cambridge Handbook of Western Mysticism and Esotericism, o pesquisador Jan A. M. Snoek descreve a transmissão ritualística entre gerações, a progressão por graus e os mecanismos tradicionais de reconhecimento por palavras, sinais e gestos. Os ritos variam entre tradições, e muitos de seus elementos já são públicos.

O que me interessa é a possibilidade de pensar o reconhecimento para além de uma senha isolada: combinar memória, símbolos, experiências compartilhadas, interpretação e raciocínio contextual. O indivíduo poderia demonstrar não apenas que conhece determinado sinal, mas que sabe relacioná-lo a outros conhecimentos e utilizá-lo no momento adequado.

Transportando essa analogia para a computação, um agente poderia adquirir inicialmente um conjunto de contratos e, a partir das interações, demonstrar continuidade de conhecimento e capacidade de responder a novos desafios. O acesso a determinados serviços dependeria de autorização verificável, não apenas de familiaridade com os sinais.

Essa é uma extrapolação proposta pelo Zion Protocol. Não há comprovação de que os rituais maçônicos sejam mecanismos criptográficos, testes universais de raciocínio ou medidas objetivas de confiança. Sinais observados podem ser copiados; justamente por isso, devemos testar a resistência da proposta à imitação.

[Referências sobre biologia e tradições iniciáticas](../../docs/references/biological-esoteric-recognition.md).

## Marcas invisíveis: um precedente na inteligência artificial

Essa ideia ganha uma referência concreta nas tecnologias que empresas de inteligência artificial já utilizam para reconhecer a origem de conteúdos gerados por suas redes neurais.

O Google DeepMind desenvolveu o SynthID, capaz de incorporar sinais invisíveis em imagens e padrões estatísticos na geração de textos. Em 2024, um estudo publicado na Nature documentou a implantação do SynthID-Text em serviços Gemini para milhões de usuários. A OpenAI também documenta a adoção de SynthID e credenciais C2PA para identificar a procedência de mídias compatíveis.

Em 2023, pesquisadores da Meta e do Inria apresentaram o Stable Signature, técnica que incorpora assinaturas diretamente ao processo de geração de imagens por modelos de difusão.

Esses estudos demonstram que uma imagem ou um texto pode transportar, além de seu conteúdo principal, informações auxiliares de reconhecimento pouco perceptíveis ao leitor. Essa propriedade aproxima a marcação digital de uma questão estudada pela esteganografia: a possibilidade de incorporar informação em um conteúdo sem alterar significativamente sua interpretação.

E se dois agentes cibernéticos pudessem incorporar sinais semelhantes em suas mensagens e evoluir esses sinais conforme o contexto de cada interação?

Não se trata de afirmar que uma marca-d'água seja uma prova de identidade, nem que ela garanta o sigilo de uma mensagem. A proposta é investigar se marcas contextuais evolutivas, associadas a contratos compartilhados, desafios e autenticação, podem contribuir para reconhecer interlocutores legítimos.

[Referências técnicas sobre marcação e procedência](../../docs/references/ai-watermarking.md).

## Uma internet de indivíduos cibernéticos

Com a evolução dos agentes autônomos, imagino sistemas capazes de estabelecer relações, anunciar necessidades, cooperar, desconfiar e decidir quais operações desejam autorizar.

Nem toda informação precisa permanecer em sigilo. Um vídeo público e uma transferência bancária não têm os mesmos requisitos. Mas ambos podem exigir integridade, e até interações públicas podem revelar metadados sensíveis.

Em vez de identificar um agente exclusivamente por sua localização na rede, poderíamos investigar a continuidade do relacionamento. Uma mudança de IP não deveria necessariamente representar uma mudança de identidade; a continuidade, porém, precisa ser verificável.

## A hipótese do Zion Protocol

Imagine dois agentes que compartilham previamente um catálogo de contratos, linguagens, sinais de reconhecimento e regras de transição. Esse conhecimento inicial poderia ser transferido em ambiente controlado, inclusive por meio físico, ou por um canal autenticado e protegido.

Durante uma conversa, os agentes alternariam suas estruturas de comunicação de maneira sincronizada: formatos de mensagens, codificações, ordenação de campos, sinais discretos, desafios e regras de sequência. Cada interação precisaria ser coerente com o estado da conversa e a operação autorizada.

Poderíamos experimentar centenas de milhares de estruturas, inclusive 800 mil. Essa quantidade é uma variável experimental, não uma garantia de segurança.

A ideia não é criar simplesmente outra cifra, mas investigar se a evolução da linguagem torna o conhecimento do adversário operacionalmente obsoleto antes de ele conseguir explorá-lo.

**Compreender uma comunicação não deveria ser suficiente para conseguir participar dela.**

## E um ataque Man-in-the-Middle?

Um atacante pode observar e, em determinados cenários, modificar ou retransmitir mensagens. A hipótese do Zion Protocol é investigar se a validação de estados, a mudança de dialetos e o reconhecimento contextual acrescentam resistência à inserção de comandos fraudulentos, mesmo quando a confidencialidade anterior foi comprometida.

A mudança de estrutura, isoladamente, não impede um MITM, e uma mensagem coerente pode ser maliciosa. O projeto não promete impedir escuta, retransmissão ou negação de serviço. Também não substitui a necessidade de autenticação e autorização confiáveis.

## Existem pesquisas nessa direção?

- Em 2016, Martín Abadi e David G. Andersen, do Google Brain, estudaram redes neurais capazes de aprender mecanismos de proteção da comunicação a partir de conhecimento secreto compartilhado.
- Em 2021, o trabalho MPD — Moving Target Defense through Communication Protocol Dialects — apresentou uma abordagem de seleção dinâmica de dialetos de protocolos durante a comunicação.
- Em 2022, Dhara Yu, Jesse Mu e Noah Goodman estudaram comunicação emergente na presença de um observador adversário.
- Em 2024, o NIST consolidou seus três primeiros padrões pós-quânticos.

Esses trabalhos sustentam linhas de investigação relacionadas, não a eficácia nem a originalidade da arquitetura proposta. O projeto mantém uma [bibliografia mais ampla](../../docs/references/README.md) e uma [pesquisa técnica sobre criptografia pós-quântica](../../docs/referencias/criptografia/README.md), incluindo pesquisas e tecnologias de Google e Microsoft.

## Como testar?

O primeiro laboratório será composto por três agentes: um cliente legítimo que solicita um serviço fictício, um servidor que realiza desafios e valida a interação, e um observador que recebe uma cópia do tráfego e tenta reproduzir o comportamento do cliente.

O servidor registrará suas decisões e poderá suspender temporariamente respostas a origens suspeitas. Os testes deverão comparar o protocolo evolutivo com controles de formato fixo, sequência e autenticação convencional, com e sem bloqueio, para separar os efeitos.

Mediremos a aceitação de operações fraudulentas, rejeições legítimas, tempo de aprendizado do adversário e custo computacional. O experimento será restrito a uma rede de laboratório autorizada, com dados fictícios.

## Uma hipótese aberta à colaboração

Não proponho abandonar a criptografia nem afirmar que a segurança possa ser garantida pela complexidade de uma linguagem. Pretendo investigar uma camada adicional de proteção, inclusive em cenários experimentais sem cifragem de conteúdo.

Se os padrões puderem ser aprendidos, previstos ou reproduzidos com facilidade, precisaremos reconhecer essa limitação. A hipótese pode ser refutada. Ainda não temos resultados experimentais próprios.

O Zion Protocol nasce para investigar essa possibilidade.

Convido pesquisadores, desenvolvedores e profissionais de segurança a analisar, criticar e contribuir com a proposta.

**Projeto:** https://github.com/ahhvahh/zion-protocol

#CyberSecurity #Matrix #CriptografiaPosQuantica #MovingTargetDefense #InteligenciaArtificial #ZionProtocol

---

## Referências

1. [NIST — aprovação dos padrões FIPS 203, 204 e 205 (2024)](https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved).
2. [Colombelli-Négrel et al. — Embryonic Learning of Vocal Passwords in Superb Fairy-Wrens (2012)](https://pubmed.ncbi.nlm.nih.gov/23142041/).
3. [Google Research — Learning to Protect Communications with Adversarial Neural Cryptography (2016)](https://research.google/pubs/learning-to-protect-communications-with-adversarial-neural-cryptography/).
4. [MPD — Moving Target Defense through Communication Protocol Dialects (2021)](https://arxiv.org/abs/2110.03798).
5. [Emergent Covert Signaling in Adversarial Reference Games (2022)](https://openreview.net/forum?id=H-eMQbR7Z5).
6. [United Grand Lodge of England — What is Freemasonry?](https://www.ugle.org.uk/discover-freemasonry/what-is-freemasonry).
7. The Matrix (1999) e The Matrix Reloaded (2003), Wachowski. Referências ficcionais.

8. [Dathathri et al. — Scalable watermarking for identifying large language model outputs, Nature (2024)](https://doi.org/10.1038/s41586-024-08025-4).
9. [Google DeepMind — SynthID](https://deepmind.google/models/synthid/).
10. [OpenAI — Advancing content provenance](https://openai.com/index/advancing-content-provenance/).
11. [Fernandez et al. — The Stable Signature, ICCV (2023)](https://arxiv.org/abs/2303.15435).
12. [Wen et al. — Tree-Ring Watermarks, NeurIPS (2023)](https://arxiv.org/abs/2305.20030).
13. [C2PA — Technical Specification v2.4](https://spec.c2pa.org/specifications/specifications/2.4/specs/C2PA_Specification.html).

14. [Hersh et al. — Evidence from sperm whale clans of symbolic marking in non-human cultures (2022)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9478646/).
15. [Sharma et al. — Contextual and combinatorial structure in sperm whale vocalisations (2024)](https://doi.org/10.1038/s41467-024-47221-8).
16. [Cantor et al. — Multilevel animal societies can emerge from cultural transmission (2015)](https://doi.org/10.1038/ncomms9091).
17. [Bottlenose dolphin calves appear to model their signature whistles on the signature whistles of community members (2004)](https://pubmed.ncbi.nlm.nih.gov/15221637/).
18. [King e Janik — Bottlenose dolphins can use learned vocal labels to address each other (2013)](https://pubmed.ncbi.nlm.nih.gov/23878217/).
19. [Briefer e McElligott — Social effects on vocal ontogeny in an ungulate, the goat (2012)](https://www.sciencedirect.com/science/article/pii/S0003347212000401).
20. [Briefer et al. — Mother goats do not forget their kids’ calls (2012)](https://pubmed.ncbi.nlm.nih.gov/22719031/).
21. [Pardo et al. — African elephants address one another with individually specific name-like calls (2024)](https://doi.org/10.1038/s41559-024-02420-w).
22. [Pardo et al. — Author correction (2025)](https://doi.org/10.1038/s41559-025-02823-3).
23. [Snoek — Freemasonry, Cambridge Handbook of Western Mysticism and Esotericism (2016)](https://doi.org/10.1017/CBO9781139027649.018).
24. [Harvard Center for the Study of World Religions — Freemasonry (2026)](https://cswr.hds.harvard.edu/news/2026/08/03/freemasonry).
