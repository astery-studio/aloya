<div align="center">

  <h1>Aloya</h1>

  <p>
    Aplicativo de acompanhamento menstrual e autoconhecimento
  </p>

  <p>
    <strong>Astery Studio</strong><br>
    Programação para Dispositivos Móveis — 2026.2
  </p>

  <p>
    <a href="#descrição-do-projeto">Sobre o projeto</a> &nbsp;·&nbsp;
    <a href="#api-rest">Backend</a> &nbsp;·&nbsp;
    <a href="#aplicação-mobile">Frontend</a> &nbsp;·&nbsp;
    <a href="#organização-git">Git</a> &nbsp;·&nbsp;
    <a href="#contribuições-individuais">Contribuições</a>
  </p>

</div>

---

## 01. Identificação da equipe

<table width="100%">
  <tr>
    <th width="280" align="left">Campo</th>
    <th width="620" align="left">Informação</th>
  </tr>
  <tr>
    <td>Disciplina</td>
    <td>Programação para Dispositivos Móveis</td>
  </tr>
  <tr>
    <td>Período</td>
    <td>2026.2</td>
  </tr>
  <tr>
    <td>Projeto</td>
    <td>Aloya</td>
  </tr>
  <tr>
    <td>Equipe</td>
    <td>Aloya</td>
  </tr>
</table>

### Integrantes

<table width="100%">
  <tr>
    <th width="280" align="left">Integrante</th>
    <th width="620" align="left">Identificação acadêmica</th>
  </tr>
  <tr>
    <td>
      <strong>Carla Cristina Sousa Araújo</strong><br>
      <sub>Product Owner</sub>
    </td>
    <td>
      Matrícula: 571600<br>
      Turma: T01A — Tarde<br>
      GitHub: <a href="https://github.com/CarlaCristinaSA">@CarlaCristinaSA</a>
    </td>
  </tr>
  <tr>
    <td>
      <strong>Kaylanne de Jesus Sousa Sátiro</strong><br>
      <sub>UI/UX Designer</sub>
    </td>
    <td>
      Matrícula: 567741<br>
      Turma: T01A — Tarde<br>
      GitHub: <a href="https://github.com/kaylannesatiro">@kaylannesatiro</a>
    </td>
  </tr>
</table>

<a id="descrição-do-projeto"></a>

## 02. Descrição do projeto

O **Aloya** é um aplicativo de acompanhamento menstrual e autoconhecimento. Foi pensado para pessoas que menstruam, independentemente da identidade de gênero, e para pessoas de confiança que elas convidem para sua Rede de Apoio.

O objetivo é reunir datas da menstruação, anotações do dia a dia, estimativas das fases do ciclo, rotina de anticoncepcionais, notificações e compartilhamento pela Rede de Apoio em um só lugar.

Por exemplo, uma pessoa pode registrar o início da menstruação pelo celular, anotar cólicas ou mudanças de humor no Diário e consultar o calendário e o histórico para observar se essas experiências se repetem. Se quiser compartilhar parte do acompanhamento, pode convidar alguém e escolher as informações que essa pessoa poderá consultar.

---

<a id="api-rest"></a>

## 03. API REST

### 3.1. Tecnologias

<table width="100%">
  <tr>
    <th width="280" align="left">Tecnologia</th>
    <th width="620" align="left">Finalidade</th>
  </tr>
  <tr>
    <td>JavaScript e Node.js 22</td>
    <td>Desenvolvimento do backend</td>
  </tr>
  <tr>
    <td>Express 5</td>
    <td>Implementação da API REST</td>
  </tr>
  <tr>
    <td>Prisma 7</td>
    <td>Mapeamento e gerenciamento dos dados</td>
  </tr>
  <tr>
    <td>SQLite com <code>better-sqlite3</code></td>
    <td>Persistência dos dados</td>
  </tr>
</table>

A comunicação com a API utiliza JSON. As rotas protegidas exigem autenticação por meio do cabeçalho `Authorization: Bearer <token>`.

### 3.2. Instalação e execução

**Pré-requisito:** Node.js 22.

**Etapa 1 — Instalação das dependências**

```bash
cd backend
npm ci
```

