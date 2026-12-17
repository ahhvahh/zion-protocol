# AES-256-GCM — criptografia autenticada simétrica

Pesquisa: 17/12/2026. AES é cifra simétrica clássica; com chave de 256 bits oferece margem contra busca quântica genérica, mas não é KEM ou assinatura pós-quântica.

## Cálculo
AES transforma blocos de 128 bits por 14 rodadas na variante AES-256. SubBytes (S-box), ShiftRows, MixColumns (campo GF(2^8)) e AddRoundKey compõem as rodadas, com exceções na inicial/final conforme FIPS 197. GCM usa contador: C=P XOR AES_K(counter), por bloco; GHASH acumula dados associados e ciphertext em GF(2^128), com chave H=AES_K(0^128). A tag combina GHASH e AES_K(J0) conforme SP 800-38D. Complexidade linear no tamanho da mensagem. Usar API AEAD, nunca implementar a partir do resumo.

Chave 32 B; nonce tipicamente 12 B; tag recomendada 16 B. Nonce jamais deve repetir sob a mesma chave. Limitar volume por chave e não liberar texto antes de autenticar. AES não protege a chave contra comprometimento de um KEM ou endpoint.

## Segurança e evidência
FIPS 197 (2001, atualização editorial 2023), SP 800-38D (2007). Busca exaustiva clássica ideal ~2^256 chaves; Grover idealizado ~2^128 consultas quânticas, não tempo real nem garantia de 128 bits para todas as propriedades de GCM. Tag, volume, ataques multiusuário, hardware e segurança de nonce impõem limites independentes. RSA/ECC não têm a mesma resistência à ameaça de Shor. CAVP/CMVP validam implementações específicas.

## Velocidade
Estudo A Software Platform for Benchmarking, Multi-Criteria Evaluation, and Integrity Validation of Symmetric Encryption Algorithms (2026), tabela 5: Intel i5-1135G7 com AES-NI, média de 913,76 Mbit/s (114,22 MB/s decimais), 2,99 ms cifra e 3,06 ms decifra nos workloads do estudo. 30 repetições após 5 aquecimentos, tabela 6: 901,8 ±42,6 Mbit/s. Não extrapolar para mensagens de outros tamanhos. Tempo ideal aproximado para 1 MiB a 913,76 Mbit/s = 9,18 ms, sem rede, overhead ou setup; não é medição do artigo para esse tamanho.
ChaCha20-Poly1305 foi 596,60 Mbit/s no mesmo estudo; hardware sem AES-NI pode inverter a ordem.

## Zion
Perfil de controle com AES-256-GCM via TLS 1.3 ou protocolo revisado. Separar chaves por direção/finalidade e usar biblioteca padrão. Para perfil de comunicação pública, HMAC ou assinatura pode autenticar sem cifrar. Logs do laboratório não devem expor chaves nem dados de produção.

## Fontes
- [FIPS 197](https://csrc.nist.gov/pubs/fips/197/final).
- [SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final).
- [NIST critérios de segurança PQC](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization/evaluation-criteria/security-(evaluation-criteria)).
- [Benchmark 2026](https://www.mdpi.com/2624-800X/6/4/106).
- [Go crypto/aes](https://pkg.go.dev/crypto/aes), [crypto/cipher](https://pkg.go.dev/crypto/cipher).
