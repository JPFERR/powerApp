# Proposta técnica — Aplicação de rastreio de geradores elétricos

## Opinião sincera (visão de engenharia eletrotécnica)

Power Apps **é uma boa escolha para MVP** (versão inicial) se:
- a equipa já usa Microsoft 365;
- querem entregar algo rápido com pouco código;
- os utilizadores estão em ambiente empresarial (telemóvel/tablet/desktop internos).

Power Apps **não é ideal** se:
- esperam lógica muito complexa de despacho em tempo real;
- precisam de integrações industriais pesadas (SCADA/IoT em alto volume);
- querem controlo fino de arquitetura e custos a grande escala.

### Conclusão prática
Para o teu caso (inventário + movimentos + histórico + perfis de acesso), a melhor rota é:
1. **Power Apps + Dataverse** para arrancar rápido e com boa governança;
2. validar em piloto operacional;
3. só depois decidir se precisas de arquitetura híbrida (API própria + app dedicada).

---

## Arquitetura recomendada (MVP)
- **Power Apps (Canvas App):** interface de Admin e Utilizador.
- **Dataverse:** base de dados relacional com segurança por perfil.
- **Power Automate:** notificações, validações e alertas de manutenção.
- **Power BI (fase 2):** dashboards de utilização, disponibilidade e horas.

---

## Perfis de utilizador
- **Administrador**
  - cria/edita geradores;
  - valida movimentos;
  - consulta histórico e relatórios;
  - gere permissões.
- **Utilizador normal**
  - requisita/retira gerador;
  - move para “Em trabalho”;
  - regista início/fim de trabalho;
  - devolve gerador.

---

## Modelo de dados mínimo (Dataverse)

### Tabela `Geradores`
- `IdGerador` (PK)
- `CodigoPatrimonio` (único)
- `MarcaModelo`
- `Potencia_kVA`
- `EstadoAtual` (Disponível, Em trânsito, Em trabalho, Em manutenção)
- `LocalAtual`
- `DataUltimaManutencao`
- `HorasTotais`

### Tabela `MovimentosGerador`
- `IdMovimento` (PK)
- `IdGerador` (FK)
- `TipoMovimento` (Retirada, Transferência, Entrada em trabalho, Devolução)
- `Origem`
- `Destino`
- `Utilizador`
- `DataHoraMovimento`
- `Observacoes`

### Tabela `JornadasTrabalhoGerador`
- `IdJornada` (PK)
- `IdGerador` (FK)
- `DataHoraInicio`
- `DataHoraFim`
- `HorasTrabalho` (calculado)
- `ProjetoObra`
- `Responsavel`

### Tabela `Utilizadores`
- `IdUtilizador` (PK)
- `Nome`
- `Email`
- `Perfil` (Admin, Normal)
- `Ativo`

---

## Fluxo operacional recomendado
1. Admin regista gerador como **Disponível**.
2. Utilizador faz **retirada** (gera registo em `MovimentosGerador`).
3. Sistema muda para **Em trânsito** ou **Em trabalho**.
4. Ao iniciar uso, utilizador abre jornada (`DataHoraInicio`).
5. Ao terminar, fecha jornada (`DataHoraFim`) e calcula horas.
6. Na devolução, estado volta para **Disponível**.
7. Todos os eventos ficam historizados.

---

## Regras de negócio críticas
- Não permitir retirar gerador já “Em trabalho”.
- Não permitir fechar jornada sem hora de início.
- Bloquear sobreposição de jornadas para o mesmo gerador.
- Auditoria obrigatória (quem, quando, o quê).
- Alertas por horas acumuladas para manutenção preventiva.

---


## Posso fazer isto através do GitHub?
Sim, mas com uma distinção importante:

- **GitHub ajuda a gerir o projeto** (tarefas, versões, documentação, bugs, revisão de mudanças).
- **GitHub não substitui o runtime da Power Platform** (Power Apps, Dataverse, Power Automate).

### O que consegues fazer no GitHub
- Guardar documentação funcional e técnica.
- Criar backlog (Issues/Projects) com fases, responsáveis e prioridades.
- Versionar componentes exportados da solução (ficheiros de configuração, fluxos, etc.).
- Fazer revisão e aprovação de mudanças com Pull Requests.
- Automatizar pipelines (ex.: validação e promoção entre ambientes) via GitHub Actions.

### O que NÃO consegues fazer só no GitHub
- Criar/operar tabelas Dataverse em produção.
- Publicar e executar a app para utilizadores finais.
- Executar fluxos de Power Automate no ambiente da empresa.
- Aplicar permissões de segurança de utilizadores dentro do Dataverse.

