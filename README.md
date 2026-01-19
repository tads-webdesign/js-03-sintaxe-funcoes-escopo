# js-03-sintaxe-funcoes-escopo
Notas de aula sobre funções e escopo em javascript

## Tutorial para Iniciantes: Sintaxe de Funções e Escopo em JavaScript

Este tutorial apresenta os conceitos fundamentais de funções e escopo em JavaScript, com exemplos práticos para facilitar o aprendizado.

---

## 📋 Índice
1. [Declaração de Funções](#1-declaração-de-funções)
2. [Parâmetros e Argumentos](#2-parâmetros-e-argumentos)
3. [Uso de Return](#3-uso-de-return)
4. [Arrow Functions](#4-arrow-functions)
5. [Escopo Global](#5-escopo-global)
6. [Escopo Local](#6-escopo-local)
7. [Block Scope](#7-block-scope)
8. [Funções Callback](#8-funções-callback)

---

## 1. Declaração de Funções

Funções são blocos de código reutilizáveis que executam uma tarefa específica. Existem diferentes formas de declarar funções em JavaScript.

### Declaração de Função (Function Declaration)

```javascript
// Sintaxe básica
function saudar() {
    console.log("Olá, mundo!");
}

// Chamando a função
saudar(); // Saída: Olá, mundo!
```

### Expressão de Função (Function Expression)

```javascript
// Função atribuída a uma variável
const cumprimentar = function() {
    console.log("Bem-vindo!");
};

cumprimentar(); // Saída: Bem-vindo!
```

### Diferença entre Declaration e Expression

```javascript
// Function Declaration pode ser chamada antes da declaração (hoisting)
dizerOla(); // Funciona!

function dizerOla() {
    console.log("Olá!");
}

// Function Expression NÃO pode ser chamada antes da declaração
// dizerOi(); // Erro!

const dizerOi = function() {
    console.log("Oi!");
};
```

---

## 2. Parâmetros e Argumentos

Parâmetros são variáveis declaradas na definição da função. Argumentos são os valores reais passados para a função quando ela é chamada.

### Função com Parâmetros

```javascript
// 'nome' é o parâmetro
function saudarPessoa(nome) {
    console.log("Olá, " + nome + "!");
}

// "Maria" é o argumento
saudarPessoa("Maria"); // Saída: Olá, Maria!
saudarPessoa("João");  // Saída: Olá, João!
```

### Múltiplos Parâmetros

```javascript
function somar(a, b) {
    console.log(a + b);
}

somar(5, 3); // Saída: 8
somar(10, 20); // Saída: 30
```

### Parâmetros com Valores Padrão

```javascript
function apresentar(nome, idade = 18) {
    console.log(`${nome} tem ${idade} anos.`);
}

apresentar("Ana", 25); // Saída: Ana tem 25 anos.
apresentar("Pedro");   // Saída: Pedro tem 18 anos.
```

### Parâmetros Rest (...)

```javascript
function somarTodos(...numeros) {
    let total = 0;
    for (let num of numeros) {
        total += num;
    }
    return total;
}

console.log(somarTodos(1, 2, 3));       // Saída: 6
console.log(somarTodos(5, 10, 15, 20)); // Saída: 50
```

---

## 3. Uso de Return

A palavra-chave `return` é usada para retornar um valor de uma função e encerrar sua execução.

### Return Básico

```javascript
function multiplicar(x, y) {
    return x * y;
}

const resultado = multiplicar(4, 5);
console.log(resultado); // Saída: 20
```

### Função sem Return

```javascript
function exibirMensagem(texto) {
    console.log(texto);
    // Não tem return - retorna undefined por padrão
}

const valor = exibirMensagem("Teste");
console.log(valor); // Saída: undefined
```

### Return com Condições

```javascript
function verificarIdade(idade) {
    if (idade >= 18) {
        return "Maior de idade";
    }
    return "Menor de idade";
}

console.log(verificarIdade(20)); // Saída: Maior de idade
console.log(verificarIdade(15)); // Saída: Menor de idade
```

### Return de Objetos

```javascript
function criarPessoa(nome, idade) {
    return {
        nome: nome,
        idade: idade,
        apresentar: function() {
            return `Eu sou ${this.nome} e tenho ${this.idade} anos`;
        }
    };
}

const pessoa = criarPessoa("Lucas", 30);
console.log(pessoa.nome);        // Saída: Lucas
console.log(pessoa.apresentar()); // Saída: Eu sou Lucas e tenho 30 anos
```

---

## 4. Arrow Functions

Arrow functions são uma sintaxe mais concisa para escrever funções, introduzida no ES6.

### Sintaxe Básica

```javascript
// Função tradicional
const somarTradicional = function(a, b) {
    return a + b;
};

// Arrow function
const somarArrow = (a, b) => {
    return a + b;
};

console.log(somarArrow(3, 7)); // Saída: 10
```

### Arrow Function Concisa

```javascript
// Quando há apenas uma expressão, pode omitir as chaves e o return
const dobrar = numero => numero * 2;

console.log(dobrar(5)); // Saída: 10

// Com múltiplos parâmetros
const subtrair = (a, b) => a - b;

console.log(subtrair(10, 4)); // Saída: 6
```

### Arrow Function sem Parâmetros

```javascript
const cumprimentar = () => console.log("Olá!");

cumprimentar(); // Saída: Olá!
```

### Arrow Function com Objetos

```javascript
// Para retornar objetos literais, use parênteses
const criarUsuario = (nome, email) => ({
    nome: nome,
    email: email,
    ativo: true
});

const usuario = criarUsuario("Ana", "ana@email.com");
console.log(usuario); 
// Saída: { nome: 'Ana', email: 'ana@email.com', ativo: true }
```

### Diferença no Contexto (this)

```javascript
// Arrow functions não possuem seu próprio 'this'
const objeto = {
    nome: "Teste",
    funcaoTradicional: function() {
        console.log("Tradicional:", this.nome);
    },
    funcaoArrow: () => {
        console.log("Arrow:", this.nome);
    }
};

objeto.funcaoTradicional(); // Saída: Tradicional: Teste
objeto.funcaoArrow();       // Saída: Arrow: undefined
```

---

## 5. Escopo Global

Variáveis declaradas fora de qualquer função têm escopo global e podem ser acessadas de qualquer lugar no código.

### Exemplo de Escopo Global

```javascript
// Variável global
let mensagemGlobal = "Eu sou global!";
const PI = 3.14159;

function mostrarMensagem() {
    // Pode acessar variáveis globais
    console.log(mensagemGlobal);
    console.log("PI =", PI);
}

mostrarMensagem(); 
// Saída: Eu sou global!
// Saída: PI = 3.14159

console.log(mensagemGlobal); // Saída: Eu sou global!
```

### Modificando Variáveis Globais

```javascript
let contador = 0;

function incrementar() {
    contador++; // Modifica a variável global
    console.log("Contador:", contador);
}

incrementar(); // Saída: Contador: 1
incrementar(); // Saída: Contador: 2
console.log(contador); // Saída: 2
```

### Cuidados com Escopo Global

```javascript
// Evite poluir o escopo global
let nome = "Global";

function alterarNome() {
    nome = "Alterado"; // Modifica a variável global
}

console.log(nome); // Saída: Global
alterarNome();
console.log(nome); // Saída: Alterado
```

---

## 6. Escopo Local

Variáveis declaradas dentro de uma função têm escopo local e só podem ser acessadas dentro dessa função.

### Exemplo de Escopo Local

```javascript
function calcular() {
    // Variável local - só existe dentro desta função
    let resultado = 10 + 20;
    console.log("Dentro da função:", resultado);
}

calcular(); // Saída: Dentro da função: 30

// Erro! 'resultado' não está definida fora da função
// console.log(resultado); // ReferenceError
```

### Funções Aninhadas e Escopo

```javascript
function externa() {
    let variavelExterna = "Estou na função externa";
    
    function interna() {
        let variavelInterna = "Estou na função interna";
        // Pode acessar variáveis da função externa
        console.log(variavelExterna);
        console.log(variavelInterna);
    }
    
    interna();
    // Não pode acessar variáveis da função interna
    // console.log(variavelInterna); // Erro!
}

externa();
// Saída: Estou na função externa
// Saída: Estou na função interna
```

### Parâmetros como Variáveis Locais

```javascript
function processar(valor) {
    // 'valor' é uma variável local
    let resultado = valor * 2;
    return resultado;
}

let num = processar(5);
console.log(num); // Saída: 10
// console.log(valor); // Erro! 'valor' não existe fora da função
```

---

## 7. Block Scope

Com `let` e `const` (ES6), variáveis podem ter escopo de bloco, limitadas ao bloco `{}` onde foram declaradas.

### Let e Const com Block Scope

```javascript
// Escopo de bloco com if
if (true) {
    let dentroDoBloco = "Só existe aqui";
    const CONSTANTE = 100;
    console.log(dentroDoBloco); // Saída: Só existe aqui
}

// Erro! Variáveis não existem fora do bloco
// console.log(dentroDoBloco); // ReferenceError
// console.log(CONSTANTE); // ReferenceError
```

### Var vs Let/Const

```javascript
// var NÃO tem block scope
if (true) {
    var comVar = "Eu escapo do bloco!";
    let comLet = "Eu fico no bloco";
}

console.log(comVar); // Saída: Eu escapo do bloco!
// console.log(comLet); // Erro!
```

### Block Scope em Loops

```javascript
// Com let (block scope)
for (let i = 0; i < 3; i++) {
    console.log("Dentro do loop:", i);
}
// console.log(i); // Erro! 'i' não existe fora do loop

// Com var (function scope)
for (var j = 0; j < 3; j++) {
    console.log("Dentro do loop:", j);
}
console.log("Fora do loop:", j); // Saída: 3 (var escapa do bloco)
```

### Block Scope Aninhado

```javascript
function testar() {
    let x = 1;
    
    if (x === 1) {
        let x = 2; // Variável diferente, escopo do bloco
        console.log("Dentro do if:", x); // Saída: 2
    }
    
    console.log("Fora do if:", x); // Saída: 1
}

testar();
```

### Const e Block Scope

```javascript
const global = "Global";

if (true) {
    const global = "Local"; // Diferente da constante global
    console.log(global); // Saída: Local
}

console.log(global); // Saída: Global
```

---

## 8. Funções Callback

Uma função callback é uma função passada como argumento para outra função, que será executada posteriormente.

### Callback Básico

```javascript
function executarCallback(callback) {
    console.log("Antes do callback");
    callback(); // Executa a função recebida
    console.log("Depois do callback");
}

function minhaFuncao() {
    console.log("Callback executado!");
}

executarCallback(minhaFuncao);
// Saída: Antes do callback
// Saída: Callback executado!
// Saída: Depois do callback
```

### Callback com Parâmetros

```javascript
function processar(numero, callback) {
    const resultado = numero * 2;
    callback(resultado);
}

processar(5, function(valor) {
    console.log("O resultado é:", valor);
});
// Saída: O resultado é: 10
```

### Callback com Arrow Function

```javascript
function executarOperacao(a, b, operacao) {
    return operacao(a, b);
}

// Usando arrow function como callback
const soma = executarOperacao(10, 5, (x, y) => x + y);
const multiplicacao = executarOperacao(10, 5, (x, y) => x * y);

console.log("Soma:", soma);           // Saída: Soma: 15
console.log("Multiplicação:", multiplicacao); // Saída: Multiplicação: 50
```

### Callbacks em Arrays

```javascript
const numeros = [1, 2, 3, 4, 5];

// forEach - executa callback para cada elemento
numeros.forEach(function(numero) {
    console.log(numero * 2);
});
// Saída: 2, 4, 6, 8, 10

// map - cria novo array com resultados do callback
const dobrados = numeros.map(numero => numero * 2);
console.log(dobrados); // Saída: [2, 4, 6, 8, 10]

// filter - filtra elementos com base no callback
const pares = numeros.filter(numero => numero % 2 === 0);
console.log(pares); // Saída: [2, 4]

// find - encontra o primeiro elemento que satisfaz o callback
const maiorQueTres = numeros.find(numero => numero > 3);
console.log(maiorQueTres); // Saída: 4
```

### Callbacks Assíncronos

```javascript
function buscarDados(callback) {
    console.log("Buscando dados...");
    
    // Simula operação assíncrona
    setTimeout(function() {
        const dados = { nome: "João", idade: 25 };
        callback(dados);
    }, 2000);
}

buscarDados(function(resultado) {
    console.log("Dados recebidos:", resultado);
});
// Saída imediata: Buscando dados...
// Saída após 2 segundos: Dados recebidos: { nome: 'João', idade: 25 }
```

### Callbacks Aninhados (Callback Hell - evite isso!)

```javascript
// Exemplo de como callbacks podem se tornar complexos
function primeiraOperacao(callback) {
    setTimeout(() => {
        console.log("Primeira operação");
        callback();
    }, 1000);
}

function segundaOperacao(callback) {
    setTimeout(() => {
        console.log("Segunda operação");
        callback();
    }, 1000);
}

// Callbacks aninhados (callback hell)
primeiraOperacao(function() {
    segundaOperacao(function() {
        console.log("Todas as operações concluídas!");
    });
});

// Nota: Para evitar callback hell, considere usar Promises ou async/await
```

---

## 📚 Conclusão

Este tutorial cobriu os conceitos fundamentais de funções e escopo em JavaScript:

- **Funções** podem ser declaradas de várias formas e são blocos de código reutilizáveis
- **Parâmetros e argumentos** permitem passar dados para as funções
- **Return** permite que funções retornem valores
- **Arrow functions** oferecem uma sintaxe mais concisa
- **Escopo global** é acessível em todo o código
- **Escopo local** é limitado à função onde a variável foi declarada
- **Block scope** com `let` e `const` limita variáveis a blocos específicos
- **Callbacks** são funções passadas como argumentos para outras funções

### Dicas para Praticar

1. Experimente modificar os exemplos e observe os resultados
2. Crie suas próprias funções combinando os conceitos aprendidos
3. Pratique identificar o escopo de diferentes variáveis
4. Use callbacks com métodos de arrays para manipular dados

---

**Bons estudos! 🚀**
