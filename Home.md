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

---

---
# Projeto 3 - Diagramas de Atividade

Os diagramas de atividade a seguir modelam o fluxo de controle de cada caso de uso identificado no Diagrama de Casos de Uso.

---

### UC001 – Manter Sessões e Salas

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNptUL1OwzAQ3nmKG1upFTtDUZq_dmEJE1aGa-yoV9kx2A4MDQ-DGJh4irwYzqUChno63fdz3-dW27fmiC7AY3YD8VULse_G74ZsvYT1egOJSBrlPToYP5xCQGmoq5mbMGF7Tsav8dPev_NyOy2HUjnVNRRVFWocIBUpSvTBxc0t5JJCHHyE6uuieDFaDpBd1c3oHbSkjVqxzwqO1sWEMTc7ppxt7pTxnJ9T27WaggWpftlge9Zf0uccpCIzQCEq8kEZhIO2L70inIivaFQXLkcKNi5FMv0J4Kn3AUGitH7Gy38hZucHbrUT1eTkQMFzf9DU_JWahTsWPi1EQaZe_gAAk4br" alt="Diagrama de Atividade – Manter Sessões e Salas">
</p>

---

### UC002 – Manter Filmes

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNplkE1uwyAQhfc9xSyTRa7Qivgn8Saq5K6KvCCGJCMBE2HkSIl7mKqLrnoKX6wYGtVVWT0N37z34KDp0p6E8_CSP0A49YJXdvxqkZolrFaPwDjbO3TQCj--azoSSAUH1EZ1TdxgEVvf2Pg5ftDTWxyup-GQORRugIw_O6Vse1IOpJDUgSSw1FPyaWYbhUQ_reQ8qV_-H1pZ4bGf4ILf9ZzKYq_ylkeHPpTHIH765eky6iLq1wUv0TTLOCpjwi68Z4ANr7HzyggQZ7JehJ8w5-CI9u6Z8jbRZsuZNGihJefwqFL_BGxnmSmgRjNAxWuhp-4Bxi5E4B41Xv8-pkodvwFy-oXp" alt="Diagrama de Atividade – Manter Filmes">
</p>

---

### UC003 – Importar Títulos da ANCINE

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpNkL1uwjAQx_c-xY0glRfoQJXwmYWhYSJiuMYHWLJz1HZSqaQPU3Vg4inyYj0cKsVT5P_XLz4Y_ixP6AJs508gJx8VWdXdSs37MUwmU0iKRFldgWejSx0QtD2zC9hdu1_ex0wSjWmRax_IIpRc-dqI1ZNrdHdlSDazbLPo3Wl0zy75v6i0P7NsNmRev6Nldre0GxloYV680VGKHTo4oDlh3zKPLQuBPbCzouGdstcWUVtetlQFUSpu0MonPdqXsT3XtoV0cNHP7UbFUtv9eMARnSvBKOmdHBA0aLSSYiNYCIogdLdQG_b9_CrOrwfcBBhqCX3d_0EbS16goMTQ_Rg-Pl5xHWPZIOYoPqPiF1AY8BlkLtRe6j5qrIIwKOqzWczu_gAsa5ZG" alt="Diagrama de Atividade – Importar Títulos da ANCINE">
</p>

---

### UC004 – Gerar Relatórios Gerenciais

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpNkM1OAjEUhfc-xV1KAi_AQgMzw3-MyRgXNrO4TAvUtL3YzggRfBjjmpWPMC9maQeliyY9Pef0u10p2pUbtBU8pTfgV37LpqY5lZKKDvR6dzBguVDCnw1aWElVWXJ92ArbnIhT9yxp0QWHCv0unGu-qQhVg5Afsly6SmiEZe1KBI6cHHCCjZebHyvL1j4M9uQwab6i6f4z6MlZPz742iOkLNvLpbSghXG4Frrvn9TRHlvS0JKxAdfSAL7WrsILdnRkcayr7lzqI4xYgqqslZ9SGi5LX2lFGxmFyJiNhfXXVigM5C34ONxODtl-S7ZC23JPrrinF-7_LBiEyp-KK3MAmbXs7vLtsCKrsSJ4TEdANST5cwzNwsPzvw9eezxA-1bL9xZtHhwLlkq3JeMJlPzwE3DaGUXIo2kaTC-3bCR10QnSIkq_nYurJw" alt="Diagrama de Atividade – Gerar Relatórios Gerenciais">
</p>

