# 🛠 Projeto QRCode - Kit de Utilidades para E-commerces

Este projeto é uma ferramenta de linha de comando (**CLI**) desenvolvida em **Node.js** que oferece funcionalidades úteis para e-commerces:

1. **Gerar QR Code** diretamente no terminal.
2. **Gerar Senha Segura** aleatória.

O projeto utiliza a biblioteca [`prompt`](https://www.npmjs.com/package/prompt) para interação via terminal e [`qrcode-terminal`](https://www.npmjs.com/package/qrcode-terminal) para renderizar QR Codes.

---
---

## 🚀 Como Executar

### 1️⃣ Clonar o repositório
```bash
git clone https://github.com/jfjoaofilho/projeto-qrcode.git
cd projeto-qrcode
```
### 2️⃣ Instalar dependências
```bash
npm install
```
### 3️⃣ Executar o programa
```bash
npm run start
```
| O comando npm run start executa node --env-file=.env src/index.js

## 📋 Funcionamento
Ao iniciar o programa, será exibido um menu no terminal:
* Opção 1 → Gera um QR Code com base no texto ou URL fornecido.

* Opção 2 → Gera uma senha forte aleatória.

O esquema de perguntas está definido em src/prompts-schema/prompt-schema-main.js, e as funcionalidades são separadas dentro de src/services/.

## 📦 Dependências
* chalk → Estilização de textos no terminal;
* prompt → Entrada de dados via terminal;
* qrcode-terminal → Geração de QR Codes diretamente no terminal.

## 🛠 Exemplo de Uso
```bash
$ npm run start

? Selecione uma opção:
1 - Gerar QR Code
2 - Gerar Senha Segura

> 1
Digite o texto ou link para o QR Code:
```

## 📄 Licença
Este projeto está licenciado sob a licença MIT.

