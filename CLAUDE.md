# CLAUDE.md - Instruções do Projeto Calculo

Este arquivo define como o Claude Code deve trabalhar neste projeto.

## Configuração Geral

- **Remote Control**: ✅ **Sempre ativo** (serviço systemd rodando 24/7)
- **Status**: Em desenvolvimento
- **Prioridade**: Alta
- **Referência**: [Claude da Faculdade - Plano de Estudos Cálculo I e II](https://claude.ai/artifact/VDWf47NHo9mU6cfohwbhWp)

## 🚀 Remote Control Contínuo (Acesso Remoto 24/7)

### Como Funciona

Este projeto roda um **serviço systemd** que mantém uma sessão Claude **permanentemente ativa** no servidor `uk-host`. Você pode acessar remotamente sem precisar iniciar uma nova sessão toda vez.

**Serviço ativo:**
```bash
systemctl --user status claude-rc@calculo-custom.service
```

### Acessar Remotamente

1. **Via Claude.ai/code**
   - Abra https://claude.ai/code
   - Procure por sessão chamada `uk-host: calculo`
   - Clique para conectar
   - Você tem acesso imediato à sessão rodando!

2. **Via Terminal Remoto**
   ```bash
   claude remote-control --continue -c
   ```
   (Reconecta à última sessão do projeto)

3. **Via Claude Mobile App**
   - Abra o app de Claude
   - Procure por `uk-host: calculo`
   - Clique para controlar remotamente

### Gerenciar o Serviço

```bash
# Ver status
systemctl --user status claude-rc@calculo-custom.service

# Reiniciar (se necessário)
systemctl --user restart claude-rc@calculo-custom.service

# Parar (vai reiniciar automaticamente em 30s)
systemctl --user stop claude-rc@calculo-custom.service

# Ver logs
journalctl --user -u claude-rc@calculo-custom.service -f
```

### Estrutura de Inicialização

**Link simbólico:**
- `~/.config/systemd/user/default.target.wants/claude-rc@calculo-custom.service` → `/etc/systemd/user/claude-rc@calculo-custom.service`

**Wrapper script:**
- `~/.local/bin/claude-calculo-rc` → Gerencia workspace trust e inicia o serviço

**Comportamento:**
- Reinicia automaticamente se cair (a cada 30 segundos)
- Válida workspace trust automaticamente
- Roda com permissões do usuário

## Como Usar Este Projeto

Este é um projeto educacional onde você interage com o Claude como um professor de Cálculo. Use prompts como:

- "Aula 1 de Pré-Cálculo: Revise funções básicas"
- "Me dê exercícios sobre derivadas"
- "Explique limites com exemplos práticos"

## Instruções Específicas do Projeto

*Serão adicionadas conforme o programa evoluir.*
