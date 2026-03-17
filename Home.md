# Proj-modelagem-de-software

---

# Projeto 1 - Diagrama de Casos de Uso

<p align="center">
  <img src="https://github.com/user-attachments/assets/04db873d-ce8c-4e08-b667-5046455c2c4f" width="1000" alt="Diagrama de Casos de Uso">
</p>
---

## Tabela de Casos de Uso — Sistema de Reservas de Cinema

| ID | Nome do UC | Atores | Descrição breve | Fluxo (principal) | Subfluxos / Alternativas |
|---|---|---|---|---|---|
| UC001 | Manter Sessões e Salas | Administrador | Cadastra e atualiza salas e sessões do cinema (inclui definição de filme, sala e horários). | Acessa área admin → cadastra/edita sala → cadastra/edita sessão (define filme, sala e horário) → valida conflitos (horário/sala) → salva/publica. | **A1:** Conflito de horário/sala → sistema bloqueia salvamento → admin ajusta dados → tenta salvar novamente. |
| UC002 | Manter Filmes | Administrador | Cadastra, edita e inativa filmes do catálogo. | Abre catálogo → cria/edita/inativa filme → valida campos → salva/disponibiliza para uso nas sessões. | **A1:** Dados inválidos (ex.: título vazio) → sistema aponta campos → admin corrige → salva. |
| UC003 | Importar Títulos da ANCINE | Administrador (ator principal), ANCINE (Sistema Externo) | Importa a lista oficial de títulos e atualiza o catálogo local. | Admin solicita importação → sistema consulta serviço da ANCINE → valida lista recebida → registra/atualiza filmes no catálogo → registra resultado (data, status, quantidade). | **A1:** Serviço ANCINE indisponível → sistema registra falha → informa admin → permite tentar novamente.|
| UC004 | Gerar Relatórios Gerenciais | Administrador | Consolida dados (vendas/reservas/renda/meia-entrada) e gera relatórios por período/sessão/filme. | Seleciona filtros (período, filme, sala, sessão) → sistema busca dados do histórico → calcula indicadores → gera relatório → exibe/baixa. | **A1:** Filtro sem resultados → sistema exibe “sem dados” → permite ajustar filtros. **A2:** Exportar (PDF/CSV) → admin seleciona formato → sistema gera arquivo → disponibiliza download. |
| UC005 | Consultar Histórico de Vendas | Administrador | Consulta vendas/reservas registradas por filtros e detalhes. | Informa filtros → sistema lista vendas/reservas → abre detalhes (sessão, assentos, valores, tipo de ingresso) → exibe status e totais. | **A1:** Filtrar por tipo (meia/inteira/fidelidade) → sistema refina listagem. **A2:** Abrir detalhes de uma venda → exibe itens (assentos, valores, descontos, status). |
| UC006 | Gerar Relatório Automático Pós-Sessão | Sistema (Timer) | Ao fim da sessão, consolida automaticamente vendas/reservas e gera relatório. | Timer detecta fim da sessão → sistema consolida vendas/reservas → calcula totais/meia-entrada → gera relatório automático → registra execução. | **A1:** Sessão sem vendas → sistema gera relatório “zerado” → registra execução. **A2:** Falha ao consolidar (erro de dados) → sistema registra falha → agenda nova tentativa / notifica admin (conforme regra do projeto). |
| UC007 | Enviar Relatórios Obrigatórios à ANCINE | Sistema (ator principal), ANCINE (Sistema Externo) | Envia relatórios obrigatórios à ANCINE e registra retorno (status/protocolo). | Sistema prepara dados/arquivo → envia ao serviço da ANCINE → recebe status/protocolo → registra retorno para auditoria/controle. | **A1:** ANCINE rejeita envio (erro de validação) → sistema registra motivo → mantém pendente para correção/reenvio. |
| UC008 | Consultar Filmes e Sessões | Cliente, Cliente Fidelidade | Exibe filmes em cartaz e sessões disponíveis. | Cliente pesquisa/filtra filmes → sistema lista sessões/horários → cliente seleciona sessão → sistema exibe disponibilidade de assentos. | **A1:** Aplicar filtros (gênero, data, cinema/sala) → sistema atualiza lista.|
| UC009 | Realizar Reserva de Ingressos | Cliente, Cliente Fidelidade | Realiza reserva/compra de ingressos para uma sessão. | Seleciona sessão → sistema carrega mapa e verifica disponibilidade → cliente escolhe assentos → informa tipo de ingresso → confirma reserva/compra → sistema emite ingresso. | **A1:** Assento ficou indisponível durante seleção → sistema alerta → cliente escolhe outro. **A2:** Meia-entrada → aciona UC012 (validação e desconto). **A3:** Fidelidade → aciona UC013 (benefício). **A4:** Cliente cancela antes de confirmar → reserva não é criada. |
| UC010 | Verificar Disponibilidade de Assento | Cliente, Sistema | Mostra assentos livres/ocupados da sessão (tempo real). | Ao selecionar a sessão, sistema carrega mapa da sala → consulta ocupação atual → marca assentos disponíveis/ocupados → atualiza conforme seleção do cliente. | **A1:** Atualização em tempo real (outro usuário reservou) → sistema atualiza mapa e bloqueia assento ocupado. |
| UC011 | Emitir Ingresso (Digital/Impresso) | Sistema, Cliente | Gera o ingresso após confirmação da compra/reserva. | Compra/reserva confirmada → sistema gera identificador/QR → monta ingresso → disponibiliza (digital/impresso) → registra emissão. | **A1:** Reemissão (ex.: cliente perdeu acesso) → sistema valida reserva → reenvia/redisponibiliza ingresso.|
| UC012 | Validar Meia-Entrada | Cliente (e/ou Verificador Meia-Entrada) | Valida elegibilidade e aplica desconto de meia-entrada. | Cliente seleciona meia-entrada → informa categoria/documento → sistema valida regras → aplica desconto → registra. | **A1:** Documento inválido/não elegível → sistema nega meia → cliente escolhe inteira ou corrige dados.|
| UC013 | Aplicar Benefício Fidelidade | Cliente Fidelidade | Aplica regras do programa de fidelidade (ex.: melhores assentos por antecedência; ingresso grátis no mês). | Sistema identifica cliente fidelidade → valida regras/condições → calcula benefício → aplica no total/assentos → registra. | **A1:** Cliente não atende condição (ex.: sem antecedência mínima) → sistema não aplica benefício → segue com preço normal. **A2:** Ingresso grátis no mês → sistema zera valor conforme regra → registra uso do benefício. |
| UC014 | Registrar-se | Cliente, Administrador | Cria uma conta no sistema para permitir acesso às funções do usuário (cliente ou admin). | Seleciona “Registrar-se” → informa dados (nome, e-mail, senha e perfil) → sistema valida dados e duplicidade → cria conta → confirma cadastro. | **A1:** E-mail já cadastrado → sistema informa → sugere login/recuperação. **A2:** Senha fora do padrão → sistema pede ajuste → usuário corrige e reenviar. |
| UC015 | Realizar Login | Cliente, Administrador | Autentica o usuário e libera acesso às funcionalidades do sistema conforme perfil. | Seleciona “Login” → informa e-mail e senha → sistema valida credenciais → cria sessão → direciona para área do usuário (cliente ou admin). | **A1:** Credenciais inválidas → sistema informa → permite tentar novamente. **A2:** Usuário bloqueado/inativo → sistema impede login → orienta contato/admin (conforme regra). |

