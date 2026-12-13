# Vox Celular: plano de produto

> Gerado em 13/12/2026 a partir da auditoria FUSE e de pesquisa de mercado. Commit: daa9185. Para implementar com o Claude Code: comece pela seção 9.

## 1. Resumo em uma página

**O que é.** A plataforma da loja Vox Celular (voxcelular.com.br): loja de celulares e acessórios com catálogo e compatibilidade de acessórios por aparelho, pedidos que fecham pelo WhatsApp, pedidos de serviço de assistência técnica com protocolo, agenda e orçamento versionado, programa de fidelidade com pontos e resgate, promoções, guias das operadoras (TIM, Vivo, Claro, Algar), um assistente com IA (DeepSeek ou Qwen, com reserva por regras) que ajuda a escolher o aparelho, notificações push, painel administrativo com editor da página inicial, PWA e um app nativo em Expo para o cliente.

**Para quem.** Hoje, uma loja física de celulares que também conserta aparelhos (cliente). Como produto genérico, assistências técnicas de celular e lojas de celular de bairro.

**Por que alguém pagaria.** A assistência técnica perde tempo respondendo "meu celular está pronto?", perde aparelho e garantia por falta de registro e não volta a falar com o cliente depois do conserto. Um sistema com ordem de serviço, acompanhamento pelo cliente e fidelidade resolve isso.

**Estado atual em uma frase.** Publicado e com deploy automático (com rollback), multiempresa por `lojaId` já no banco, mas a parte de assistência é só um pedido de serviço simples (sem ordem de serviço completa, IMEI, checklist, garantia, peças ou nota fiscal) e os apps nativos não foram publicados nas lojas.

**Nota da matriz.** 75 (operacional, classe B). O piloto corrigiu a matriz: há rollback com backup do banco, uploads e segredos (registro do piloto).

**Recomendação.** (a) Para a Vox Celular: manter e completar (pagamento online, publicação dos apps, OS completa). (b) **Reposicionar** a parte de serviços como produto genérico para assistências técnicas de celular, com OS completa e acompanhamento pelo cliente no WhatsApp, aproveitando que o banco já separa dados por loja.

**Três próximos passos.**
1. Enviar o commit do piloto (deploy por chave SSH) e arrumar a casa: README real, remover o template `app/` não usado, criar `AGENTS.md` (tarefas 1 e 2).
2. Ordem de serviço completa (entrada com checklist, IMEI, senha de desbloqueio protegida, termo, técnico, peças, garantia) (tarefa 3).
3. Acompanhamento da OS pelo cliente por link e WhatsApp, e pagamento online (tarefas 4 e 5).

## 2. Nome, marca e domínio

- **Domínio:** voxcelular.com.br (com `www`), em produção na VPS-A. A marca é da loja e fica para ela.
- **Observação de marca (inferido):** as cores e os guias da loja seguem a TIM (`docs/`, guias de operadora; e o v1 "Ajustou cores para a TIM"), o que sugere uma loja ligada à operadora. Se a loja for revenda autorizada, o uso da marca TIM depende do contrato com a operadora; não verificado.
- **Produto genérico para assistências (conferido no Hostinger em 13/12/2026):**

| Nome | .com.br | .com | Comentário |
|---|---|---|---|
| OS do Celular | livre | livre | Diz o que é (ordem de serviço); ótimo para busca |
| TecBalcão | livre | livre | Curto, de marca, lembra o balcão da assistência |
| BancadaPro | ocupado | ocupado | Descartado |
| Reparo360 | ocupado | ocupado | Descartado |
| ConsertaPro | ocupado | ocupado | Descartado |
| BancadaCell | a conferir | a conferir | A consulta foi limitada por excesso de pedidos |
| Consertou | a conferir | a conferir | A consulta foi limitada por excesso de pedidos |

Recomendação: **OS do Celular** (osdocelular.com.br) pela clareza e busca; alternativa de marca: TecBalcão. Marca no INPI não verificada.

## 3. O que o produto faz hoje

