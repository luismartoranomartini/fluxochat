# FluxoChat

Plataforma própria de automação de conversas omnichannel para atendimento, captação de leads e envio automatizado de respostas em redes sociais.

> **Código-fonte privado.** Este repositório público mantém apenas a documentação de apresentação do projeto.

---

## Visão geral

O **FluxoChat** centraliza o recebimento de comentários e mensagens diretas em um único painel, permitindo criar automações rápidas sem código e acompanhar atendimentos em tempo real no celular ou no computador.

### Canais suportados
- **Instagram** — comentários em Posts, Reels, Fotos e Carrosséis + Mensagens Diretas (DM) via API oficial da Meta
- **WhatsApp** — arquitetura preparada para WhatsApp Cloud API
- **TikTok** — suporte a fluxos e simulações de mensagens/comentários
- **YouTube** — suporte a sincronização e automação de comentários

---

## Principais recursos

- **Editor guiado em 3 etapas**: configure canal, gatilho (comentário por palavra-chave, palavra na DM ou qualquer DM) e mensagem de resposta em segundos.
- **Editor visual de fluxos (Modo Avançado)**: construa jornadas com blocos de gatilho, mensagem com botões clicáveis, condições, atrasos, ações de CRM e webhooks externos.
- **Resposta pública configurável no comentário**: campo opcional por automação para responder publicamente ao comentário quando a DM é disparada.
- **Proteções nativas contra duplicidade e loops**:
  - **Filtro de próprio perfil**: ignora comentários feitos pela própria conta conectada (validação por ID e por `@username`).
  - **Deduplicação de webhook**: registra cada evento por chave única (`conta conectada + ID do comentário`) para impedir reenvios em retries da API.
  - **Trava anti-repetição de 24 horas**: evita envio de DMs repetidas para a mesma pessoa na mesma automação dentro da janela de 24h, de forma independente de etiquetas de CRM.
- **Live Chat e CRM**: caixa de entrada unificada com histórico de conversas, etiquetas automáticas, campos personalizados e pausa do robô para atendimento humano.
- **Notificações push no celular (PWA)**: alertas em tempo real no navegador ou aplicativo instalado na tela inicial.
- **Conformidade com plataformas**: páginas públicas de Política de Privacidade, Termos de Serviço e Exclusão de Dados do Usuário.

---

## Licença e acesso

Todos os direitos reservados. O código-fonte do **FluxoChat** é proprietário e mantido em ambiente privado.
