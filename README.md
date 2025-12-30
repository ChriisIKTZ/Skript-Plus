# ➕ Sistema PLUS v1.0

Sistema de customização que permite aos jogadores adicionar um símbolo "+" colorido ao lado de suas tags/nomes no chat, TAB e outros plugins.

## 👥 Autores
**Chriis (iKaTz)** + **ClaudeAI**

## 🔧 Requisitos

- **Skript**: Versão 1.8 ou superior
- **PlaceholderAPI** (Opcional): Para integração com outros plugins
- **Minecraft**: Compatível com versões que suportam Skript 1.8

## ✨ Funcionalidades

### Sistema de Customização
- Ativar/desativar o símbolo "+" a qualquer momento
- Escolher entre 7 cores diferentes para o símbolo
- Interface gráfica intuitiva com 2 menus
- Configurações salvas automaticamente por jogador
- Placeholders para integração com outros plugins

### Cores Disponíveis

| Cor | Código | Preview |
|-----|--------|---------|
| Vermelho | `&c` | ❤️ `&c+` |
| Laranja | `&6` | 🧡 `&6+` |
| Amarelo | `&e` | 💛 `&e+` |
| Verde | `&a` | 💚 `&a+` |
| Azul | `&9` | 💙 `&9+` |
| Rosa | `&d` | 💗 `&d+` |
| Branco | `&f` | 🤍 `&f+` |

## 📥 Instalação

1. Certifique-se de ter o Skript instalado no servidor
2. Copie o arquivo `plus.sk` para a pasta `plugins/Skript/scripts/`
3. Execute `/skript reload plus` ou `/sk reload plus`
4. (Opcional) Instale o PlaceholderAPI para usar os placeholders

## 🎮 Como Usar

### Comandos do Jogador

```
/plus - Abre o menu principal do sistema PLUS
/plus cores - Abre diretamente o menu de seleção de cores
```

### Menu Principal
- **Slot 11**: Ativar/Desativar o símbolo PLUS
- **Slot 13**: Acessar menu de cores
- **Slot 15**: Visualizar cor atual

### Menu de Cores
- **Slots 10-16**: Selecionar cores disponíveis
- **Slot 22**: Voltar ao menu anterior

## 📊 Placeholders

O sistema fornece 4 placeholders para integração com outros plugins:

### Placeholders Disponíveis

| Placeholder | Retorno | Exemplo |
|------------|---------|---------|
| `%plus_ativo%` | `true` ou `false` | Verificar se está ativo |
| `%plus_cor%` | Código de cor | `&c`, `&6`, `&e`, etc |
| `%plus_simbolo%` | Símbolo colorido | `&c+`, `&6+` ou vazio |
| `%plus_tag%` | Símbolo + espaço | `&c+ `, `&6+ ` ou vazio |

## 🔌 Integração com Outros Plugins

### TAB Plugin
```yaml
# config.yml
groups:
  vip:
    tagprefix: "%luckperms_prefix%%plus_tag%"
    tabprefix: "%luckperms_prefix%%plus_tag%"
```

### DeluxeTags
```yaml
# tags.yml
vip:
  tag: "%luckperms_prefix%%plus_simbolo%"
```

### LuckPerms (com PlaceholderAPI)
```bash
# Adicionar o PLUS como sufixo
/lp group vip meta setsuffix " %plus_tag%"

# Ou como parte do prefixo
/lp group vip meta setprefix "%luckperms_prefix%%plus_simbolo% "
```

### EssentialsChat
```yaml
# config.yml do EssentialsX
format: "%luckperms_prefix%%plus_tag%{DISPLAYNAME}&7: {MESSAGE}"
```

### NametagEdit
```yaml
# config.yml
Groups:
  vip:
    Prefix: '%luckperms_prefix%%plus_simbolo%'
```

### Legendchat
```yaml
# config.yml
chat-format: '%luckperms_prefix%%plus_tag%%player_name%&7: %message%'
```

## 🎨 Personalização

### Modificar Prefix do Sistema
Altere no início do arquivo:

```skript
options:
    prefix: &8[&6PLUS&8]  # Modifique aqui
```

### Adicionar Novas Cores
1. Adicione um novo slot no menu de cores (comando `/plus cores`)
2. Configure o evento de clique correspondente
3. Defina o código de cor desejado

Exemplo para adicionar Roxo (`&5`):
```skript
set slot 17 of player's current inventory to purple wool named "&5&lROXO" with lore "&7Clique para selecionar"

# No evento de clique:
else if index of clicked slot is 17:
    set {plus.cor::%player%} to "&5"
    send "{@prefix} &aCor alterada para &5&lROXO&a!" to player
    close player's inventory
    delete {plusmenu::%player%}
```

## 💾 Sistema de Dados

### Variáveis Armazenadas
- `{plus.ativo::%player%}` - Estado de ativação (true/false)
- `{plus.cor::%player%}` - Cor escolhida pelo jogador
- `{plusmenu::%player%}` - Controle temporário de menus (deletada ao sair)

### Valores Padrão
- **PLUS Ativo**: `false` (desativado)
- **Cor Padrão**: `&f` (branco)

Os dados são configurados automaticamente no primeiro login do jogador.

## 🔍 Exemplos de Uso

### Exemplo 1: Tag VIP com PLUS Verde
```
Jogador ativa o PLUS e escolhe verde:
[VIP] &a+ NomeDoJogador
```

### Exemplo 2: Tag Admin com PLUS Vermelho
```
Jogador ativa o PLUS e escolhe vermelho:
[Admin] &c+ NomeDoJogador
```

### Exemplo 3: PLUS Desativado
```
Jogador desativa o PLUS:
[VIP] NomeDoJogador
```

## 🐛 Solução de Problemas

**O comando /plus não funciona:**
- Verifique se o Skript está ativo: `/skript info`
- Recarregue o script: `/skript reload plus`

**Os placeholders não funcionam:**
- Instale o PlaceholderAPI
- Instale a expansão do Skript: `/papi ecloud download Skript`
- Recarregue os placeholders: `/papi reload`

**O menu não abre:**
- Confirme que o script foi carregado sem erros
- Verifique os logs do Skript: `/skript info plus`

**A cor não muda no chat:**
- Certifique-se de que o plugin de chat suporta PlaceholderAPI
- Verifique se o placeholder está correto na configuração
- Teste com: `/papi parse me %plus_tag%`

**Dados não salvam após reiniciar:**
- O Skript salva automaticamente as variáveis
- Verifique a pasta `plugins/Skript/variables/` para arquivos corrompidos

## 💡 Dicas de Uso

1. **Recompensa para VIPs**: Configure para que apenas VIPs possam usar o sistema PLUS
2. **Evento Especial**: Libere cores especiais durante eventos
3. **Sistema de Níveis**: Desbloqueie cores conforme o jogador evolui
4. **Combos**: Combine com o sistema de tags para criar visuais únicos

## 📝 Changelog

### v1.0 (Inicial)
- Sistema de ativação/desativação do PLUS
- 7 cores disponíveis para escolha
- Integração via placeholders
- Menus interativos
- Sistema de salvamento automático

## 📄 Licença

Script criado por Chriis (iKaTz) + ClaudeAI - v1.0

## 🤝 Suporte

Para reportar bugs ou sugerir melhorias, entre em contato com os autores.

---

**Versão**: 1.0  
**Compatibilidade**: Skript 1.8+  
**Tipo**: Sistema de Customização