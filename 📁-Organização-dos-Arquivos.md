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

# 🧱 Padrão para Commits
# 📝 Padrão de mensagens de commit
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
