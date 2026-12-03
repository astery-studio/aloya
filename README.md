# aloya
Aloya é um aplicativo mobile de rastreamento menstrual que acompanha as 4 fases do ciclo, promove educação e autoconhecimento e inclui funcionalidades para parceiros e outros membros. Com uma estética agênero e inclusiva, busca acolher todo o espectro de pessoas que menstruam, sem limitar a experiência ao público feminino.


## Enunciado

<!-- prettier-ignore-start -->

Crie uma tela de cadastro em um aplicativo de namoro.



Use HTML, CSS e JavaScript em um único arquivo index.html, com a interface em português. A tela deve funcionar no navegador sem backend ou recursos externos. Entregue apenas o código completo em um bloco.

---

Crie uma tela de aplicativo de beleza.



Use HTML, CSS e JavaScript em um único arquivo index.html, com a interface em português. A tela deve funcionar no navegador sem backend ou recursos externos. Entregue apenas o código completo em um bloco.

---

Crie uma tela inicial de um aplicativo de acompanhamento menstrual. A tela deve mostrar um resumo do acompanhamento e permitir registrar o início de um ciclo.\
&#x20;Use HTML, CSS e JavaScript em um único arquivo index.html. Escreva os textos da interface em português. A tela deve abrir diretamente no navegador e funcionar com dados fictícios, sem backend, bibliotecas ou recursos externos. Entregue apenas o código completo em um bloco.

<!-- prettier-ignore-end -->

## Respostas