**Etapa 2 — Configuração do ambiente**

Copie o arquivo `backend/.env.example` para `backend/.env` e configure as seguintes variáveis:

<table width="100%">
  <tr>
    <th width="280" align="left">Variável</th>
    <th width="620" align="left">Descrição</th>
  </tr>
  <tr>
    <td><code>PORT</code></td>
    <td>Porta HTTP utilizada pela API</td>
  </tr>
  <tr>
    <td><code>DATABASE_URL</code></td>
    <td>Configuração da conexão com o banco de dados</td>
  </tr>
  <tr>
    <td><code>JWT_SECRET</code></td>
    <td>Chave utilizada na autenticação</td>
  </tr>
  <tr>
    <td><code>JWT_EXPIRES_IN</code></td>
    <td>Duração das sessões autenticadas</td>
  </tr>
  <tr>
    <td><code>PARENTAL_CONSENT_BASE_URL</code></td>
    <td>Endereço utilizado nos links de consentimento parental</td>
  </tr>
  <tr>
    <td><code>PASSWORD_RESET_BASE_URL</code></td>
    <td>Endereço utilizado nos links de recuperação de senha</td>
  </tr>
  <tr>
    <td><code>SUPPORT_INVITATION_BASE_URL</code></td>
    <td>Endereço utilizado nos convites da Rede de Apoio</td>
  </tr>
  <tr>
    <td><code>SMTP_*</code></td>
    <td>Configuração para testar o envio de e-mails</td>
  </tr>
</table>

**Etapa 3 — Inicialização do ambiente**

```bash
npm run db:prepare
npm run dev
```

A API estará disponível em `http://localhost:3000`.

<details>
  <summary><strong>Observação para ambientes Windows</strong></summary>

  Caso o Prisma apresente problemas ao criar o banco SQLite, crie o arquivo vazio `backend/prisma/aloya-dev.db`, se ainda não existir, e execute novamente `npm run db:prepare`.

</details>

<sub>
  <strong>Referências:</strong>
  <a href="backend/.env.example">Exemplo de configuração</a> ·
  <a href="backend/package.json">Comandos do backend</a>
</sub>

### 3.3. Entidades