-----

# Projeto 1 - Diagrama de Classes

<p align="center">
  <img width="980" height="808" alt="image" src="https://github.com/user-attachments/assets/4a1c1869-d237-45a6-b654-104174699ce1" />
</p>

---

# Projeto 2 - Diagramas de Sequencia

Os diagramas de sequencia a seguir detalham as interacoes entre os objetos do sistema para cada caso de uso identificado no Diagrama de Casos de Uso.

---

## Modulo do Cliente

### Registrar-se

> Fluxo de criacao de conta de um novo cliente no sistema. O controlador `Registrar` valida os dados, cria a entidade `Cliente` e gera as credenciais de acesso (`Credencial`). Em caso de dados invalidos, retorna mensagem de erro ao cliente.

---

### Realizar Login

> Fluxo de autenticacao do cliente. O controlador `Login` busca a credencial pelo e-mail, valida senha e status da conta. Contempla tres cenarios: login bem-sucedido, credenciais invalidas e conta inativa.

---

### Consultar Filmes e Sessoes

> Fluxo de consulta do catalogo de filmes e sessoes disponiveis. O cliente consulta os filmes, seleciona um titulo e recebe a lista de sessoes com dados da sala (`Sala`) e do cinema (`Cinema`).

---

### Realizar Reserva de Ingressos