| Módulo | O que faz | Evidência |
|---|---|---|
| Multiempresa | Modelo `Loja` com `lojaId` em todas as tabelas de negócio e `chavePublica` | `apps/api/prisma/schema.prisma` (modelo `Loja`, 33 modelos) |
| Catálogo | Produtos, compatibilidade de acessório por aparelho, favoritos, novidades, promoções | `apps/api/src/routes/produtos.ts`, `compatibilidades.ts`, `favoritos.ts`, `novidades.ts`, `promocoes.ts` |
| Pedidos | Pedido com itens e linha do tempo; fechamento pelo WhatsApp | `routes/pedidos.ts`; modelos `Pedido`, `ItemPedido`, `TimelinePedido` |
| Serviços (assistência) | Serviço com preço e agendamento; pedido de serviço com protocolo, aparelho, problema e status em texto; histórico; orçamento versionado com idempotência; agenda com capacidade por horário | `routes/servicos.ts`, `orcamentosServico.ts`, `agenda.ts`; modelos `Servico`, `SolicitacaoServico`, `OrcamentoServico`, `HorarioServico`, `HistoricoServico` |
| Fidelidade | Pontos, catálogo de recompensas e resgate | `routes/fidelidade.ts`; modelos `RecompensaCatalogo`, `ResgateRecompensa`, `HistoricoPontos` |
| Guias das operadoras | Guias com links dos domínios oficiais de TIM, Vivo, Claro e Algar, funcionando offline | `routes/guias.ts`; modelo `GuiaOperadora` |
| Assistente com IA | Ajuda a escolher o aparelho por necessidade (fotos, estudos, redes sociais), com limite mensal, cache e reserva por regras sem chave | `routes/assistente.ts`, `iaConfig.ts`; modelos `ConfiguracaoIa`, `OrcamentoIa`, `ReservaIa`; `GOAL.md` |
| Notificações | Push web e nativo com consentimento e limite de aparelhos; avisos ao cliente; e-mail configurável | `routes/push.ts`, `notificacoes.ts`, `emailConfig.ts` |
| Privacidade | Consentimentos e pedido de encerramento de conta | `routes/privacidade.ts`; modelos `ConsentimentoCliente`, `SolicitacaoEncerramentoConta` |
| Integrações | Estrutura para marketplaces | `routes/integracoes.ts`; modelo `IntegracaoMarketplace`; `docs/PLANO_MULTICANAL.md` |
| Painel da loja | Dashboard, produtos, pedidos, serviços, clientes, guias, IA, integrações, e-mail, novidades, editor da página inicial | `apps/web/src/pages/admin/` |
| Área do cliente (web) | Home, pedidos, serviços, fidelidade, benefícios, promoções, favoritos, avisos, assistente, instalar app | `apps/web/src/pages/cliente/`, `apps/web/src/pages/Assistente.jsx`, `InstalarApp.jsx` |
| App nativo (Expo) | Abas, carrinho, pedidos, serviços, benefícios, favoritos, avisos, privacidade, acessos | `apps/mobile/app/` |
| Publicação | Deploy pela `main` com testes contra imagens de produção e Postgres real; backup e rollback no `remote-deploy.sh` | `.github/workflows/deploy.yml`; registro do piloto |

**No ar:** voxcelular.com.br respondeu em 11/12/2026 (contexto). Os apps nativos não estão nas lojas (`docs/PUBLICACAO_APPS_CLIENTE.md`, `GOAL.md`).

## 4. O que falta ou está quebrado