<table width="100%">
  <tr>
    <th width="280" align="left">Entidades</th>
    <th width="620" align="left">Atributos principais</th>
  </tr>
  <tr>
    <td><code>Usuario</code></td>
    <td>Nome, nascimento, e-mail, papel, status da conta, preferências e parâmetros do ciclo</td>
  </tr>
  <tr>
    <td><code>ConfirmacaoEmail</code></td>
    <td>Token, status, validade e data de utilização da confirmação</td>
  </tr>
  <tr>
    <td><code>ConsentimentoParental</code></td>
    <td>Responsável legal, token, status, validade e data da resposta</td>
  </tr>
  <tr>
    <td><code>Sessao</code></td>
    <td>Token, dispositivo, validade e data de revogação da sessão</td>
  </tr>
  <tr>
    <td><code>RecuperacaoSenha</code></td>
    <td>Token, validade, status e data de utilização do link</td>
  </tr>
  <tr>
    <td><code>RegistroCiclo</code></td>
    <td>Datas, durações, classificação e indicação de ciclo inicial</td>
  </tr>
  <tr>
    <td><code>SincronizacaoMenstrual</code></td>
    <td>Chave, solicitação, resultado e data da sincronização</td>
  </tr>
  <tr>
    <td><code>DiaMenstruacao</code></td>
    <td>Data menstrual e status de sincronização</td>
  </tr>
  <tr>
    <td><code>Previsao</code></td>
    <td>Fases, janela fértil, duração prevista e nível de confiança</td>
  </tr>
  <tr>
    <td><code>MacrocategoriaDiario</code></td>
    <td>Nome, ordem e indicação de conteúdo sensível</td>
  </tr>
  <tr>
    <td><code>CategoriaDiario</code></td>
    <td>Macrocategoria, nome, ordem, tipo de valor e sensibilidade</td>
  </tr>
  <tr>
    <td><code>OpcaoDiario</code></td>
    <td>Categoria, grupo, nome e ordem da opção</td>
  </tr>
  <tr>
    <td><code>ConfiguracaoDiario</code></td>
    <td>Pessoa usuária, versão e datas da configuração</td>
  </tr>
  <tr>
    <td><code>PreferenciaMacrocategoriaDiario</code></td>
    <td>Pessoa usuária, macrocategoria e estado de ativação</td>
  </tr>
  <tr>
    <td><code>PreferenciaCategoriaDiario</code></td>
    <td>Pessoa usuária, categoria e estado de ativação</td>
  </tr>
  <tr>
    <td><code>RegistroDiario</code></td>
    <td>Data, sintomas, anotação, temperatura, fase e realização do check-in</td>
  </tr>
  <tr>
    <td><code>RegistroDiarioCategoria</code></td>
    <td>Categoria, nomes históricos e valores registrados</td>
  </tr>
  <tr>
    <td><code>RegistroDiarioOpcao</code></td>
    <td>Opção, grupo e nome histórico selecionado</td>
  </tr>
  <tr>
    <td><code>MedicaoTemperaturaBasal</code></td>
    <td>Valor, unidade, precisão, interferência e estado de utilização</td>
  </tr>
  <tr>
    <td><code>AnaliseTermicaCiclo</code></td>
    <td>Algoritmo, versão, estado, configuração, evidências e período avaliado</td>
  </tr>
  <tr>
    <td><code>Anticoncepcional</code></td>
    <td>Nome, tipo, frequência, horários, validade, alerta e estado de ativação</td>
  </tr>
  <tr>
    <td><code>UsoAnticoncepcional</code></td>
    <td>Data, horário programado, confirmação, status e indicação de atraso</td>
  </tr>
  <tr>
    <td><code>CategoriaPermissao</code></td>
    <td>Nome normalizado e conjunto de dados visíveis</td>
  </tr>
  <tr>
    <td><code>VinculoRedeApoio</code></td>
    <td>Titular, contato, convite, permissões, aparência, status e validade</td>
  </tr>
  <tr>
    <td><code>PreferenciaNotificacao</code></td>
    <td>Eventos ativos, horário do Diário, antecedências e ajustes individuais</td>
  </tr>
  <tr>
    <td><code>Notificacao</code></td>
    <td>Origem, evento, agendamento, disparo, intensidade e status de envio</td>
  </tr>
  <tr>
    <td><code>DispositivoPush</code></td>
    <td>Instalação, token, plataforma, fuso, vínculo e invalidação</td>
  </tr>
  <tr>
    <td><code>EntregaPush</code></td>
    <td>Dispositivo, status, tentativas, ticket, aceite e erro</td>
  </tr>
  <tr>
    <td><code>CatalogoNotificacao</code></td>
    <td>Versão e dados do catálogo de notificações</td>
  </tr>
  <tr>
    <td><code>Conversa</code></td>
    <td>Pessoa usuária e datas da conversa de suporte</td>
  </tr>
  <tr>
    <td><code>Mensagem</code></td>
    <td>Remetente, conteúdo, status e datas da mensagem</td>
  </tr>
</table>

<sub>
  <strong>Referência:</strong>
  <a href="backend/prisma/schema.prisma">Schema Prisma</a>
</sub>

### 3.4. Endpoints

<table width="100%">
  <tr>
    <th width="280" align="left">Operação</th>
    <th width="620" align="left">Endpoint e descrição</th>
  </tr>
  <tr>
    <td><strong>Autenticação</strong></td>
    <td>
      <code>POST /auth/login</code><br>
      Inicia uma sessão e retorna o token.
    </td>
  </tr>
  <tr>
    <td><strong>Registro menstrual</strong></td>
    <td>
      <code>POST /api/cycles/registrations</code><br>
      Registra um dia ou período de menstruação.
    </td>
  </tr>
  <tr>
    <td><strong>Calendário menstrual</strong></td>
    <td>
      <code>GET /api/cycles/calendar?mes=2026-09</code><br>
      Consulta o calendário do mês.
    </td>
  </tr>
  <tr>
    <td><strong>Registros do Diário</strong></td>
    <td>
      <code>GET /api/diario/registros</code><br>
      Lista os registros do Diário.
    </td>
  </tr>
  <tr>
    <td><strong>Configurações da conta</strong></td>
    <td>
      <code>GET /users/me</code><br>
      Consulta o perfil e as configurações da pessoa autenticada.
    </td>
  </tr>
  <tr>
    <td><strong>Anticoncepcionais</strong></td>
    <td>
      <code>GET /api/anticoncepcionais</code><br>
      Lista os anticoncepcionais ativos e seus dados de uso.
    </td>
  </tr>
  <tr>
    <td><strong>Rede de Apoio</strong></td>
    <td>
      <code>GET /support-network/permission-categories</code><br>
      Lista as categorias de permissão da titular.
    </td>
  </tr>
  <tr>
    <td><strong>Notificações</strong></td>
    <td>
      <code>GET /api/preferencias-notificacao</code><br>
      Consulta as preferências e os eventos de notificação disponíveis.
    </td>
  </tr>
