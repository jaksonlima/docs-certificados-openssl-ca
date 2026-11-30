# Guia de Certificados Digitais e PKI Interna com OpenSSL (Ubuntu)

Este documento reúne os conceitos fundamentais de autoridades certificadoras e os comandos OpenSSL para gerar certificados autoassinados, Root CAs, ACs Subordinadas e certificados finais de servidor no Ubuntu.

---

## 1. Conceitos Fundamentais

### O que é uma Root CA (Autoridade Certificadora Raiz)?

Uma **Root CA** é o certificado mestre no topo de uma cadeia de confiança. Ela existe para **emitir e assinar outros certificados** (ACs subordinadas ou certificados de servidores). É chamada de **autoassinada** porque não existe nenhuma autoridade acima dela — ela assina a si mesma.

```text
Root CA (AC Raiz — autoassinada)
  └── Sub CA (AC Subordinada / Intermediária — assinada pela Root CA)
        └── Certificado Final (Servidor / API / Site — assinado pela Sub CA)
```

### Certificado Autoassinado Comum vs. Root CA

| Tipo | Permissão `CA` | Quando usar | Confiança nos clientes |
| :--- | :--- | :--- | :--- |
| **Autoassinado comum** | `CA:FALSE` | Testes rápidos em um único servidor ou `localhost`. | Precisa instalar cada certificado individualmente em cada máquina cliente. |
| **Root CA autoassinada** | `CA:TRUE` | Ambientes corporativos (`dev`, `hmg`, `prod`) com vários serviços internos. | Instala-se apenas a `rootCA.crt` na *truststore*; qualquer certificado assinado por ela (ou por suas Sub CAs) passa a ser confiado automaticamente. |

### Por que o comando gera `.crt` e `.key`?

Certificados TLS/SSL utilizam **criptografia assimétrica**, que exige sempre um par de chaves matematicamente ligadas:

* **`.crt` (Certificado / Chave Pública):** Documento público (`-----BEGIN CERTIFICATE-----`). Pode ser distribuído livremente para servidores, navegadores, aplicações e *truststores* para verificar assinaturas e validar conexões.
* **`.key` (Chave Privada):** Chave secreta usada pelo dono do certificado para provar autenticidade.
  * Em um **servidor (HTTPS/TLS)**, a `.key` comprova a posse do `.crt` e estabelece a conexão criptografada.
  * Em uma **Root CA ou Sub CA**, a `.key` é usada para assinar novos certificados.

> **Atenção de segurança:** Nunca compartilhe arquivos `.key` nem faça commit deles em repositórios Git. Quem obtiver acesso à `rootCA.key` pode emitir certificados válidos para qualquer domínio, e todos os sistemas que confiam na `rootCA.crt` irão aceitá-los.

---

## 2. Pré-requisitos (Ubuntu)

Caso o OpenSSL não esteja instalado:

```bash
sudo apt update && sudo apt install -y openssl
```

---

## 3. Cenário A: Gerar um Certificado Autoassinado Simples

Ideal para uso local ou testes isolados. Já inclui o campo **SAN (`subjectAltName`)**, exigido por navegadores e clientes TLS modernos.

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
  -keyout chave.key -out certificado.crt \
  -subj "/C=BR/ST=SP/L=Sao Paulo/O=MinhaEmpresa/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

### Explicação dos parâmetros principais

* `-newkey rsa:4096`: gera uma nova chave RSA de 4096 bits.
* `-sha256`: algoritmo de assinatura SHA-256.
* `-days 365`: prazo de validade em dias.
* `-nodes`: gera a chave privada sem senha (remova esta flag caso queira proteger o `.key` com passphrase).
* `-subj`: preenche os dados de identificação sem perguntas interativas.
* `-addext "subjectAltName=..."`: define todos os domínios e IPs válidos para o certificado (ex.: `DNS:meudominio.local,IP:192.168.0.10`).

---

## 4. Cenário B: Criar uma Cadeia Completa (Root CA → Sub CA → Servidor)

Execute os passos abaixo em um diretório dedicado para manter os arquivos organizados.

### Passo 1: Gerar a Root CA autoassinada

Cria o certificado raiz com validade de 10 anos (`3650` dias) e permissão explícita para assinar outros certificados (`CA:TRUE`):

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -nodes \
  -keyout rootCA.key -out rootCA.crt \
  -subj "/C=BR/ST=SP/L=Sao Paulo/O=MinhaEmpresa/CN=Minha Root CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,digitalSignature,keyCertSign,cRLSign"