| # | Problema | Evidência | Impacto |
|---|---|---|---|
| F1 | Assistência sem ordem de serviço completa: não há IMEI ou número de série, checklist de entrada, senha ou padrão de desbloqueio, termo de responsabilidade, técnico responsável, peças usadas, garantia, fotos de entrada; status é texto livre | modelo `SolicitacaoServico` em `schema.prisma` (nenhum campo de IMEI; busca por "imei" só acha a palavra "primeiro") | Não serve para uma assistência de verdade |
| F2 | Sem estoque de peças nem custo do conserto | `schema.prisma` | Sem margem por serviço |
| F3 | Sem pagamento online; pedido fecha no WhatsApp | `routes/pedidos.ts`, contexto | Perde venda |
| F4 | Sem nota fiscal de serviço (NFS-e) nem de produto | árvore de `routes/` | Depende de outro sistema |
| F5 | Apps nativos sem publicação nas lojas (contas, certificados, assinatura pendentes) | `docs/PUBLICACAO_APPS_CLIENTE.md`, `GOAL.md` | App só como PWA |
| F6 | README é um texto de entrega de design (handoff) que não descreve o projeto | `README.md` | Confunde agentes e pessoas |
| F7 | Pasta `app/` na raiz é um template Vite não usado | `app/README.md`, `app/src` | Ruído e risco de editar o lugar errado |
| F8 | Sem `AGENTS.md` ou `CLAUDE.md` (matriz: "docs para agentes: nenhum") | raiz | Agentes sem regras do repositório |
| F9 | Deploy entra na VPS como root com senha; o piloto trocou para chave, mas não enviou | registro do piloto, commit f357428 | Risco operacional |
| F10 | Sem cobrança SaaS, super admin ou cadastro de loja nova, apesar do banco multiempresa | ausência de rotas de assinatura ou super admin em `routes/` | Impede vender como produto |
| F11 | IA sem configuração em produção (o assistente cai na regra) | contexto | Diferencial desligado |
| F12 | Histórico do repositório cita bloqueio do GitHub Actions por faturamento (resolvido tornando o repositório público) | `GOAL.md`, contexto | Repositório público com código do cliente |
| F13 | Sem testes E2E Playwright segundo a matriz (o GOAL cita testes de navegador; não confirmado) | matriz | Regressões |

## 5. Pesquisa de mercado

### 5.1 Público e problema

- Assistências técnicas de celular são, em grande parte, pequenos negócios de balcão com 1 a 5 técnicos (inferido). Não achei número oficial e recente de assistências técnicas de celular no Brasil com fonte primária.
- A procura por conserto cresce com o preço dos aparelhos: buscas por conserto de celular usado subiram 68%, segundo reportagem do Canaltech de 08/04/2026 (a origem do dado não foi identificada na matéria; usar com cautela).
- Problema: controle em papel ou planilha, cliente ligando para saber do aparelho, briga por garantia, aparelho esquecido na loja, peça comprada sem controle.

### 5.2 Concorrentes

| Nome | País | O que faz | Preço público (13/12/2026) | Ponto forte | Ponto fraco | Fonte |
|---|---|---|---|---|---|---|
| RepairDesk | EUA | Sistema para assistências: OS, PDV, estoque, CRM | US$ 99/mês (Essential), US$ 149/mês (Growth), personalizado acima | Feito para assistência de celular | Em inglês, preço em dólar; usuários citam cobranças extras | capterra.com/p/146659/RepairDesk/pricing |
| RepairShopr | EUA | OS, faturamento, CRM para assistências | US$ 59,99/mês Starter (75 faturas), US$ 119,99/mês | Simples | Em inglês; sem fiscal brasileiro | capterra.com/p/133945/RepairShopr/pricing |
| GestãoClick | Brasil | ERP com ordem de serviço, financeiro e nota fiscal | A partir de R$ 119/mês no plano anual; R$ 199 no plano Prata com nota fiscal; NFS-e em 1.669 municípios | Fiscal brasileiro | Genérico; não é feito para celular | capterra.com/p/207022/GestaoClick |
| AgoraOS | Brasil | Sistema de OS para assistências, com foco em celulares, desde 2010 | Sem preço público; teste de 21 dias | Especialista no segmento | Preço escondido; sem app do cliente citado | agoraos.com.br (material em PDF) |

### 5.3 Tamanho e tendências

- Crescimento da procura por conserto e por aparelhos usados (Canaltech, 08/04/2026, origem do dado não identificada).
- Não achei, com fonte confiável, o número de assistências técnicas ativas nem o faturamento do setor; não incluído.

### 5.4 O que faz o cliente pagar e o que reclama

