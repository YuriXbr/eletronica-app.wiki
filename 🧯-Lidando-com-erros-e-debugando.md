# 🧯 Lidando com erros e debugando

## 🔍 Tipos comuns de erro

- **Erro de sintaxe:** Código escrito de forma incorreta.
- **Erro de tempo de execução:** Ocorre ao rodar o código.
- **Erro lógico:** O código roda, mas faz algo errado.

## 🛠️ Como resolver

1. Leia a mensagem de erro.
2. Use `console.log()` para depurar.
3. Comente partes do código para isolar.
4. Pesquise a mensagem do erro.
5. Peça ajuda com clareza.

## 🧠 Boas práticas

- Declare tipos claros:
```ts
function somar(a: number, b: number): number {
  return a + b;
}
```

- Use try/catch:
```ts
try {
  const dados = await fetchDados();
} catch (erro) {
  console.error("Erro ao buscar dados:", erro);
}
```