---

### UC005 – Consultar Histórico de Vendas

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpVkD1uwzAMhfeegmMCOBfI0MKJ46BLF3eK4YG26YaAfgJJdgvEPU3nniIXKy0bbapFEPn0-D12yr43Z3QBXrMHkFOsymdz-27YVmvYbB4hlXdnnUYHHavgrIeWoO59g1X8kUbZrizYB9IISm6EgUyLHggceXID-lm8i-L9NZ-sxPJiHQS-2KfP2N5P7bFgPUJWFqRIOAzOki1oYkyATSB2CLYXoJYUt9jS7J5F98MviqOOzUL0RnoWHaIov6a1YydZAqozxVC9Xrj_0bzcvuwIeazkf3zH8vDB9Z3DFtB7MsH6BAZUVoIn0vSNnWqyCYEI_bKHY4Q4rcqcdbW-856nnX4AMPKBeQ" alt="Diagrama de Atividade – Consultar Histórico de Vendas">
</p>

---

### UC006 – Gerar Relatório Automático Pós-Sessão

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNplULtSw0AM7PkKlUnhX4BJnDiPgoKk4iaFuJMTzfh8zN05MCR8DENBRcUn-MeQzx7IgCqNtLvaVVm5J31AH2E7uwKpzUit6vZTs9uNIcuuYaK2bMmDoUg6IpRswSAECqF9d7tEmiTkVOWuDq5igx6OVBsMQOApkD9K-5c0TaT89ENqP2QHD2Sz0GgyMrl5Tci8Q55vZXuGmbqjPYfo5UaJ1QF7sVkSm6vJvrvroXZHhEh1xMjSkQwil6xlhcZy3bPmiXU_UgXb3fji1obtGYrTpvcLjy6EhodMg6niwtRCLagz5KnC2H55dvAiAzMkLX41lyrHSjeVgKOLyN2HLDFmYlUIQ5pl8rX6r4pNdLZ9i6wH6UVCri-eQs-km_TKHrHqEalf93m_AWGmpKw" alt="Diagrama de Atividade – Gerar Relatório Automático Pós-Sessão">
</p>

---

### UC007 – Enviar Relatórios Obrigatórios à ANCINE

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpNkD1Sw0AMRntOoTIpcgUYxz9JClxgqnhSCFsJYmzLyGtTxJyGgoqKI_hiKGsKb7e7T5-edK7ko3hFdfAc3YGdbJUfmumnYDmtYbO5hyDPuHNUI7RKLSpCiaV0QID63vMgUAooVeimX7UqnxL40m0eNwOjAgp0pANP3wJBGh7SeMa2Hguv8xtgQewQyIrk4dMT4Y0Y0-lLRojyJ7qYi1piLc63Rmv9RhZsxJwZ-cw4f8TGkS7MoJBaoKWmJPuZ4djDyTUUVb6w2lRK5KX_BRIvkHE9QrB4mI2Oqzzh-rReqHpyZ6YFvVj7zqHrb8tqVZwUUpkzmUlzZq1xob3zJvvFiEpOtDHj286xL9mujDO99_TxD-1Wkbc" alt="Diagrama de Atividade – Enviar Relatórios Obrigatórios à ANCINE">
</p>

---

### UC008 – Consultar Filmes e Sessões

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpFjzFuwzAMRfeegmMCJBfo0MCxYyBLFmeq4IGxmJaBLLmmjBaNe5psBTr2BL5YFdlJBU76n-9_Ho17r16x9bDPHiC8Yqa2dvip2JVzWC6fIFGpYbKeoCF561gQjmxqkjL6k2han5PGcIXtVfOtk9VXVNdXtS-47iFVBRkKXPvveoSX4dtS6xag0SO4DgQNjuQ0kjNVsHiqEdB3aPgTwYQPBE1TDyAQEhl-b5XG0N1wcT2MR2URtblfIrcm4-bFBZrQCfUUvYn-_B5NH3wg0CyNs3xgwxpDfBgUCUA3Bedx7Xmmcq7L-R8slnEz" alt="Diagrama de Atividade – Consultar Filmes e Sessões">
</p>

---

