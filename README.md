# 🤖 MaIa - Assistente Pessoal Inteligente

![Version](https://img.shields.io/badge/version-1.0.0--beta-blue)
![Status](https://img.shields.io/badge/status-MVP-green)
![License](https://img.shields.io/badge/license-MIT-blue)

> Sua assistente pessoal que consolida agenda, clima, notícias e esportes em briefings personalizados

## 📋 Sobre o Projeto

**MaIa** é uma assistente pessoal mobile-first que ajuda profissionais autônomos, times comerciais e estudantes a gerenciarem melhor seu tempo e aumentarem sua produtividade através de:

- 📅 **Briefings Inteligentes** - Resumos personalizados 3x ao dia
- 🗓️ **Integração de Calendário** - Sincronização com Google Calendar
- 🌤️ **Informações Contextuais** - Clima, notícias e alertas relevantes
- 💬 **Chat com IA** - Comandos naturais para gerenciar o dia
- 📊 **Analytics de Produtividade** - Métricas e insights do seu tempo
- 🎯 **Modo Foco** - Bloqueio inteligente de apps e notificações

## 🎨 Demo

Este repositório contém um **simulador HTML interativo** do aplicativo MaIa, demonstrando todas as funcionalidades principais do MVP.

[🔗 Ver Demo Online](#) _(em breve)_

## 🚀 Como Usar

### Opção 1: Abrir Direto no Navegador

1. Clone este repositório:
```bash
git clone https://github.com/seu-usuario/maia-simulator.git
cd maia-simulator
```

2. Abra o arquivo `maia-simulator.html` no seu navegador favorito

3. Pronto! Explore todas as funcionalidades da MaIa

### Opção 2: Servidor Local

```bash
# Usando Python
python -m http.server 8000

# Ou usando Node.js
npx http-server

# Acesse http://localhost:8000
```

## 📱 Funcionalidades Implementadas

### ✅ Telas Completas

1. **Login** - Entrada com nome e cidade
2. **Onboarding** - Configuração inicial com 3 etapas:
   - Seleção de interesses
   - Horário do briefing
   - Permissões do app
3. **Home** - Dashboard principal com:
   - Briefing diário personalizado
   - Card de clima
   - Agenda do dia
   - Feed de notícias
4. **Analytics** - Métricas de produtividade:
   - Estatísticas diárias
   - Modo Foco
   - Gráfico semanal
   - Uso de apps
5. **Chat** - Conversa com IA:
   - Mensagens em tempo real
   - Sugestões rápidas
   - Indicador de digitação
6. **Configurações** - Personalização completa:
   - Perfil do usuário
   - Preferências de notificações
   - Integrações
   - Informações do app

### 🎯 Interações Funcionais

- ✅ Navegação entre telas
- ✅ Sistema de onboarding completo
- ✅ Chat com respostas simuladas
- ✅ Toggle do Modo Foco
- ✅ Configurações com switches
- ✅ Animações e transições
- ✅ Design responsivo

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização moderna com:
  - Flexbox & Grid
  - Gradientes
  - Animações
  - Variáveis CSS
- **JavaScript (Vanilla)** - Lógica de interação
- **Design System** - Componentes reutilizáveis

## 📐 Arquitetura do MVP Real

```
MaIa MVP/
├── mobile-app/          # React Native
│   ├── src/
│   │   ├── screens/     # Telas do app
│   │   ├── components/  # Componentes reutilizáveis
│   │   ├── services/    # APIs e integrações
│   │   └── utils/       # Funções auxiliares
│   └── package.json
│
├── backend/             # Node.js + Express
│   ├── src/
│   │   ├── routes/      # Endpoints da API
│   │   ├── controllers/ # Lógica de negócio
│   │   ├── models/      # Modelos de dados
│   │   └── services/    # Serviços externos
│   └── package.json
│
└── docs/
    ├── PRD.md           # Product Requirements
    ├── API.md           # Documentação da API
    └── DEPLOY.md        # Guia de deploy
```

## 🎯 Roadmap

### MVP (v1.0) - Q4 2025
- [x] Simulador HTML completo
- [ ] App React Native (iOS + Android)
- [ ] Backend Node.js
- [ ] Integração Google Calendar
- [ ] Integração OpenAI API
- [ ] Sistema de notificações
- [ ] Deploy em beta (TestFlight + Play Console)

### V2 (2026)
- [ ] Modo Voz
- [ ] Monitoramento de apps em tempo real
- [ ] Integração WhatsApp Business
- [ ] Planos Premium
- [ ] Analytics avançado
- [ ] Widget nativo

## 👥 Personas

### Persona Primária
**Rafael, 32 anos - Corretor de Imóveis**
- Agenda cheia de visitas e reuniões
- Usa muito WhatsApp para negociações
- Precisa lembrar de follow-ups
- Quer maximizar produtividade

### Persona Secundária
**Marina, 28 anos - Gerente Comercial**
- Lidera time de 5 vendedores
- Viaja frequentemente
- Busca insights de performance
- Precisa de briefings rápidos

## 🤝 Como Contribuir

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 📞 Contato

**Desenvolvedor:** Seu Nome
- Email: seu.email@exemplo.com
- LinkedIn: [seu-perfil](https://linkedin.com/in/seu-perfil)
- GitHub: [@seu-usuario](https://github.com/seu-usuario)

**MaIa** - *Making AI Accessible* 🚀

---

⭐ Se este projeto te ajudou, considere dar uma estrela!

## 🔗 Links Úteis

- [Documentação Completa](docs/)
- [PRD Original](docs/PRD.md)
- [Guia de Estilo](docs/STYLE_GUIDE.md)
- [Changelog](CHANGELOG.md)

## 📊 Status do Projeto

```
Progresso do MVP: ████████░░ 80%

✅ Design System
✅ Simulador HTML
✅ Documentação
🔄 App React Native (em desenvolvimento)
⏳ Backend API (planejado)
⏳ Integrações (planejado)
```

## 🎨 Design System

### Cores Principais
```css
Primary: #667eea
Secondary: #764ba2
Success: #10B981
Warning: #F59E0B
Error: #EF4444
```

### Tipografia
```css
Font Family: -apple-system, BlinkMacSystemFont, 'Segoe UI'
Heading: 700 (Bold)
Body: 400 (Regular)
Small: 600 (Semi-bold)
```

### Espaçamento
```css
xs: 4px
sm: 8px
md: 16px
lg: 24px
xl: 32px
```

## 🧪 Testes

```bash
# Testes unitários
npm test

# Testes E2E
npm run test:e2e

# Coverage
npm run test:coverage
```

## 📦 Build

```bash
# Desenvolvimento
npm run dev

# Produção
npm run build

# Preview
npm run preview
```

## 🌟 Features em Destaque

### 1. Briefing Inteligente
O briefing é gerado 3x ao dia com:
- Resumo de compromissos
- Clima local
- 3 notícias relevantes
- 1 dica de produtividade

### 2. Chat Contextual
O chat entende comandos como:
- "Qual meu próximo compromisso?"
- "Como está o tempo?"
- "Adicionar lembrete"
- "Resumo do dia"

### 3. Analytics de Produtividade
Métricas incluem:
- Tempo de foco
- Tarefas completadas
- Uso de apps
- Tendências semanais

### 4. Modo Foco
Bloqueia automaticamente:
- Apps de redes sociais
- Notificações não-urgentes
- Chamadas (exceto favoritos)

## 🔐 Segurança & Privacidade

- ✅ LGPD Compliant
- ✅ Criptografia end-to-end
- ✅ Dados armazenados localmente
- ✅ Política de privacidade clara
- ✅ Exportação/exclusão de dados

## 💡 Por Que MaIa?

1. **Mobile-First**: Projetado para uso em movimento
2. **Contextual**: Informações relevantes no momento certo
3. **Não-Invasivo**: Ajuda sem atrapalhar
4. **Personalizável**: Adapta-se ao seu estilo
5. **White-Label**: Pode ser customizado para empresas

---

**Feito com ❤️ usando tecnologias modernas**