- **Paga** por: OS organizada com garantia, cliente avisado sozinho quando o aparelho fica pronto, controle de peças e de lucro por serviço, nota fiscal de serviço (inferido das funções que os concorrentes destacam).
- **Reclama:** cobranças extras no RepairDesk (avaliações no Capterra); sistemas estrangeiros sem português nem fiscal brasileiro; sistemas nacionais genéricos sem foco em celular (inferido da tabela).

### 5.5 Diferencial possível

1. App e página do cliente para acompanhar a OS, com aviso no WhatsApp (já existe área do cliente, push e linha do tempo).
2. Loja de acessórios com compatibilidade por aparelho no mesmo sistema (já pronto).
3. Fidelidade com pontos por conserto e compra (já pronto).
4. Assistente com IA para indicar aparelho (já pronto).
5. Multiempresa já no banco, o que reduz o caminho até o SaaS.

## 6. Proposta de produto

**Posicionamento.** "OS do Celular: a ordem de serviço da sua assistência no celular do seu cliente. Ele acompanha o conserto, você para de atender ligação."

**Cliente ideal.** Assistência técnica de celular com 1 a 5 técnicos que também vende acessórios, em cidade média ou bairro de capital.

**Proposta de valor.** Menos ligações, menos briga por garantia, mais retorno de cliente e controle do lucro por conserto.

**Planos sugeridos (inferido; a validar com 5 assistências).**

| Plano | Mensal | Inclui | Lógica |
|---|---|---|---|
| Bancada | R$ 59,90 | 1 técnico, OS completa, acompanhamento por link, avisos por WhatsApp manual (link pronto) | Abaixo do GestãoClick, acima dos gratuitos |
| Loja | R$ 119,90 | Até 4 usuários, estoque de peças, catálogo de acessórios, fidelidade, avisos automáticos | Preço do GestãoClick, com foco em celular |
| Loja + Fiscal | R$ 189,90 | Tudo do Loja + NFS-e e NF-e por integração, relatórios de lucro | Fiscal pesa na decisão |
| App da loja | R$ 49,90 adicional | App do cliente com a marca da loja nas lojas de aplicativos | Custo de publicação e manutenção |

**Canais.** Grupos e comunidades de técnicos no Instagram, YouTube e WhatsApp; distribuidores de peças (parceria); caso Vox Celular; conteúdo "como organizar sua assistência".

**Funil.** Página com demonstração da OS e do link do cliente, cadastro grátis por 14 dias, primeira OS em 5 minutos, mensagem de ativação no dia seguinte.

## 7. Inventário completo de melhorias

(A) é melhoria para a loja Vox Celular; (B) é para o produto genérico.