```

**Validação:**
```bash
openssl x509 -in rootCA.crt -text -noout | grep -A 3 "Basic Constraints"
```
*Saída esperada:* `CA:TRUE`.

---

### Passo 2: Gerar a AC Subordinada (`subCA`) assinada pela Root CA

1. **Gere a chave privada e o pedido de assinatura (CSR) da Sub CA:**
   ```bash
   openssl req -new -newkey rsa:4096 -nodes \
     -keyout subCA.key -out subCA.csr \
     -subj "/C=BR/ST=SP/L=Sao Paulo/O=MinhaEmpresa/CN=Minha Sub CA"
   ```

2. **Crie o arquivo de extensões (`subCA.ext`):**
   ```bash
   cat << 'EOF' > subCA.ext
   basicConstraints = critical, CA:TRUE, pathlen:0
   keyUsage = critical, digitalSignature, cRLSign, keyCertSign
   subjectKeyIdentifier = hash
   authorityKeyIdentifier = keyid:always,issuer
   EOF
   ```
   > **Nota sobre `pathlen:0`:** restringe esta Sub CA para assinar apenas certificados finais (servidores/APIs), impedindo que ela crie outras Sub CAs abaixo dela. Remova `, pathlen:0` se precisar de mais níveis na hierarquia.

3. **Assine o CSR da Sub CA usando a Root CA (validade de 5 anos / `1825` dias):**
   ```bash
   openssl x509 -req -in subCA.csr \
     -CA rootCA.crt -CAkey rootCA.key -CAcreateserial \
     -out subCA.crt -days 1825 -sha256 \
     -extfile subCA.ext
   ```
   > A Sub CA deve sempre expirar antes da Root CA. O parâmetro `-CAcreateserial` cria o arquivo `rootCA.srl` na primeira execução para controlar os números de série.

4. **Valide a Sub CA contra a Root CA:**
   ```bash
   openssl verify -CAfile rootCA.crt subCA.crt
   openssl x509 -in subCA.crt -text -noout | grep -A 3 "Basic Constraints"
   ```
   *Saída esperada:* `subCA.crt: OK` e `CA:TRUE, pathlen:0`.

---

### Passo 3: Emitir um Certificado Final (Servidor / API) usando a Sub CA

1. **Gere a chave privada e o CSR do servidor:**
   ```bash
   openssl req -new -newkey rsa:2048 -nodes \
     -keyout servidor.key -out servidor.csr \
     -subj "/C=BR/ST=SP/L=Sao Paulo/O=MinhaEmpresa/CN=app.meudominio.local"
   ```

2. **Crie o arquivo de extensões do servidor (`servidor.ext`):**
   ```bash
   cat << 'EOF' > servidor.ext
   basicConstraints = critical, CA:FALSE
   keyUsage = critical, digitalSignature, keyEncipherment
   extendedKeyUsage = serverAuth
   subjectAltName = DNS:app.meudominio.local, DNS:localhost, IP:127.0.0.1
   subjectKeyIdentifier = hash
   authorityKeyIdentifier = keyid,issuer
   EOF
   ```
   > Ajuste o campo `subjectAltName` com os domínios e IPs reais do seu serviço.

3. **Assine o certificado com a Sub CA e monte a cadeia completa (`fullchain.crt`):**
   ```bash
   openssl x509 -req -in servidor.csr \
     -CA subCA.crt -CAkey subCA.key -CAcreateserial \
     -out servidor.crt -days 365 -sha256 \
     -extfile servidor.ext

   cat servidor.crt subCA.crt > fullchain.crt
   ```
   > Caso queira assinar o servidor **diretamente pela Root CA** (sem Sub CA), substitua `-CA subCA.crt -CAkey subCA.key` por `-CA rootCA.crt -CAkey rootCA.key`. Nesse caso, não há necessidade de concatenar `subCA.crt`.

4. **Valide a cadeia completa:**
   ```bash
   openssl verify -CAfile rootCA.crt -untrusted subCA.crt servidor.crt
   ```
   *Saída esperada:* `servidor.crt: OK`.

---

## 5. Onde usar cada arquivo gerado

| Arquivo | Onde configurar | Pode compartilhar? |
| :--- | :--- | :--- |
| `rootCA.crt` | *Truststore* dos clientes, navegadores, SO ou bundles de ambiente (`dev`, `hmg`, `prod`). | Sim |
| `fullchain.crt` | Servidor web / Proxy / Ingress (Nginx, Apache, Kubernetes) como certificado público. | Sim |
| `servidor.key` | Servidor web / Proxy / Ingress como chave privada do serviço. | **Não** (manter restrito ao servidor) |
| `subCA.key` | Cofre seguro / ambiente de emissão de certificados. | **Não** |
| `rootCA.key` | Armazenamento offline / cofre de alta segurança. | **Não** |

---

## 6. Comandos Úteis de Inspeção e Troubleshooting

### Ver todos os detalhes de um certificado (Subject, Issuer, Validade, Extensões)
```bash
openssl x509 -in certificado.crt -text -noout
```

### Ver apenas datas de validade e emissor
```bash
openssl x509 -in certificado.crt -noout -subject -issuer -dates
```

### Inspecionar múltiplos certificados concatenados em um único bundle (ex.: `ca-bundle.crt`)
```bash
openssl crl2pkcs7 -nocrl -certfile bundle.crt | openssl pkcs7 -print_certs -text -noout | grep -E "Subject:|Issuer:|Not Before|Not After"
```

### Atenção ao concatenar múltiplas Root CAs no mesmo arquivo
* *Truststores* padrão (OpenSSL, Linux CA bundle, Node.js, Go, Python) suportam múltiplos blocos `-----BEGIN CERTIFICATE-----` no mesmo arquivo.
* Ferramentas ou parsers mais restritos podem ler **apenas o primeiro bloco** do arquivo e ignorar os demais. Sempre valide se a aplicação que consome o bundle carrega todos os certificados listados.
