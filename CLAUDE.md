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
systemctl --user status claude-rcp@calculo.service

# Reiniciar (se necessário)
systemctl --user restart claude-rcp@calculo.service

# Parar (vai reiniciar automaticamente em 30s)
systemctl --user stop claude-rcp@calculo.service

# Ver logs em tempo real
journalctl --user -u claude-rcp@calculo.service -f
```

### Estrutura de Inicialização

**Arquivo de serviço:**
- `~/.config/systemd/user/claude-rcp@calculo.service` → Configuração específica do projeto
- Base: `/home/ukstin/iac-homelab/uk-host/claude-remote/claude-rcp@.service` (template)

**Wrapper script:**
- `~/.local/bin/claude-calculo-rc` → Gerencia workspace trust e inicia remote control

**Comportamento:**
- Reinicia automaticamente se cair (a cada 30 segundos)
- Valida workspace trust automaticamente
- Roda com permissões do usuário
- Funciona como os demais projetos (financeiro-aws, iac-homelab, etc)

## Como Usar Este Projeto

Este é um projeto educacional onde você interage com o Claude como um professor de Cálculo. Use prompts como:

- "Aula 1 de Pré-Cálculo: Revise funções básicas"
- "Me dê exercícios sobre derivadas"
- "Explique limites com exemplos práticos"

## ⚡ Criando Novos Projetos com Remote Control Automático

**Para próximos projetos**, use o script automático em vez de fazer manualmente:

```bash
/home/ukstin/iac-homelab/uk-host/claude-remote/new-project.sh <nome-do-projeto>
```

Este script:
✅ Cria `~/projects/<nome>` com git
✅ Habilita `claude-rcp@<nome>` automaticamente
✅ Faz todo o setup de Remote Control 24/7
✅ Valida workspace trust

(Este projeto foi criado manualmente, mas segue o mesmo padrão)

## Instruções Específicas do Projeto

*Serão adicionadas conforme o programa evoluir.*
