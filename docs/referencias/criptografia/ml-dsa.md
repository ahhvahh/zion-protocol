# ML-DSA — assinatura digital (FIPS 204)

Pesquisa: 17/12/2026. Derivado de CRYSTALS-Dilithium. Permite autenticar origem e integridade quando a chave pública é vinculada a uma identidade confiável; não oculta conteúdo.

## Fundamento e cálculo
Anel Rq=Zq[X]/(X^256+1), q=8380417. Esquematicamente t=A·s1+s2; a chave pública inclui a parte alta de t. O assinante amostra y, calcula w=A·y, produz desafio c a partir do hash da mensagem/contexto e do compromisso e calcula z=y+c·s1. Amostras fora das normas são rejeitadas para evitar vazamento. O verificador reconstrói o compromisso a partir de A·z−c·t (com decomposição e hints definidos pelo padrão) e verifica hash e limites. Usa Fiat–Shamir com abortos, NTT, SHAKE, problemas de reticulados MLWE e variantes de Module-SIS. Provas/reduções dependem de hipóteses e modelos de segurança; conformidade não garante proteção de canais laterais. Fórmulas ilustrativas, não uma implementação completa.

| Variante | Categoria | Chave pública B | Chave privada expandida B | Assinatura B |
|---|---:|---:|---:|---:|
| ML-DSA-44 | 2 | 1312 | 2560 | 2420 |
| ML-DSA-65 | 3 | 1952 | 4032 | 3309 |
| ML-DSA-87 | 5 | 2592 | 4896 | 4627 |

## Desempenho
QNSI, 03/12/2026, M4 Max arm64, liboqs 0.16.0, mensagens de 177 B, 100–200 iterações, medianas:
| Variante | KeyGen µs | Sign µs | Verify µs |
|---|---:|---:|---:|
| 44 | 21 | 44 | 19 |
| 65 | 43 | 66 | 32 |
| 87 | 60 | 94 | 55 |
Sign tem variabilidade por rejeição. Não tratar 1/mediana como capacidade sustentada. Em rede, medir custo da assinatura e dos certificados, retransmissão e p95/p99.

## Evidência e integração
NIST FIPS 204 final desde 2024. OpenSSL 3.5 tem suporte nativo; Windows CNG/SymCrypt anuncia suporte. Microsoft Research descreve metodologia de verificação formal de código criptográfico em Rust para SymCrypt: prova de implementação não equivale à prova de dificuldade do problema. Cloudflare documenta ML-DSA na conexão com origens em configurações suportadas. Para Zion, assinar contratos ou autenticar operações com biblioteca revisada e protocolo padronizado; não usar assinatura avulsa sem proteção contra replay e sem associar identidade e intenção. Verificar compatibilidade real de certificados e TLS em ambas as pontas.

## Referências
- [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final).
- [Projeto Dilithium](https://pq-crystals.org/dilithium/).
- [Evaluating the security of CRYSTALS-Dilithium, ePrint 2023/1968](https://eprint.iacr.org/2023/1968).
- [QNSI](https://qnsi.heossi.com/benchmarks).
- [Microsoft Research: verificação em SymCrypt](https://www.microsoft.com/en-us/research/blog/verifying-rust-cryptography-in-symcrypt-from-standards-to-code/).
- [Cloudflare: conexão com origem](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/).
- [OpenSSL 3.5](https://openssl-library.org/post/2025-04-08-openssl-35-final-release/index.html).
