# Portal de Notas com Autenticação Kerberos

Implementação didática do protocolo **Kerberos** em Python: um portal em que professores lançam notas e alunos consultam só as próprias, com o acesso protegido por tickets e criptografia.

> **Trabalho em grupo** da disciplina de Segurança Computacional na UnB (2026).
> Repositório do grupo: [Akin01sb/Kerberos-Nota-SegComp](https://github.com/Akin01sb/Kerberos-Nota-SegComp). Este repositório resume o projeto e a **minha parte**.

## O que o sistema faz

- Autenticação por senha, com a chave derivada por KDF.
- Emissão do **TGT** pelo Servidor de Autenticação e do ticket de serviço pelo **TGS**.
- **Autenticação mútua** entre o cliente e o serviço de notas.
- Comunicação entre os componentes por sockets TCP com mensagens JSON.
- Documentação técnica gerada com Doxygen.

## Arquitetura

```
Cliente Web (Flask)
     │ socket TCP
     ▼
Servidor de Autenticação (AS) ── emite o TGT
     │
     ▼
Ticket Granting Server (TGS) ─── emite o ticket de serviço
     │
     ▼
Serviço de Notas (protegido)
```

## O que eu fiz

- Preparei a **versão de entrega** do projeto.
- Escrevi a **documentação técnica com Doxygen** e o README.
- Criei os **testes automatizados** que faltavam.
- Ajustei a inicialização para abrir a aplicação antes da documentação.

## Tecnologias

Python · Flask · sockets TCP · criptografia simétrica · Doxygen

## Contato

Kassio Gândara de Souza · [LinkedIn](https://www.linkedin.com/in/kassiogandara) · [Portfólio](https://kassio-souza.vercel.app)
