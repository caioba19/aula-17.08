# JavaScript x TypeScript

> Um guia completo e prático para entender as diferenças entre **JavaScript** e **TypeScript**, quando usar cada um e por que o TypeScript se tornou tão popular no desenvolvimento moderno.

---

## 📚 Índice

- [O que é JavaScript?](#-o-que-é-javascript)
- [O que é TypeScript?](#-o-que-é-typescript)
- [A principal diferença](#️-a-principal-diferença)
- [JavaScript é TypeScript?](#-javascript-é-typescript)
- [Tipagem](#-tipagem)
- [Exemplo prático](#-exemplo-prático)
- [Interfaces](#-interfaces)
- [Classes](#️-classes)
- [Erros em tempo de desenvolvimento](#-erros-em-tempo-de-desenvolvimento)
- [Compilação](#️-compilação)
- [Vantagens do JavaScript](#-vantagens-do-javascript)
- [Vantagens do TypeScript](#-vantagens-do-typescript)
- [Desvantagens](#️-desvantagens-do-javascript)
- [Comparação rápida](#-comparação-rápida)
- [Quando usar JavaScript?](#-quando-usar-javascript)
- [Quando usar TypeScript?](#-quando-usar-typescript)
- [Comandos usados na aula](#-comandos-usados-na-aula)
- [Conclusão](#-conclusão)

---

## 🟨 O que é JavaScript?

**JavaScript (JS)** é uma linguagem de programação criada originalmente para adicionar interatividade às páginas web.

Hoje, porém, JavaScript vai muito além do navegador. Ele pode ser utilizado para desenvolver:

- 🌐 Aplicações web
- 🖥️ Aplicações desktop
- 📱 Aplicações mobile
- ⚙️ APIs e backends
- 🤖 Automação
- 🎮 Jogos
- ☁️ Aplicações serverless
- 🧩 Ferramentas de linha de comando

JavaScript é uma linguagem **dinamicamente tipada** — você não precisa declarar explicitamente o tipo de uma variável:

```javascript
let nome = "João";
let idade = 25;
let ativo = true;
```

O tipo de cada valor é identificado durante a execução do programa.

---

## 🔷 O que é TypeScript?

**TypeScript (TS)** é uma linguagem desenvolvida pela Microsoft que adiciona recursos ao JavaScript, principalmente um sistema de **tipagem estática**.

Uma das características mais importantes:

> **Todo código JavaScript válido também é, em princípio, código TypeScript válido.**

```typescript
let nome = "João";
let idade = 25;
let ativo = true;
```

Mas podemos ir além e declarar explicitamente os tipos:

```typescript
let nome: string = "João";
let idade: number = 25;
let ativo: boolean = true;
```

O TypeScript ajuda o desenvolvedor a detectar vários problemas **antes mesmo de executar a aplicação**.

---

## ⚔️ A principal diferença

A diferença mais importante entre JavaScript e TypeScript está na **tipagem**.

### JavaScript

```javascript
function somar(a, b) {
  return a + b;
}

somar(10, 20);      // 30
somar("10", "20");  // "1020" (concatenação, não soma)
somar(10, "20");    // "1020"
```

Nada impede tipos misturados — o que pode gerar comportamentos inesperados.

### TypeScript

```typescript
function somar(a: number, b: number): number {
  return a + b;
}

somar(10, 20);     // ✅ válido
somar("10", "20"); // ❌ erro de tipagem em tempo de desenvolvimento
```

Isso torna o código mais previsível.

---

## 🤔 JavaScript é TypeScript?

Não exatamente. O TypeScript foi projetado como um **superset do JavaScript**: ele parte da base do JS e adiciona funcionalidades por cima.

```text
┌─────────────────────────────┐
│         TypeScript          │
│  ┌────────────────────────┐ │
│  │       JavaScript        │ │
│  └────────────────────────┘ │
│  + Tipagem                  │
│  + Interfaces                │
│  + Generics                  │
│  + Enums                     │
│  + Outros recursos           │
└─────────────────────────────┘
```

O navegador não executa TypeScript diretamente — o código precisa antes ser **transformado (transpilado)** em JavaScript.

---

## 🔢 Tipagem

### JavaScript — tipagem dinâmica

```javascript
let valor = 10;
valor = "dez";
valor = true;
```

A mesma variável pode receber valores de tipos diferentes. Isso dá flexibilidade, mas também facilita alguns erros.

### TypeScript — tipagem estática

```typescript
let valor: number = 10;
valor = 20;   // ✅ válido
valor = "dez"; // ❌ erro de tipo
```

O TypeScript ajuda o editor e as ferramentas de desenvolvimento a identificar o problema antes mesmo de rodar o código.

---

## 💡 Exemplo prático

### JavaScript

```javascript
function calcularPreco(preco, quantidade) {
  return preco * quantidade;
}

calcularPreco(50, 2);              // funciona
calcularPreco("cinquenta", "dois"); // problema só aparece em runtime
```

### TypeScript

```typescript
function calcularPreco(preco: number, quantidade: number): number {
  return preco * quantidade;
}
```

Agora o contrato da função é explícito: `preco` e `quantidade` são `number`, e o retorno também.

---

## 🧱 Interfaces

```typescript
interface Usuario {
  id: number;
  nome: string;
  email: string;
  ativo: boolean;
}

const usuario: Usuario = {
  id: 1,
  nome: "João",
  email: "joao@email.com",
  ativo: true,
};
```

Se esquecermos uma propriedade obrigatória, o TypeScript sinaliza que o objeto não segue a estrutura esperada.

---

## 🏗️ Classes

JavaScript moderno já tem classes:

```javascript
class Usuario {
  constructor(nome) {
    this.nome = nome;
  }

  apresentar() {
    console.log(`Olá, eu sou ${this.nome}`);
  }
}
```

Em TypeScript podemos tipar tudo e usar modificadores de acesso:

```typescript
class Usuario {
  private senha: string;
  public nome: string;

  constructor(nome: string, senha: string) {
    this.nome = nome;
    this.senha = senha;
  }

  apresentar(): void {
    console.log(`Olá, eu sou ${this.nome}`);
  }
}
```

Isso cria contratos mais claros para as classes.

---

## 🧠 Erros em tempo de desenvolvimento

```typescript
let idade: number = 25;
idade = "vinte e cinco"; // Type 'string' is not assignable to type 'number'.
```

O editor aponta o erro imediatamente — extremamente útil em projetos grandes.

---

## ⚙️ Compilação

```text
Código TypeScript → Compilador (tsc) → Código JavaScript → Navegador/Node
```

```typescript
// TypeScript
const mensagem: string = "Olá, mundo!";
```

```javascript
// JavaScript gerado
const mensagem = "Olá, mundo!";
```

As anotações de tipo existem só para análise em tempo de desenvolvimento — elas não vão para o JavaScript final.

---

## 🟨 Vantagens do JavaScript

1. **Simplicidade** — barreira de entrada baixa, dá pra começar com `console.log("Olá, mundo!")`.
2. **Ecossistema enorme** — bibliotecas, frameworks, cursos e comunidades por todo lado.
3. **Execução direta** — roda nativamente em navegadores e runtimes JS (Node, Deno, Bun).
4. **Flexibilidade** — tipagem dinâmica facilita scripts pequenos e protótipos.

## 🔷 Vantagens do TypeScript

1. **Tipagem** — contratos claros para funções e dados.
2. **Autocomplete melhor** — editores como VS Code entendem melhor a estrutura do código.
3. **Refatoração mais segura** — a tipagem ajuda a encontrar tudo que uma mudança afeta.
4. **Código mais previsível** — fica claro o que entra, o que sai e qual estrutura é esperada.
5. **Melhor manutenção** — essencial em projetos grandes com muitos desenvolvedores.

---

## ⚠️ Desvantagens do JavaScript

Em projetos grandes, a flexibilidade pode facilitar erros:

```javascript
function enviarEmail(usuario) {
  console.log(usuario.email);
}
```

Se `usuario` tiver uma estrutura inesperada, o problema só aparece durante a execução.

## ⚠️ Desvantagens do TypeScript

1. **Mais complexidade** — tipos, interfaces, generics, unions, intersections, utility types, narrowing, type guards.
2. **Configuração adicional** — normalmente exige um `tsconfig.json`.
3. **Etapa de build** — precisa ser compilado/transpilado antes de rodar.
4. **Tipos também exigem manutenção** — definições mal projetadas podem aumentar a complexidade. TypeScript não elimina bugs sozinho, apenas ajuda a detectar alguns deles mais cedo.

---

## 🆚 Comparação rápida

| Característica               | JavaScript                | TypeScript                        |
|-------------------------------|----------------------------|------------------------------------|
| Tipagem                       | Dinâmica                   | Estática / gradual                 |
| Extensão                      | `.js`                      | `.ts`                              |
| Execução direta no navegador  | ✅                          | ❌ Geralmente requer transpilação  |
| Interfaces                    | ❌                          | ✅                                  |
| Generics                      | Limitados                  | ✅                                  |
| Autocomplete                  | Bom                        | Excelente                          |
| Refatoração                   | Boa                        | Excelente                          |
| Curva de aprendizado          | Menor                      | Maior                              |
| Configuração                  | Mais simples               | Mais complexa                      |
| Projetos grandes              | ✅                          | ⭐ Excelente                        |
| Projetos pequenos             | ⭐ Excelente                | ✅                                  |
| Compatibilidade com JS        | —                           | Alta                                |

---

## 🚀 Quando usar JavaScript?

- Você está começando a programar
- Scripts pequenos ou protótipos rápidos
- Projeto pequeno, sem necessidade de configuração extra
- A tipagem adicional não traria benefício relevante

```javascript
const botao = document.querySelector("#botao");
botao.addEventListener("click", () => {
  console.log("Clicou!");
});
```

## 🚀 Quando usar TypeScript?

- Projeto grande, com vários desenvolvedores
- Código que terá manutenção por muito tempo
- Muitas estruturas de dados e APIs complexas
- Você quer melhor autocomplete e refatorações mais seguras

Muito comum em:

```text
Frontend: React · Angular · Vue · Next.js
Backend:  Node.js · NestJS · Express
```

---

## 🧠 Uma analogia simples

**JavaScript** é como construir uma casa com bastante liberdade: você decide os detalhes conforme avança. Ótimo para projetos pequenos e experimentação.

**TypeScript** é como trabalhar com uma planta detalhada, definindo tamanho de porta, janela e material da parede antes de construir. Se algo não bater com o projeto, você percebe antes de terminar — essencial em projetos grandes.

> **JavaScript permite mais liberdade. TypeScript adiciona mais estrutura.**

---

## 🛣️ Qual aprender primeiro?

```text
1. Lógica de programação
2. JavaScript
3. ES6+
4. DOM / APIs do navegador
5. Async / Await
6. Node.js ou Frontend (React, Vue, Angular)
7. TypeScript
```

TypeScript não substitui o conhecimento de JavaScript — ele **estende** a linguagem com recursos adicionais.

---

## 💻 Comandos usados na aula

```bash
# Verificar versão do npm
npm --version

# Iniciar um projeto Node.js
npm init -y

# Instalar o TypeScript como dependência de desenvolvimento
npm install --save-dev typescript

# Verificar a versão do compilador TypeScript
npx tsc --version

# Criar o arquivo de configuração tsconfig.json
npx tsc --init

# Compilar um arquivo .ts específico
npx tsc src/hello.ts
npx tsc src/alunos.ts
npx tsc src/eu.ts

# Rodar o arquivo JavaScript gerado pela compilação
node dist/hello.js
```

> ⚠️ Correções em relação à versão original: o comando é `npx tsc`, não `npx txs`. E o Node.js executa o arquivo **`.js`** gerado após a compilação (ex: `dist/hello.js`), não o `.ts` diretamente.

📖 Documentação oficial: [typescriptlang.org/tsconfig](https://www.typescriptlang.org/tsconfig/)

---

## ⭐ Resumo final

| Pergunta                                          | Resposta                                                                          |
|-----------------------------------------------------|-------------------------------------------------------------------------------------|
| O que é JavaScript?                                | Linguagem amplamente usada na web e em outros ambientes                            |
| O que é TypeScript?                                | Linguagem baseada em JS que adiciona tipagem estática e outros recursos            |
| TypeScript substitui JavaScript?                    | Não exatamente — é um superset                                                     |
| TypeScript roda direto no navegador?                | Normalmente não; precisa ser transpilado para JS                                   |
| Todo JavaScript é TypeScript válido?                | Em geral, sim                                                                       |
| TypeScript ajuda a encontrar erros?                 | Sim, principalmente erros de tipagem, antes da execução                            |
| JavaScript é mais simples?                          | Geralmente sim                                                                      |
| TypeScript é melhor para projetos grandes?          | Frequentemente sim                                                                  |
| Preciso aprender JavaScript antes de TypeScript?    | É altamente recomendado                                                            |

---

## 🏁 Conclusão

**JavaScript e TypeScript não são concorrentes diretos.**

TypeScript foi criado para melhorar a experiência de desenvolvimento sobre o ecossistema JavaScript, adicionando recursos que ajudam principalmente na **segurança, manutenção, escalabilidade e produtividade**.

```text
JavaScript                    TypeScript
├── Flexível                  ├── Tipagem
├── Dinâmico                  ├── Interfaces
└── Simples de começar        ├── Generics
                               ├── Melhor tooling
                               └── Maior previsibilidade
```

> 💡 **Dica final:** não pense em TypeScript como uma linguagem separada do JavaScript. Pense nele como uma evolução do ecossistema JS, com ferramentas que tornam o desenvolvimento de aplicações grandes e complexas mais seguro e organizado.

---

## 📖 Próximos passos

1. JavaScript moderno (ES6+)
2. Tipos básicos do TypeScript
3. Interfaces e type aliases
4. Union e intersection types
5. Generics
6. Type narrowing
7. Utility Types
8. TypeScript com Node.js
9. TypeScript com React
10. Arquitetura e boas práticas