### UC009 – Realizar Reserva de Ingressos

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpdUrtug0AQ7PMVW9oFUuz0iTA2Nn5EkeykMKI4wWKfdHDojjiFydekSJWv8I9l2XMICdXqdmZnZpdc6bf0KEwNu-kN0LcdxFF5-UqlTobgeffgx4GSWNYIFhXSeymosvbyoRNm-AybxFtpaywEpMIYPAgoRCUgQxDWEl1bh54wOuiGok21OnYoBwoYND377hEyaStNrk6oHt4ZMW0RzSOZaGDWSQuFpiYHbrabNXOCPdZWFg2EFDPXphAGalnp1qgsD4aCXT2EzJufd_-6VwNzHrVBKTzSMiITDSzi5-B2NAYPXoSSGY3m_sz1kx4vlBm2iAwbiJh1Ryy_UpK2BxMsMecbwC-wT48onTSkuIyfjKYlHV6lgVQXUBm8fGoo22TKURYcZHUOdJlLDkw50JzENUnk-lwve_Wqt-L9aBCHsiCPVy5duUxRtbGGPTSvdt3dg_4Dqoz4YTlDaxbZcOwRjZwVsib70Z_1bxi0H7NuMvwGgH3TlA" alt="Diagrama de Atividade – Realizar Reserva de Ingressos">
</p>

---

### UC010 – Verificar Disponibilidade de Assento

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpVUD1OwzAU3jnFG9shVwA1fy0DMIQJK8PDMWDJzgt2XBCEwyAGxMApcjFe7aiAJ8v-_u8MPckHdCNclyfAp1mJ837-lpraNWTZKWxEYbTqRwVeGcXvPfLN-_mD2sjYRFguGu1HZREkOqfuESwOCB2D0WBC5hFZiIJ6H8yIDkiGAedP1gIcAxroyAN6z37kE6mIpFJcoGPl4ydIsgSd9gNx3L0yQCHJdUuuMhIrUT3rW-1SHCSQqU3CVBFTv16F0REEH-Z3pwmc8srtWXBxgy44PEyAcYQY-OwtKtQHhanRdoLtcYLYRb8sGygL_DocZNEk32303Ync0GNQv7UYIucvm_0rsktF_thdsv8ENytRa9uufwC5Kpc-" alt="Diagrama de Atividade – Verificar Disponibilidade de Assento">
</p>

---

### UC011 – Emitir Ingresso

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpNUEtOwzAQ3XOKWbaLXgHU5tOmFUikFQusLEzstCMlnsgJBZFwGMSaU_RiTOx-4tXI7zNvXlHSR36QtoVdeAf8thORmNNfjpRNYTa7h3m3w5pAadAVNs3plx6-HXM-wP0THeUV6WEhAqpqK4HewepGW0ZzMgXaSiqZjYSpvqkC8SJLVNJeNfoTm1abVntJ4KKEXXqGj6efgX9OEvokziri-AXxNgvaWgJJkJd4c4qc0-tExFhl05F8i1UPsVhqy1JUrMACc6mIjeA5hYDU2WLhLGI3x25eikcy7aAze76gIU9cOnDVxUOe9tLbyq0LcY-tLHtIRIhNTQbfsMSvkQcoT8lGqoS7HbAe1iIyR2R6Lblt9P_cgGcnbvNGpHrPPQ4XXcr2-Nrjbt74Rv4B9JOmCg" alt="Diagrama de Atividade – Emitir Ingresso">
</p>

---

### UC012 – Validar Meia-Entrada

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNptkLFSwlAQRXu_YksoMmNjqwOEAI2FWJlJsb4scZ0ky-yLWBA_xrGw4ivyY25eACl41Zuds_fevZtSPt0bagPP8Q3YW4_SVd0dHEs2hii6h0k6K5nqhsBTSTavESpijGymmGMW1iaBndruRrRCBYcNFaKMQJCL-6gMl4GdBnaWrtk3VCHssOQcQalQ9JATmE_Br9xPcxp2ZmEn3scnKdh13wYIDHh32FH58BXYuGfbx-5HWpifXWoqrgWfB-FkfzoyJ0_vCE5UuWAFiyD-KJwE4TVXLUwvBoPT4tyTbBuErShwXSh5L_ZpiPV4_iI4vozShKtsfJE4CC_TybZkZw1aEif9pdbI3W0QdP8lLoPKKn2yqrzdo8cau19LMyCrwegP84qbjg" alt="Diagrama de Atividade – Validar Meia-Entrada">
</p>

