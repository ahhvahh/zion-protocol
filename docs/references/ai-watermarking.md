# Marcas-d'água em IA generativa e impressões digitais — referência para Zion Protocol

Revisão: 17/12/2026. Objetivo: fundamentar a possibilidade de transportar informação auxiliar de reconhecimento dentro de conteúdo textual ou visual, sem alteração perceptível relevante de seu significado. Não confundir marcação, esteganografia, autenticação criptográfica e confidencialidade.

## Evidências de adoção

- Google DeepMind, SynthID: marcação invisível de imagens e outros meios, e marcação estatística de textos gerados pelo Gemini. O artigo de 2024 na Nature registra implantação em Gemini e Gemini Advanced para milhões de usuários. O código de referência aberto de SynthID-Text é destinado à pesquisa, não a produção.
- OpenAI: documenta o uso combinado de SynthID e C2PA em conteúdos compatíveis. Sua ferramenta Verify e API verificam sinais de procedência em formatos suportados. A documentação de Verify não oferece verificação de texto; não afirmar que toda resposta textual da OpenAI contenha uma marca detectável.
- Meta AI e Inria: Stable Signature (ICCV 2023), estudo de incorporação de assinaturas ao decodificador de modelos de difusão latente. Evidência experimental, não afirmação de implantação em todos os produtos Meta.
- Tree-Ring Watermarks (NeurIPS 2023): pesquisa que incorpora uma assinatura ao ruído inicial do processo de difusão e verifica sua presença por inversão aproximada. Evidência em modelos e condições testados.

## Mecanismos e distinções

| Abordagem | Princípio | Limite |
|---|---|---|
| Marca de imagem | Alterações distribuídas na imagem ou no processo gerador, recuperadas por detector | Pode degradar após edição; falsos positivos e negativos |
| Marca de texto | Influência na seleção de tokens durante a inferência; detector estatístico | Depende do comprimento, entropia e transformação do texto |
| Impressão digital passiva | Reconhecimento de características estatísticas deixadas pelo gerador | Atribuição probabilística, não prova de identidade |
| Esteganografia | Transporte de informação auxiliar com baixa perceptibilidade | Não oferece sigilo ou integridade por si só |
| C2PA | Manifestos de procedência assinados e vinculados ao conteúdo; vínculos suaves opcionais por impressão digital ou marca-d'água | Depende de confiança no emissor e validação do vínculo; ausência de credencial não prova origem humana |

SynthID-Text utiliza amostragem por torneio durante a geração de tokens. O detector busca evidência estatística do sinal. Stable Signature ajusta o decodificador para que um extrator recupere uma assinatura. Esses trabalhos indicam que conteúdo e informação auxiliar de reconhecimento podem coexistir. Não demonstram que toda mensagem arbitrária possa ser escondida com segurança ou que o sinal seja impossível de copiar.

## Relação com Zion Protocol

Hipótese exploratória: investigar sinais de reconhecimento distribuídos no conteúdo, em combinação com evolução de dialetos, contexto da sessão e autorização. A denominação provisória Dynamic Agent Fingerprinting (DAF) designa esta linha de pesquisa, sem reivindicação de novidade científica.

O objetivo é estudar a capacidade de reconhecer a continuidade de um interlocutor, mesmo quando o conteúdo principal é legível. Diferentemente de uma marca de origem persistente, a proposta investiga sinais que mudam com o relacionamento e o estado da conversa. Marcas não são substitutas para autenticação criptográfica, e a capacidade de reconhecer uma marca não implica capacidade de provar quem a inseriu. Usar controles com HMAC/assinaturas padronizadas e avaliar se há ganho incremental.

## Questões experimentais

Medir, em laboratório autorizado com dados sintéticos:
- taxa de detecção, falsos positivos e negativos, tamanho mínimo do conteúdo e custo;
- preservação de significado, normalização de texto e transformações usuais de imagem;
- resistência à reprodução de sinais observados, erro de atribuição e evolução de estado;
- valor incremental em relação a autenticação convencional, sem confundir procedência com autorização;
- capacidade de transporte de informação auxiliar e seus limites, sem presumir confidencialidade.

Nenhuma implementação ou resultado próprio nesta etapa. Não usar marcações para ocultar ações indevidas ou contornar controles de terceiros.

## Fontes primárias

1. DATHATHRI et al. Scalable watermarking for identifying large language model outputs. Nature 634, 818–823 (2024). https://doi.org/10.1038/s41586-024-08025-4 — artigo, método, avaliação e implantação.
2. Google DeepMind. SynthID. https://deepmind.google/models/synthid/ — modalidades e uso comercial.
3. Google DeepMind. SynthID-Text reference implementation. https://github.com/google-deepmind/synthid-text — código de pesquisa.
4. OpenAI. Advancing content provenance for a safer, more transparent AI ecosystem. https://openai.com/index/advancing-content-provenance/ — adoção de SynthID e C2PA.
5. OpenAI. Verify OpenAI-generated content. https://openai.com/research/verify/ — formatos e limitações da verificação.
6. OpenAI. Content provenance API. https://developers.openai.com/api/docs/guides/content-provenance — integração e interpretação dos resultados.
7. FERNANDEZ et al. The Stable Signature: Rooting Watermarks in Latent Diffusion Models. ICCV (2023). https://arxiv.org/abs/2303.15435 ; https://ai.meta.com/research/publications/the-stable-signature-rooting-watermarks-in-latent-diffusion-models/
8. WEN et al. Tree-Ring Watermarks: Fingerprints for Diffusion Images that are Invisible and Robust. NeurIPS (2023). https://arxiv.org/abs/2305.20030 ; https://papers.nips.cc/paper_files/paper/2023/hash/b54d1757c190ba20dbc4f9e4a2f54149-Abstract-Conference.html
9. C2PA. Technical Specification v2.4. https://spec.c2pa.org/specifications/specifications/2.4/specs/C2PA_Specification.html — hard/soft bindings e credenciais de procedência.
