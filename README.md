<h1 align="center">📘 Estudos de JavaScript</h1>

<p align="center">Exercícios de um curso de JavaScript: fundamentos, orientação a objetos e herança com o projeto Bytebank.</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Estudos%20·%20Curso-2e8b57?style=flat-square" alt="Estudos · Curso"/>
</p>

<details>
<summary>🇺🇸 English summary</summary>

Study repository with code written while following JavaScript courses. It goes from basics (variables, type conversion, lists, logical operators, loops) to object-oriented programming with classes and, in the last folder, inheritance in a small banking system called "bytebank" (customers, accounts, employees and an authentication system).

</details>

## 📌 Sobre

Código escrito durante cursos de JavaScript. Os dois projetos de orientação a objetos usam o nome `bytebank` no `package.json` e modelam clientes e contas bancárias.

## ✨ O que tem aqui

| Pasta | O que faz |
|---|---|
| `javascript-introducao/` | Scripts de fundamentos: primeiro programa, operações aritméticas, conversão de tipos, atribuição de variáveis, listas, operadores lógicos e loops |
| `javascript-orientado_objetos/` | Classes `Cliente` e `ContaCorrente` (depósito e transferência) e um `index.js` que as usa; inclui as anotações `baguncado.txt` e `menos_bagunca.txt` |
| `javascript_heranca/` | Herança: `Conta` com `ContaCorrente`, `ContaPoupanca` e `ContaSalario`; `Funcionario` com `Gerente` e `Diretor`; `Cliente` e `SistemaAutenticacao` |

## 🛠 Tecnologias

- JavaScript (módulos ES, `"type": "module"`)
- Node.js

## ▶ Como rodar

```bash
cd javascript_heranca
node index.js
```

Os scripts de `javascript-introducao/` rodam com `node <arquivo>.js`.

> Em `javascript-orientado_objetos/`, o `index.js` importa `./Cliente.js`, mas o arquivo se chama `cliente.js`. Em sistemas com diferenciação de maiúsculas (Linux), é preciso renomear o arquivo ou ajustar o import.

## 📂 Estrutura

```text
Javascript_Estudos/
├── javascript-introducao/
├── javascript-orientado_objetos/
└── javascript_heranca/
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)
