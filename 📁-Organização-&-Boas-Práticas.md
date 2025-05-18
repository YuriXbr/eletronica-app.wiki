# 🗂️ Organização dos arquivos

- `/app/`
  - `components/` → Componentes reutilizáveis
  - `(tabs)/` → Telas principais do app que aparecem na barra inferior
  - `screens/` → Telas principais do app
  - `disciplina/` → Telas de disciplinas
  - `services/` → Funções que lidam com dados (futuramente API)
  - `utils/` → Funções auxiliares
  - `assets/` → Imagens e ícones
  - `constants/` → Cores, textos fixos, configurações

📝 Se for criar uma nova funcionalidade, siga esse padrão:
- Crie uma nova pasta em `/(tabs)` se for uma nova tela que deve aparecer na barra inferior
- Reutilize componentes ou crie em `/components`
- Crie funções auxiliares em `/utils`

# 🧱 Padrões

## 📝 Padrão de mensagens de commit
Use o seguinte formato:

`<tipo>: descrição curta`

**Tipos comuns:**
- `feat:` nova funcionalidade
- `fix:` correção de bug
- `docs:` mudanças na documentação
- `refactor:` melhorias no código sem alterar funcionalidade
- `style:` mudanças de formatação

**Exemplo:**
```bash
git commit -m "feat: adicionar tela de calendário de provas"
```

# 🧠 Padrões de Código e Boas Práticas
Para manter o código limpo, organizado e fácil de entender por qualquer desenvolvedor, adotamos os seguintes padrões:

---

## 📝 Nomes de variáveis e funções

Utilizamos o **camelCase** (começa com minúscula e cada nova palavra começa com letra maiúscula), por exemplo:
- ❌ `btn1`, `dataX`, `xpto`
- ✅ `botaoLogin`, `dadosDoUsuario`, `nomeDoCurso`

> Use nomes descritivos. Um bom nome elimina a necessidade de comentários.

```ts
// Correto:
let userName = "Yuri";
const maxVoltage = 5;
function calculateResistance(voltage, current) {
  return voltage / current;
}

// Errado:
let User_name = "Yuri";
const Max_voltage = 5;
function Calculate_resistance(V, I) { return V/I; }
```

---

✅ Boas práticas para funções

* Dê nomes claros e objetivos. Use verbos no início.
* Funções devem fazer uma única coisa (evite funções muito grandes).
* Use parâmetros descritivos.
* Retorne valores, não apenas exiba no console.

```ts
// Boa prática:
function calculateOhmLaw(voltage: number, resistance: number): number {
  return voltage / resistance;
}

// Evite:
function fazerTudo() {
  // código confuso e sem foco
}
```


> [!tip]
> VEJA EXEMPLOS DE CÓDIGOS BEM ESTRUTURADOS [AQUI](https://github.com/YuriXbr/eletronica-app/wiki/%F0%9F%A7%BC-Como-Escrever-Fun%C3%A7%C3%B5es-Claras)

## 🧩 Componentes reutilizáveis

Evite repetir o mesmo botão várias vezes em arquivos diferentes.

### ❌ Copiando e colando:
```tsx
<TouchableOpacity style={{ backgroundColor: "blue", padding: 10 }}>
  <Text>Confirmar</Text>
</TouchableOpacity>
```

### ✅ Criando um componente:
```tsx
// components/BotaoPrimario.tsx
export function BotaoPrimario({ texto, aoPressionar }: { texto: string; aoPressionar: () => void }) {
  return (
    <TouchableOpacity style={estilos.botao} onPress={aoPressionar}>
      <Text style={estilos.texto}>{texto}</Text>
    </TouchableOpacity>
  );
}
```

## 📦 Organização de arquivos
* Cada tela ou componente pode ter sua própria pasta com:
* * `index.tsx` ou `ComponentName.tsx`
* * `styles.ts` (se houver estilos separados)
* ❗ Evite arquivos gigantes. Divida o código por responsabilidade.

Exemplo de estrutura:

```bash
/src
  /components
    /FormulaCard
      index.tsx
      styles.ts
  /screens
    /Calculator
      CalculatorScreen.tsx
      styles.ts
```

---

# ✨ Outras boas práticas
* Prefira const sempre que possível (para valores que não mudam).
* Use let apenas quando for alterar o valor depois.
* Evite var (forma antiga, pode causar bugs).
* Sempre digite variáveis e funções com tipagem do TypeScript.

```ts
const userName: string = "Ana";
let resistance: number = 10;
```

## 🧪 Evite `any` no TypeScript
O tipo `any` recebe QUALQUER valor, o que pode causar erros se uma string entrar em uma operação matemática ou algo como `{"name": "fulano"}` for recebido na variável que vai salvar o nome do usuário por um erro na sanitização dos dados, as vezes bugs e erros podem ser evitados apenas com boas praticas.

### ❌ Código com tipo Qualquer
```ts
function processarDados(dados: any) { ... }
```

### ✅ Código tipado
```ts
type Usuario = {
  nome: string;
  idade: number;
};

function processarDados(usuario: Usuario) { ... }
```
> Esse código jamais aceitará um objeto ou número no `nome` ou um NaN (not a number) em `idade`

> [!TIP]
> NOTA: Tipos devem começar com letra maiuscula

---

## ♻️ Use hooks personalizados para lógica compartilhada

```ts
// hooks/useAutenticacao.ts
export function useAutenticacao() {
  const login = async (email: string, senha: string) => { ... };
  const logout = () => { ... };
  return { login, logout };
}
```

---

## 🧼 Remova `console.log` ao finalizar testes

Use `console.log()` só para debug, e remova antes de fazer commit.
```ts
if (__DEV__) console.log("Carregando dados...");
```

---

## 📦 Evite hardcode (números, textos fixos)

Use arquivos para guardar cores, strings e constantes.

```ts
// constants/cores.ts
export const CORES = {
  primaria: "#007bff",
  erro: "#dc3545",
};
```

---

## 🧮 9. Separe lógica de cálculo do componente

- ❌ Colocar toda a lógica no mesmo arquivo da tela
- ✅ Colocar funções em `/utils/`, como:

```ts
// utils/calculos.ts
export function calcularCorrente(resistencia: number, tensao: number) {
  return tensao / resistencia;
}
```

---

## 🔍 10. Comente o necessário

- Evite comentar o óbvio
- Use comentários para:
  - Explicar decisões difíceis
  - Apontar algo incompleto: `// TODO: melhorar validação`

---

# 💡 Dicas finais
* Comente apenas quando for realmente necessário explicar algo complexo.
* Nome de arquivos e pastas: use camelCase ou kebab-case (calculator-screen.tsx ou CalculatorScreen.tsx).
* **Siga os padrões do projeto mesmo que pareçam chatos no começo — isso ajuda o time e facilita manutenções futuras.**