</table>

<details>
  <summary><strong>Exemplo de requisição e resposta</strong></summary>

  **Verificação de disponibilidade de e-mail**

  Endpoint: `POST /auth/email-availability`

  Corpo da requisição:

  ```json
  {
    "email": "pessoa@example.com"
  }
  ```

  Resposta `200 OK`, quando o e-mail está disponível:

  ```json
  {
    "disponivel": true
  }
  ```

</details>

<sub>
  <strong>Referência:</strong>
  <a href="backend/src/shared/http/server.js">Rotas registradas da API</a>
</sub>

### 3.5. Validações

<table width="100%">
  <tr>
    <th width="280" align="left">Contexto</th>
    <th width="620" align="left">Regra de validação</th>
  </tr>
  <tr>
    <td>Cadastro</td>
    <td>E-mail válido e senha com, no mínimo, oito caracteres</td>
  </tr>
  <tr>
    <td>Registro menstrual</td>
    <td>Não permite o registro de datas futuras</td>
  </tr>
  <tr>
    <td>Dados inválidos</td>
    <td>Retorna o código HTTP <code>422</code></td>
  </tr>
  <tr>
    <td>Sessões inválidas</td>
    <td>Retorna o código HTTP <code>401</code></td>
  </tr>
</table>

### 3.6. Persistência

Os dados são persistidos pelo Prisma no arquivo SQLite definido pela variável de ambiente `DATABASE_URL`.

<sub>
  <strong>Referência:</strong>
  <a href="backend/prisma/migrations">Migrações do banco de dados</a>
</sub>

---

<a id="aplicação-mobile"></a>

## 04. Aplicação mobile

### 4.1. Tecnologias

<table width="100%">
  <tr>
    <th width="280" align="left">Tecnologia</th>
    <th width="620" align="left">Finalidade</th>
  </tr>
  <tr>
    <td>React Native 0.88</td>
    <td>Desenvolvimento da aplicação mobile</td>
  </tr>
  <tr>
    <td>Expo SDK 58</td>
    <td>Ambiente de desenvolvimento e execução</td>
  </tr>
</table>

<sub>
  <strong>Referência:</strong>
  <a href="https://www.figma.com/design/GWvPXwwgK6JtgXhwpccCFF/Prototipa%C3%A7%C3%A3o-PI-III---Aloya?node-id=34-2&t=KSWgbSVdmMgCFZVX-1">Protótipo da aplicação no Figma</a>
</sub>

### 4.2. Funcionalidades

<table width="100%">
  <tr>
    <th width="280" align="left">Módulo</th>
    <th width="620" align="left">Funcionalidades</th>
  </tr>
  <tr>
    <td>Conta</td>
    <td>Cadastro, consentimento parental, login, recuperação de senha, perfil, alteração de senha e exclusão da conta</td>
  </tr>
  <tr>
    <td>Ciclo menstrual</td>
    <td>Registro e edição de menstruação, calendário, histórico e estimativas quando há dados suficientes</td>
  </tr>
  <tr>
    <td>Diário</td>
    <td>Registros categorizados do dia a dia, filtros, histórico e temperatura basal</td>
  </tr>
  <tr>
    <td>Anticoncepcionais</td>
    <td>Cadastro, edição, remoção e acompanhamento dos usos programados</td>
  </tr>
  <tr>
    <td>Rede de Apoio</td>
    <td>Convites, contatos, categorias de permissão e visualização compartilhada de ciclo e Diário</td>
  </tr>
  <tr>
    <td>Notificações</td>
    <td>Preferências por evento, lembrete do Diário, registro do dispositivo e recebimento de notificações push</td>
  </tr>
  <tr>
    <td>Configurações</td>
    <td>Tema claro, escuro ou automático e gerenciamento da conta</td>
  </tr>
  <tr>
    <td>Informações legais</td>
    <td>Consulta à Política de Privacidade e aos Termos de Uso</td>
  </tr>
