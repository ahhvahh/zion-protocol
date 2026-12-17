# FN-DSA / Falcon — assinatura compacta (em padronização)

Pesquisa: 17/12/2026. Candidato Falcon selecionado pelo NIST; FIPS 206 ainda em desenvolvimento segundo a página de padronização. Não substituir ML-DSA em produção por uma implementação experimental supondo compatibilidade com padrão futuro.

## Fundamento
Reticulados NTRU, anel polinomial com grau n=512 ou 1024, q=12289 no candidato. A chave pública h=g/f mod q; a chave privada é uma base curta (f,g,F,G) que satisfaz relação NTRU fG−gF=q. Hash-to-point da mensagem e nonce define c; o assinante amostra vetor curto (s1,s2) tal que s1+s2·h=c mod q. O verificador testa norma e relação. Usa amostragem gaussiana com FFT; custo de operações polinomiais em torno de O(n log n), não de todo o KeyGen. Segurança relacionada a SIS em reticulados NTRU; amostragem incorreta/canais laterais podem comprometer a chave.

## Benchmark do candidato (referência dos autores)
Intel Core i5-8259U a 2,3 GHz, turbo desativado:
| Variante | KeyGen ms | Assinaturas/s | Verificações/s | Pública B | Assinatura B (reportada) |
|---|---:|---:|---:|---:|---:|
| Falcon-512 | 8,64 | 5948,1 | 27933 | 897 | 666 |
| Falcon-1024 | 27,45 | 2913 | 13650 | 1793 | 1280 |
Inverso de taxa de 1024: ~343 µs/assinatura e 73 µs/verificação, estimativa derivada. Tamanhos e codificação são do candidato, não FIPS final. Diferentes formatos podem dar tamanhos distintos.

## Avaliação
Potencial para assinaturas pequenas e verificação rápida; implementação do sampler, precisão numérica e resistência a canais laterais são desafios. Acompanhar FIPS 206. Não confundir categoria pretendida 1/5 com prova absoluta.

## Fontes
- [Falcon: especificação, código, testes e benchmarks](https://falcon-sign.info/).
- [NIST processo de padronização](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization).
