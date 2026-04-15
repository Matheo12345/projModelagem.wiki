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
| UC015 | Realizar Login | Cliente, Administrador | Autentica o usuário e libera acesso às funcionalidades do sistema conforme perfil. | Seleciona “Login” → informa e-mail e senha → sistema valida credenciais → cria sessão → direciona para área do usuário (cliente ou admin). | **A1:** Credenciais inválidas → sistema informa. **A2:** Após 5 tentativas inválidas → sistema bloqueia o usuário → impede novo login → exibe mensagem de bloqueio → orienta contato/admin. |

-----

# Projeto 1 - Diagrama de Classes

<p align="center">
  <img width="980" alt="image" src="https://github.com/user-attachments/assets/4a1c1869-d237-45a6-b654-104174699ce1" />
</p>

---

# Projeto 2 - Diagramas de Sequência

Os diagramas de sequencia a seguir detalham as interações entre os objetos do sistema para cada caso de uso identificado no Diagrama de Casos de Uso.

---


### UC014 – Registrar-se


<img width="2354" alt="image" src="https://github.com/user-attachments/assets/69d2c6d2-3b77-4245-bd76-b783b6bf6b19" />


---

### UC015 – Realizar Login


<img width="1886" alt="image" src="https://github.com/user-attachments/assets/8721cbe6-0617-4aee-9875-3fa202261385" />


---

### UC008 – Consultar Filmes e Sessões



<img width="3090" alt="image" src="https://github.com/user-attachments/assets/0eff50ff-facb-49cb-a814-bf3fece70935" />


---

### UC009 – Realizar Reserva de Ingressos



<img width="2976" alt="image" src="https://github.com/user-attachments/assets/2f7acb80-c57b-419a-9b14-e9019e1c57c4" />


---

### UC012 – Validar Meia-Entrada



<img width="2206" alt="image" src="https://github.com/user-attachments/assets/c700cca2-e81a-42ea-998b-5c9f4ef179a0" />


---

### UC013: Aplicar Benefício Fidelidade



<img width="2188" alt="image" src="https://github.com/user-attachments/assets/7dab4ce1-739f-4f55-87ae-5dbb479ede4f" />


---

### UC011 – Emitir Ingresso (Digital/Impresso)



<img width="1824" alt="image" src="https://github.com/user-attachments/assets/9226bb50-f030-4cf7-9e6a-a5005607b4d3" />

---

### UC002 – Cadastrar Filme (Digital/Impresso)


<img width="1734" alt="image" src="https://github.com/user-attachments/assets/c11c9043-e738-4f56-9a6c-eae56952be9f" />

---

### UC001 - Manter Sessões e Salas (Cadastrar Sala e Agendar Sessão)

<img width="3224" alt="image" src="https://github.com/user-attachments/assets/277fc82c-4e3d-4de4-a8ee-da6b2237d0bd" />

---

### UC004 - Gerar Relatório Gerencial

<img width="2312" alt="image" src="https://github.com/user-attachments/assets/057c1e26-0abd-4ccb-9b40-a0ece1b02313" />

---

### UC005 - Consultar Histórico de Vendas

<img width="2804" alt="image" src="https://github.com/user-attachments/assets/d32c4f27-1bea-4726-953c-f45d58169c47" />

---

### UC006 - Gerar Relatório Automático Pós-Sessão

<img width="2174" alt="image" src="https://github.com/user-attachments/assets/25d628d8-942e-403f-a2cc-f067ff61ebe7" />

---

### UC007 - Enviar Relatórios Obrigatórios à ANCINE

<img width="2038" alt="image" src="https://github.com/user-attachments/assets/6314739c-a016-46a4-a238-b475c3d18325" />

---

### UC003 – Importar títulos da ANCINE

<img width="2537" alt="mermaid-diagram-2026-03-18-215830" src="https://github.com/user-attachments/assets/93496686-b9d1-4901-8532-976af9ccde09" />


---

### UC010 – Verificar disponibilidade do assento 
---

<img width="3580" alt="image" src="https://github.com/user-attachments/assets/f5457fec-c634-41f7-b3f4-eed68706d5df" />


# Projeto 1 - Diagrama de Estados

## 1. Reserva

<img width="301" height="437" alt="image" src="https://github.com/user-attachments/assets/dc2a6912-8439-4b74-b891-71d40bb1ea75" />


## 2. Sessão

<img width="587" height="582" alt="image" src="https://github.com/user-attachments/assets/299d95f2-6d88-4aa3-9520-7928d18f96cc" />

## 3. Assento da Sessão

<img width="320" height="541" alt="image" src="https://github.com/user-attachments/assets/6110bd39-e8b6-4410-aa70-31c85a46bb66" />

## 4. Ingresso

<img width="215" height="425" alt="image" src="https://github.com/user-attachments/assets/dcd12a3d-646c-4fc7-87a7-24851a8cc8cc" />

## 5. Relatório

<img width="316" height="420" alt="image" src="https://github.com/user-attachments/assets/a7410fe1-7059-4f73-9e2f-d7c7e19698a1" />

## 6. Usuário / Credencial

<img width="519" height="361" alt="image" src="https://github.com/user-attachments/assets/a807cfc5-2ed4-49a9-a33b-115cde23666a" />

