# 🧼 Como Escrever Funções Claras (e Evitar a função fazTudo)

## 🚫 Exemplo ruim: função fazTudo

```ts
function processarDadosDoAluno(aluno) {
  console.log("Iniciando processo...");

  // Calcula a média
  let media = (aluno.nota1 + aluno.nota2 + aluno.nota3) / 3;

  // Verifica aprovação
  if (media >= 7) {
    aluno.status = "Aprovado";
  } else {
    aluno.status = "Reprovado";
  }

  // Salva no banco (simulação)
  console.log("Salvando aluno:", aluno);

  // Envia notificação
  console.log(\`Enviando email para \${aluno.email}: Status - \${aluno.status}\`);
}
```

### ❗ Problemas:
- Faz muitas coisas diferentes na mesma função.
- Difícil de entender e manter.
- Difícil de reaproveitar partes do código.

---

## ✅ Versão refatorada e organizada

```ts
type Aluno = {
  nome: string;
  email: string;
  nota1: number;
  nota2: number;
  nota3: number;
  status?: string;
};

function calcularMedia(aluno: Aluno): number {
  return (aluno.nota1 + aluno.nota2 + aluno.nota3) / 3;
}

function definirStatus(media: number): string {
  return media >= 7 ? "Aprovado" : "Reprovado";
}

function salvarAluno(aluno: Aluno): void {
  console.log("Salvando aluno:", aluno);
}

function enviarNotificacao(aluno: Aluno): void {
  console.log(\`Enviando email para \${aluno.email}: Status - \${aluno.status}\`);
}

function processarAluno(aluno: Aluno): void {
  console.log("Iniciando processamento...");
  const media = calcularMedia(aluno);
  aluno.status = definirStatus(media);
  salvarAluno(aluno);
  enviarNotificacao(aluno);
}
```

---

## 🧠 Por que é melhor assim?
Este, claro, é um exemplo exagerado, você não precisa de uma função para uma linha de código, mas separar o seu código em blocos de forma que, quando for necessário atualizar e melhorar o que já foi feito, não seja necessário ficar gastando tempo tentando entender o que uma função faz, o nome deve ser exata e unicamente o que ela faz, a função 'calculaMedia' não deve ter nada relacionado a banco de dados, mesmo que seja necessário salvar a média em um  banco de dados por exemplo.
Isso também ajuda a evitar repetição de blocos de código, uma função genérica para salvar informações no banco de dados por exemplo, pode ser usada em várias ocasiões, tornando mais simples de dar manutenção já que quando precisar mudar, só vai precisar ser alterado em um local, e não em todas as implementações da função

- ✅ Funções menores e fáceis de entender
- ✅ Cada função tem um único propósito
- ✅ Código reaproveitável
- ✅ Mais fácil de testar e manter

---

Use essa estrutura em todo o projeto. Isso vai ajudar seus colegas e futuros devs a entender e contribuir com mais facilidade. 💪


# 📚 Mais Exemplos de Boas Práticas em Funções

Este documento mostra **casos reais e comuns** em projetos React Native com TypeScript. Evite funções "fazTudo" e prefira separar responsabilidades.

---

## 🧪 Exemplo real 1: Tela de Login

### ❌ Exemplo ruim: tudo junto

```ts
async function handleLogin(email: string, senha: string) {
  setCarregando(true);
  const res = await api.post("/login", { email, senha });

  if (res.status === 200) {
    AsyncStorage.setItem("token", res.data.token);
    navigation.navigate("Home");
  } else {
    Alert.alert("Erro", "Login inválido");
  }

  setCarregando(false);
}
```

### ✅ Versão refatorada

```ts
async function handleLogin(email: string, senha: string) {
  setCarregando(true);

  try {
    const token = await autenticarUsuario(email, senha);
    await salvarToken(token);
    navegarParaHome();
  } catch (error) {
    mostrarErro("Login inválido");
  } finally {
    setCarregando(false);
  }
}

async function autenticarUsuario(email: string, senha: string): Promise<string> {
  const res = await api.post("/login", { email, senha });
  if (res.status !== 200) throw new Error("Falha na autenticação");
  return res.data.token;
}

async function salvarToken(token: string): Promise<void> {
  await AsyncStorage.setItem("token", token);
}

function navegarParaHome(): void {
  navigation.navigate("Home");
}

function mostrarErro(msg: string): void {
  Alert.alert("Erro", msg);
}
```

---

## 📱 Exemplo real 2: Validação de formulário

### ❌ Código acoplado no botão

```ts
<Button onPress={() => {
  if (!email.includes("@") || senha.length < 6) {
    Alert.alert("Erro", "Email ou senha inválidos");
  } else {
    enviarCadastro(email, senha);
  }
}}>Cadastrar</Button>
```

### ✅ Código separado e reutilizável

```ts
<Button onPress={handleCadastro}>Cadastrar</Button>

function handleCadastro() {
  if (!validarEmail(email)) return mostrarErro("Email inválido");
  if (!validarSenha(senha)) return mostrarErro("Senha muito curta");

  enviarCadastro(email, senha);
}

function validarEmail(email: string): boolean {
  return email.includes("@");
}

function validarSenha(senha: string): boolean {
  return senha.length >= 6;
}
```

---

## 📦 Exemplo real 3: Reduzindo repetições

### ❌ Copiando lógica em vários lugares

```ts
const nome = input.trim().toUpperCase();
if (nome === "") {
  Alert.alert("Erro", "Nome inválido");
}
```

### ✅ Função utilitária reutilizável

```ts
function limparTexto(texto: string): string {
  return texto.trim().toUpperCase();
}

function validarNome(nome: string): boolean {
  return limparTexto(nome) !== "";
}

const nome = limparTexto(input);
if (!validarNome(nome)) {
  mostrarErro("Nome inválido");
}
```

---

## ✅ Dica final

Se a função **faz mais de uma coisa**, ela provavelmente pode ser separada.  
Dê nomes claros e verbais às funções: `salvarNoBanco`, `validarFormulario`, `navegarParaHome`, `calcularMedia`, etc.

Essas práticas deixam o projeto mais **profissional, legível e fácil de manter** por qualquer pessoa que chegar depois. 💼🚀