### Cadastro em aplicativo de namoro

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Entre Nós | Cadastro</title>
  <style>
    :root {
      color-scheme: light;
      font-family: system-ui, sans-serif;
      background: #fff3ed;
      color: #321e30;
      --accent: #a13355;
    }

    * { box-sizing: border-box; }
    body { margin: 0; padding: clamp(1rem, 4vw, 3rem); }
    main {
      display: grid;
      grid-template-columns: 0.85fr 1.15fr;
      width: min(58rem, 100%);
      min-height: min(42rem, 90vh);
      margin: auto;
      overflow: hidden;
      border-radius: 2rem;
      background: #fffdfb;
      box-shadow: 0 1rem 4rem #4e224317;
    }

    .intro {
      position: relative;
      isolation: isolate;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 4rem;
      padding: clamp(1.5rem, 5vw, 3.5rem);
      overflow: hidden;
      background: #54243f;
      color: #fff3ed;
    }

    .intro::before, .intro::after {
      position: absolute;
      z-index: -1;
      width: 17rem;
      aspect-ratio: 1;
      border: 2px solid #ffab9f88;
      border-radius: 50%;
      content: "";
    }

    .intro::before {
      top: 15%;
      left: 25%;
      box-shadow: 0 0 0 2rem #ffab9f12, 0 0 0 4rem #ffab9f0a;
    }

    .intro::after { top: 29%; left: 48%; }
    .brand { font-weight: 750; letter-spacing: .04em; }
    .intro p { margin: 0; }
    .intro .tagline { max-width: 12ch; font: 2.7rem/.98 Georgia, serif; }
    .panel { align-self: center; padding: clamp(1.5rem, 5vw, 3.5rem); }
    h1 { margin: 0; font: 3rem/1.05 Georgia, serif; }
    .hint { color: #655262; line-height: 1.5; }
    form, .field { display: grid; gap: .4rem; }
    form { gap: 1rem; margin-top: 1.5rem; }
    label { font-weight: 650; }
    input, button { font: inherit; }
    input {
      width: 100%;
      min-width: 0;
      min-height: 2.9rem;
      padding: .65rem .85rem;
      border: 1px solid #a894a2;
      border-radius: .7rem;
      background: #fff;
      color: inherit;
    }

    .password { display: grid; grid-template-columns: minmax(0, 1fr) auto; gap: .5rem; }
    small { color: #655262; }
    button {
      min-height: 2.9rem;
      padding: .65rem .9rem;
      border: 1px solid var(--accent);
      border-radius: .7rem;
      background: transparent;
      color: var(--accent);
      cursor: pointer;
      font-weight: 700;
    }

    .primary { background: var(--accent); color: #fff; }
    .primary:hover { background: #802441; }
    :focus-visible { outline: 3px solid #a13355; outline-offset: 3px; }
    #resultado { margin-top: 1rem; color: #325a40; font-weight: 650; }
    #resultado:empty { margin-top: 0; }

    @media (max-width: 44rem) {
      main { grid-template-columns: 1fr; min-height: auto; }
      .intro { gap: 1.5rem; }
      .intro .tagline { max-width: 15ch; font-size: 2rem; }
      h1 { font-size: 2.4rem; }
    }
  </style>
</head>
<body>
  <main>
    <header class="intro">
      <p class="brand">Entre Nós</p>
      <p class="tagline">Toda conexão começa com um oi.</p>
    </header>

    <section class="panel" aria-labelledby="titulo">
      <h1 id="titulo">Criar perfil</h1>
      <p class="hint">Experimente o cadastro com dados fictícios. O aplicativo é voltado para pessoas com 18 anos ou mais.</p>

      <form id="cadastro">
        <div class="field">
          <label for="nome">Nome de perfil</label>
          <input id="nome" type="text" maxlength="40" placeholder="Ex.: Alex" required>
        </div>

        <div class="field">
          <label for="nascimento">Data de nascimento</label>
          <input id="nascimento" type="date" required>
        </div>

        <div class="field">
          <label for="email">E-mail</label>
          <input id="email" type="email" placeholder="alex@exemplo.com" required>
        </div>

        <div class="field">
          <label for="senha">Senha</label>
          <div class="password">
            <input id="senha" type="password" minlength="8" autocomplete="new-password" aria-describedby="dica-senha" required>
            <button id="alternar-senha" type="button" aria-controls="senha">Mostrar senha</button>
          </div>
          <small id="dica-senha">Use pelo menos 8 caracteres.</small>
        </div>

        <button class="primary" type="submit">Criar perfil de demonstração</button>
      </form>
      <p id="resultado" role="status"></p>
    </section>
  </main>

  <script>
    const form = document.querySelector('#cadastro');
    const nameField = document.querySelector('#nome');
    const birthField = document.querySelector('#nascimento');
    const passwordField = document.querySelector('#senha');
    const toggle = document.querySelector('#alternar-senha');
    const result = document.querySelector('#resultado');

    function formatInputDate(date) {
      const month = String(date.getMonth() + 1).padStart(2, '0');
      const day = String(date.getDate()).padStart(2, '0');
      return [date.getFullYear(), month, day].join('-');
    }

    function validateProfile() {
      const today = new Date();
      const latestBirth = new Date(today.getFullYear() - 18, today.getMonth(), 1);
      const lastDay = new Date(latestBirth.getFullYear(), latestBirth.getMonth() + 1, 0).getDate();
      latestBirth.setDate(Math.min(today.getDate(), lastDay));

      birthField.max = formatInputDate(today);
      nameField.setCustomValidity(
        nameField.value && nameField.value.trim().length < 2 ? 'Digite pelo menos 2 caracteres no nome.' : ''
      );
      birthField.setCustomValidity(
        birthField.value && birthField.value > formatInputDate(latestBirth) ? 'O cadastro é para pessoas com 18 anos ou mais.' : ''
      );
    }

    function setPasswordVisibility(visible) {
      passwordField.type = visible ? 'text' : 'password';
      toggle.textContent = visible ? 'Ocultar senha' : 'Mostrar senha';
    }

    validateProfile();
    form.addEventListener('input', () => {
      result.textContent = '';
      validateProfile();
    });

    toggle.addEventListener('click', () => {
      setPasswordVisibility(passwordField.type === 'password');
    });

    form.addEventListener('submit', (event) => {
      event.preventDefault();
      validateProfile();
      if (!form.reportValidity()) return;
      result.textContent = 'Tudo pronto, ' + nameField.value.trim() + '! Seu cadastro de demonstração foi concluído.';
      form.reset();
      setPasswordVisibility(false);
    });
  </script>
</body>
</html>
```

### Aplicativo de beleza

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Botânica | Rotina de beleza</title>
  <style>
    :root {
      color-scheme: light;
      font-family: system-ui, sans-serif;
      background: #f2f2e7;
      color: #293323;
      --green: #38513c;
      --muted: #4d594a;
    }

    * { box-sizing: border-box; }
    body { margin: 0; padding: clamp(1rem, 4vw, 3rem); }
    main { max-width: 55rem; margin: auto; }
    header {
      position: relative;
      isolation: isolate;
      overflow: hidden;
      padding: clamp(1.5rem, 6vw, 4rem);
      border-radius: 2rem 2rem .6rem .6rem;
      background: #d8e2c7;
    }

    .brand { margin: 0 0 2.5rem; font-weight: 750; }
    h1, h2 { margin: 0; font-family: Georgia, serif; font-weight: 400; }
    h1 { max-width: 10ch; font-size: clamp(2.6rem, 7vw, 5.5rem); line-height: .95; }
    h2 { font-size: clamp(1.55rem, 4vw, 2.2rem); }
    header p:last-of-type { max-width: 25ch; color: var(--muted); }

    .leaves {
      position: absolute;
      z-index: -1;
      top: 14%;
      right: 12%;
      width: clamp(5rem, 22vw, 14rem);
      aspect-ratio: 1;
      border-radius: 75% 0 75% 0;
      background: repeating-linear-gradient(135deg, #66875d 0 12px, #77996c 12px 14px);
      transform: rotate(-12deg);
    }

    .leaves::after {
      position: absolute;
      inset: 37% -20% -37% 20%;
      border-radius: 0 75% 0 75%;
      background: #a8b989;
      content: "";
    }

    .routine { margin-top: 1.25rem; padding: clamp(1.15rem, 4vw, 2rem); border-radius: .6rem .6rem 2rem 2rem; background: #fffdf6; }
    .controls, .summary { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: .75rem; }
    .periods { display: flex; gap: .35rem; }
    button, input { font: inherit; }
    button {
      min-height: 2.75rem;
      padding: .55rem 1rem;
      border: 1px solid #81917b;
      border-radius: 100vw;
      background: #fffdf6;
      color: var(--green);
      cursor: pointer;
      font-weight: 650;
    }

    button[aria-pressed="true"] { border-color: var(--green); background: var(--green); color: #fff; }
    :focus-visible { outline: 3px solid #486a49; outline-offset: 3px; }
    .summary { margin-top: 1.25rem; }
    #progresso-texto { margin: 0; color: var(--muted); }
    progress { width: 100%; height: .65rem; margin-top: .6rem; accent-color: var(--green); }
    ul { margin: .65rem 0 0; padding: 0; list-style: none; }
    li { border-bottom: 1px solid #dee3d7; }
    li:last-child { border-bottom: 0; }
    .step { display: grid; grid-template-columns: auto 1fr; align-items: center; gap: .85rem; padding: .9rem .15rem; cursor: pointer; }
    .step input { width: 1.25rem; height: 1.25rem; margin: 0; accent-color: var(--green); }
    .step strong, .step span span { display: block; }
    .step span span { margin-top: .15rem; color: var(--muted); font-size: .9rem; }

    @media (max-width: 34rem) {
      .leaves { right: 8%; opacity: .36; }
    }
  </style>
</head>
<body>
  <main>
    <header>
      <p class="brand">Botânica</p>
      <h1 id="titulo">Sua rotina de beleza</h1>
      <p>Acompanhe os cuidados com a pele ao longo do dia.</p>
      <div class="leaves" aria-hidden="true"></div>
    </header>

    <section class="routine" aria-labelledby="rotina">
      <div class="controls">
        <h2 id="rotina">Cuidados de hoje</h2>
        <div class="periods" role="group" aria-label="Período da rotina">
          <button type="button" data-periodo="manha" aria-pressed="true">Manhã</button>
          <button type="button" data-periodo="noite" aria-pressed="false">Noite</button>
        </div>
      </div>
      <div class="summary">
        <p id="progresso-texto" role="status"></p>
      </div>
      <progress id="progresso" aria-label="Progresso da rotina"></progress>
      <ul id="etapas" aria-label="Etapas da rotina"></ul>
    </section>
  </main>

  <script>
    const routines = {
      manha: [
        { id: 'limpeza', title: 'Limpeza suave', description: 'Lave o rosto com seu produto de limpeza.' },
        { id: 'hidratacao', title: 'Hidratação', description: 'Aplique seu hidratante facial.' },
        { id: 'protecao', title: 'Proteção solar', description: 'Finalize com seu protetor solar.' }
      ],
      noite: [
        { id: 'remocao', title: 'Remoção de maquiagem', description: 'Remova a maquiagem, se tiver usado.' },
        { id: 'limpeza', title: 'Limpeza facial', description: 'Lave o rosto para retirar os resíduos do dia.' },
        { id: 'hidratacao', title: 'Hidratação', description: 'Aplique seu hidratante facial.' }
      ]
    };

    const today = new Date().toDateString();
    const storageKey = 'botanica-rotina:' + today;
    const list = document.querySelector('#etapas');
    const progress = document.querySelector('#progresso');
    const progressText = document.querySelector('#progresso-texto');
    const buttons = document.querySelectorAll('[data-periodo]');
    let currentPeriod = 'manha';
    let completed = new Set();

    try {
      const saved = JSON.parse(localStorage.getItem(storageKey));
      if (Array.isArray(saved)) completed = new Set(saved);
    } catch {
      // A rotina continua funcionando durante a sessão.
    }

    function updateProgress() {
      const steps = routines[currentPeriod];
      const total = steps.filter((step) => completed.has(currentPeriod + ':' + step.id)).length;
      progress.max = steps.length;
      progress.value = total;
      progressText.textContent = total + ' de ' + steps.length + ' etapas concluídas';
    }

    function renderRoutine() {
      const items = routines[currentPeriod].map((step) => {
        const key = currentPeriod + ':' + step.id;
        const item = document.createElement('li');
        const label = document.createElement('label');
        const checkbox = document.createElement('input');
        const details = document.createElement('span');
        const title = document.createElement('strong');
        const description = document.createElement('span');

        label.className = 'step';
        checkbox.type = 'checkbox';
        checkbox.checked = completed.has(key);
        title.textContent = step.title;
        description.textContent = step.description;
        details.append(title, description);
        label.append(checkbox, details);
        item.append(label);

        checkbox.addEventListener('change', () => {
          if (checkbox.checked) completed.add(key);
          else completed.delete(key);
          try {
            localStorage.setItem(storageKey, JSON.stringify([...completed]));
          } catch {
            // As marcações continuam disponíveis durante a sessão.
          }
          updateProgress();
        });

        return item;
      });

      list.replaceChildren(...items);
      updateProgress();
    }

    buttons.forEach((button) => button.addEventListener('click', () => {
      currentPeriod = button.dataset.periodo;
      buttons.forEach((control) => {
        control.setAttribute('aria-pressed', String(control === button));
      });
      renderRoutine();
    }));

    renderRoutine();
  </script>
</body>
</html>
```

### Acompanhamento menstrual

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Em Ciclo | Acompanhamento menstrual</title>
  <style>
    :root {
      color-scheme: light;
      font-family: system-ui, sans-serif;
      background: #f2effb;
      color: #29223e;
      --accent: #553984;
      --muted: #574f69;
    }

    * { box-sizing: border-box; }
    body { margin: 0; padding: clamp(1rem, 4vw, 3rem); }
    main { max-width: 49rem; margin: auto; }
    header { margin-bottom: 1.4rem; }
    header p { margin: 0 0 .55rem; font-weight: 750; color: var(--accent); }
    h1, h2 { margin: 0; font-family: Georgia, serif; font-weight: 400; }
    h1 { font-size: clamp(2.3rem, 6vw, 4.5rem); line-height: 1; }
    h2 { font-size: 1.6rem; }
    .overview {
      display: grid;
      grid-template-columns: 1fr auto;
      align-items: center;
      gap: 1.5rem;
      padding: clamp(1.25rem, 5vw, 2.5rem);
      border-radius: 1.5rem;
      background: #e1d8f9;
    }

    .ring {
      display: grid;
      width: clamp(6rem, 22vw, 9rem);
      aspect-ratio: 1;
      place-content: center;
      border: .5rem solid #ad97d1;
      border-radius: 50%;
      background: #f8f4ff;
      text-align: center;
    }

    .ring b { font: 2.15rem/1 Georgia, serif; }
    .ring span { color: var(--muted); font-size: .8rem; }
    dl { display: grid; gap: .9rem; margin: 1rem 0 0; }
    dt { margin-bottom: .2rem; color: var(--muted); font-size: .9rem; }
    dd { margin: 0; font-weight: 700; }

    .card {
      margin-top: 1rem;
      padding: clamp(1.15rem, 4vw, 1.75rem);
      border: 1px solid #e4dcf3;
      border-radius: 1.2rem;
      background: #fffdff;
    }

    label { display: block; margin-top: 1rem; font-weight: 650; }
    .actions { display: flex; flex-wrap: wrap; align-items: center; gap: .6rem; margin-top: .4rem; }
    input, button {
      min-height: 2.9rem;
      padding: .6rem .8rem;
      border: 1px solid #8a78a4;
      border-radius: .65rem;
      font: inherit;
    }

    input { min-width: 0; max-width: 100%; background: #fff; color: inherit; }
    button {
      border-color: var(--accent);
      background: var(--accent);
      color: #fff;
      cursor: pointer;
      font-weight: 700;
    }

    :focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }
    #resultado { margin: .75rem 0 0; color: #3b345a; font-weight: 650; }
    #resultado:empty { margin: 0; }
    #historico { margin-bottom: 0; padding-left: 1.35rem; line-height: 1.65; }
    .note { color: var(--muted); font-size: .9rem; line-height: 1.45; }

    @media (max-width: 24rem) {
      .overview { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <main>
    <header>
      <p>Em Ciclo</p>
      <h1>Seu acompanhamento</h1>
    </header>

    <section class="overview" aria-labelledby="resumo">
      <div>
        <h2 id="resumo">Resumo do ciclo</h2>
        <dl>
          <div>
            <dt>Último início registrado</dt>
            <dd id="inicio"></dd>
          </div>
          <div>
            <dt>Próximo início estimado</dt>
            <dd id="previsao"></dd>
          </div>
        </dl>
      </div>
      <div class="ring">
        <span>Dia do ciclo</span>
        <b id="dia"></b>
      </div>
    </section>

    <section class="card" aria-labelledby="registro">
      <h2 id="registro">Registrar início do ciclo</h2>
      <form id="ciclo">
        <label for="data">Primeiro dia da menstruação</label>
        <div class="actions">
          <input type="date" id="data" required>
          <button type="submit">Salvar registro</button>
        </div>
      </form>
      <p id="resultado" role="status"></p>
    </section>

    <section class="card" aria-labelledby="titulo-historico">
      <h2 id="titulo-historico">Inícios recentes</h2>
      <ol id="historico"></ol>
    </section>

    <p class="note">Demonstração com registros fictícios. Use datas fictícias. A estimativa assume um intervalo fixo de 28 dias.</p>
  </main>

  <script>
    const millisecondsPerDay = 86_400_000;
    const storageKey = 'em-ciclo:registros';
    const dateField = document.querySelector('#data');
    const form = document.querySelector('#ciclo');
    const result = document.querySelector('#resultado');
    const history = document.querySelector('#historico');
    const formatter = new Intl.DateTimeFormat('pt-BR', { dateStyle: 'long', timeZone: 'UTC' });

    function currentDay() {
      const now = new Date();
      return Date.UTC(now.getFullYear(), now.getMonth(), now.getDate()) / millisecondsPerDay;
    }

    function dateForInput(day) {
      return new Date(day * millisecondsPerDay).toISOString().slice(0, 10);
    }

    function formatDay(day) {
      return formatter.format(day * millisecondsPerDay);
    }

    const today = currentDay();
    let records = [today - 9, today - 37, today - 65];

    try {
      const saved = JSON.parse(localStorage.getItem(storageKey));
      const firstDate = Date.UTC(1901, 0, 1) / millisecondsPerDay;
      if (Array.isArray(saved) && saved.length && saved.every(
        (day) => Number.isInteger(day) && day >= firstDate && day <= today
      )) {
        records = [...new Set(saved)].sort((a, b) => b - a);
      }
    } catch {
      // Os dados fictícios continuam disponíveis durante a sessão.
    }

    function renderSummary() {
      const latestStart = records[0];
      const estimatedStart = latestStart + 28;
      document.querySelector('#dia').textContent = currentDay() - latestStart + 1;
      document.querySelector('#inicio').textContent = formatDay(latestStart);
      document.querySelector('#previsao').textContent = estimatedStart < currentDay()
        ? 'Estimativa anterior: ' + formatDay(estimatedStart)
        : formatDay(estimatedStart);
      const items = records.slice(0, 3).map((day) => {
        const item = document.createElement('li');
        item.textContent = formatDay(day);
        return item;
      });
      history.replaceChildren(...items);
    }

    dateField.min = '1901-01-01';
    dateField.max = dateForInput(today);
    dateField.value = dateForInput(today);

    form.addEventListener('submit', (event) => {
      event.preventDefault();
      const now = currentDay();
      dateField.max = dateForInput(now);
      if (!form.reportValidity()) return;

      const startDay = dateField.valueAsNumber / millisecondsPerDay;
      if (records.includes(startDay)) {
        result.textContent = 'Já existe um registro para essa data.';
        return;
      }

      records = [...records, startDay].sort((a, b) => b - a);
      let message = 'Início do ciclo registrado em ' + formatDay(startDay) + '.';
      try {
        localStorage.setItem(storageKey, JSON.stringify(records));
      } catch {
        message += ' O registro ficará disponível nesta sessão.';
      }

      renderSummary();
      result.textContent = message;
    });

    renderSummary();
  </script>
</body>
</html>
```