| ID | Área | Melhoria | Por que importa | Prio | Esforço | Critério de pronto |
|---|---|---|---|---|---|---|
| VX-01 | segurança | Enviar o commit do piloto (deploy por chave) e tirar a senha da VPS das secrets depois (A) | F9 | P0 | P | Log do deploy mostra "SSH with deploy key"; secret de senha removida |
| VX-02 | qualidade | README real do projeto (A, B) | F6 | P0 | P | README descreve apps, como rodar e publicar |
| VX-03 | qualidade | Remover o template `app/` da raiz (A) | F7 | P1 | P | Pasta removida; build e CI verdes |
| VX-04 | qualidade | Criar `AGENTS.md` com as regras (main, deploy só pelo Actions, VPS compartilhada, dados reais) (A, B) | F8 | P0 | P | Arquivo criado e revisado pelo Charles |
| VX-05 | segurança | Avaliar tornar o repositório privado de novo (Actions pago ou runner próprio) (A) | F12 | P1 | P | Decisão registrada |
| VX-06 | produto | OS completa: IMEI ou número de série, marca e modelo, acessórios deixados, checklist de entrada, fotos de entrada, senha ou padrão de desbloqueio cifrado e com acesso restrito, termo aceito (A, B) | F1 | P0 | G | OS criada no balcão com todos os campos; senha visível só para o técnico com registro de acesso |
| VX-07 | produto | Status da OS como estados fixos (recebido, em análise, aguardando aprovação, aguardando peça, em reparo, pronto, entregue, sem conserto) com histórico (A, B) | F1 | P0 | M | Transições válidas testadas |
| VX-08 | produto | Aprovação do orçamento pelo cliente no link ou no app (aproveitando o orçamento versionado) (A, B) | Fecha o serviço sem ligação | P0 | M | Cliente aprova; OS muda para "em reparo" |
| VX-09 | produto | Garantia por serviço com prazo, termo e consulta pelo protocolo (A, B) | Briga por garantia | P1 | M | OS entregue mostra garantia e validade |
| VX-10 | produto | Técnico responsável e fila por técnico (A, B) | Organização | P1 | M | Painel por técnico |
| VX-11 | produto | Estoque de peças com custo, vínculo à OS e lucro por serviço (A, B) | F2 | P1 | G | OS mostra custo de peça e lucro |
| VX-12 | produto | Impressão da OS e etiqueta do aparelho (A, B) | Balcão | P1 | P | PDF da OS e etiqueta com protocolo |
| VX-13 | produto | Página pública de acompanhamento por protocolo, sem login (A, B) | Menos ligação | P0 | M | Link mostra status sem dados sensíveis |
| VX-14 | produto | Aviso de mudança de status por WhatsApp e push (A, B) | Menos ligação | P1 | M | Mensagem enviada em "pronto" e "aguardando aprovação" |
| VX-15 | produto | Aviso de aparelho parado ("está pronto há 30 dias") (A, B) | Aparelho esquecido | P2 | P | Lembretes automáticos |
| VX-16 | produto | Pontos de fidelidade por OS paga (A, B) | Retorno | P2 | P | Pontos creditados na entrega |
| VX-17 | vendas/cobrança | Pagamento online de pedidos e de OS (Pix e cartão) (A, B) | F3 | P0 | M | Pago confirma sozinho por webhook |
| VX-18 | vendas/cobrança | PDV simples de balcão (venda de acessório e recebimento de OS) (A, B) | Caixa | P2 | G | Venda no balcão baixa estoque |
| VX-19 | produto | NFS-e e NF-e por integração com emissor (A, B) | F4 | P2 | G | Nota emitida a partir da OS e da venda |
| VX-20 | produto | Configurar a IA em produção com limite mensal (A) | F11 | P2 | P | Assistente responde com IA dentro do limite |
| VX-21 | produto | Publicar o app Android na Play Store (A) | F5 | P1 | M | App na loja com a marca Vox |
| VX-22 | produto | Publicar o app iOS na App Store (A) | F5 | P2 | M | App aprovado |
| VX-23 | produto | App do cliente com marca da loja gerado por configuração (B) | Plano "App da loja" | P3 | G | Build por loja sem mudar código |
| VX-24 | produto | Venda de aparelhos usados com laudo e garantia (A, B) | Tendência de usados | P3 | M | Produto usado com laudo |
| VX-25 | produto | Compra de usados (avaliação e troca) (A, B) | Tendência | P3 | M | Fluxo de avaliação |
| VX-26 | infraestrutura | Cadastro de loja nova com marca, endereço, serviços e horários (B) | F10 | P1 (B) | M | Loja nova operando em 1 hora |
| VX-27 | infraestrutura | Subdomínio por loja e domínio próprio opcional (B) | Produto | P1 (B) | M | `<loja>.osdocelular.com.br` responde |
| VX-28 | infraestrutura | Testes de isolamento entre lojas em todas as rotas (B) | Multiempresa | P0 (B) | M | Teste por rota tentando ler outra loja |
| VX-29 | vendas/cobrança | Assinatura das lojas, planos e limites (B) | F10 | P1 (B) | M | Loja assina e paga; limite por plano |
| VX-30 | vendas/cobrança | Super admin com lojas, planos, uso e suporte (B) | F10 | P1 (B) | M | Painel com MRR |
| VX-31 | onboarding | Modelos de serviço comuns (troca de tela, bateria, conector, software) com preço sugerido editável (B) | Ativação | P1 (B) | P | Loja nova já tem serviços |
| VX-32 | onboarding | Importação de clientes e produtos por planilha (B) | Migração | P2 | M | CSV com prévia |
| VX-33 | UX | Tela de balcão rápida para abrir OS em menos de 1 minuto (A, B) | Fila no balcão | P1 | M | Teste cronometrado |
| VX-34 | UX | Painel do dono: OS por status, valor em aberto, lucro do mês, aparelhos parados (A, B) | Gestão | P1 | M | 6 indicadores |
| VX-35 | segurança | 2FA para administradores (A, B) | Dados de clientes | P1 | M | Login de admin com 2FA |
| VX-36 | segurança | Registro de acesso à senha do aparelho e às fotos (A, B) | Dado sensível do cliente | P0 | P | Cada visualização registrada |
| VX-37 | LGPD | Termo de entrada com base legal e prazo de guarda das fotos e da senha (apagar a senha na entrega) (A, B) | Dados sensíveis | P0 | P | Senha apagada ao entregar; termo versionado |
| VX-38 | LGPD | Política de privacidade atualizada para OS (A, B) | Transparência | P1 | P | Página publicada |
| VX-39 | qualidade | Playwright no CI cobrindo OS, aprovação e pedido (A, B) | F13 | P1 | M | 3 fluxos E2E |
| VX-40 | infraestrutura | Backup externo com restauração testada (A) | VPS compartilhada | P1 | M | Restauração testada |
| VX-41 | marketing/SEO | Landing do produto genérico com demonstração do link do cliente (B) | Funil | P1 (B) | M | Página com formulário |
| VX-42 | marketing/SEO | SEO local da Vox (Google Business Profile, páginas de serviço por modelo) (A) | Procura por conserto | P2 | M | Páginas por serviço indexadas |
| VX-43 | marketing/SEO | Pedido de avaliação no Google após a entrega da OS (A, B) | Reputação local | P2 | P | Link enviado na entrega |
| VX-44 | suporte | Central de ajuda e vídeos curtos (B) | Escala | P2 | M | 15 artigos |