### Abordagem recomendada (GitHub + Power Platform)
1. Construir a app e dados na Power Platform.
2. Usar GitHub para governação, histórico, revisão e pipelines.
3. Separar ambientes `Dev`, `Test` e `Prod` com promoção controlada.

**Resumo:** consegues gerir muito bem o projeto no GitHub, mas a aplicação em si deve viver no ecossistema Power Platform.

---

## Como proceder passo a passo (execução prática)

## Passo 0 — Preparação (1 dia)
1. Confirmar licenças: Power Apps, Dataverse, Power Automate.
2. Definir responsável funcional (operações) e técnico (app).
3. Recolher lista inicial de geradores (Excel com código, kVA, estado, local).

**Entregável:** checklist de acessos + ficheiro base de ativos.

## Passo 1 — Criar ambiente e base de dados (1–2 dias)
1. Criar ambiente no Power Platform (ex.: `Geradores-Prod` e `Geradores-Test`).
2. Criar tabelas Dataverse (`Geradores`, `MovimentosGerador`, `JornadasTrabalhoGerador`, `Utilizadores`).
3. Configurar colunas obrigatórias e listas de opções (EstadoAtual, TipoMovimento, Perfil).
4. Definir relações 1:N:
   - `Geradores` → `MovimentosGerador`
   - `Geradores` → `JornadasTrabalhoGerador`

**Entregável:** modelo de dados funcional e validado.

## Passo 2 — Segurança e perfis (1 dia)
1. Criar roles de segurança:
   - `AdminGeradores`
   - `OperadorGeradores`
2. Admin com CRUD completo.
3. Operador com leitura de geradores e criação de movimentos/jornadas.
4. Restringir edição de registos fechados (jornadas terminadas).

**Entregável:** matriz de permissões aplicada.

## Passo 3 — Construir a app (3–5 dias)
1. Criar Canvas App com 5 ecrãs mínimos:
   - Login/Perfil
   - Lista de Geradores
   - Detalhe do Gerador
   - Novo Movimento
   - Jornada (Iniciar/Terminar)
2. Botões principais no detalhe:
   - `Retirar`
   - `Iniciar Trabalho`
   - `Terminar Trabalho`
   - `Devolver`
3. Em cada ação, gravar movimento + atualizar estado.
4. Mostrar histórico do gerador no mesmo ecrã.

**Entregável:** MVP navegável para testes.

## Passo 4 — Regras automáticas (1–2 dias)
1. Criar validação para bloquear transições inválidas de estado.
2. Calcular `HorasTrabalho` ao fechar jornada.
3. Somar horas em `HorasTotais` no gerador.
4. Criar fluxo Power Automate de alerta:
   - quando `HorasTotais` > limiar (ex.: 250h), notificar manutenção.

**Entregável:** lógica crítica automatizada.

## Passo 5 — Carga inicial e piloto (2–3 dias)
1. Importar geradores iniciais via Dataflow/Excel.
2. Treinar 1 admin + 3 operadores.
3. Executar piloto real durante 1 semana.
4. Recolher falhas e ajustar UX/regras.

**Entregável:** versão pronta para rollout interno.

## Passo 6 — Operação e melhoria contínua (contínuo)
1. Criar dashboard Power BI:
   - disponibilidade por dia;
   - horas por obra;
   - taxa de utilização;
   - alertas de manutenção.
2. Rever mensalmente regras e campos obrigatórios.
3. Definir roadmap v2 (QR code, geolocalização, assinatura digital, anexos de checklist).

**Entregável:** governança e evolução controlada.

---

## O que eu faria já esta semana (plano curto)
- Dia 1: ambiente + tabelas + campos.
- Dia 2: permissões + carga de 10 geradores de exemplo.
- Dia 3: ecrãs principais e ações de movimento.
- Dia 4: jornadas e cálculo de horas.
- Dia 5: testes com utilizadores e correções.

Se completares isto, tens um **MVP funcional em 5 dias úteis**.

---

## Opinião crítica final
- Se nunca trabalhaste com Power Apps, a curva de aprendizagem é aceitável para este tipo de app.
- O maior risco não é a ferramenta; é começar sem processo operacional definido.
- Se definires estados, responsabilidades e validações logo no início, a solução funciona bem.
- Se no futuro precisares de telemetria pesada/tempo real, evoluis para arquitetura mista sem perder o trabalho feito.