</table>

### 4.3. Instalação e execução

**Etapa 1 — Configuração do ambiente**

Com a API em execução, configure as seguintes variáveis no arquivo `frontend/.env`:

<table width="100%">
  <tr>
    <th width="280" align="left">Variável</th>
    <th width="620" align="left">Descrição</th>
  </tr>
  <tr>
    <td><code>EXPO_PUBLIC_API_URL</code></td>
    <td>Endereço da API utilizada pela aplicação</td>
  </tr>
  <tr>
    <td><code>EXPO_PUBLIC_ALLOW_HTTP_FOR_TESTING</code></td>
    <td>Definir como <code>true</code> para testes com HTTP local</td>
  </tr>
</table>

**Etapa 2 — Inicialização da aplicação**

```bash
cd frontend
npm ci
npm start
```

**Etapa 3 — Acesso à aplicação**

Escaneie o QR Code gerado utilizando o Expo Go compatível com o SDK do projeto.

<sub>
  <strong>Referências:</strong>
  <a href="frontend/.env.example">Exemplo de configuração</a> ·
  <a href="frontend/package.json">Comandos e dependências</a> ·
  <a href="frontend/src/features">Módulos da aplicação</a>
</sub>

---

<a id="organização-git"></a>

## 05. Organização Git

O desenvolvimento do projeto foi organizado em branches destinadas à implementação, integração e disponibilização das funcionalidades.