> Fluxo completo de reserva de ingressos. O cliente seleciona sessao e assentos, o sistema ocupa os assentos, calcula o valor total (com possivel meia-entrada e/ou beneficio fidelidade), processa o pagamento e, se autorizado, emite os ingressos digitais. Em caso de recusa do pagamento, os assentos sao liberados e a reserva cancelada.

---

### Validar Meia-Entrada

> Fluxo de validacao de elegibilidade para meia-entrada. O `VerificadorMeiaEntrada` solicita a validacao da reserva; o sistema obtem os dados do cliente e verifica a elegibilidade. Se elegivel, aplica o desconto; caso contrario, nega a meia-entrada.

---

### Aplicar Beneficio Fidelidade

> Fluxo de aplicacao do beneficio do programa de fidelidade. O `ClienteFidelidade` solicita o beneficio; o sistema obtem os dados de fidelidade do cliente e verifica se esta ativa. Se ativa, aplica o desconto conforme a categoria; caso contrario, retorna erro de fidelidade inativa.

---

### Emitir Ingresso

> Fluxo de emissao do ingresso apos reserva confirmada. O cliente solicita a emissao, o sistema busca o ingresso associado a reserva e o emite no formato escolhido: digital (QR Code) ou impresso.

---

## Modulo do Administrador

### Cadastrar Filme

> Fluxo de cadastro de filmes pelo administrador. O sistema valida os dados informados (titulo, classificacao, duracao) e cadastra o filme. Inclui tambem o subfluxo de atualizacao via catalogo ANCINE, em que o `ANCINEIntegracao` importa titulos e atualiza o catalogo local.

---

### Cadastrar Sala e Agendar Sessao

> Fluxo de criacao de salas e agendamento de sessoes. O administrador cadastra a sala no `Cinema`, que cria a entidade `Sala`. Em seguida, agenda a sessao: o sistema verifica disponibilidade, lista os assentos da sala e cria os registros `AssentoSessao` para cada assento, disponibilizando-os para reserva.

---

### Importar Titulos da ANCINE

> Fluxo de importacao de titulos via integracao com a ANCINE. O administrador inicia a importacao; o `ANCINEIntegracao` conecta-se ao sistema externo e envia a lista de titulos ao catalogo local (`Filme`). Para cada titulo importado, o sistema verifica se ja existe e cadastra ou atualiza conforme o caso.

---

### Gerar Relatorio Gerencial

> Fluxo de geracao de relatorio gerencial sob demanda. O administrador informa tipo e periodo; o sistema busca dados de sessoes e reservas, consolida os indicadores (periodo, renda total etc.) e exporta o relatorio no formato desejado.

---

### Consultar Historico de Vendas

> Fluxo de consulta ao historico de vendas. O administrador informa os filtros (periodo e sessao); o sistema obtem os dados da sessao, do pagamento e dos ingressos associados a reserva, consolidando o historico de vendas.

---

## Modulo do Sistema (Automatico)

### Gerar Relatorio Automatico Pos-Sessao

> Fluxo disparado automaticamente pelo `SistemaTimer` ao fim de cada sessao. A `Sessao` encerra o evento, gera o relatorio automatico e aciona `Relatorio` para consolidar os dados (total de ingressos, meia-entrada e renda total), registrando o relatorio pos-sessao.

---

### Enviar Relatorios Obrigatorios a ANCINE

> Fluxo de envio dos relatorios obrigatorios a ANCINE. O administrador solicita o envio; o `ANCINEIntegracao` consolida os dados de sessao, aciona `Relatorio` para gerar e enviar o relatorio a ANCINE, e por fim envia o relatorio obrigatorio registrando a conclusao do envio.