---

### UC013 – Aplicar Benefício Fidelidade

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpdkc1Og0AQx-8-xRzbQ19B0--SGGOk8dANhykMOAnskl2qh-K7aDw0MfHoE-yLOSxEiVyYLL__xyx5aV7SJ7QN7FdXIE88UZH2XymbZAqz2TXMVcyuoQqBM9IN55wipCXLTJDLWckZZpQE9TxIFuoRu1MLlgqLDghSozP2F_9NDjIDtTXyocJetQiq5Xk5uGJDOiPwb26su3kN8LKD2zv_YVpYqe4NWJdSysKRNOV994Cugu9a3VvjHBUntuJXSTj5iwFtbIVlT64DeZioDVfJdJQTc9XC5rzn2oBU-ksY2mwCFenCknMGCuvfG3biDZX_dC1s1YGsVHvG0thucx7QZCSPqZRGYRNZP-UaM-zSUFrrxojNTt3yMRhhGoJ-QRklC-vhKrdhkUg9UCF_rROchBbq_93sejDMUb_9DzsCsQo" alt="Diagrama de Atividade – Aplicar Benefício Fidelidade">
</p>

---

### UC014 – Registrar-se

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNpNkD1ug0AQhfucYkpbMhdIkcj_P0UUhaTJysVoGfBYsGMNkBR2DmOlSJVTcLEsC7GgQcD39nu8NJdPe0Ct4HVxB_6KR2brml_Lsh9DFD3A1MSUk392qPBCGZeVokYl7QM_DdDMPCuRswdSSDCR8h6cFDQBigrkfAIluQMCwYk05byLzkJ0fl4GBo7NFSwm2J6fyONXYOYtc4m5uMDCxN5NBQK7VNTfk_qUs2Uv7MsswolLE9cZKSvkkrEDqUHJ1l6NzU_zLZAQWHEVdqFlCL2PzIqL_XhgffLsBVbnOHTHipwPosAJE_Wf-oarAbu-VSylbVb52LH2b1plmKBTroNyY97Kurkqi6-jyhn5gdoZP7jnNoFbDTxhie1NY5Vx-C_bENiZubiU_UT6v6i0xete17G77r__AAVtpOY" alt="Diagrama de Atividade – Registrar-se">
</p>

---

### UC015 – Realizar Login

<p align="center">
  <img src="https://kroki.io/mermaid/svg/eNp1ks1OwzAMx-88hY_ssCNX0NZ9f4EoJ6IessbbLDUNJO1AWnmYiTNP0RfDSTdWgeglaf3z3_bf3WTmLd1JW8DT4Ar4ia_FNK-_UjJJB7rdW-iJGDPk91xaWJgt5UkAeyHaZ3pjrOYYdrWkDBAc5jvZQP0ARSImV6CWsJcZKQmpRYV5SpJcw0WBGxyiSwD29dHD7u4jIAOPVKv601Qw5KqsoTEvuHBq-FDGgkIo_KeC9vIkPAzCo8MNmBK0l70QQPmvGqNQIyZdwVj0M_NaIuuXrqyPlg0JzDgoTsTwndZkgXtwcovaF1-HjDM4CeBU3Ftq9VkYPjVIpc9GTgP3fC1GpJNOq49m1lnLYWuNr_PHvlmzi5ZPYYa5iCxxnkPnWAtk6YenVKrTeuYhb3F4QLvh1SnzM-vJkEUQizI_AVawFI-oyJ7_hhdpJTCO0qemDZW0Ent-Sl699eupYPVvesuOZWNHuK-a-zc3KtlG" alt="Diagrama de Atividade – Realizar Login">
</p>

---

##Diagrama de atividades

<img width="1063" height="1058" alt="image" src="https://github.com/user-attachments/assets/94c1873e-485c-436b-b044-a10d47ab2361" />
<img width="866" height="1119" alt="image" src="https://github.com/user-attachments/assets/06cb2f03-9bf5-4585-9105-c7a78240a446" />
<img width="1023" height="1102" alt="image" src="https://github.com/user-attachments/assets/832ea11d-d08e-4c7d-a94a-513323f513fa" />