<table width="100%">
  <tr>
    <th width="280" align="left">Branch</th>
    <th width="620" align="left">Responsabilidade</th>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/astery-studio/aloya/tree/main">
        <code>main</code>
      </a>
    </td>
    <td>Versão estável do projeto, destinada à entrega</td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/astery-studio/aloya/tree/develop">
        <code>develop</code>
      </a>
    </td>
    <td>Integração das funcionalidades em desenvolvimento antes da entrega</td>
  </tr>
  <tr>
    <td><code>feature/*</code> e <code>feat/*</code></td>
    <td>Desenvolvimento de funcionalidades específicas</td>
  </tr>
</table>

<sub>
  <strong>Exemplos:</strong>
  <code>feature/calendario</code> ·
  <code>feat/fluxo-diario</code>
</sub>

---

<a id="contribuições-individuais"></a>

## 06. Contribuições individuais

### 6.1. Carla Cristina Sousa Araújo

**Product Owner (PO)**

<table width="100%">
  <tr>
    <th width="280" align="left">Área de atuação</th>
    <th width="620" align="left">Contribuições</th>
  </tr>
  <tr>
    <td><strong>Gestão e documentação</strong></td>
    <td>
      Atuação como Product Owner (PO)<br>
      Elaboração da documentação do projeto
    </td>
  </tr>
  <tr>
    <td><strong>Autenticação</strong></td>
    <td>
      <code>HU-001</code> — Criar conta<br>
      <code>HU-002</code> — Realizar login<br>
      <code>HU-003</code> — Recuperar senha
    </td>
  </tr>
  <tr>
    <td><strong>Gerenciamento do ciclo menstrual</strong></td>
    <td>
      <code>HU-007</code> — Configurar parâmetros do ciclo<br>
      <code>HU-008</code> — Adicionar registro de menstruação<br>
      <code>HU-009</code> — Editar registro de menstruação<br>
      <code>HU-010</code> — Remover registro de menstruação<br>
      <code>HU-013</code> — Visualizar previsão e nível de confiabilidade
    </td>
  </tr>
  <tr>
    <td><strong>Diário</strong></td>
    <td>
      <code>HU-014</code> — Criar registro no diário<br>
      <code>HU-014.1</code> — Gerenciar categorias do diário<br>
      <code>HU-015</code> — Editar registro no diário<br>
      <code>HU-016</code> — Excluir registro no diário<br>
      <code>HU-017</code> — Visualizar histórico do diário<br>
      <code>HU-018</code> — Filtrar histórico do diário
    </td>
  </tr>
  <tr>
    <td><strong>Anticoncepcionais</strong></td>
    <td>
      <code>HU-019</code> — Visualizar lista de anticoncepcionais cadastrados<br>
      <code>HU-023</code> — Marcar uso do anticoncepcional
    </td>
  </tr>
  <tr>
    <td><strong>Funcionalidades adicionais</strong></td>
    <td>
      Desenvolvimento da Home<br>
      Desenvolvimento do sistema de notificações
    </td>
  </tr>
</table>

### 6.2. Kaylanne de Jesus Sousa Sátiro

**UI/UX Designer**

<table width="100%">
  <tr>
    <th width="280" align="left">Área de atuação</th>
    <th width="620" align="left">Contribuições</th>
  </tr>
  <tr>
    <td><strong>Design e prototipação</strong></td>
    <td>
      Atuação como UI/UX Designer<br>
      Desenvolvimento da identidade visual e do protótipo da aplicação
    </td>
  </tr>
  <tr>
    <td><strong>Gerenciamento da conta</strong></td>
    <td>
      <code>HU-004</code> — Gerenciar configurações da conta<br>
      <code>HU-005</code> — Excluir conta<br>
      <code>HU-006</code> — Encerrar sessão (logout)
    </td>
  </tr>
  <tr>
    <td><strong>Acompanhamento do ciclo menstrual</strong></td>
    <td>
      <code>HU-011</code> — Visualizar histórico de ciclos<br>
      <code>HU-012</code> — Visualizar calendário e estado atual do ciclo
    </td>
  </tr>
  <tr>
    <td><strong>Anticoncepcionais</strong></td>
    <td>
      <code>HU-021</code> — Editar anticoncepcional<br>
      <code>HU-022</code> — Remover anticoncepcional
    </td>
  </tr>
  <tr>
    <td><strong>Gerenciamento de permissões</strong></td>
    <td>
      <code>HU-025</code> — Visualizar lista de categorias de permissão<br>
      <code>HU-026</code> — Editar permissões de uma categoria<br>
      <code>HU-027</code> — Excluir categoria de permissão
    </td>
  </tr>
  <tr>
    <td><strong>Rede de Apoio</strong></td>
    <td>
      <code>HU-028</code> — Convidar contato para a rede de apoio<br>
      <code>HU-028.1</code> — Aceitar ou recusar convite de rede de apoio<br>
      <code>HU-029</code> — Visualizar contatos da rede de apoio<br>
      <code>HU-030</code> — Alterar vínculo de contato<br>
      <code>HU-031</code> — Remover contato da rede de apoio
    </td>
  </tr>
  <tr>
    <td><strong>Funcionalidades adicionais</strong></td>
    <td>
      <code>HU-039</code> — Ativar ou desativar modo escuro<br>
      Desenvolvimento do calendário
    </td>
  </tr>
</table>

### 6.3. Contribuições conjuntas

**Carla Cristina e Kaylanne Sátiro**

<table width="100%">
  <tr>
    <th width="280" align="left">Área de atuação</th>
    <th width="620" align="left">Contribuições</th>
  </tr>
  <tr>
    <td><strong>Desenvolvimento</strong></td>
    <td>Correções e ajustes de telas da aplicação</td>
  </tr>
  <tr>
    <td><strong>Quality Assurance (QA)</strong></td>
    <td>Atuação como QA durante todo o desenvolvimento do projeto</td>
  </tr>
  <tr>
    <td><strong>Gerenciamento de projetos</strong></td>
    <td>Atuação conjunta como Gerentes de Projeto</td>
  </tr>
</table>

---

<div align="center">

  <strong>Astery Studio</strong><br>
  <sub>Aloya · 2026.2</sub>

</div>
