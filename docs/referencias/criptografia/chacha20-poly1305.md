# ChaCha20-Poly1305 — AEAD simétrica alternativa

Pesquisa: 17/12/2026. Alternativa madura para software sem aceleração AES, padronizada no RFC 8439 e empregada no TLS 1.3. Não é troca de chaves PQC.

## Matemática
ChaCha20 usa chave de 256 bits, nonce de 96 bits e contador de 32 bits no formato IETF. Vinte rodadas de operações ARX (soma mod 2^32, XOR e rotações) geram fluxo de 64 B por bloco; C=P XOR fluxo. Poly1305 calcula autenticação polinomial modulo 2^130−5 com chave de uso único derivada de ChaCha20; tag 16 B. Custo O(n) no comprimento. Seguir RFC, não reutilizar nonce com chave e não usar texto antes da verificação. A margem de busca da chave de 256 bits contra Grover é idealizada; a autenticação tem limites próprios. Não alegar resistência quântica absoluta nem aprovação FIPS para esta cifra.

## Desempenho e evidência
Estudo de 2026 [benchmark](https://www.mdpi.com/2624-800X/6/4/106), Intel i5-1135G7 AES-NI, média 596,60 Mbit/s, cifra 4,14 ms e decifra 4,18 ms no workload. Na repetição de 30 execuções: 584,7 ±38,8 Mbit/s. AES-256-GCM foi mais rápido nesse ambiente; testar em ARM e hardware sem AES dedicado.
RFC 8439 inclui vetores de teste; TLS 1.3 define TLS_CHACHA20_POLY1305_SHA256. Anos de uso e revisão pública não provam invulnerabilidade.

## Fontes
- [RFC 8439](https://www.rfc-editor.org/rfc/rfc8439.html).
- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html).
- [Go x/crypto/chacha20poly1305](https://pkg.go.dev/golang.org/x/crypto/chacha20poly1305).