## 8. Roteiro em fases

**Fase 0, arrumar a casa (1 semana).** VX-01 a VX-05, VX-40. Saída: deploy por chave, README e AGENTS.md, template removido.

**Fase 1, OS de verdade na Vox (3 a 5 semanas).** VX-06 a VX-10, VX-12, VX-13, VX-17, VX-33, VX-36, VX-37, VX-39. Saída: a Vox abre todas as OS no sistema e o cliente acompanha pelo link.

**Fase 2, produto vendável (4 a 6 semanas).** VX-11, VX-14, VX-26 a VX-31, VX-34, VX-35, VX-38, VX-41. Saída: segunda assistência operando em produção.

**Fase 3, crescimento.** VX-15, VX-16, VX-18 a VX-25, VX-32, VX-42 a VX-44. Saída: 20 assistências pagantes; app Android da Vox publicado.

## 9. Plano de execução para o Claude Code

Regras: o repositório não tem `AGENTS.md`; o `GOAL.md` registra o costume de trabalhar na `main`, publicar pelo GitHub Actions e não fazer deploy manual nem escrita direta na VPS. A tarefa 2 cria o `AGENTS.md`; depois dela, siga o que ele disser. Todo push na `main` publica em produção, então rode localmente build da web e da API, `tsc` do mobile e os testes antes. Não copie dados reais de clientes para testes ou documentos.

### Tarefa 1: enviar o piloto e limpar a raiz
- **Fecha:** VX-01 (parte do código), VX-02, VX-03.

```text
Prompt para o Claude Code:
Confirme que o commit do piloto (deploy por chave SSH com DEPLOY_SSH_KEY e
transição pela VPS_PASSWORD) está na main. Remova a pasta app/ da raiz (template
Vite não usado), conferindo antes que nenhum workflow, Dockerfile, script ou
package.json a referencia. Reescreva o README.md descrevendo o projeto real:
apps/api (Express, Prisma, multiempresa por lojaId), apps/web (loja, painel,
área do cliente, PWA), apps/mobile (Expo), como rodar com docker compose,
testes e publicação. Rode build, testes e tsc. Não toque em segredos.
```

