# 🧱 Conceitos básicos de programação orientada a objetos (POO)

A Programação Orientada a Objetos (POO) é uma forma de organizar o código usando **objetos**, que representam "coisas" do mundo real com características (propriedades) e ações (métodos). Isso ajuda a manter o código organizado, reutilizável e mais fácil de entender.

## 🎓 Termos importantes com exemplos

### 1. Classe
Uma **classe** é como uma planta ou molde para criar objetos.

```ts
class Pessoa {
  nome: string;
  idade: number;

  constructor(nome: string, idade: number) {
    this.nome = nome;
    this.idade = idade;
  }

  apresentar() {
    console.log(`Olá, meu nome é ${this.nome} e tenho ${this.idade} anos.`);
  }
}
```

### 2. Objeto
Um **objeto** é uma instância da classe.

```ts
const aluno = new Pessoa("João", 17);
aluno.apresentar();
```

Também pode ser uma "lista" de informações

```ts
const usuario = {
  nome: "Lucas",
  idade: 20,
  email: "lucas@email.com",
  estaAtivo: true,
  interesses: ["eletrônica", "programação", "música"],
  endereco: {
    rua: "Rua das Flores",
    numero: 123,
    cidade: "São Paulo",
    estado: "SP"
  }
};
```

### 🧠 O que está acontecendo aqui?
* **nome**, **idade**, **email** e **estaAtivo** são propriedades simples.
* **interesses** é uma lista (array) com vários valores.
* **endereco** é um *objeto dentro de outro objeto* (isso é chamado de objeto aninhado).

### 📤 Como acessar informações do objeto:
```ts
console.log(usuario.nome); // "Lucas"
console.log(usuario.endereco.cidade); // "São Paulo"
console.log(usuario.interesses[1]); // "programação"
```

### 🛠️ Como modificar um valor:
```ts
usuario.estaAtivo = false;
usuario.endereco.numero = 456;
```

### 3. Encapsulamento
Oculta detalhes internos de funcionamento da classe.

```ts
class ContaBancaria {
  private saldo: number = 0;

  depositar(valor: number) {
    if (valor > 0) {
      this.saldo += valor;
    }
  }

  consultarSaldo() {
    return this.saldo;
  }
}
```

### 4. Herança
Permite que uma classe herde propriedades e métodos de outra.

```ts
class Aluno extends Pessoa {
  matricula: string;

  constructor(nome: string, idade: number, matricula: string) {
    super(nome, idade);
    this.matricula = matricula;
  }

  mostrarMatricula() {
    console.log(`Matrícula: ${this.matricula}`);
  }
}
```

### 5. Polimorfismo
Métodos com o mesmo nome mas comportamentos diferentes.

```ts
class Animal {
  emitirSom() {
    console.log("Som genérico");
  }
}

class Cachorro extends Animal {
  emitirSom() {
    console.log("Au au");
  }
}

class Gato extends Animal {
  emitirSom() {
    console.log("Miau");
  }
}
```