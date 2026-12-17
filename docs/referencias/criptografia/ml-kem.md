# ML-KEM — encapsulamento de chaves (FIPS 203)

Pesquisa em 17/12/2026. Recomendado para estabelecimento de chaves, não para cifrar arquivos diretamente nem autenticar interlocutores sozinho.

## Fundamento matemático
Derivado de CRYSTALS-Kyber. Trabalha no anel Rq = Zq[X]/(X^256+1), q=3329, com vetores de dimensão k=2,3,4. A chave pública contém uma representação de t=A·s+e mod q, com matriz pseudoaleatória A e vetores pequenos de segredo s e erro e. Recuperar s a partir de A,t é relacionado ao Module Learning With Errors (MLWE). Na cifra de chave pública interna, de forma simplificada, u=Aᵀr+e1 e v=tᵀr+e2+Encode(m); o receptor aproxima m a partir de v−sᵀu. O padrão inclui compressão, NTT, funções SHA3/SHAKE e transformação de encapsulamento com rejeição implícita. A NTT acelera multiplicações polinomiais; uma multiplicação por NTT tem ordem O(n log n) no modelo usual, mas o custo total também depende de k, hashing e implementação. Não implementar pelas equações resumidas.

KeyGen → (ek,dk); Encaps(ek) → (K,c); Decaps(dk,c) → K. O segredo compartilhado K tem 32 bytes. A segurança IND-CCA é condicionada às hipóteses matemáticas e ao modelo de prova; não é prova de invulnerabilidade.

## Parâmetros finais (bytes)
| Variante | Categoria NIST | ek | dk expandida | ciphertext |
|---|---:|---:|---:|---:|
| 512 | 1 | 800 | 1632 | 768 |
| 768 | 3 | 1184 | 2400 | 1088 |
| 1024 | 5 | 1568 | 3168 | 1568 |

## Desempenho publicado
QNSI, 03/12/2026, Apple M4 Max, macOS arm64, liboqs 0.16.0, 500 iterações, p50 por operação; benchmark de fornecedor, não reproduzido por Zion:
| Variante | KeyGen µs | Encaps µs | Decaps µs | Soma das medianas µs |
|---|---:|---:|---:|---:|
| 512 | 6 | 7 | 7 | 20 |
| 768 | 9 | 10 | 11 | 30 |
| 1024 | 14 | 15 | 16 | 45 |
A soma não é mediana de handshake. Em 1024, ek+c=3136 B versus 2272 B em 768 (864 B adicionais). O ganho de segurança não é proporcional ao tamanho. As categorias NIST não são uma previsão de tempo de quebra.

## Evidências e uso
NIST selecionou Kyber após avaliação pública iniciada em 2016 e publicou FIPS 203 em 2024. SP 800-227 orienta uso de KEM. Cloudflare disponibiliza X25519MLKEM768 e usa ML-KEM híbrido em IPsec. Go 1.24 introduziu crypto/mlkem (768 e 1024) e troca híbrida TLS. OpenSSL 3.5 suporta o padrão. Microsoft CNG/SymCrypt também oferece ML-KEM. A implementação deve ter proteção contra canais laterais, RNG confiável, testes de conformidade e autenticação de chaves públicas; o KEM sozinho não impede MITM.

## Referências
- [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) — especificação, tamanhos e algoritmos.
- [NIST SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final) — uso seguro de KEM.
- [Projeto Kyber](https://pq-crystals.org/kyber/) — submissões e análise de segurança anteriores ao padrão.
- [Avaliação NIST](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization).
- [QNSI benchmark](https://qnsi.heossi.com/benchmarks), commit informado 468e5c095d1e.
- [Go 1.24](https://go.dev/doc/go1.24), [crypto/mlkem](https://pkg.go.dev/crypto/mlkem), [Cloudflare](https://developers.cloudflare.com/ssl/post-quantum-cryptography/), [Microsoft CNG](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/cryptography-certificate-mgmt).