### Tarefa 2: AGENTS.md
- **Fecha:** VX-04.

```text
Prompt para o Claude Code:
Crie AGENTS.md com regras curtas: branch de trabalho e publicação (main
publica produção pelo GitHub Actions; nada de deploy manual), VPS
compartilhada (só os contêineres e arquivos da Vox), nunca ler ou copiar
segredos, dados reais da loja não vão para testes nem docs, migrações Prisma
sempre aditivas com backfill, todo modelo de negócio tem lojaId e toda
consulta filtra por loja, e a lista de validações locais antes do push.
Marque no topo: "revisar com o Charles".
```

### Tarefa 3: ordem de serviço completa
- **Fecha:** VX-06, VX-07, VX-36, VX-37. **Arquivos:** `apps/api/prisma/schema.prisma`, `apps/api/src/routes/servicos.ts`, novo `apps/api/src/services/ordemServico.ts`, `apps/web/src/pages/admin/AdminServicos.jsx`.
- **Passos:** estender `SolicitacaoServico` (ou criar `OrdemServico` ligada a ela) com IMEI ou série, marca, modelo, cor, acessórios, checklist de entrada (lista configurável por loja), fotos, senha ou padrão cifrado com chave do servidor, termo aceito com versão, técnico; status como enum com transições válidas; registro de cada visualização da senha; senha apagada ao entregar.
- **Aceite:** testes de transição, de cifra, de acesso por papel e de isolamento por loja.

```text
Prompt para o Claude Code:
Leia o modelo SolicitacaoServico e as rotas de serviços e orçamentos. Crie a
ordem de serviço completa com migração aditiva: IMEI ou número de série
(validar dígito do IMEI quando houver 15 dígitos), marca, modelo, cor,
acessórios deixados, checklist de entrada configurável por loja, fotos de
entrada (pipeline de imagens existente), senha ou padrão de desbloqueio
cifrado no servidor (nunca em log, só visível ao técnico e ao admin, cada
visualização registrada, apagado automaticamente ao entregar), termo
aceito com versão, técnico responsável. Troque o status em texto por um
enum com transições válidas e histórico, migrando os valores atuais. Tela
de balcão no painel. Testes de transição, cifra, papéis e isolamento por
lojaId.
```

### Tarefa 4: acompanhamento e aprovação pelo cliente
- **Fecha:** VX-08, VX-13. **Arquivos:** `routes/orcamentosServico.ts`, nova rota pública por protocolo e token, `apps/web/src/pages/` (página pública), `apps/mobile/app/servicos.tsx`.

```text
Prompt para o Claude Code:
Crie uma página pública de acompanhamento da OS acessada por um link com
token aleatório (não só pelo protocolo), mostrando status, linha do tempo,
orçamento atual e garantia, sem IMEI completo, senha ou fotos. Permita
aprovar ou recusar o orçamento por esse link e pela área do cliente,
reaproveitando o orçamento versionado e a idempotência existentes. Mesma
tela no app Expo. Rate limit na rota pública. Testes.
```

### Tarefa 5: pagamento online
- **Fecha:** VX-17. **Arquivos:** `routes/pedidos.ts`, novo `services/pagamentos/`, telas de pedido e OS.

```text
Prompt para o Claude Code:
Crie uma camada de pagamentos com driver fake (dev e testes) e driver real
atrás de variável PAYMENT_PROVIDER, falhando fechado sem credencial por
loja (credencial cifrada por loja, como já é feito para a IA). Pix e cartão
para pedidos e para OS aprovadas; webhook idempotente com assinatura. O
WhatsApp continua como alternativa. Testes do webhook.
```

### Tarefa 6: avisos por WhatsApp e push
- **Fecha:** VX-14, VX-15.

```text
Prompt para o Claude Code:
Dispare avisos ao cliente nas mudanças de status da OS (aguardando
aprovação, pronto, entregue) e lembrete de aparelho parado após N dias
configuráveis, usando o push existente e um canal de WhatsApp com driver
fake e driver real atrás de variável. Respeite os consentimentos já
modelados (ConsentimentoCliente). Testes.
```

### Tarefa 7: garantia, técnico e impressão
- **Fecha:** VX-09, VX-10, VX-12.

```text
Prompt para o Claude Code:
Acrescente garantia por serviço (prazo em dias e texto), calculada na
entrega e consultável pelo link do cliente; fila por técnico no painel; e
geração de PDF da OS (via loja e via cliente) e etiqueta com protocolo e
QR do link de acompanhamento. Testes do cálculo de garantia.
```

### Tarefa 8: isolamento entre lojas e cadastro de loja nova
- **Fecha:** VX-26, VX-28, VX-31. **Arquivos:** todas as rotas em `apps/api/src/routes/`, novo `routes/superadmin.ts`.

```text
Prompt para o Claude Code:
Escreva um teste de isolamento para cada rota autenticada: cria duas lojas,
autentica na loja A e tenta ler, alterar e apagar dados da loja B. Corrija
qualquer vazamento. Depois, crie o cadastro de loja nova restrito a um
papel de super admin: dados da loja, usuário dono, serviços modelo (troca
de tela, bateria, conector, software, limpeza) com preço editável e
horários. Migrações aditivas. Testes.
```

### Tarefa 9: Playwright no CI
- **Fecha:** VX-39.

```text
Prompt para o Claude Code:
Adicione testes E2E com Playwright para: abrir OS no balcão, cliente aprova
pelo link, OS pronta e entregue; e pedido de acessório com pagamento fake.
Rode no workflow existente antes da publicação, contra o ambiente de teste
que o CI já sobe com Postgres. Não toque em produção.
```

## 10. Métricas de sucesso

- Vox Celular: percentual de OS abertas no sistema; ligações de "está pronto?" (pergunta ao balcão, antes e depois); tempo médio da OS; aprovação de orçamento pelo link; pedidos pagos online; instalações do app.
- Produto: assistências pagantes, MRR, tempo até a primeira OS (meta: 5 minutos), OS por loja por mês, churn mensal abaixo de 4% (inferido para o porte).

## 11. Riscos, dependências e decisões do Charles

**Decisões do Charles.**
1. Autorizar o push do commit do piloto; criar a secret de chave de deploy e depois remover a de senha.
2. Decidir se o repositório volta a ser privado (exige Actions pago ou runner próprio).
3. Combinar com o dono da Vox Celular a propriedade do código e se pode virar produto para outras assistências.
4. Escolher o provedor de pagamento e o canal de WhatsApp.
5. Criar contas de desenvolvedor Google Play e Apple em nome da loja.
6. Escolher o nome do produto genérico e registrar o domínio; conferir de novo BancadaCell e Consertou se quiser essas opções.
7. Confirmar a relação da loja com a TIM e o uso da marca e das cores.

**Riscos.**
- Senha de desbloqueio do aparelho é dado muito sensível; um erro de acesso vira problema de reputação e de LGPD (mitigado por VX-36 e VX-37).
- Concorrentes nacionais especializados (AgoraOS) e ERPs com fiscal (GestãoClick).
- Publicação nas lojas de aplicativos depende de contas e revisões externas.

## 12. Fontes

Consultadas em 13/12/2026.
- https://www.capterra.com/p/146659/RepairDesk/pricing/ (preços e avaliações do RepairDesk)
- https://www.capterra.com/p/133945/RepairShopr/pricing/ (preços do RepairShopr)
- https://www.capterra.com/p/207022/GestaoClick/ (preços do GestãoClick)
- agoraos.com.br (material de apresentação em PDF; sem preço público)
- Canaltech, reportagem de 08/04/2026 sobre a procura por conserto de celular usado (endereço exato não registrado; origem do dado não identificada na matéria)
- Conferência de domínios: Hostinger `domains_availability_check`, 13/12/2026.
- Repositório: `README.md`, `GOAL.md`, `apps/api/prisma/schema.prisma`, `docs/PUBLICACAO_APPS_CLIENTE.md`; registro do piloto de 11/12/2026.
