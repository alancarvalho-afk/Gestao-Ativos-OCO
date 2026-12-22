[Uploading index.html…]()
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Suporte Tech O&amp;CO — Gestão de Ativos, Triagem e Freelas</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-tech-gradient: radial-gradient(circle at 12% 18%, rgba(20, 184, 166, 0.22), transparent 42%),
                          radial-gradient(circle at 86% 14%, rgba(59, 130, 246, 0.22), transparent 44%),
                          radial-gradient(circle at 50% 90%, rgba(99, 102, 241, 0.16), transparent 48%),
                          linear-gradient(135deg, #020617 0%, #0f172a 48%, #111827 100%);
    }
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: var(--bg-tech-gradient);
      background-attachment: fixed;
      background-size: cover;
      background-position: center;
      min-height: 100vh;
    }
    .glass-header {
      background: rgba(2, 6, 23, 0.84);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
    }
    .chart-box {
      position: relative;
      height: 225px;
      width: 100%;
    }
    @media print {
      .no-print { display: none !important; }
      body { background: #ffffff !important; }
      .print-break { break-inside: avoid; }
    }
  </style>
</head>
<body class="text-slate-800 antialiased">

  <!-- TOASTS DE NOTIFICAÇÃO -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-[95] flex flex-col gap-2 max-w-sm pointer-events-none no-print"></div>

  <!-- ===================================================================== -->
  <!-- PORTÃO DE AUTENTICAÇÃO CORPORATIVA (LOGIN / PRIMEIRO ACESSO)          -->
  <!-- ===================================================================== -->
  <div id="auth-gate" class="min-h-screen flex items-center justify-center p-4 no-print">
    <div class="w-full max-w-md bg-slate-900/95 backdrop-blur-xl border border-slate-800 rounded-3xl shadow-2xl overflow-hidden">
      <div class="px-6 pt-6 pb-5 bg-gradient-to-b from-slate-800/60 to-transparent border-b border-slate-800/80">
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-teal-500 to-blue-600 flex items-center justify-center shadow-lg shadow-teal-500/25 shrink-0">
            <i data-lucide="cpu" class="w-6 h-6 text-white"></i>
          </div>
          <div>
            <h1 class="text-lg font-extrabold text-white tracking-tight">Suporte Tech O&amp;CO</h1>
            <p class="text-[11px] text-slate-400">Acesso Corporativo • Gestão de Ativos &amp; Freelas</p>
          </div>
        </div>

        <div class="mt-5 grid grid-cols-2 gap-1.5 bg-slate-950/90 p-1 rounded-xl border border-slate-800">
          <button type="button" id="auth-tab-login" onclick="switchAuthTab('login')" class="py-2 rounded-lg text-xs font-bold bg-teal-600 text-white transition">
            Entrar
          </button>
          <button type="button" id="auth-tab-register" onclick="switchAuthTab('register')" class="py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition">
            Primeiro Acesso
          </button>
        </div>
      </div>

      <!-- FORM ENTRAR -->
      <form id="form-auth-login" onsubmit="handleAuthLogin(event)" class="p-6 space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">E-mail Corporativo</label>
          <input
            type="email"
            id="login-email"
            required
            placeholder="nome@omeletecompany.com"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-teal-500"
          />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">Senha</label>
          <div class="relative">
            <input
              type="password"
              id="login-password"
              required
              placeholder="Digite sua senha"
              class="w-full px-3.5 py-2.5 pr-11 rounded-xl bg-slate-950 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-teal-500"
            />
            <button type="button" onclick="togglePasswordVisibility('login-password')" class="absolute right-3 top-2.5 text-slate-400 hover:text-white p-0.5" title="Mostrar/ocultar senha">
              <i data-lucide="eye" class="w-4 h-4"></i>
            </button>
          </div>
        </div>

        <p id="login-error" class="hidden text-xs font-semibold text-rose-400 bg-rose-950/60 border border-rose-800/70 px-3 py-2 rounded-xl"></p>

        <button type="submit" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-teal-600 to-blue-600 hover:from-teal-500 hover:to-blue-500 text-white font-bold text-sm shadow-lg shadow-teal-900/40 transition">
          Acessar Painel
        </button>

        <p class="text-[11px] text-slate-400 text-center leading-relaxed">
          E-mails pessoais (Gmail, Hotmail, Outlook, Yahoo, iCloud) são bloqueados.<br/>
          Novos acessos entram automaticamente como <span class="text-teal-400 font-semibold">Comum</span> (visualização dos próprios equipamentos).
        </p>
      </form>

      <!-- FORM PRIMEIRO ACESSO -->
      <form id="form-auth-register" onsubmit="handleAuthRegister(event)" class="hidden p-6 space-y-4">
        <div class="p-3 rounded-xl bg-teal-950/50 border border-teal-800/70 text-[11px] text-teal-200 leading-relaxed">
          <b>Primeiro Acesso Corporativo:</b> Crie sua senha com seu e-mail da empresa. Você visualizará os equipamentos vinculados ao seu e-mail (ou o painel técnico caso já esteja autorizado pelo Acesso Mestre).
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">E-mail Corporativo</label>
          <input
            type="email"
            id="reg-email"
            required
            placeholder="seu.nome@omeletecompany.com"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-teal-500"
          />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">Criar Senha (mín. 6 caracteres)</label>
          <div class="relative">
            <input
              type="password"
              id="reg-password"
              required
              minlength="6"
              placeholder="Mínimo 6 caracteres"
              class="w-full px-3.5 py-2.5 pr-11 rounded-xl bg-slate-950 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-teal-500"
            />
            <button type="button" onclick="togglePasswordVisibility('reg-password')" class="absolute right-3 top-2.5 text-slate-400 hover:text-white p-0.5">
              <i data-lucide="eye" class="w-4 h-4"></i>
            </button>
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">Confirmar Senha</label>
          <input
            type="password"
            id="reg-password-confirm"
            required
            minlength="6"
            placeholder="Repita a senha"
            class="w-full px-3.5 py-2.5 rounded-xl bg-slate-950 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-teal-500"
          />
        </div>

        <p id="reg-error" class="hidden text-xs font-semibold text-rose-400 bg-rose-950/60 border border-rose-800/70 px-3 py-2 rounded-xl"></p>

        <button type="submit" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-teal-600 to-blue-600 hover:from-teal-500 hover:to-blue-500 text-white font-bold text-sm shadow-lg transition">
          Criar Acesso Corporativo
        </button>
      </form>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- SHELL PRINCIPAL DO PAINEL                                             -->
  <!-- ===================================================================== -->
  <div id="app-shell" class="hidden min-h-screen flex flex-col">

    <!-- CABEÇALHO CLEAN -->
    <header class="glass-header sticky top-0 z-40 border-b border-slate-800/90 text-white no-print">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
        <!-- Marca -->
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-teal-500 to-blue-600 flex items-center justify-center shrink-0 shadow-md shadow-teal-500/20">
            <i data-lucide="cpu" class="w-5 h-5 text-white"></i>
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-2">
              <h1 class="text-sm sm:text-base font-extrabold tracking-tight truncate">Suporte Tech O&amp;CO</h1>
              <span id="header-role-pill" class="px-2 py-0.5 rounded-md text-[10px] font-extrabold uppercase bg-teal-500/20 text-teal-300 border border-teal-500/30">Comum</span>
            </div>
            <p id="header-user-email" class="text-[10px] text-slate-400 truncate">usuario@empresa.com</p>
          </div>
        </div>

        <!-- Abas Centrais (Visíveis apenas para Admin e Analista) -->
        <nav id="header-main-nav" class="hidden items-center gap-1 bg-slate-900/90 p-1 rounded-xl border border-slate-800">
          <button
            type="button"
            id="btn-tab-resumo"
            onclick="switchMainTab('resumo')"
            class="px-3.5 py-1.5 rounded-lg text-xs font-bold bg-teal-600 text-white transition"
          >
            Resumo
          </button>
          <button
            type="button"
            id="btn-tab-estoque"
            onclick="switchMainTab('estoque')"
            class="px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition"
          >
            Estoque <span id="badge-count-estoque" class="ml-1 px-1.5 py-0.5 rounded-md bg-slate-800 text-[10px] text-slate-300">23</span>
          </button>
          <button
            type="button"
            id="btn-tab-freelas"
            onclick="switchMainTab('freelas')"
            class="px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition"
          >
            Freelas <span id="badge-count-freelas" class="ml-1 px-1.5 py-0.5 rounded-md bg-slate-800 text-[10px] text-amber-300">0</span>
          </button>
        </nav>

        <!-- Ações Rápidas + Sino + Engrenagem -->
        <div class="flex items-center gap-1.5 sm:gap-2">
          <button
            type="button"
            id="btn-header-add-nb"
            onclick="openEditModal(null, 'Notebook')"
            class="hidden inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-bold text-xs shadow-sm transition"
            title="Cadastrar novo notebook (com opção de Persona)"
          >
            <i data-lucide="plus" class="w-3.5 h-3.5"></i>
            <span class="hidden md:inline">Adicionar Notebook</span>
            <span class="md:hidden">Notebook</span>
          </button>

          <button
            type="button"
            id="btn-header-add-item"
            onclick="openEditModal(null, 'Periférico')"
            class="hidden inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl bg-indigo-600/90 hover:bg-indigo-500 text-white font-bold text-xs shadow-sm transition"
            title="Cadastrar periférico ou acessório"
          >
            <i data-lucide="mouse" class="w-3.5 h-3.5"></i>
            <span class="hidden lg:inline">Adicionar Item</span>
            <span class="lg:hidden">Item</span>
          </button>

          <button
            type="button"
            id="btn-header-freelas"
            onclick="openFreelaModal(null)"
            class="hidden inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl bg-amber-600 hover:bg-amber-500 text-white font-bold text-xs shadow-sm transition"
            title="Cadastrar notebook, desktop ou celular alugado para freelancer"
          >
            <i data-lucide="briefcase" class="w-3.5 h-3.5"></i>
            <span class="hidden sm:inline">Freelas</span>
          </button>

          <button
            type="button"
            id="btn-header-termo"
            onclick="openTermoPickerModal()"
            class="hidden inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl bg-teal-600 hover:bg-teal-500 text-white font-bold text-xs shadow-sm transition"
            title="Abrir Gerador de Termo pré-preenchido"
          >
            <i data-lucide="file-text" class="w-3.5 h-3.5"></i>
            <span class="hidden xl:inline">Gerar Termo</span>
          </button>

          <!-- Sino de Notificação de Contratos de Freelas (Admin e Analista) -->
          <div id="freela-notif-wrapper" class="relative hidden">
            <button
              type="button"
              id="btn-freela-bell"
              onclick="toggleFreelaNotifications(event)"
              class="relative inline-flex items-center justify-center p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 hover:text-white border border-slate-700 transition"
              title="Notificações de vencimento de contratos de freelas"
              aria-label="Notificações de contratos de freelas"
            >
              <i data-lucide="bell" class="w-4 h-4"></i>
              <span
                id="freela-bell-badge"
                class="hidden -top-1.5 -right-1.5 absolute min-w-[18px] h-[18px] px-1 rounded-full bg-rose-600 text-white text-[10px] font-extrabold flex items-center justify-center ring-2 ring-slate-950"
              >0</span>
            </button>

            <div
              id="freela-notif-popover"
              class="hidden absolute right-0 mt-2 w-96 max-w-[92vw] bg-white text-slate-800 rounded-2xl shadow-2xl border border-slate-200 overflow-hidden z-50"
              onclick="event.stopPropagation()"
            >
              <div class="px-4 py-3 bg-slate-900 text-white flex items-center justify-between gap-2">
                <div>
                  <h4 class="text-xs font-extrabold">Contratos de Freelas</h4>
                  <p id="freela-notif-subtitle" class="text-[10px] text-slate-400">Monitoramento de término de locação</p>
                </div>
                <button type="button" onclick="closeFreelaNotifications()" class="p-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300">
                  <i data-lucide="x" class="w-3.5 h-3.5"></i>
                </button>
              </div>
              <div id="freela-notif-list" class="max-h-80 overflow-y-auto divide-y divide-slate-100"></div>
            </div>
          </div>

          <!-- Botão de Engrenagem (Configurações, Relatórios, Teto, Peças, Acesso Mestre e Sessão) -->
          <button
            type="button"
            onclick="openSettingsModal()"
            class="inline-flex items-center justify-center p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 hover:text-white border border-slate-700 transition"
            title="Configurações, Acesso Mestre, Peças, Teto e Relatórios"
            aria-label="Configurações"
          >
            <i data-lucide="settings" class="w-4 h-4"></i>
          </button>
        </div>
      </div>

      <!-- Barra de Navegação Mobile (Admin/Analista) -->
      <div id="mobile-main-nav" class="hidden md:hidden border-t border-slate-800 px-4 py-2 flex items-center justify-center gap-2 bg-slate-950/90">
        <button type="button" onclick="switchMainTab('resumo')" class="flex-1 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-white">Resumo</button>
        <button type="button" onclick="switchMainTab('estoque')" class="flex-1 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-slate-300">Estoque</button>
        <button type="button" onclick="switchMainTab('freelas')" class="flex-1 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-amber-300">Freelas</button>
      </div>
    </header>

    <!-- BANNER DE SIMULAÇÃO DE CAMADA (QUANDO ADMIN TESTA OUTRA VISÃO) -->
    <div id="simulation-banner" class="hidden bg-amber-500/95 text-slate-950 px-4 py-2 text-xs font-bold no-print">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2 flex-wrap">
          <i data-lucide="eye" class="w-4 h-4"></i>
          <span id="simulation-banner-text">Visualizando como camada simulada</span>
          <div id="comum-sim-email-box" class="hidden inline-flex items-center gap-1.5 ml-2">
            <span class="text-[11px] font-semibold">E-mail simulado:</span>
            <select id="comum-sim-email-select" onchange="onChangeSimulatedComumEmail(this.value)" class="px-2 py-0.5 rounded-lg bg-white text-slate-900 text-xs font-bold border border-amber-700/30"></select>
          </div>
        </div>
        <button type="button" onclick="setActiveViewRole('Admin')" class="px-3 py-1 rounded-lg bg-slate-950 text-white text-[11px] font-extrabold hover:bg-slate-800">
          Voltar para Admin
        </button>
      </div>
    </div>

    <!-- CONTEÚDO PRINCIPAL -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6">

      <!-- ================================================================= -->
      <!-- VIEW 0: PORTAL EXCLUSIVO DO USUÁRIO COMUM (SEM BOTÃO DE TERMO)    -->
      <!-- ================================================================= -->
      <section id="view-comum" class="hidden space-y-5">
        <div class="bg-white/95 backdrop-blur rounded-2xl p-5 border border-slate-200/90 shadow-lg flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-teal-100 text-teal-800 text-[11px] font-extrabold uppercase">
              <i data-lucide="user-check" class="w-3.5 h-3.5"></i> Meu Inventário Corporativo
            </span>
            <h2 class="text-xl font-extrabold text-slate-900 mt-2">Equipamentos Vinculados ao Seu E-mail</h2>
            <p class="text-xs text-slate-500 mt-0.5">
              Exibindo exclusivamente os notebooks e periféricos atribuídos a <b id="comum-portal-email" class="text-slate-800"></b>.
            </p>
          </div>
          <div class="grid grid-cols-3 gap-2.5 shrink-0">
            <div class="px-3.5 py-2.5 rounded-xl bg-slate-100 border border-slate-200 text-center">
              <div class="text-[10px] font-bold uppercase text-slate-500">Total</div>
              <div id="comum-kpi-total" class="text-xl font-extrabold text-slate-900">0</div>
            </div>
            <div class="px-3.5 py-2.5 rounded-xl bg-blue-50 border border-blue-200 text-center">
              <div class="text-[10px] font-bold uppercase text-blue-700">Notebooks</div>
              <div id="comum-kpi-nb" class="text-xl font-extrabold text-blue-900">0</div>
            </div>
            <div class="px-3.5 py-2.5 rounded-xl bg-indigo-50 border border-indigo-200 text-center">
              <div class="text-[10px] font-bold uppercase text-indigo-700">Periféricos</div>
              <div id="comum-kpi-item" class="text-xl font-extrabold text-indigo-900">0</div>
            </div>
          </div>
        </div>

        <div id="comum-cards-grid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
      </section>

      <!-- ================================================================= -->
      <!-- VIEW 1: RESUMO EXECUTIVO (ADMIN & ANALISTA)                       -->
      <!-- ================================================================= -->
      <section id="view-resumo" class="hidden space-y-5">
        <!-- Faixa Compacta de Insights Técnicos -->
        <div class="bg-slate-900/80 backdrop-blur border border-slate-700/80 rounded-2xl p-3.5 text-slate-200 no-print">
          <div class="flex items-center justify-between gap-2 cursor-pointer" onclick="toggleInsightsBanner()">
            <div class="flex items-center gap-2 text-xs font-bold">
              <span class="px-2 py-0.5 rounded-md bg-teal-500/20 text-teal-300 border border-teal-500/30">Resumo Técnico</span>
              <span class="text-slate-300">Destaques do Lote O&amp;CO: reaproveitamento Latitude 3420 e alerta Galaxy Book 3 Ultra</span>
            </div>
            <i id="insights-chevron" data-lucide="chevron-down" class="w-4 h-4 text-slate-400"></i>
          </div>
          <div id="insights-details" class="hidden mt-3 pt-3 border-t border-slate-800 grid grid-cols-1 md:grid-cols-2 gap-3 text-xs text-slate-300">
            <div class="p-3 rounded-xl bg-emerald-950/40 border border-emerald-800/50">
              <b class="text-emerald-300">Economia entre Latitude 3420:</b> O patrimônio <b>O&amp;CO001322</b> (Descarte) tem 16 GB de RAM que pode equipar o <b>O&amp;CO001529</b> (4 GB), reduzindo o custo real de peças.
            </div>
            <div class="p-3 rounded-xl bg-amber-950/40 border border-amber-800/50">
              <b class="text-amber-300">Alerta Galaxy Book 3 Ultra (O&amp;CO001713):</b> A tela AMOLED + dobradiça normalmente ultrapassa o teto de <b class="ceiling-label">R$ 1.000,00</b>. Ajuste o valor exato na aba Peças após a cotação oficial.
            </div>
          </div>
        </div>

        <!-- KPIs Principais -->
        <div class="grid grid-cols-2 lg:grid-cols-5 gap-3.5">
          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-slate-200/90 shadow-sm">
            <p class="text-[11px] font-bold uppercase text-slate-500">Total no Estoque</p>
            <p id="kpi-total" class="text-2xl font-extrabold text-slate-900 mt-1">0</p>
            <p id="kpi-total-sub" class="text-[11px] text-slate-500 mt-0.5">0 Note • 0 Itens</p>
          </div>

          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-emerald-200 shadow-sm">
            <p class="text-[11px] font-bold uppercase text-emerald-700">Aprovados / Viáveis</p>
            <p id="kpi-aprovados" class="text-2xl font-extrabold text-emerald-700 mt-1">0</p>
            <p class="text-[11px] text-emerald-600 mt-0.5">Teto <span class="ceiling-label font-bold">R$ 1.000,00</span></p>
          </div>

          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-teal-200 shadow-sm">
            <p class="text-[11px] font-bold uppercase text-teal-700">Investimento Aprovado</p>
            <p id="kpi-investimento" class="text-2xl font-extrabold text-teal-800 mt-1">R$ 0,00</p>
            <p id="kpi-ticket" class="text-[11px] text-slate-500 mt-0.5">Média: R$ 0,00</p>
          </div>

          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-amber-200 shadow-sm">
            <p class="text-[11px] font-bold uppercase text-amber-700">Acima do Teto / Reprov.</p>
            <p id="kpi-reprovados" class="text-2xl font-extrabold text-amber-700 mt-1">0</p>
            <p class="text-[11px] text-slate-500 mt-0.5">Avaliar cotação / descarte</p>
          </div>

          <div class="col-span-2 lg:col-span-1 bg-white/95 backdrop-blur rounded-2xl p-4 border border-rose-200 shadow-sm">
            <p class="text-[11px] font-bold uppercase text-rose-700">Descarte / Doadores</p>
            <p id="kpi-descarte" class="text-2xl font-extrabold text-rose-700 mt-1">0</p>
            <p class="text-[11px] text-slate-500 mt-0.5">Aproveitar SSD / RAM / Fonte</p>
          </div>
        </div>

        <!-- 3 GRÁFICOS EXECUTIVOS RESTAURADOS -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4 print-break">
          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-slate-200/90 shadow-sm">
            <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-700 mb-3">1. Status Geral do Lote</h3>
            <div class="chart-box">
              <canvas id="chart-status"></canvas>
            </div>
          </div>

          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-slate-200/90 shadow-sm">
            <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-700 mb-3">2. Backups vs. Descarte por Área</h3>
            <div class="chart-box">
              <canvas id="chart-areas"></canvas>
            </div>
          </div>

          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-slate-200/90 shadow-sm">
            <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-700 mb-3">3. Investimento por Área (R$)</h3>
            <div class="chart-box">
              <canvas id="chart-investimento"></canvas>
            </div>
          </div>
        </div>

        <!-- GRÁFICOS 4A E 4B: GASTO DE SOFTWARES SEPARADO (COLABORADORES vs. FREELAS) -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 print-break">
          <!-- 4A: SOFTWARES COLABORADORES -->
          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 sm:p-5 border border-violet-200/90 shadow-sm space-y-3 flex flex-col">
            <div class="flex flex-wrap items-start justify-between gap-2.5">
              <div>
                <h3 class="text-xs font-extrabold uppercase tracking-wider text-violet-900 flex items-center gap-1.5">
                  <i data-lucide="users" class="w-4 h-4 text-violet-600"></i>
                  4A. Softwares — Colaboradores (Estoque)
                </h3>
                <p class="text-[11px] text-slate-500 mt-0.5">
                  Licenças atribuídas aos notebooks e equipamentos internos.
                </p>
              </div>
              <button
                type="button"
                onclick="openSoftwaresCatalogModal()"
                class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-xl bg-violet-100 hover:bg-violet-200 text-violet-900 text-[11px] font-bold transition no-print shrink-0"
              >
                <i data-lucide="sliders-horizontal" class="w-3.5 h-3.5"></i>
                <span>Valores</span>
              </button>
            </div>

            <div class="grid grid-cols-3 gap-2">
              <div class="px-2.5 py-1.5 rounded-xl bg-violet-50 border border-violet-200 text-right">
                <div class="text-[10px] font-bold uppercase text-violet-700">Licenças</div>
                <div id="kpi-sw-colab-count" class="text-sm font-extrabold text-violet-950">0</div>
              </div>
              <div class="px-2.5 py-1.5 rounded-xl bg-violet-600 text-white text-right shadow-sm">
                <div class="text-[10px] font-bold uppercase text-violet-100">Gasto Mensal</div>
                <div id="kpi-sw-colab-mensal" class="text-sm font-extrabold">R$ 0,00</div>
              </div>
              <div class="px-2.5 py-1.5 rounded-xl bg-slate-100 border border-slate-200 text-right">
                <div class="text-[10px] font-bold uppercase text-slate-500">Anual</div>
                <div id="kpi-sw-colab-anual" class="text-sm font-extrabold text-slate-800">R$ 0,00</div>
              </div>
            </div>

            <div id="chart-softwares-colab-wrapper" class="hidden relative w-full" style="min-height: 220px;">
              <canvas id="chart-softwares-colab"></canvas>
            </div>

            <div id="chart-softwares-colab-empty" class="flex-1 flex flex-col items-center justify-center py-8 px-4 rounded-xl bg-violet-50/50 border border-dashed border-violet-200 text-center space-y-1.5">
              <p class="text-xs font-extrabold text-violet-900">Nenhum software vinculado a colaboradores</p>
              <p class="text-[11px] text-slate-500">
                Marque os softwares ao cadastrar ou editar um <b>Notebook</b> para acompanhar o gasto mensal interno.
              </p>
            </div>
          </div>

          <!-- 4B: SOFTWARES FREELAS -->
          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 sm:p-5 border border-amber-200/90 shadow-sm space-y-3 flex flex-col">
            <div class="flex flex-wrap items-start justify-between gap-2.5">
              <div>
                <h3 class="text-xs font-extrabold uppercase tracking-wider text-amber-900 flex items-center gap-1.5">
                  <i data-lucide="briefcase" class="w-4 h-4 text-amber-600"></i>
                  4B. Softwares — Freelas (Ativos)
                </h3>
                <p class="text-[11px] text-slate-500 mt-0.5">
                  Licenças utilizadas nos contratos ativos de freelancers.
                </p>
              </div>
              <button
                type="button"
                onclick="openSoftwaresCatalogModal()"
                class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 text-[11px] font-bold transition no-print shrink-0"
              >
                <i data-lucide="sliders-horizontal" class="w-3.5 h-3.5"></i>
                <span>Valores</span>
              </button>
            </div>

            <div class="grid grid-cols-3 gap-2">
              <div class="px-2.5 py-1.5 rounded-xl bg-amber-50 border border-amber-200 text-right">
                <div class="text-[10px] font-bold uppercase text-amber-700">Licenças</div>
                <div id="kpi-sw-freela-count" class="text-sm font-extrabold text-amber-950">0</div>
              </div>
              <div class="px-2.5 py-1.5 rounded-xl bg-amber-600 text-white text-right shadow-sm">
                <div class="text-[10px] font-bold uppercase text-amber-100">Gasto Mensal</div>
                <div id="kpi-sw-freela-mensal" class="text-sm font-extrabold">R$ 0,00</div>
              </div>
              <div class="px-2.5 py-1.5 rounded-xl bg-slate-100 border border-slate-200 text-right">
                <div class="text-[10px] font-bold uppercase text-slate-500">Anual</div>
                <div id="kpi-sw-freela-anual" class="text-sm font-extrabold text-slate-800">R$ 0,00</div>
              </div>
            </div>

            <div id="chart-softwares-freela-wrapper" class="hidden relative w-full" style="min-height: 220px;">
              <canvas id="chart-softwares-freela"></canvas>
            </div>

            <div id="chart-softwares-freela-empty" class="flex-1 flex flex-col items-center justify-center py-8 px-4 rounded-xl bg-amber-50/50 border border-dashed border-amber-200 text-center space-y-1.5">
              <p class="text-xs font-extrabold text-amber-900">Nenhum software vinculado a freelas ativos</p>
              <p class="text-[11px] text-slate-500">
                Marque os softwares ao cadastrar um <b>Freela</b> para acompanhar o custo mensal de licenças temporárias.
              </p>
            </div>
          </div>
        </div>

        <!-- QUADRO DE APROVAÇÃO (RESUMO) -->
        <div class="bg-white/95 backdrop-blur rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
          <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between gap-2">
            <div>
              <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-800">Quadro de Aprovação — Notebooks para Reparo</h3>
              <p class="text-[11px] text-slate-500">Selecione as peças e defina opcionalmente o Status Teto (Aprovado / Reprovado).</p>
            </div>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-slate-900 text-white text-[11px] uppercase tracking-wider">
                  <th class="py-3 px-3 font-bold">Patrimônio / Tag</th>
                  <th class="py-3 px-3 font-bold">Equipamento &amp; Diagnóstico</th>
                  <th class="py-3 px-3 font-bold">Área / Persona</th>
                  <th class="py-3 px-3 font-bold">Peças / Reparo</th>
                  <th class="py-3 px-3 font-bold text-right">Custo</th>
                  <th class="py-3 px-3 font-bold text-center">Status</th>
                  <th class="py-3 px-3 font-bold text-right no-print">Ações</th>
                </tr>
              </thead>
              <tbody id="tbody-aprovacao" class="divide-y divide-slate-200 text-xs"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ================================================================= -->
      <!-- VIEW 2: ESTOQUE COMPLETO (FILTROS EMPRESA, MARCA, PERSONA, FREELA)-->
      <!-- ================================================================= -->
      <section id="view-estoque" class="hidden space-y-4">
        <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-slate-200/90 shadow-sm no-print space-y-2.5">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5">
            <input
              type="text"
              id="filter-search"
              oninput="renderEstoqueTable()"
              placeholder="Buscar patrimônio, tag, modelo, colaborador, cargo, empresa, marca..."
              class="sm:col-span-2 px-3.5 py-2 rounded-xl border border-slate-300 text-xs focus:outline-none focus:border-teal-600"
            />
            <select id="filter-empresa" onchange="renderEstoqueTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todas as Empresas</option>
            </select>
            <select id="filter-marca" onchange="renderEstoqueTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todas as Marcas</option>
            </select>
          </div>
          <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5">
            <select id="filter-status" onchange="renderEstoqueTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todos os Status</option>
            </select>
            <select id="filter-persona" onchange="renderEstoqueTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todas as Personas</option>
            </select>
            <select id="filter-freela" onchange="renderEstoqueTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todos (Estoque + Freelas)</option>
              <option value="estoque">Somente Estoque Interno</option>
              <option value="somente">Somente Freelas Alugados</option>
            </select>
            <select id="filter-tipo" onchange="renderEstoqueTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todos os Tipos</option>
              <option value="Notebook">Notebook</option>
              <option value="Periférico">Periférico</option>
              <option value="Desktop">Desktop</option>
              <option value="Celular">Celular</option>
            </select>
            <select id="filter-decisao" onchange="renderEstoqueTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todas as Decisões</option>
              <option value="Arrumar">Arrumar (Backup)</option>
              <option value="Descartar">Descartar / Peças</option>
            </select>
            <select id="filter-area" onchange="renderEstoqueTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todas as Áreas</option>
              <option value="Administrativo">Administrativo</option>
              <option value="Financeiro">Financeiro</option>
              <option value="Marketing">Marketing</option>
              <option value="TI">TI</option>
              <option value="Comercial / Liderança">Comercial / Liderança</option>
              <option value="Obsoleto">Obsoleto</option>
            </select>
          </div>
        </div>

        <div class="bg-white/95 backdrop-blur rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-slate-900 text-white text-[11px] uppercase tracking-wider">
                  <th class="py-3 px-3 font-bold">Patrimônio / Tag</th>
                  <th class="py-3 px-3 font-bold">Equipamento &amp; Vínculo</th>
                  <th class="py-3 px-3 font-bold">Diagnóstico &amp; Estado</th>
                  <th class="py-3 px-3 font-bold">Peças / Reparo</th>
                  <th class="py-3 px-3 font-bold text-right">Custo</th>
                  <th class="py-3 px-3 font-bold text-center">Status</th>
                  <th class="py-3 px-3 font-bold text-right no-print">Ações</th>
                </tr>
              </thead>
              <tbody id="tbody-estoque" class="divide-y divide-slate-200 text-xs"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ================================================================= -->
      <!-- VIEW 3: FREELAS (EQUIPAMENTOS ALUGADOS - NOTEBOOK/DESKTOP/CELULAR)-->
      <!-- ================================================================= -->
      <section id="view-freelas" class="hidden space-y-4">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3.5">
          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-slate-200 shadow-sm">
            <p class="text-[11px] font-bold uppercase text-slate-500">Equipamentos Alugados</p>
            <p id="freela-kpi-total" class="text-2xl font-extrabold text-slate-900 mt-1">0</p>
            <p id="freela-kpi-tipos" class="text-[11px] text-slate-500 mt-0.5">0 Note • 0 Desk • 0 Cel</p>
          </div>

          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-emerald-200 shadow-sm">
            <p class="text-[11px] font-bold uppercase text-emerald-700">Contratos Ativos</p>
            <p id="freela-kpi-ativos" class="text-2xl font-extrabold text-emerald-700 mt-1">0</p>
            <p class="text-[11px] text-slate-500 mt-0.5">Em posse de freelancers</p>
          </div>

          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-amber-200 shadow-sm">
            <p class="text-[11px] font-bold uppercase text-amber-700">Custo Mensal Ativo</p>
            <p id="freela-kpi-mensal" class="text-2xl font-extrabold text-amber-700 mt-1">R$ 0,00</p>
            <p class="text-[11px] text-slate-500 mt-0.5">Soma de locações ativas</p>
          </div>

          <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-slate-200 shadow-sm flex flex-col justify-between">
            <div>
              <p class="text-[11px] font-bold uppercase text-slate-500">Nova Locação Freela</p>
              <p class="text-[11px] text-slate-500 mt-0.5">Notebook, Desktop ou Celular</p>
            </div>
            <button
              type="button"
              id="btn-freela-section-add"
              onclick="openFreelaModal(null)"
              class="mt-2 inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-amber-600 hover:bg-amber-500 text-white text-xs font-bold transition no-print"
            >
              <i data-lucide="plus" class="w-3.5 h-3.5"></i>
              <span>Cadastrar Freela</span>
            </button>
          </div>
        </div>

        <div class="bg-white/95 backdrop-blur rounded-2xl p-4 border border-slate-200/90 shadow-sm no-print space-y-2.5">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-2.5">
            <input
              type="text"
              id="filter-freela-search"
              oninput="renderFreelasSection()"
              placeholder="Buscar freela, cargo, empresa, marca, unidade, projeto, gestor..."
              class="lg:col-span-2 px-3.5 py-2 rounded-xl border border-slate-300 text-xs focus:outline-none focus:border-amber-600"
            />
            <select id="filter-freela-empresa" onchange="renderFreelasSection()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todas as Empresas</option>
            </select>
            <select id="filter-freela-marca" onchange="renderFreelasSection()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todas as Marcas</option>
            </select>
            <div class="flex items-center gap-1.5">
              <select id="filter-freela-projeto" onchange="onFilterProjetoChange(this.value)" class="w-full min-w-0 px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
                <option value="">Todos os Projetos</option>
              </select>
              <button
                type="button"
                id="btn-filter-new-projeto"
                onclick="toggleFilterNewProjetoBox()"
                class="px-2.5 py-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 border border-amber-300 text-xs font-extrabold shrink-0 transition"
                title="Cadastrar novo projeto"
              >+</button>
            </div>
            <select id="filter-freela-equip" onchange="renderFreelasSection()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="">Todos os Equipamentos</option>
              <option value="Notebook">Notebook</option>
              <option value="Desktop">Desktop</option>
              <option value="Celular">Celular</option>
            </select>
          </div>

          <!-- Cadastro rápido de novo projeto direto na aba Freelas -->
          <div id="filter-new-projeto-box" class="hidden p-2.5 rounded-xl bg-amber-50 border border-amber-200 flex flex-wrap items-center gap-2">
            <span class="text-[11px] font-extrabold text-amber-950">Novo Projeto:</span>
            <input
              type="text"
              id="filter-new-projeto-input"
              onkeydown="if(event.key==='Enter'){event.preventDefault(); saveCustomProjeto('filter');}"
              placeholder="Ex: CCXP Tour, G3X Cup, Evento Especial..."
              class="flex-1 min-w-[180px] px-3 py-1.5 rounded-lg border border-amber-300 bg-white text-xs focus:outline-none focus:border-amber-600"
            />
            <button type="button" onclick="saveCustomProjeto('filter')" class="px-3 py-1.5 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold">Salvar Projeto</button>
            <button type="button" onclick="toggleFilterNewProjetoBox(false)" class="px-2.5 py-1.5 rounded-lg bg-white hover:bg-slate-100 border border-slate-300 text-slate-600 text-xs font-semibold">Cancelar</button>
          </div>
        </div>

        <div class="bg-white/95 backdrop-blur rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-slate-900 text-white text-[11px] uppercase tracking-wider">
                  <th class="py-3 px-3 font-bold">Equipamento Alugado</th>
                  <th class="py-3 px-3 font-bold">Dados do Freela</th>
                  <th class="py-3 px-3 font-bold">Projeto, Gestor &amp; Área</th>
                  <th class="py-3 px-3 font-bold">Contrato / Locação</th>
                  <th class="py-3 px-3 font-bold text-center">Termo</th>
                  <th class="py-3 px-3 font-bold text-right no-print">Ações</th>
                </tr>
              </thead>
              <tbody id="tbody-freelas" class="divide-y divide-slate-200 text-xs"></tbody>
            </table>
          </div>
        </div>
      </section>
    </main>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 1: ADICIONAR / EDITAR NOTEBOOK OU ITEM (COM PERSONAS + COLAB)   -->
  <!-- ===================================================================== -->
  <div id="edit-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closeEditModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-3xl w-full overflow-hidden border border-slate-200" onclick="event.stopPropagation()">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <i data-lucide="laptop" class="w-5 h-5 text-teal-400"></i>
          <div>
            <h3 id="edit-modal-title" class="text-sm font-bold">Adicionar Notebook</h3>
            <p class="text-[11px] text-slate-400">Preencha os dados técnicos, Persona, PC, colaborador e fotos</p>
          </div>
        </div>
        <button type="button" onclick="closeEditModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-white">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <form id="edit-form" onsubmit="saveEditModal(event)" class="p-5 space-y-4 max-h-[84vh] overflow-y-auto">
        <input type="hidden" id="ed-uid" />

        <!-- BLOCO PERSONA (VISÍVEL PARA NOTEBOOK) -->
        <div id="persona-section" class="p-4 rounded-2xl bg-indigo-50/80 border border-indigo-200 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <p class="text-xs font-extrabold text-indigo-950 flex items-center gap-1.5">
                <i data-lucide="sparkles" class="w-4 h-4 text-indigo-600"></i>
                Compra / Cadastro por Persona (Auto-preenchimento)
              </p>
              <p class="text-[11px] text-indigo-700">Selecione uma Persona para abrir notebooks homologados e preencher automaticamente.</p>
            </div>
            <select id="ed-persona" onchange="onPersonaChanged(this.value)" class="px-3 py-1.5 rounded-xl border border-indigo-300 bg-white text-xs font-bold text-indigo-950">
              <option value="">— Selecionar Persona (Opcional) —</option>
            </select>
          </div>

          <!-- Botões rápidos de Persona -->
          <div id="persona-quick-pills" class="flex flex-wrap gap-1.5"></div>

          <!-- Cartões de notebooks homologados da Persona selecionada -->
          <div id="persona-models-container" class="hidden space-y-2.5 pt-2 border-t border-indigo-200/80">
            <div class="flex items-center justify-between gap-2">
              <span class="text-[11px] font-bold text-indigo-900">Clique em um modelo para auto-preencher o cadastro:</span>
              <button type="button" onclick="toggleNewPersonaModelForm()" class="text-[11px] font-extrabold text-indigo-700 hover:underline">
                + Cadastrar modelo nesta Persona
              </button>
            </div>
            <div id="persona-models-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2"></div>

            <!-- Mini formulário para cadastrar novo modelo na Persona -->
            <div id="new-persona-model-form" class="hidden p-3 rounded-xl bg-white border border-indigo-200 grid grid-cols-1 sm:grid-cols-4 gap-2">
              <input type="text" id="npm-modelo" placeholder="Marca / Modelo" class="px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs" />
              <input type="text" id="npm-config" placeholder="Configuração (CPU, RAM, SSD)" class="sm:col-span-2 px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs" />
              <div class="flex gap-1.5">
                <select id="npm-so" class="w-full px-2 py-1.5 rounded-lg border border-slate-300 text-xs bg-white">
                  <option value="Windows">Windows</option>
                  <option value="macOS">macOS</option>
                  <option value="Linux">Linux</option>
                </select>
                <button type="button" onclick="saveNewPersonaModel()" class="px-3 py-1.5 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shrink-0">OK</button>
              </div>
            </div>
          </div>
        </div>

        <!-- IDENTIFICAÇÃO -->
        <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Tipo</label>
            <select id="ed-tipo" onchange="togglePersonaVisibility()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option value="Notebook">Notebook</option>
              <option value="Periférico">Periférico</option>
            </select>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Tag (Service Tag)</label>
            <input type="text" id="ed-tag" placeholder="Ex: 8H2K9X3" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold uppercase" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Patrimônio</label>
            <input type="text" id="ed-patrimonio" required placeholder="Ex: O&CO001800" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Sistema Operacional</label>
            <select id="ed-sistema" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="Windows">Windows</option>
              <option value="macOS">macOS</option>
              <option value="Linux">Linux</option>
              <option value="N/A (Periférico)">N/A (Periférico)</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Marca e Modelo</label>
            <input type="text" id="ed-modelo" required placeholder="Ex: Latitude 3420 / Monitor Dell 24" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Configuração</label>
            <input type="text" id="ed-config" placeholder="Ex: i7 1165G7, 240SSD, 16GB RAM" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Garantia</label>
            <input type="text" id="ed-garantia" placeholder="Ex: Até Jan/2027 ou Expirada" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
        </div>

        <!-- DIAGNÓSTICO, STATUS, DECISÃO & STATUS TETO OPCIONAL -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Problema / Defeito</label>
            <input type="text" id="ed-problema" placeholder="Ex: bateria, webcam, memória..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Estado Físico</label>
            <input type="text" id="ed-estado" placeholder="Ex: ok, adesivos na tampa..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <div class="flex items-center justify-between mb-1">
              <label class="block text-[11px] font-bold text-slate-700">Status</label>
              <button type="button" onclick="openStatusManagerModal()" class="text-[10px] font-extrabold text-teal-700 hover:underline">Editar opções</button>
            </div>
            <select id="ed-status" onchange="onStatusSelectChange('ed', this.value)" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white"></select>
            <div id="ed-new-status-box" class="hidden mt-1.5 flex gap-1.5">
              <input
                type="text"
                id="ed-new-status-input"
                onkeydown="if(event.key==='Enter'){event.preventDefault(); saveCustomStatus('ed');}"
                placeholder="Novo status..."
                class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-teal-300 bg-white text-[11px]"
              />
              <button type="button" onclick="saveCustomStatus('ed')" class="px-2.5 py-1 rounded-lg bg-teal-600 hover:bg-teal-700 text-white text-[11px] font-bold">OK</button>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Área Destino</label>
            <select id="ed-area" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="Administrativo">Administrativo</option>
              <option value="Financeiro">Financeiro</option>
              <option value="Marketing">Marketing</option>
              <option value="TI">TI</option>
              <option value="Comercial / Liderança">Comercial / Liderança</option>
              <option value="Obsoleto">Obsoleto</option>
            </select>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Decisão Técnica</label>
            <select id="ed-decisao" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option value="Arrumar">Arrumar (Backup)</option>
              <option value="Descartar">Descartar / Peças</option>
            </select>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Status Teto (Opcional)</label>
            <select id="ed-status-teto" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option value="">— Selecionar (Opcional) —</option>
              <option value="Aprovado">Aprovado</option>
              <option value="Reprovado">Reprovado</option>
            </select>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">PC (Pedido de Compra)</label>
            <div class="flex gap-1">
              <input type="url" id="ed-pc-link" placeholder="https://..." class="w-full min-w-0 px-2.5 py-2 rounded-xl border border-slate-300 text-xs" />
              <button type="button" onclick="openPcLinkFromModal()" class="px-2.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold shrink-0" title="Abrir link do PC">↗</button>
            </div>
          </div>
        </div>

        <!-- DADOS DO COLABORADOR (INTEGRAÇÃO COM TERMO E PORTAL COMUM) -->
        <div class="p-3.5 rounded-2xl bg-teal-50/70 border border-teal-200 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <p class="text-xs font-extrabold text-teal-950 flex items-center gap-1.5">
              <i data-lucide="user-check" class="w-4 h-4 text-teal-700"></i>
              Dados do Colaborador (Preenchimento Automático O&amp;CO &amp; Termo)
            </p>
            <span class="px-2 py-0.5 rounded-md bg-teal-100 text-teal-800 text-[10px] font-bold">Base: Lista V2</span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Nome do Colaborador</label>
              <input type="text" id="ed-colab-nome" placeholder="Nome completo" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">E-mail Corporativo</label>
              <input type="email" id="ed-colab-email" placeholder="colaborador@omeletecompany.com" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
          </div>

          <!-- CARGO COM AUTO-PREENCHIMENTO ORGANIZACIONAL -->
          <div class="relative">
            <label class="block text-[11px] font-bold text-teal-900 mb-1">
              Cargo (digite ou selecione para preencher Empresa, Marca, Unidade e Departamento automaticamente)
            </label>
            <div class="flex gap-1.5">
              <input
                type="text"
                id="ed-colab-cargo"
                autocomplete="off"
                onfocus="onCargoInput('ed', true)"
                oninput="onCargoInput('ed', false)"
                placeholder="Ex: Analista de Suporte Técnico Jr., Diretor (a) de Arte Sr., Gerente de Projetos..."
                class="w-full px-3 py-2 rounded-xl border border-teal-300 bg-white text-xs font-semibold focus:outline-none focus:border-teal-600"
              />
              <button type="button" onclick="clearOrgFields('ed')" class="px-2.5 py-2 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-[11px] font-bold text-slate-600 shrink-0" title="Limpar cargo e estrutura">Limpar</button>
            </div>
            <div id="ed-cargo-suggestions" class="hidden absolute left-0 right-0 mt-1 max-h-52 overflow-y-auto bg-white border border-teal-300 rounded-xl shadow-xl z-30 divide-y divide-slate-100"></div>
            <div id="ed-org-matches" class="hidden mt-2 p-2.5 rounded-xl bg-white border border-teal-200 space-y-1.5"></div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Empresa</label>
              <select id="ed-colab-empresa" onchange="onOrgMatrixFieldChange('ed', 'empresa')" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
                <option value="">— Selecionar Empresa —</option>
              </select>
              <div id="ed-new-empresa-box" class="hidden mt-1.5 flex gap-1.5">
                <input type="text" id="ed-new-empresa-input" placeholder="Nova empresa..." class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-teal-300 bg-white text-[11px]" />
                <button type="button" onclick="saveCustomOrgField('ed', 'empresa')" class="px-2.5 py-1 rounded-lg bg-teal-600 hover:bg-teal-700 text-white text-[11px] font-bold">OK</button>
              </div>
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Marca</label>
              <select id="ed-colab-marca" onchange="onOrgMatrixFieldChange('ed', 'marca')" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
                <option value="">— Selecionar Marca —</option>
              </select>
              <div id="ed-new-marca-box" class="hidden mt-1.5 flex gap-1.5">
                <input type="text" id="ed-new-marca-input" placeholder="Nova marca..." class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-teal-300 bg-white text-[11px]" />
                <button type="button" onclick="saveCustomOrgField('ed', 'marca')" class="px-2.5 py-1 rounded-lg bg-teal-600 hover:bg-teal-700 text-white text-[11px] font-bold">OK</button>
              </div>
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Unidade de Negócio</label>
              <select id="ed-colab-unidade" onchange="onOrgMatrixFieldChange('ed', 'unidade')" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
                <option value="">— Selecionar Unidade —</option>
              </select>
              <div id="ed-new-unidade-box" class="hidden mt-1.5 flex gap-1.5">
                <input type="text" id="ed-new-unidade-input" placeholder="Nova unidade..." class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-teal-300 bg-white text-[11px]" />
                <button type="button" onclick="saveCustomOrgField('ed', 'unidade')" class="px-2.5 py-1 rounded-lg bg-teal-600 hover:bg-teal-700 text-white text-[11px] font-bold">OK</button>
              </div>
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Departamento</label>
              <select id="ed-colab-departamento" onchange="onOrgMatrixFieldChange('ed', 'departamento')" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
                <option value="">— Selecionar Departamento —</option>
              </select>
              <div id="ed-new-departamento-box" class="hidden mt-1.5 flex gap-1.5">
                <input type="text" id="ed-new-departamento-input" placeholder="Novo departamento..." class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-teal-300 bg-white text-[11px]" />
                <button type="button" onclick="saveCustomOrgField('ed', 'departamento')" class="px-2.5 py-1 rounded-lg bg-teal-600 hover:bg-teal-700 text-white text-[11px] font-bold">OK</button>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">CPF / CNPJ</label>
              <input type="text" id="ed-colab-doc" oninput="this.value = formatCpfCnpj(this.value)" placeholder="000.000.000-00" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Telefone</label>
              <input type="text" id="ed-colab-tel" oninput="this.value = formatPhone(this.value)" placeholder="(11) 99999-9999" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Gestor</label>
              <input type="text" id="ed-colab-gestor" placeholder="Nome do gestor" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
          </div>
        </div>

        <!-- SOFTWARES & LICENÇAS UTILIZADOS -->
        <div class="p-3.5 rounded-2xl bg-violet-50/75 border border-violet-200 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <p class="text-xs font-extrabold text-violet-950 flex items-center gap-1.5">
                <i data-lucide="package" class="w-4 h-4 text-violet-700"></i>
                Softwares Utilizados &amp; Licenças (Editável)
              </p>
              <p class="text-[11px] text-violet-700">Marque os softwares que o usuário utilizará e ajuste o valor aproximado se necessário.</p>
            </div>
            <div class="flex items-center gap-2">
              <span class="px-2.5 py-1 rounded-lg bg-white border border-violet-200 text-[11px] font-extrabold text-violet-900">
                Licenças: <span id="ed-sw-total">R$ 0,00</span>/mês
              </span>
              <button type="button" onclick="openSoftwaresCatalogModal()" class="text-[11px] font-bold text-violet-700 hover:underline">
                Catálogo
              </button>
            </div>
          </div>

          <div id="ed-sw-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2 max-h-52 overflow-y-auto pr-1"></div>

          <div class="flex flex-wrap items-center gap-2 pt-1 border-t border-violet-200/70">
            <input type="text" id="ed-sw-new-name" placeholder="Novo software (ex: Adobe CC, Figma...)" class="flex-1 min-w-[160px] px-2.5 py-1.5 rounded-lg border border-violet-200 bg-white text-xs" />
            <input type="number" step="0.01" id="ed-sw-new-price" placeholder="R$/mês" class="w-24 px-2.5 py-1.5 rounded-lg border border-violet-200 bg-white text-xs text-right" />
            <button type="button" onclick="quickAddSoftwareInline('ed')" class="px-3 py-1.5 rounded-lg bg-violet-600 hover:bg-violet-700 text-white text-xs font-bold">
              + Incluir Software
            </button>
          </div>
        </div>

        <div>
          <label class="block text-[11px] font-bold text-slate-700 mb-1">Observações Técnicas</label>
          <textarea id="ed-obs" rows="2" placeholder="Anotações sobre reaproveitamento de peças, histórico ou entrega..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs"></textarea>
        </div>

        <!-- FOTOS DO EQUIPAMENTO -->
        <div class="space-y-2">
          <label class="block text-[11px] font-bold text-slate-700">Fotos do Equipamento (até 3 fotos comprimidas)</label>
          <div class="grid grid-cols-3 gap-3">
            <div class="space-y-1.5">
              <div id="preview-photo-0" class="h-24 rounded-xl bg-slate-100 border border-dashed border-slate-300 flex items-center justify-center text-[11px] text-slate-400 overflow-hidden">Sem foto</div>
              <input type="file" accept="image/*" onchange="handlePhotoUpload(event, 0)" class="w-full text-[10px]" />
            </div>
            <div class="space-y-1.5">
              <div id="preview-photo-1" class="h-24 rounded-xl bg-slate-100 border border-dashed border-slate-300 flex items-center justify-center text-[11px] text-slate-400 overflow-hidden">Sem foto</div>
              <input type="file" accept="image/*" onchange="handlePhotoUpload(event, 1)" class="w-full text-[10px]" />
            </div>
            <div class="space-y-1.5">
              <div id="preview-photo-2" class="h-24 rounded-xl bg-slate-100 border border-dashed border-slate-300 flex items-center justify-center text-[11px] text-slate-400 overflow-hidden">Sem foto</div>
              <input type="file" accept="image/*" onchange="handlePhotoUpload(event, 2)" class="w-full text-[10px]" />
            </div>
          </div>
        </div>

        <div class="pt-4 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2.5">
          <button
            type="button"
            onclick="openTermoFromEditModal()"
            class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold shadow-sm transition"
          >
            <i data-lucide="external-link" class="w-4 h-4"></i>
            <span>Gerar Termo Pré-preenchido ↗</span>
          </button>
          <div class="flex items-center gap-2.5">
            <button type="button" onclick="closeEditModal()" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700">
              Cancelar
            </button>
            <button type="submit" class="px-5 py-2 rounded-xl text-xs font-bold bg-blue-600 hover:bg-blue-700 text-white">
              Salvar Registro
            </button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 2: FREELAS (EQUIPAMENTO ALUGADO + PROJETO + SOFTWARES)          -->
  <!-- ===================================================================== -->
  <div id="freela-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closeFreelaModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-2xl w-full overflow-hidden border border-slate-200" onclick="event.stopPropagation()">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <i data-lucide="briefcase" class="w-5 h-5 text-amber-400"></i>
          <div>
            <h3 id="freela-modal-title" class="text-sm font-bold">Cadastrar Equipamento Alugado — Freela</h3>
            <p class="text-[11px] text-slate-400">Notebook, Desktop ou Celular alugado, projeto, dados do freela, gestor e termo</p>
          </div>
        </div>
        <button type="button" onclick="closeFreelaModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-white">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <form id="freela-form" onsubmit="saveFreelaModal(event)" class="p-5 space-y-4 max-h-[84vh] overflow-y-auto">
        <input type="hidden" id="fr-uid" />

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Tipo de Equipamento</label>
            <select id="fr-equip-tipo" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option value="Notebook">Notebook</option>
              <option value="Desktop">Desktop</option>
              <option value="Celular">Celular</option>
            </select>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Tag / Serial / IMEI</label>
            <input type="text" id="fr-tag" placeholder="Ex: 9K2M4X1" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold uppercase" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Patrimônio / ID Locação</label>
            <input type="text" id="fr-patrimonio" required placeholder="Ex: LOC-001" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Marca e Modelo</label>
            <input type="text" id="fr-modelo" required placeholder="Ex: Dell Latitude / iPhone 14" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Configuração</label>
            <input type="text" id="fr-config" placeholder="Ex: i7, 16GB, 512SSD" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Locadora / Fornecedor</label>
            <input type="text" id="fr-locadora" placeholder="Ex: Allugg, Plugify, TecMobile" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
        </div>

        <div class="p-3.5 rounded-2xl bg-amber-50/70 border border-amber-200 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <p class="text-xs font-extrabold text-amber-950">Dados do Freelancer &amp; Preenchimento Automático</p>
            <span class="px-2 py-0.5 rounded-md bg-amber-100 text-amber-900 text-[10px] font-bold">Base: Lista V2</span>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Nome do Freela</label>
              <input type="text" id="fr-nome" required placeholder="Nome completo" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">E-mail do Freela</label>
              <input type="email" id="fr-email" placeholder="freela@empresa.com" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">CPF / CNPJ</label>
              <input type="text" id="fr-doc" oninput="this.value = formatCpfCnpj(this.value)" placeholder="000.000.000-00" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
            <div>
              <label class="block text-[11px] font-bold text-slate-700 mb-1">Telefone / WhatsApp</label>
              <input type="text" id="fr-tel" oninput="this.value = formatPhone(this.value)" placeholder="(11) 99999-9999" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
            </div>
          </div>

          <!-- CARGO COM AUTO-PREENCHIMENTO NO FREELA -->
          <div class="relative pt-1">
            <label class="block text-[11px] font-bold text-amber-950 mb-1">
              Cargo / Função (auto-preenche Empresa, Marca, Unidade e Departamento)
            </label>
            <div class="flex gap-1.5">
              <input
                type="text"
                id="fr-cargo"
                autocomplete="off"
                onfocus="onCargoInput('fr', true)"
                oninput="onCargoInput('fr', false)"
                placeholder="Ex: Editor (a) de Vídeo, Analista de Marketing, Gerente de Projetos..."
                class="w-full px-3 py-2 rounded-xl border border-amber-300 bg-white text-xs font-semibold focus:outline-none focus:border-amber-600"
              />
              <button type="button" onclick="clearOrgFields('fr')" class="px-2.5 py-2 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-[11px] font-bold text-slate-600 shrink-0" title="Limpar cargo e estrutura">Limpar</button>
            </div>
            <div id="fr-cargo-suggestions" class="hidden absolute left-0 right-0 mt-1 max-h-52 overflow-y-auto bg-white border border-amber-300 rounded-xl shadow-xl z-30 divide-y divide-slate-100"></div>
            <div id="fr-org-matches" class="hidden mt-2 p-2.5 rounded-xl bg-white border border-amber-200 space-y-1.5"></div>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Empresa</label>
            <select id="fr-empresa" onchange="onOrgMatrixFieldChange('fr', 'empresa')" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
              <option value="">— Selecionar Empresa —</option>
            </select>
            <div id="fr-new-empresa-box" class="hidden mt-1.5 flex gap-1.5">
              <input type="text" id="fr-new-empresa-input" placeholder="Nova empresa..." class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-amber-300 bg-white text-[11px]" />
              <button type="button" onclick="saveCustomOrgField('fr', 'empresa')" class="px-2.5 py-1 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-[11px] font-bold">OK</button>
            </div>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Marca</label>
            <select id="fr-marca" onchange="onOrgMatrixFieldChange('fr', 'marca')" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
              <option value="">— Selecionar Marca —</option>
            </select>
            <div id="fr-new-marca-box" class="hidden mt-1.5 flex gap-1.5">
              <input type="text" id="fr-new-marca-input" placeholder="Nova marca..." class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-amber-300 bg-white text-[11px]" />
              <button type="button" onclick="saveCustomOrgField('fr', 'marca')" class="px-2.5 py-1 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-[11px] font-bold">OK</button>
            </div>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Unidade de Negócio</label>
            <select id="fr-unidade" onchange="onOrgMatrixFieldChange('fr', 'unidade')" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
              <option value="">— Selecionar Unidade —</option>
            </select>
            <div id="fr-new-unidade-box" class="hidden mt-1.5 flex gap-1.5">
              <input type="text" id="fr-new-unidade-input" placeholder="Nova unidade..." class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-amber-300 bg-white text-[11px]" />
              <button type="button" onclick="saveCustomOrgField('fr', 'unidade')" class="px-2.5 py-1 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-[11px] font-bold">OK</button>
            </div>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Departamento</label>
            <select id="fr-departamento" onchange="onOrgMatrixFieldChange('fr', 'departamento')" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
              <option value="">— Selecionar Departamento —</option>
            </select>
            <div id="fr-new-departamento-box" class="hidden mt-1.5 flex gap-1.5">
              <input type="text" id="fr-new-departamento-input" placeholder="Novo departamento..." class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-amber-300 bg-white text-[11px]" />
              <button type="button" onclick="saveCustomOrgField('fr', 'departamento')" class="px-2.5 py-1 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-[11px] font-bold">OK</button>
            </div>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Gestor Responsável</label>
            <input type="text" id="fr-gestor" required placeholder="Nome do gestor" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <div class="flex items-center justify-between mb-1">
              <label class="block text-[11px] font-bold text-slate-700">Projeto</label>
              <button type="button" onclick="toggleModalNewProjetoBox()" class="text-[10px] font-extrabold text-amber-700 hover:underline">+ Novo Projeto</button>
            </div>
            <select id="fr-projeto" onchange="onFreelaProjetoChange(this.value)" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold">
              <option value="">— Selecionar Projeto —</option>
            </select>
            <div id="fr-new-projeto-box" class="hidden mt-1.5 flex gap-1.5">
              <input
                type="text"
                id="fr-new-projeto-input"
                onkeydown="if(event.key==='Enter'){event.preventDefault(); saveCustomProjeto('modal');}"
                placeholder="Nome do novo projeto..."
                class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-amber-300 bg-white text-[11px]"
              />
              <button type="button" onclick="saveCustomProjeto('modal')" class="px-2.5 py-1 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-[11px] font-bold">OK</button>
            </div>
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Área</label>
            <select id="fr-area" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-semibold bg-white">
              <option value="Marketing">Marketing</option>
              <option value="Administrativo">Administrativo</option>
              <option value="Financeiro">Financeiro</option>
              <option value="TI">TI</option>
              <option value="Comercial / Liderança">Comercial / Liderança</option>
            </select>
          </div>
          <div>
            <div class="flex items-center justify-between mb-1">
              <label class="block text-[11px] font-bold text-slate-700">Status</label>
              <button type="button" onclick="openStatusManagerModal()" class="text-[10px] font-extrabold text-amber-700 hover:underline">Editar opções</button>
            </div>
            <select id="fr-status" onchange="onStatusSelectChange('fr', this.value)" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white"></select>
            <div id="fr-new-status-box" class="hidden mt-1.5 flex gap-1.5">
              <input
                type="text"
                id="fr-new-status-input"
                onkeydown="if(event.key==='Enter'){event.preventDefault(); saveCustomStatus('fr');}"
                placeholder="Novo status..."
                class="flex-1 min-w-0 px-2.5 py-1 rounded-lg border border-amber-300 bg-white text-[11px]"
              />
              <button type="button" onclick="saveCustomStatus('fr')" class="px-2.5 py-1 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-[11px] font-bold">OK</button>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Valor Mensal Aluguel (R$)</label>
            <input type="number" step="0.01" id="fr-valor-mensal" placeholder="0.00" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Início da Locação</label>
            <input type="date" id="fr-inicio" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-slate-700 mb-1">Previsão de Devolução (Alerta 🔔)</label>
            <input type="date" id="fr-fim" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
          </div>
        </div>

        <!-- SOFTWARES & LICENÇAS DO FREELA -->
        <div class="p-3.5 rounded-2xl bg-violet-50/75 border border-violet-200 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <p class="text-xs font-extrabold text-violet-950 flex items-center gap-1.5">
                <i data-lucide="package" class="w-4 h-4 text-violet-700"></i>
                Softwares Utilizados pelo Freela (Editável)
              </p>
              <p class="text-[11px] text-violet-700">Selecione as licenças necessárias e edite o valor aproximado se precisar.</p>
            </div>
            <div class="flex items-center gap-2">
              <span class="px-2.5 py-1 rounded-lg bg-white border border-violet-200 text-[11px] font-extrabold text-violet-900">
                Licenças: <span id="fr-sw-total">R$ 0,00</span>/mês
              </span>
              <button type="button" onclick="openSoftwaresCatalogModal()" class="text-[11px] font-bold text-violet-700 hover:underline">
                Catálogo
              </button>
            </div>
          </div>

          <div id="fr-sw-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2 max-h-52 overflow-y-auto pr-1"></div>

          <div class="flex flex-wrap items-center gap-2 pt-1 border-t border-violet-200/70">
            <input type="text" id="fr-sw-new-name" placeholder="Novo software (ex: Adobe CC, Figma...)" class="flex-1 min-w-[160px] px-2.5 py-1.5 rounded-lg border border-violet-200 bg-white text-xs" />
            <input type="number" step="0.01" id="fr-sw-new-price" placeholder="R$/mês" class="w-24 px-2.5 py-1.5 rounded-lg border border-violet-200 bg-white text-xs text-right" />
            <button type="button" onclick="quickAddSoftwareInline('fr')" class="px-3 py-1.5 rounded-lg bg-violet-600 hover:bg-violet-700 text-white text-xs font-bold">
              + Incluir Software
            </button>
          </div>
        </div>

        <div>
          <label class="block text-[11px] font-bold text-slate-700 mb-1">Link do Gerador de Termo</label>
          <input type="url" id="fr-termo-link" placeholder="https://galoterio.github.io/Criacao-Termo/" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs" />
        </div>

        <div class="pt-4 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2.5">
          <button
            type="button"
            onclick="openTermoFromFreelaModal()"
            class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold shadow-sm transition"
          >
            <i data-lucide="external-link" class="w-4 h-4"></i>
            <span>Abrir Gerador de Termo ↗</span>
          </button>
          <div class="flex items-center gap-2.5">
            <button type="button" onclick="closeFreelaModal()" class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700">
              Cancelar
            </button>
            <button type="submit" class="px-5 py-2 rounded-xl text-xs font-bold bg-amber-600 hover:bg-amber-700 text-white">
              Salvar Freela
            </button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 3: ENGRENAGEM (CONFIGURAÇÕES, ACESSO MESTRE, TETO, RELATÓRIOS)  -->
  <!-- ===================================================================== -->
  <div id="settings-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closeSettingsModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-2xl w-full overflow-hidden border border-slate-200" onclick="event.stopPropagation()">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <i data-lucide="settings" class="w-5 h-5 text-teal-400"></i>
          <div>
            <h3 class="text-sm font-bold">Configurações &amp; Ferramentas</h3>
            <p id="settings-logged-info" class="text-[11px] text-slate-400">Sessão corporativa ativa</p>
          </div>
        </div>
        <button type="button" onclick="closeSettingsModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-white">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <div class="p-5 space-y-5 max-h-[82vh] overflow-y-auto">
        <!-- FERRAMENTAS DE ADMIN & ANALISTA -->
        <div id="settings-tech-tools" class="hidden space-y-4">
          <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 flex flex-wrap items-center justify-between gap-3">
            <div>
              <p class="text-xs font-extrabold text-slate-900">Teto Máximo para Reparo (R$)</p>
              <p class="text-[11px] text-slate-500">Valor de referência para sinalização de orçamento.</p>
            </div>
            <div class="flex items-center gap-2">
              <input type="number" id="settings-ceiling-input" step="50" class="w-28 px-3 py-1.5 rounded-xl border border-slate-300 text-xs font-bold text-right bg-white" />
              <button type="button" onclick="updateCeilingFromSettings()" class="px-3 py-1.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold">Aplicar</button>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <button type="button" onclick="closeSettingsModal(); openPartsCatalogModal();" class="flex items-center gap-2.5 p-3 rounded-xl bg-indigo-50 hover:bg-indigo-100 border border-indigo-200 text-left transition">
              <i data-lucide="shopping-cart" class="w-4 h-4 text-indigo-700"></i>
              <div>
                <div class="text-xs font-bold text-indigo-950">Peças &amp; Lista de Compras</div>
                <div class="text-[10px] text-indigo-700">Preços, links e quantidade a comprar</div>
              </div>
            </button>

            <button type="button" onclick="closeSettingsModal(); openSoftwaresCatalogModal();" class="flex items-center gap-2.5 p-3 rounded-xl bg-violet-50 hover:bg-violet-100 border border-violet-200 text-left transition">
              <i data-lucide="package" class="w-4 h-4 text-violet-700"></i>
              <div>
                <div class="text-xs font-bold text-violet-950">Softwares &amp; Licenças</div>
                <div class="text-[10px] text-violet-700">Catálogo de softwares e valores editáveis</div>
              </div>
            </button>

            <button type="button" onclick="closeSettingsModal(); openStatusManagerModal();" class="flex items-center gap-2.5 p-3 rounded-xl bg-teal-50 hover:bg-teal-100 border border-teal-200 text-left transition">
              <i data-lucide="tag" class="w-4 h-4 text-teal-700"></i>
              <div>
                <div class="text-xs font-bold text-teal-950">Opções de Status</div>
                <div class="text-[10px] text-teal-700">Editar, renomear ou adicionar status</div>
              </div>
            </button>

            <button type="button" onclick="exportManagementHTML()" class="flex items-center gap-2.5 p-3 rounded-xl bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 text-left transition">
              <i data-lucide="file-code" class="w-4 h-4 text-emerald-700"></i>
              <div>
                <div class="text-xs font-bold text-emerald-950">Baixar Relatório HTML p/ Gestão</div>
                <div class="text-[10px] text-emerald-700">Arquivo fechado com gráficos e fotos</div>
              </div>
            </button>

            <button type="button" onclick="exportCSV()" class="flex items-center gap-2.5 p-3 rounded-xl bg-slate-100 hover:bg-slate-200 border border-slate-200 text-left transition">
              <i data-lucide="table" class="w-4 h-4 text-slate-700"></i>
              <div>
                <div class="text-xs font-bold text-slate-900">Exportar CSV (Excel)</div>
                <div class="text-[10px] text-slate-600">Planilha com todos os dados e links PC</div>
              </div>
            </button>

            <button type="button" onclick="closeSettingsModal(); window.print();" class="flex items-center gap-2.5 p-3 rounded-xl bg-slate-100 hover:bg-slate-200 border border-slate-200 text-left transition">
              <i data-lucide="printer" class="w-4 h-4 text-slate-700"></i>
              <div>
                <div class="text-xs font-bold text-slate-900">Imprimir / Salvar PDF</div>
                <div class="text-[10px] text-slate-600">Layout limpo para reunião</div>
              </div>
            </button>
          </div>

          <!-- IMPORTAÇÃO DE PLANILHA ORGANIZACIONAL (.XLSX / .CSV) -->
          <div class="p-3.5 rounded-2xl bg-teal-50/80 border border-teal-200 flex flex-wrap items-center justify-between gap-3">
            <div>
              <p class="text-xs font-extrabold text-teal-950">Base de Preenchimento Automático (Lista de Funcionários V2)</p>
              <p id="settings-org-matrix-info" class="text-[11px] text-teal-800">Carregando combinações organizacionais...</p>
            </div>
            <label class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold cursor-pointer transition">
              <i data-lucide="upload" class="w-3.5 h-3.5"></i>
              <span>Importar .xlsx / .csv</span>
              <input type="file" accept=".xlsx,.xls,.csv" onchange="handleImportOrgSpreadsheet(event)" class="hidden" />
            </label>
          </div>

          <div id="settings-admin-reset-box" class="hidden pt-1">
            <button type="button" onclick="confirmResetData()" class="w-full py-2 rounded-xl bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-700 text-xs font-bold transition">
              Restaurar Dados Originais da Planilha O&amp;CO (23 Notebooks)
            </button>
          </div>
        </div>

        <!-- SIMULAÇÃO DE CAMADAS (APENAS ADMIN / MESTRE) -->
        <div id="settings-layer-switcher" class="hidden p-4 rounded-2xl bg-amber-50 border border-amber-200 space-y-2.5">
          <p class="text-xs font-extrabold text-amber-950">Visualizar Camadas de Acesso (Teste Rápido)</p>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" onclick="setActiveViewRole('Admin'); closeSettingsModal();" class="py-2 rounded-xl bg-slate-900 text-white text-xs font-bold">1. Admin</button>
            <button type="button" onclick="setActiveViewRole('Analista'); closeSettingsModal();" class="py-2 rounded-xl bg-blue-600 text-white text-xs font-bold">2. Analista</button>
            <button type="button" onclick="setActiveViewRole('Comum'); closeSettingsModal();" class="py-2 rounded-xl bg-teal-600 text-white text-xs font-bold">3. Comum</button>
          </div>
        </div>

        <!-- ACESSO RESTRITO (ACESSO MESTRE) -->
        <div class="p-4 rounded-2xl bg-slate-900 text-white space-y-3">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <i data-lucide="lock" class="w-4 h-4 text-amber-400"></i>
              <div>
                <h4 class="text-xs font-extrabold uppercase tracking-wide">Acesso Restrito — Acesso Mestre</h4>
                <p class="text-[10px] text-slate-400">Controle de e-mails autorizados como Admin e Analista</p>
              </div>
            </div>
            <span id="master-status-badge" class="px-2 py-0.5 rounded-md bg-slate-800 text-[10px] font-bold text-slate-300">Bloqueado</span>
          </div>

          <!-- Formulário de desbloqueio Mestre -->
          <form id="master-unlock-form" onsubmit="unlockMasterPanel(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-2">
            <input type="email" id="master-email-input" required placeholder="E-mail Mestre" class="px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-xs text-white" />
            <input type="password" id="master-pass-input" required placeholder="Senha Mestre" class="px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-xs text-white" />
            <button type="submit" class="px-3 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-extrabold">
              Desbloquear Mestre
            </button>
          </form>

          <!-- Painel Mestre Desbloqueado -->
          <div id="master-permissions-panel" class="hidden space-y-3 pt-2 border-t border-slate-800">
            <form onsubmit="addOrUpdateRoleRule(event)" class="grid grid-cols-1 sm:grid-cols-4 gap-2">
              <input type="email" id="perm-new-email" required placeholder="colaborador@omeletecompany.com" class="sm:col-span-2 px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-xs text-white" />
              <select id="perm-new-role" class="px-2.5 py-2 rounded-xl bg-slate-950 border border-slate-700 text-xs text-white font-bold">
                <option value="Admin">Admin</option>
                <option value="Analista">Analista</option>
                <option value="Comum">Comum</option>
              </select>
              <button type="submit" class="px-3 py-2 rounded-xl bg-teal-500 hover:bg-teal-400 text-slate-950 text-xs font-extrabold">
                Autorizar
              </button>
            </form>

            <div id="master-users-list" class="max-h-48 overflow-y-auto space-y-1.5"></div>
          </div>
        </div>

        <!-- APARÊNCIA / PLANO DE FUNDO -->
        <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200 space-y-2">
          <p class="text-xs font-bold text-slate-800">Plano de Fundo</p>
          <div class="flex flex-wrap gap-2">
            <input type="url" id="settings-bg-url" placeholder="Cole URL de imagem de fundo (opcional)" class="flex-1 min-w-[200px] px-3 py-1.5 rounded-xl border border-slate-300 text-xs bg-white" />
            <button type="button" onclick="applyCustomBgUrl()" class="px-3 py-1.5 rounded-xl bg-slate-800 text-white text-xs font-bold">Aplicar URL</button>
            <button type="button" onclick="resetThemeBg()" class="px-3 py-1.5 rounded-xl bg-slate-200 text-slate-700 text-xs font-semibold">Padrão Tech</button>
          </div>
        </div>

        <!-- SAIR / BLOQUEAR -->
        <div class="pt-2 border-t border-slate-200 flex items-center justify-between">
          <span class="text-[11px] text-slate-500">Encerrar sessão corporativa neste navegador</span>
          <button type="button" onclick="logoutSession()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold">
            <i data-lucide="log-out" class="w-3.5 h-3.5"></i>
            <span>Sair / Bloquear</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 4: SELECIONAR PEÇAS DO EQUIPAMENTO                              -->
  <!-- ===================================================================== -->
  <div id="select-parts-modal" class="fixed inset-0 z-[60] hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closeSelectPartsModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-xl w-full overflow-hidden border border-slate-200" onclick="event.stopPropagation()">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div>
          <h3 id="sp-modal-title" class="text-sm font-bold">Selecionar Peças para Reparo</h3>
          <p class="text-[11px] text-slate-400">Marque as peças necessárias para recalcular o custo automaticamente</p>
        </div>
        <button type="button" onclick="closeSelectPartsModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <div id="sp-parts-list" class="p-4 max-h-[60vh] overflow-y-auto divide-y divide-slate-100"></div>
      <div class="px-5 py-3.5 bg-slate-50 border-t border-slate-200 flex items-center justify-between">
        <div class="text-xs font-bold text-slate-700">Total estimado: <span id="sp-total-preview" class="text-sm font-extrabold text-teal-700">R$ 0,00</span></div>
        <div class="flex gap-2">
          <button type="button" onclick="closeSelectPartsModal()" class="px-4 py-2 rounded-xl bg-slate-200 text-slate-700 text-xs font-semibold">Cancelar</button>
          <button type="button" onclick="saveSelectedParts()" class="px-4 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold">Salvar Peças</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 5: CATÁLOGO DE PEÇAS & LISTA DE COMPRAS                         -->
  <!-- ===================================================================== -->
  <div id="parts-catalog-modal" class="fixed inset-0 z-[60] hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closePartsCatalogModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-4xl w-full overflow-hidden border border-slate-200" onclick="event.stopPropagation()">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div>
          <h3 class="text-sm font-bold">Peças &amp; Lista de Compras (Preços e Links Editáveis)</h3>
          <p class="text-[11px] text-slate-400">Ajuste valores unitários e links de compra — os totais atualizam em todo o painel</p>
        </div>
        <button type="button" onclick="closePartsCatalogModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <div class="p-4 space-y-4 max-h-[80vh] overflow-y-auto">
        <form onsubmit="addNewCatalogPart(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-2 p-3 rounded-xl bg-indigo-50 border border-indigo-200">
          <input type="text" id="np-name" required placeholder="Nome da nova peça ou serviço" class="sm:col-span-5 px-3 py-2 rounded-xl border border-indigo-200 bg-white text-xs" />
          <input type="number" step="0.01" id="np-price" required placeholder="Preço R$" class="sm:col-span-2 px-3 py-2 rounded-xl border border-indigo-200 bg-white text-xs text-right" />
          <input type="url" id="np-url" placeholder="Link de compra (opcional)" class="sm:col-span-3 px-3 py-2 rounded-xl border border-indigo-200 bg-white text-xs" />
          <button type="submit" class="sm:col-span-2 px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold">+ Adicionar</button>
        </form>
        <div class="overflow-x-auto border border-slate-200 rounded-xl">
          <table class="w-full text-left border-collapse text-xs">
            <thead>
              <tr class="bg-slate-100 text-slate-700 text-[11px] uppercase">
                <th class="py-2.5 px-3 font-bold">Peça / Serviço</th>
                <th class="py-2.5 px-3 font-bold text-right">Preço (R$)</th>
                <th class="py-2.5 px-3 font-bold">Link de Referência</th>
                <th class="py-2.5 px-3 font-bold text-center">Qtd Aprov.</th>
                <th class="py-2.5 px-3 font-bold text-right">Subtotal</th>
                <th class="py-2.5 px-3 font-bold text-right">Ação</th>
              </tr>
            </thead>
            <tbody id="tbody-parts-catalog" class="divide-y divide-slate-200"></tbody>
          </table>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 5B: CATÁLOGO DE SOFTWARES & LICENÇAS (EDITÁVEL)                 -->
  <!-- ===================================================================== -->
  <div id="softwares-catalog-modal" class="fixed inset-0 z-[65] hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closeSoftwaresCatalogModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-4xl w-full overflow-hidden border border-slate-200" onclick="event.stopPropagation()">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div>
          <h3 class="text-sm font-bold">Catálogo de Softwares &amp; Licenças (Editável)</h3>
          <p class="text-[11px] text-slate-400">Edite nomes, categorias e valores mensais aproximados — os gráficos atualizam na hora</p>
        </div>
        <button type="button" onclick="closeSoftwaresCatalogModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <div class="p-4 space-y-4 max-h-[80vh] overflow-y-auto">
        <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-xl bg-violet-50 border border-violet-200">
          <span class="text-xs font-bold text-violet-900">Gasto Mensal Consolidado em Licenças Ativas:</span>
          <span id="sw-catalog-total-monthly" class="text-base font-extrabold text-violet-950">R$ 0,00</span>
        </div>

        <form onsubmit="addNewCatalogSoftware(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-2 p-3 rounded-xl bg-slate-50 border border-slate-200">
          <input type="text" id="nsw-name" required placeholder="Nome do software (ex: AutoCAD, Miro, ChatGPT...)" class="sm:col-span-5 px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
          <input type="text" id="nsw-cat" placeholder="Categoria (ex: Design, IA, TI)" class="sm:col-span-3 px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
          <input type="number" step="0.01" id="nsw-price" required placeholder="R$/mês" class="sm:col-span-2 px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs text-right" />
          <button type="submit" class="sm:col-span-2 px-3 py-2 rounded-xl bg-violet-600 hover:bg-violet-700 text-white text-xs font-bold">+ Adicionar</button>
        </form>

        <div class="overflow-x-auto border border-slate-200 rounded-xl">
          <table class="w-full text-left border-collapse text-xs">
            <thead>
              <tr class="bg-slate-100 text-slate-700 text-[11px] uppercase">
                <th class="py-2.5 px-3 font-bold">Software</th>
                <th class="py-2.5 px-3 font-bold">Categoria</th>
                <th class="py-2.5 px-3 font-bold text-right">Valor Mensal (R$)</th>
                <th class="py-2.5 px-3 font-bold text-center">Notebooks</th>
                <th class="py-2.5 px-3 font-bold text-center">Freelas</th>
                <th class="py-2.5 px-3 font-bold text-right">Subtotal/mês</th>
                <th class="py-2.5 px-3 font-bold text-right">Ação</th>
              </tr>
            </thead>
            <tbody id="tbody-softwares-catalog" class="divide-y divide-slate-200"></tbody>
          </table>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 6: SELETOR RÁPIDO PARA GERAR TERMO                              -->
  <!-- ===================================================================== -->
  <div id="termo-picker-modal" class="fixed inset-0 z-[60] hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closeTermoPickerModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-lg w-full overflow-hidden border border-slate-200" onclick="event.stopPropagation()">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div>
          <h3 class="text-sm font-bold">Gerar Termo no Link Oficial</h3>
          <p class="text-[11px] text-slate-400">Escolha um equipamento para pré-preencher o Criacao-Termo</p>
        </div>
        <button type="button" onclick="closeTermoPickerModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <div id="termo-picker-list" class="max-h-80 overflow-y-auto divide-y divide-slate-100"></div>
      <div class="px-5 py-3 bg-slate-50 border-t border-slate-200 flex justify-between items-center">
        <a href="https://galoterio.github.io/Criacao-Termo/" target="_blank" rel="noopener" class="text-xs font-bold text-teal-700 hover:underline">Abrir Criacao-Termo em branco ↗</a>
        <button type="button" onclick="closeTermoPickerModal()" class="px-3.5 py-1.5 rounded-xl bg-slate-200 text-slate-700 text-xs font-semibold">Fechar</button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 6B: GERENCIAR OPÇÕES DE STATUS (EDITÁVEL)                       -->
  <!-- ===================================================================== -->
  <div id="status-manager-modal" class="fixed inset-0 z-[70] hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closeStatusManagerModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-lg w-full overflow-hidden border border-slate-200" onclick="event.stopPropagation()">
      <div class="px-5 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <i data-lucide="tag" class="w-5 h-5 text-teal-400"></i>
          <div>
            <h3 class="text-sm font-bold">Gerenciar Opções de Status</h3>
            <p class="text-[11px] text-slate-400">Edite, renomeie ou adicione novos status para Notebooks e Freelas</p>
          </div>
        </div>
        <button type="button" onclick="closeStatusManagerModal()" class="p-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>
      <div class="p-4 space-y-4 max-h-[75vh] overflow-y-auto">
        <form onsubmit="addStatusFromManager(event)" class="flex gap-2">
          <input
            type="text"
            id="sm-new-status-input"
            required
            placeholder="Novo status (ex: Em manutenção, Aguardando devolução...)"
            class="flex-1 px-3 py-2 rounded-xl border border-slate-300 text-xs focus:outline-none focus:border-teal-600"
          />
          <button type="submit" class="px-4 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold shrink-0">
            + Adicionar
          </button>
        </form>

        <div id="sm-status-list" class="space-y-2"></div>

        <p class="text-[11px] text-slate-500">
          Dica: ao renomear um status aqui, todos os notebooks e freelas vinculados a ele são atualizados automaticamente.
        </p>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL 7: CONFIRMAÇÃO CUSTOMIZADA (SEM ALERT/CONFIRM NATIVO)           -->
  <!-- ===================================================================== -->
  <div id="confirm-modal" class="fixed inset-0 z-[80] hidden items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4 no-print" onclick="closeConfirmModal()">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full p-5 space-y-4 border border-slate-200" onclick="event.stopPropagation()">
      <h3 id="confirm-title" class="text-sm font-extrabold text-slate-900">Confirmar Ação</h3>
      <p id="confirm-message" class="text-xs text-slate-600 leading-relaxed"></p>
      <div class="flex justify-end gap-2 pt-2">
        <button type="button" onclick="closeConfirmModal()" class="px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold">Cancelar</button>
        <button type="button" id="confirm-ok-btn" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold">Confirmar</button>
      </div>
    </div>
  </div>

  <!-- MODAL 8: LIGHTBOX DE FOTOS -->
  <div id="lightbox-modal" class="fixed inset-0 z-[85] hidden items-center justify-center bg-slate-950/90 p-4 no-print" onclick="closeLightbox()">
    <div class="max-w-3xl w-full flex flex-col items-center gap-3" onclick="event.stopPropagation()">
      <img id="lightbox-img" src="" alt="Foto do equipamento" class="max-h-[80vh] rounded-2xl shadow-2xl border border-slate-700 object-contain" />
      <div class="flex items-center gap-3">
        <span id="lightbox-caption" class="text-xs font-semibold text-white"></span>
        <button type="button" onclick="closeLightbox()" class="px-3 py-1 rounded-lg bg-slate-800 text-white text-xs font-bold">Fechar</button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // CONSTANTES, CREDENCIAIS MESTRE E DADOS INICIAIS (23 NOTEBOOKS O&CO)
    // =========================================================================
    const STORAGE_KEY = 'suporte_tech_oco_state_v5';
    const AUTH_USERS_KEY = 'suporte_tech_oco_users_v5';
    const AUTH_ROLES_KEY = 'suporte_tech_oco_roles_v5';
    const AUTH_SESSION_KEY = 'suporte_tech_oco_session_v5';
    const THEME_BG_KEY = 'suporte_tech_oco_bg_v5';

    const TERMO_URL = 'https://galoterio.github.io/Criacao-Termo/';
    const MASTER_EMAIL = 'suporte.admin@omeletecompany.com';
    const MASTER_PASS = 'infg3a2i1';

    const BLOCKED_PERSONAL_DOMAINS = [
      'gmail.com', 'googlemail.com', 'hotmail.com', 'hotmail.com.br',
      'outlook.com', 'outlook.com.br', 'live.com', 'msn.com',
      'yahoo.com', 'yahoo.com.br', 'icloud.com', 'me.com',
      'uol.com.br', 'bol.com.br', 'terra.com.br', 'ig.com.br', 'protonmail.com'
    ];

    const DEFAULT_PARTS = [
      { id: 'P01', name: 'Bateria Dell Latitude 3420 (Interna)', price: 290, url: 'https://lista.mercadolivre.com.br/bateria-dell-latitude-3420' },
      { id: 'P02', name: 'Webcam / Módulo Câmera Dell Latitude 3420', price: 140, url: 'https://lista.mercadolivre.com.br/webcam-camera-dell-latitude-3420' },
      { id: 'P03', name: 'Memória RAM 8 GB DDR4 Notebook (SODIMM)', price: 165, url: 'https://lista.mercadolivre.com.br/memoria-notebook-8gb-ddr4' },
      { id: 'P04', name: 'Memória RAM 16 GB DDR4 Notebook (SODIMM)', price: 295, url: 'https://lista.mercadolivre.com.br/memoria-notebook-16gb-ddr4' },
      { id: 'P05', name: 'Teclado Dell Inspiron 3530 / Latitude (ABNT2)', price: 185, url: 'https://lista.mercadolivre.com.br/teclado-dell-inspiron-3530' },
      { id: 'P06', name: 'Trackpad / Touchpad Dell Latitude 3420', price: 155, url: 'https://lista.mercadolivre.com.br/touchpad-dell-latitude-3420' },
      { id: 'P07', name: 'Limpeza Interna + Pasta Térmica (Superaquecimento)', price: 130, url: '' },
      { id: 'P08', name: 'Tela AMOLED + Dobradiça Galaxy Book 3 Ultra', price: 1850, url: 'https://lista.mercadolivre.com.br/tela-samsung-galaxy-book-3-ultra' },
      { id: 'P09', name: 'SSD NVMe M.2 256 GB', price: 210, url: 'https://lista.mercadolivre.com.br/ssd-nvme-256gb' },
      { id: 'P10', name: 'SSD NVMe M.2 512 GB', price: 340, url: 'https://lista.mercadolivre.com.br/ssd-nvme-512gb' },
      { id: 'P11', name: 'Mão de Obra Técnica / Troca de Peças', price: 150, url: '' }
    ];

    const DEFAULT_SOFTWARES = [
      { id: 'SW01', name: 'Google Workspace Business', category: 'Produtividade', price: 85 },
      { id: 'SW02', name: 'Microsoft 365 (Pacote Office)', category: 'Produtividade', price: 75 },
      { id: 'SW03', name: 'Adobe Creative Cloud (Completo)', category: 'Design / Vídeo', price: 320 },
      { id: 'SW04', name: 'Adobe App Único (Photoshop / Premiere)', category: 'Design / Vídeo', price: 125 },
      { id: 'SW05', name: 'Figma Professional', category: 'Design / UX', price: 85 },
      { id: 'SW06', name: 'Canva Pro / Equipes', category: 'Design / Mkt', price: 45 },
      { id: 'SW07', name: 'Slack Pro', category: 'Comunicação', price: 45 },
      { id: 'SW08', name: 'Notion Plus / Business', category: 'Gestão', price: 60 },
      { id: 'SW09', name: 'Power BI Pro', category: 'Dados / BI', price: 60 },
      { id: 'SW10', name: 'Zoom Pro', category: 'Comunicação', price: 85 },
      { id: 'SW11', name: 'Jira / Confluence (Atlassian)', category: 'TI / Projetos', price: 50 },
      { id: 'SW12', name: 'GitHub Copilot / IDE (Dev)', category: 'TI / Dev', price: 110 },
      { id: 'SW13', name: 'Antivírus Corporativo / EDR', category: 'Segurança', price: 35 }
    ];

    // BASE OFICIAL: Lista de funcionários atualizada V2.xlsx (Empresa | Cargo | Marca | Unidade de Negócio | Departamento)
    const EMP_CCXP = 'CCXP EVENTOS LTDA';
    const EMP_EV = 'EVENTOS E LIVE EXPERIENCES PRODUCAO LTDA';
    const EMP_GC = 'GAMESCOM LATAM LTDA';
    const EMP_GAU = 'GAULES PRODUCAO AUDIOVISUAL E ESPORTIVA LTDA';
    const EMP_MG = 'MUNDO GEEK COMERCIO ELETRONICO DE PRESENTES LTDA';
    const EMP_OME = 'OMELETE DESENVOLVIMENTO CULTURAL LTDA';

    const DEFAULT_ORG_MATRIX = [
      [EMP_CCXP, 'Analista de Business Intelligence', 'CCXP', 'Live Experience', 'MARKETING'],
      [EMP_CCXP, 'Analista de Moderação de Redes Sociais', 'CCXP', 'Live Experience', 'MARKETING - SOCIAL MEDIA'],
      [EMP_CCXP, 'Chief of Content & Studios Officer', 'CCXP', 'Live Experience', 'GESTÃO BU/CORPORATIVA'],
      [EMP_CCXP, 'Coordenador (a) de Social Media', 'CCXP', 'Live Experience', 'MARKETING - SOCIAL MEDIA'],
      [EMP_CCXP, 'Coordenador de Growth Marketing', 'CCXP', 'Live Experience', 'MARKETING - BI'],
      [EMP_CCXP, 'Coordenador(a) Pós Produção', 'CCXP', 'Live Experience', 'AUDIOVISUAL'],
      [EMP_CCXP, 'Desenvolvedor(a) Full Stack Pleno', 'CCXP', 'Live Experience', 'PRODUTO/GERENCIAMENTO'],
      [EMP_CCXP, 'Diretor (a) de Arte Pl.', 'CCXP', 'Live Experience', 'MARKETING - CRIAÇÃO'],
      [EMP_CCXP, 'Diretor (a) de Arte Sr.', 'CCXP', 'Live Experience', 'MARKETING - CRIAÇÃO'],
      [EMP_CCXP, 'Diretor Sócio', 'CCXP', 'Live Experience', 'GESTÃO BU/CORPORATIVA'],
      [EMP_CCXP, 'Diretor(a) Artístico e Criativo', 'CCXP', 'Live Experience', 'GESTÃO BU/CORPORATIVA'],
      [EMP_CCXP, 'Editor (a) de Vídeo', 'CCXP', 'Live Experience', 'AUDIOVISUAL'],
      [EMP_CCXP, 'Especialista em Marketing', 'CCXP', 'Live Experience', 'MARKETING'],
      [EMP_CCXP, 'Especialista em Projetos', 'CCXP', 'Live Experience', 'PRODUTO/GERENCIAMENTO'],
      [EMP_CCXP, 'Gerente de Marketing e Comunicação', 'CCXP', 'Live Experience', 'MARKETING - CRIAÇÃO'],
      [EMP_CCXP, 'Gerente de Projetos', 'CCXP', 'Live Experience', 'PRODUTO/GERENCIAMENTO'],
      [EMP_CCXP, 'Gerente de Projetos Sr.', 'CCXP', 'Live Experience', 'PRODUTO/GERENCIAMENTO'],
      [EMP_EV, 'Analista de Atendimento Jr.', 'O&CO', 'Live Experience', 'NEGOCIOS - CLIENT SUCESS'],
      [EMP_EV, 'Analista de Mídia Jr.', 'CCXP', 'Live Experience', 'MARKETING - MIDIA'],
      [EMP_EV, 'Analista de Planejamento Pl.', 'O&CO', 'Live Experience', 'NEGOCIOS - PLANEJAMENTO'],
      [EMP_EV, 'Analista de Planejamento Sr.', 'O&CO', 'Live Experience', 'NEGOCIOS - PLANEJAMENTO'],
      [EMP_EV, 'Arquiteto (a)', 'O&CO', 'Live Experience', 'PRODUÇÃO'],
      [EMP_EV, 'Chief Strategy Officer', 'O&CO', 'O&CO', 'NEGOCIOS'],
      [EMP_EV, 'Diretor de Planejamento', 'O&CO', 'Live Experience', 'NEGOCIOS - PLANEJAMENTO'],
      [EMP_EV, 'Diretora de Experiência do Cliente', 'O&CO', 'Live Experience', 'NEGOCIOS'],
      [EMP_EV, 'Especialista de Planejamento', 'O&CO', 'Live Experience', 'NEGOCIOS - PLANEJAMENTO'],
      [EMP_EV, 'Executivo de Vendas Jr', 'O&CO', 'Live Experience', 'NEGOCIOS - VENDAS & DIREÇÃO'],
      [EMP_EV, 'Gerente de Arquitetura', 'O&CO', 'Live Experience', 'PRODUÇÃO'],
      [EMP_EV, 'Gerente de Atendimento', 'O&CO', 'Live Experience', 'NEGOCIOS - CLIENT SUCESS'],
      [EMP_EV, 'Gerente de Operações', 'O&CO', 'Live Experience', 'PRODUÇÃO'],
      [EMP_EV, 'Gerente de Planejamento de Produção', 'O&CO', 'Live Experience', 'PRODUÇÃO'],
      [EMP_EV, 'Gerente de Projetos', 'O&CO', 'Live Experience', 'PRODUÇÃO'],
      [EMP_EV, 'Gerente de Projetos', 'SFX', 'Live Experience', 'PRODUTO/GERENCIAMENTO'],
      [EMP_EV, 'Gerente de Vendas', 'O&CO', 'Live Experience', 'NEGOCIOS - VENDAS & DIREÇÃO'],
      [EMP_EV, 'Head de Growth e Aquisição', 'CCXP', 'Live Experience', 'MARKETING'],
      [EMP_EV, 'Head de Produção', 'O&CO', 'Live Experience', 'PRODUÇÃO'],
      [EMP_GC, 'Analista de Marketing Senior', 'GAMESCOM', 'Live Experience', 'MARKETING'],
      [EMP_GC, 'Analista de Mídias Sociais Sr.', 'GAMESCOM', 'Live Experience', 'MARKETING'],
      [EMP_GC, 'Coordenador (a) de Marketing', 'GAMESCOM', 'Live Experience', 'MARKETING'],
      [EMP_GC, 'Coordenador de Projetos', 'GAMESCOM', 'Live Experience', 'PRODUTO/GERENCIAMENTO'],
      [EMP_GC, 'Diretor (a) de Arte Sr.', 'GAMESCOM', 'Live Experience', 'MARKETING - CRIAÇÃO'],
      [EMP_GC, 'Especialista de Operações', 'GAMESCOM', 'Live Experience', 'PRODUÇÃO'],
      [EMP_GC, 'General Manager', 'GAMESCOM', 'Live Experience', 'PRODUÇÃO'],
      [EMP_GAU, 'Analista de Desempenho', 'G3X F.C.', 'eSports', 'DESPORTISTA'],
      [EMP_GAU, 'Analista de Fidelidade e Comunidade', 'GAULES', 'eSports', 'COMUNIDADE & INOVAÇÃO'],
      [EMP_GAU, 'Analista de Produção Júnior', 'GAULES', 'eSports', 'PRODUÇÃO'],
      [EMP_GAU, 'Analista de Relacionamento com Sócios', 'GAULES', 'eSports', 'PRODUTO/GERENCIAMENTO'],
      [EMP_GAU, 'ARTISTA 3 D', 'GAULES', 'eSports', 'MARKETING'],
      [EMP_GAU, 'Auxiliar Técnico G3XFC', 'G3X F.C.', 'eSports', 'DESPORTISTA'],
      [EMP_GAU, 'Coordenador (a) de Marketing', 'GAULES', 'eSports', 'MARKETING'],
      [EMP_GAU, 'Desenvolvedor Full Stack Jr', 'G3X F.C.', 'eSports', 'TECH - DESENVOLVIMENTO'],
      [EMP_GAU, 'Desenvolvedor Full Stack Pleno', 'GAULES', 'eSports', 'TECH - DESENVOLVIMENTO'],
      [EMP_GAU, 'Diretor (a) de Arte Sr.', 'GAULES', 'eSports', 'CRIAÇÃO E CONTEUDO'],
      [EMP_GAU, 'Diretor de Estratégia e Negócios', 'GAULES', 'eSports', 'COMUNIDADE & INOVAÇÃO'],
      [EMP_GAU, 'Diretor de Transmissão e Parcerias', 'GAULES', 'eSports', 'GESTÃO BU/CORPORATIVA'],
      [EMP_GAU, 'Diretor Sócio', 'GAULES', 'eSports', 'GESTÃO BU/CORPORATIVA'],
      [EMP_GAU, 'Gerente de Marketing', 'GAULES', 'eSports', 'MARKETING'],
      [EMP_MG, 'Analista de Atendimento Jr.', 'MUNDO TICKET', 'Live Experience', 'OPERAÇÕES E CREDENCIAMENTO'],
      [EMP_MG, 'Analista de Atendimento Pl.', 'MUNDO TICKET', 'Live Experience', 'SAC'],
      [EMP_MG, 'Analista de Operações de Ticketing Pl.', 'MUNDO TICKET', 'Live Experience', 'OPERAÇÕES E CREDENCIAMENTO'],
      [EMP_MG, 'Analista de Testes Jr', 'MUNDO TICKET', 'Live Experience', 'TECH - DESENVOLVIMENTO'],
      [EMP_MG, 'Analista UX Sr.', 'MUNDO TICKET', 'Live Experience', 'TECH - DESENVOLVIMENTO'],
      [EMP_MG, 'Assistente de Atendimento', 'MUNDO TICKET', 'Live Experience', 'SAC'],
      [EMP_MG, 'Assistente de Credenciamento', 'MUNDO TICKET', 'Live Experience', 'OPERAÇÕES E CREDENCIAMENTO'],
      [EMP_MG, 'Auxiliar de Credenciamento', 'MUNDO TICKET', 'Live Experience', 'OPERAÇÕES E CREDENCIAMENTO'],
      [EMP_MG, 'Desenvolvedor (a) Pleno', 'MUNDO TICKET', 'Live Experience', 'TECH - DESENVOLVIMENTO'],
      [EMP_MG, 'Desenvolvedor FullStack Sr', 'MUNDO TICKET', 'Live Experience', 'TECH - DESENVOLVIMENTO'],
      [EMP_MG, 'Desenvolvedora FullStack Jr.', 'MUNDO TICKET', 'Live Experience', 'TECH - DESENVOLVIMENTO'],
      [EMP_MG, 'Gerente de Produto', 'MUNDO TICKET', 'Live Experience', 'TECH - DESENVOLVIMENTO'],
      [EMP_MG, 'Head de Atendimento & Ticketeira', 'MUNDO TICKET', 'Live Experience', 'SAC'],
      [EMP_OME, 'Analista de Atendimento B2B Pleno', 'O&CO', 'Mídia & Conteúdo', 'NEGOCIOS - CLIENT SUCESS'],
      [EMP_OME, 'Analista de Comunicação Interna Junior', 'O&CO', 'O&CO', 'TREINAMENTO, DESENVOLVIMENTO E COMUNICAÇÃO'],
      [EMP_OME, 'Analista de Contentops Sr.', 'O&CO', 'O&CO', 'FORMALIZAÇÕES'],
      [EMP_OME, 'Analista de Conteúdo e Comunidade', 'OMELETE', 'Mídia & Conteúdo', 'CONTEUDO'],
      [EMP_OME, 'Analista de Contratos Pleno', 'O&CO', 'O&CO', 'FORMALIZAÇÕES'],
      [EMP_OME, 'Analista de Dados Jr', 'OMELETE', 'Mídia & Conteúdo', 'PRODUTO/GERENCIAMENTO'],
      [EMP_OME, 'Analista de Facilities Sr.', 'O&CO', 'O&CO', 'CEO'],
      [EMP_OME, 'Analista de Operações Comerciais Sr.', 'O&CO', 'O&CO', 'FINANÇAS : CONTROLADORIA'],
      [EMP_OME, 'Analista de Planejamento Comercial Sênior', 'O&CO', 'Mídia & Conteúdo', 'NEGOCIOS - PLANEJAMENTO'],
      [EMP_OME, 'Analista de Planejamento Financeiro Sr.', 'O&CO', 'O&CO', 'FINANÇAS : CONTROLADORIA'],
      [EMP_OME, 'Analista de Planejamento Pleno', 'O&CO', 'eSports', 'NEGOCIOS - PLANEJAMENTO'],
      [EMP_OME, 'Analista de Planejamento Sr.', 'O&CO', 'eSports', 'NEGOCIOS - PLANEJAMENTO'],
      [EMP_OME, 'Analista de Produção Pleno', 'OMELETE', 'Mídia & Conteúdo', 'AUDIOVISUAL'],
      [EMP_OME, 'Analista de Produto Pl', 'OMELETE', 'Mídia & Conteúdo', 'TECH - DESENVOLVIMENTO'],
      [EMP_OME, 'Analista de Redes Sociais', 'OMELETE', 'Mídia & Conteúdo', 'MARKETING - SOCIAL MEDIA'],
      [EMP_OME, 'Analista de Redes Sociais Pl.', 'OMELETE', 'Mídia & Conteúdo', 'MARKETING - SOCIAL MEDIA'],
      [EMP_OME, 'Analista de RH Jr.', 'O&CO', 'O&CO', 'DEPARTAMENTO PESSOAL'],
      [EMP_OME, 'Analista de RH Pl.', 'O&CO', 'O&CO', 'TREINAMENTO, DESENVOLVIMENTO E COMUNICAÇÃO'],
      [EMP_OME, 'Analista de RH Sr.', 'O&CO', 'O&CO', 'DEPARTAMENTO PESSOAL'],
      [EMP_OME, 'Analista de Sales Ops Jr.', 'O&CO', 'O&CO', 'TECH - DESENVOLVIMENTO'],
      [EMP_OME, 'Analista de Suporte e Infraestrutura Pleno', 'O&CO', 'O&CO', 'TECH - SUPORTE & INFRAESTRUTURA'],
      [EMP_OME, 'Analista de Suporte e Infraestrutura Sênior', 'O&CO', 'O&CO', 'TECH - SUPORTE & INFRAESTRUTURA'],
      [EMP_OME, 'Analista de Suporte Técnico Jr.', 'O&CO', 'O&CO', 'TECH - SUPORTE & INFRAESTRUTURA'],
      [EMP_OME, 'Analista Financeiro Pl.', 'O&CO', 'O&CO', 'FINANÇAS : OPERAÇÕES FINANCEIRAS'],
      [EMP_OME, 'Analista Financeiro Sr.', 'O&CO', 'O&CO', 'COMPRAS'],
      [EMP_OME, 'Analista Financeiro Sr.', 'O&CO', 'O&CO', 'FINANÇAS : CONTROLADORIA'],
      [EMP_OME, 'Analista Financeiro Sr.', 'O&CO', 'O&CO', 'FINANÇAS : OPERAÇÕES FINANCEIRAS'],
      [EMP_OME, 'Assistente ADM/Financeiro', 'O&CO', 'O&CO', 'FINANÇAS : ADM/FACILITIES'],
      [EMP_OME, 'Assistente de Designer', 'OMELETE', 'Mídia & Conteúdo', 'MARKETING - SOCIAL MEDIA'],
      [EMP_OME, 'CEO - Chief Executive Officer', 'O&CO', 'O&CO', 'CEO'],
      [EMP_OME, 'Chief Business Officer', 'O&CO', 'O&CO', 'NEGOCIOS'],
      [EMP_OME, 'Chief Finance Officer', 'O&CO', 'O&CO', 'CORPORATIVO'],
      [EMP_OME, 'Chief Operations, Tech & People Officer', 'O&CO', 'O&CO', 'OPERAÇÕES E PESSOAS'],
      [EMP_OME, 'Chief Product Officer - Pop Culture', 'OMELETE', 'Mídia & Conteúdo', 'GESTÃO BU/CORPORATIVA'],
      [EMP_OME, 'Cientista de Dados Pleno', 'O&CO', 'O&CO', 'DADOS'],
      [EMP_OME, 'Client Success Specialist', 'O&CO', 'eSports', 'NEGOCIOS - CLIENT SUCESS'],
      [EMP_OME, 'Client Success Sr Analyst', 'O&CO', 'eSports', 'NEGOCIOS - CLIENT SUCESS'],
      [EMP_OME, 'Coordenador (a) de Adops', 'O&CO', 'Mídia & Conteúdo', 'NEGOCIOS - PERFORMANCE'],
      [EMP_OME, 'Coordenador (a) de Compras', 'O&CO', 'O&CO', 'COMPRAS'],
      [EMP_OME, 'Coordenador (a) de Conteúdo', 'OMELETE', 'Mídia & Conteúdo', 'CONTEUDO'],
      [EMP_OME, 'Coordenador de People Journey', 'O&CO', 'O&CO', 'TREINAMENTO, DESENVOLVIMENTO E COMUNICAÇÃO']
    ].map(function (r) {
      return { empresa: r[0], cargo: r[1], marca: r[2], unidade: r[3], departamento: r[4] };
    });

    const DEFAULT_EMPRESAS = [EMP_CCXP, EMP_EV, EMP_GC, EMP_GAU, EMP_MG, EMP_OME];
    const DEFAULT_MARCAS = ['CCXP', 'GAMESCOM', 'GAULES', 'G3X F.C.', 'MUNDO TICKET', 'O&CO', 'OMELETE', 'SFX', 'EGGZ', 'LiveXP'];
    const DEFAULT_UNIDADES_NEGOCIO = ['Live Experience', 'Mídia & Conteúdo', 'O&CO', 'eSports'];
    const DEFAULT_PROJETOS = ['CCXP', 'Gamescom', 'CCXP MX', 'SFX'];
    const DEFAULT_STATUS_OPTIONS = ['Alugado', 'Novo', 'Usado', 'Backup', 'Obsoleto', 'Em reparo'];
    const DEFAULT_DEPARTAMENTOS = [
      'AUDIOVISUAL', 'CEO', 'COMPRAS', 'COMUNIDADE & INOVAÇÃO', 'CONTEUDO',
      'CORPORATIVO', 'CRIAÇÃO E CONTEUDO', 'DADOS', 'DEPARTAMENTO PESSOAL',
      'DESPORTISTA', 'FINANÇAS : ADM/FACILITIES', 'FINANÇAS : CONTROLADORIA',
      'FINANÇAS : OPERAÇÕES FINANCEIRAS', 'FORMALIZAÇÕES', 'GESTÃO BU/CORPORATIVA',
      'MARKETING', 'MARKETING - BI', 'MARKETING - CRIAÇÃO', 'MARKETING - MIDIA',
      'MARKETING - SOCIAL MEDIA', 'NEGOCIOS', 'NEGOCIOS - CLIENT SUCESS',
      'NEGOCIOS - PERFORMANCE', 'NEGOCIOS - PLANEJAMENTO', 'NEGOCIOS - VENDAS & DIREÇÃO',
      'OPERAÇÕES E CREDENCIAMENTO', 'OPERAÇÕES E PESSOAS', 'PRODUÇÃO',
      'PRODUTO/GERENCIAMENTO', 'SAC', 'TECH - DESENVOLVIMENTO',
      'TECH - SUPORTE & INFRAESTRUTURA', 'TREINAMENTO, DESENVOLVIMENTO E COMUNICAÇÃO'
    ];

    const DEFAULT_PERSONAS = [
      {
        id: 'persona-adm',
        name: 'Administrativo & Operacional',
        area: 'Administrativo',
        models: [
          { modelo: 'Dell Latitude 3440', config: 'i5 13ª Ger, 16GB RAM, SSD 256GB', sistema: 'Windows', garantia: '36 meses Dell ProSupport' },
          { modelo: 'Lenovo ThinkPad E14 Gen 5', config: 'i5 13ª Ger, 16GB RAM, SSD 256GB', sistema: 'Windows', garantia: '24 meses Lenovo' }
        ]
      },
      {
        id: 'persona-fin',
        name: 'Financeiro, Controladoria & BI',
        area: 'Financeiro',
        models: [
          { modelo: 'Dell Latitude 5540 (Teclado Numérico)', config: 'i7 13ª Ger, 16GB RAM, SSD 512GB', sistema: 'Windows', garantia: '36 meses Dell ProSupport' },
          { modelo: 'Lenovo ThinkPad T16', config: 'i7 13ª Ger, 16GB RAM, SSD 512GB', sistema: 'Windows', garantia: '36 meses Lenovo' }
        ]
      },
      {
        id: 'persona-mkt',
        name: 'Marketing, Audiovisual & Design',
        area: 'Marketing',
        models: [
          { modelo: 'MacBook Pro 14" M3 Pro', config: 'Apple M3 Pro, 18GB RAM, SSD 512GB', sistema: 'macOS', garantia: '12 meses AppleCare' },
          { modelo: 'MacBook Air 13" M3', config: 'Apple M3, 16GB RAM, SSD 512GB', sistema: 'macOS', garantia: '12 meses AppleCare' }
        ]
      },
      {
        id: 'persona-ti',
        name: 'TI, Infraestrutura & Desenvolvimento',
        area: 'TI',
        models: [
          { modelo: 'MacBook Pro 14" M3', config: 'Apple M3, 16GB RAM, SSD 512GB', sistema: 'macOS', garantia: '12 meses AppleCare' },
          { modelo: 'Dell Latitude 5440', config: 'i7 13ª Ger, 32GB RAM, SSD 512GB', sistema: 'Windows', garantia: '36 meses Dell ProSupport' }
        ]
      },
      {
        id: 'persona-lid',
        name: 'Liderança & Comercial Executivo',
        area: 'Comercial / Liderança',
        models: [
          { modelo: 'Dell XPS 13 / Latitude 7440', config: 'i7 13ª Ger, 16GB RAM, SSD 512GB', sistema: 'Windows', garantia: '36 meses Dell ProSupport' },
          { modelo: 'MacBook Air 15" M3', config: 'Apple M3, 16GB RAM, SSD 512GB', sistema: 'macOS', garantia: '12 meses AppleCare' }
        ]
      }
    ];

    const DEFAULT_NOTEBOOKS = [
      { uid: 'nb-1', tipo: 'Notebook', id: 'TAG-01', patrimonio: 'O&CO001529', modelo: 'Latitude 3420', sistema: 'Windows', config: 'i7 1165G7, 240SSD, 4gb ram', garantia: 'Terminou em janeiro 26, 2026', problema: 'bateria, camera. memoria', estado: 'ok, alguns adesivos no teclado', decisao: 'Arrumar', area: 'Administrativo', parts: ['P01', 'P02', 'P03', 'P11'], statusTeto: '', obs: 'Pode usar 16GB RAM do O&CO001322 (descarte) para economizar', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-2', tipo: 'Notebook', id: 'TAG-02', patrimonio: 'O&CO001322', modelo: 'Latitude 3420', sistema: 'Windows', config: 'i7 1165G7, 240SSD, 16gb ram', garantia: 'Terminou em janeiro 26, 2026', problema: 'bateria, falha teclado', estado: 'ok, alguns adesivos na tampa', decisao: 'Descartar', area: 'Financeiro', parts: [], statusTeto: '', obs: 'Doador excelente: 16GB RAM + SSD 240GB', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-3', tipo: 'Notebook', id: 'TAG-03', patrimonio: 'O&CO001530', modelo: 'Latitude 3420', sistema: 'Windows', config: 'i7 1165G7, 240SSD, 4gb ram', garantia: 'Terminou em janeiro 26, 2026', problema: 'bateria, camera. slot1 memoria defeito, ja teve assistencia', estado: 'detalhe de uso', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Placa com defeito no slot de memória', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-4', tipo: 'Notebook', id: 'TAG-04', patrimonio: 'O&CO001188', modelo: 'Latitude 3420', sistema: 'Windows', config: 'i7 1165G7, 240SSD, 8gb ram', garantia: 'Terminou em maio 31, 2025', problema: 'camera roxa, bateria.', estado: 'ok, alguns adesivos na tampa', decisao: 'Arrumar', area: 'Administrativo', parts: ['P01', 'P02', 'P11'], statusTeto: '', obs: 'Bom candidato a backup', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-5', tipo: 'Notebook', id: 'TAG-05', patrimonio: 'O&CO001127', modelo: 'Latitude 3420', sistema: 'Windows', config: 'i7 1165G7, 240SSD, 8gb ram', garantia: 'Terminou em maio 24, 2025', problema: 'camera roxa, bateria, trackpad', estado: 'ok, detalhe no trackpad', decisao: 'Arrumar', area: 'Administrativo', parts: ['P01', 'P02', 'P06', 'P11'], statusTeto: '', obs: 'Custo ainda abaixo de R$ 1.000', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-6', tipo: 'Notebook', id: 'TAG-06', patrimonio: 'O&CO001317', modelo: 'Latitude 3420', sistema: 'Windows', config: 'i7 1165G7, 240SSD, 4gb ram', garantia: 'Terminou em agosto 31, 2025', problema: 'teclado desgastado, camera roxa, superaquecimento', estado: 'ruim, teclado apagado, muito adesivo na carcaça', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Carcaça muito desgastada; aproveitar SSD', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-7', tipo: 'Notebook', id: 'TAG-07', patrimonio: 'O&CO001303', modelo: 'Latitude 3420', sistema: 'Windows', config: 'i7 1165G7, 240SSD, 16gb ram', garantia: 'Terminou em agosto 31, 2025', problema: 'camera roxa', estado: 'ok, adesivado na tampa', decisao: 'Arrumar', area: 'Financeiro', parts: ['P02', 'P11'], statusTeto: '', obs: 'Melhor custo-benefício do lote (16GB RAM)', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-8', tipo: 'Notebook', id: 'TAG-08', patrimonio: 'O&CO001649', modelo: 'Inspiron 3530', sistema: 'Windows', config: 'i7 1355U, 500SSD, 16gb ram, GPU2GB', garantia: 'Terminou em março 2, 2025', problema: 'Superaquecimento, falha teclado', estado: 'ok, adesivado na tampa, falta borracha de apoio', decisao: 'Arrumar', area: 'TI', parts: ['P05', 'P07', 'P11'], statusTeto: '', obs: 'Equipamento 13ª geração — prioridade máxima', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-9', tipo: 'Notebook', id: 'TAG-09', patrimonio: 'O&CO000450', modelo: 'Inspiron 5482 2-in-1', sistema: 'Windows', config: 'i7 8565, 256SSD-GPU2GB, 8gb ram', garantia: 'Terminou em abril 6, 2020', problema: 'superaquecimento, obsoleto', estado: 'detalhe de uso, muito adesivo, equipamento antigo', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Obsoleto (2019/2020)', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-10', tipo: 'Notebook', id: 'TAG-10', patrimonio: 'O&CO001700', modelo: 'Inspiron 5482 2-in-1', sistema: 'Windows', config: 'i7 8565, 256SSD-GPU2GB, 8gb ram', garantia: 'Terminou em maio 18, 2020', problema: 'superaquecimento, bateria, trackpad, obsoleto', estado: 'ok, adesivado na tampa', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Obsoleto', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-11', tipo: 'Notebook', id: 'TAG-11', patrimonio: 'O&CO001689', modelo: 'Dell G5 15 5590', sistema: 'Windows', config: 'i7 9750H, 1TBSSD, 16gb ram, 1660ti 6GB', garantia: 'Terminou em fevereiro 12, 2021', problema: 'superaquecimento, tela com defeito, obsoleto', estado: 'ok, detalhe de uso', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Aproveitar SSD 1TB e 16GB RAM', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-12', tipo: 'Notebook', id: 'TAG-12', patrimonio: 'O&CO000662', modelo: 'Dell G5 15 5590', sistema: 'Windows', config: 'i7 9750H, 1TBSSD, 16gb ram, 1660ti 6GB', garantia: 'Terminou em fevereiro 12, 2021', problema: 'superaquecimento, obsoleto', estado: 'ok, detalhe de uso', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Aproveitar SSD 1TB e 16GB RAM', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-13', tipo: 'Notebook', id: 'TAG-13', patrimonio: 'O&CO000648', modelo: 'Inspiron 5482 2-in-1', sistema: 'Windows', config: 'i7 8565, 256SSD-GPU2GB, 8gb ram', garantia: 'Terminou em fevereiro 2, 2021', problema: 'bateria, trackpad, obsoleto', estado: 'ok, adesivado na tampa', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Obsoleto', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-14', tipo: 'Notebook', id: 'TAG-14', patrimonio: 'O&CO00698', modelo: 'Inspiron 5482 2-in-1', sistema: 'Windows', config: 'i7 8565, 256SSD-GPU2GB, 8gb ram', garantia: 'Terminou em setembro 21, 2020', problema: 'bateria, trackpad, carcaça, obsoleto', estado: 'ruim, carcaça do USB quebrado', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Descarte / retirar SSD', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-15', tipo: 'Notebook', id: 'TAG-15', patrimonio: 'O&CO00555', modelo: 'Inspiron 5482 2-in-1', sistema: 'Windows', config: 'i7 8565, 256SSD-GPU2GB, 8gb ram', garantia: 'Terminou em outubro 5, 2020', problema: 'bateria, trackpad, carcaça, obsoleto', estado: 'ruim, carcaça ponta direita quebrada', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Descarte / retirar SSD', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-16', tipo: 'Notebook', id: 'TAG-16', patrimonio: 'O&CO00558', modelo: 'Inspiron 5482 2-in-1', sistema: 'Windows', config: 'i7 8565, 256SSD-GPU2GB, 8gb ram', garantia: 'Terminou em outubro 5, 2020', problema: 'bateria, placa mãe curto', estado: 'ok, detalhes de uso', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Placa em curto', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-17', tipo: 'Notebook', id: 'TAG-17', patrimonio: 'O&CO1681', modelo: 'MacBook Pro 2017', sistema: 'macOS', config: 'i5 8GB', garantia: '14 de junho de 2018 expirado', problema: 'não funciona, obsoleto', estado: 'ok, adesivado na tampa', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Sem suporte macOS atual', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-18', tipo: 'Notebook', id: 'TAG-18', patrimonio: 'O&CO002081', modelo: 'MacBook Pro 2018', sistema: 'macOS', config: 'i5 8GB', garantia: '2 de outubro de 2019 expirado', problema: 'não funciona, obsoleto', estado: 'ok, adesivado na tampa', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Sem suporte / não liga', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-19', tipo: 'Notebook', id: 'TAG-19', patrimonio: 'O&CO001254', modelo: 'MacBook Pro 2019', sistema: 'macOS', config: 'i5 8GB', garantia: '12 de novembro de 2020 expirado', problema: 'teclado ruim, sistema travado e obsoleto', estado: 'ok, adesivado na tampa', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Obsoleto', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-20', tipo: 'Notebook', id: 'TAG-20', patrimonio: 'O&CO001537', modelo: 'Macbook Pro 2018', sistema: 'macOS', config: 'i5 8GB', garantia: '5 de novembro de 2019 expirado', problema: 'travado icloud, obsoleto', estado: 'ok, detalhes de uso', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Bloqueio iCloud', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-21', tipo: 'Notebook', id: 'TAG-21', patrimonio: 'O&CO001713', modelo: 'Samsung Galaxy Book 3 Ultra', sistema: 'Windows', config: 'Não informada', garantia: 'Não informada', problema: 'dobradiça e tela quebrada', estado: 'ruim, tela quebrada', decisao: 'Arrumar', area: 'Marketing', parts: ['P08', 'P11'], statusTeto: '', obs: 'Atenção: tela AMOLED tende a passar do teto de R$ 1.000', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-22', tipo: 'Notebook', id: 'TAG-22', patrimonio: 'O&CO000469', modelo: 'Macbook Pro 2019', sistema: 'macOS', config: 'i5 8GB', garantia: '7 de junho de 2020 expirado', problema: 'não funciona, obsoleto', estado: 'ok, detalhes de uso', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Não liga', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] },
      { uid: 'nb-23', tipo: 'Notebook', id: 'TAG-23', patrimonio: 'O&CO0001656', modelo: 'Macbook Pro 2017', sistema: 'macOS', config: 'i5 8GB', garantia: '-', problema: 'obsoleto', estado: 'ok, detalhes de uso', decisao: 'Descartar', area: 'Obsoleto', parts: [], statusTeto: '', obs: 'Obsoleto', pcLink: '', persona: '', colab_nome: '', colab_email: '', colab_doc: '', colab_tel: '', colab_gestor: '', photos: ['', '', ''] }
    ];

    // =========================================================================
    // ESTADO DA APLICAÇÃO E SESSÃO
    // =========================================================================
    let state = {
      ceiling: 1000.00,
      parts: JSON.parse(JSON.stringify(DEFAULT_PARTS)),
      softwares: JSON.parse(JSON.stringify(DEFAULT_SOFTWARES)),
      orgMatrix: JSON.parse(JSON.stringify(DEFAULT_ORG_MATRIX)),
      empresas: DEFAULT_EMPRESAS.slice(),
      marcas: DEFAULT_MARCAS.slice(),
      unidadesNegocio: DEFAULT_UNIDADES_NEGOCIO.slice(),
      departamentos: DEFAULT_DEPARTAMENTOS.slice(),
      projetos: DEFAULT_PROJETOS.slice(),
      statusOptions: DEFAULT_STATUS_OPTIONS.slice(),
      personas: JSON.parse(JSON.stringify(DEFAULT_PERSONAS)),
      notebooks: JSON.parse(JSON.stringify(DEFAULT_NOTEBOOKS)),
      freelas: []
    };

    let currentSessionEmail = '';
    let currentAccountRole = 'Comum';
    let activeViewRole = 'Comum';
    let masterUnlocked = false;
    let simulatedComumEmail = '';
    let currentMainTab = 'resumo';

    let editingPhotos = ['', '', ''];
    let selectingPartsUid = null;
    let confirmCallback = null;
    let chartInstances = { status: null, areas: null, inv: null, softwaresColab: null, softwaresFreela: null };

    // =========================================================================
    // UTILITÁRIOS SEGUROS
    // =========================================================================
    function esc(str) {
      return String(str == null ? '' : str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function fmtBRL(val) {
      const n = Number(val) || 0;
      return n.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    }

    function formatCpfCnpj(v) {
      const d = String(v || '').replace(/\D/g, '').slice(0, 14);
      if (d.length <= 11) {
        return d
          .replace(/(\d{3})(\d)/, '$1.$2')
          .replace(/(\d{3})(\d)/, '$1.$2')
          .replace(/(\d{3})(\d{1,2})$/, '$1-$2');
      }
      return d
        .replace(/^(\d{2})(\d)/, '$1.$2')
        .replace(/^(\d{2})\.(\d{3})(\d)/, '$1.$2.$3')
        .replace(/\.(\d{3})(\d)/, '.$1/$2')
        .replace(/(\d{4})(\d{1,2})$/, '$1-$2');
    }

    function formatPhone(v) {
      const d = String(v || '').replace(/\D/g, '').slice(0, 11);
      if (d.length <= 10) {
        return d.replace(/^(\d{2})(\d)/, '($1) $2').replace(/(\d{4})(\d)/, '$1-$2');
      }
      return d.replace(/^(\d{2})(\d)/, '($1) $2').replace(/(\d{5})(\d)/, '$1-$2');
    }

    function refreshIcons() {
      try {
        if (window.lucide && typeof window.lucide.createIcons === 'function') {
          window.lucide.createIcons();
        }
      } catch (e) {
        console.warn('Lucide icons warning:', e);
      }
    }

    function showToast(msg, type) {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const styles = {
        success: 'bg-emerald-600 text-white border-emerald-500',
        error: 'bg-rose-600 text-white border-rose-500',
        warning: 'bg-amber-500 text-slate-950 border-amber-400',
        info: 'bg-slate-900 text-white border-slate-700'
      };
      const el = document.createElement('div');
      el.className = 'pointer-events-auto px-4 py-2.5 rounded-xl border shadow-xl text-xs font-bold transition-all ' + (styles[type] || styles.info);
      el.textContent = String(msg || '');
      container.appendChild(el);
      setTimeout(function () {
        el.style.opacity = '0';
        el.style.transform = 'translateY(6px)';
        setTimeout(function () {
          if (el.parentNode) el.parentNode.removeChild(el);
        }, 260);
      }, 3200);
    }

    function togglePasswordVisibility(inputId) {
      const inp = document.getElementById(inputId);
      if (!inp) return;
      inp.type = inp.type === 'password' ? 'text' : 'password';
    }

    function toggleInsightsBanner() {
      const details = document.getElementById('insights-details');
      const chev = document.getElementById('insights-chevron');
      if (details) details.classList.toggle('hidden');
      if (chev) chev.classList.toggle('rotate-180');
    }

    // =========================================================================
    // PERSISTÊNCIA DE ESTADO (LOCALSTORAGE)
    // =========================================================================
    function normalizePersonasList(list) {
      if (!Array.isArray(list) || list.length === 0) {
        return JSON.parse(JSON.stringify(DEFAULT_PERSONAS));
      }
      const valid = list.filter(function (p) { return p && typeof p.name === 'string' && p.name.trim(); }).map(function (p, i) {
        return {
          id: p.id || ('persona-' + (i + 1)),
          name: p.name.trim(),
          area: p.area || 'Administrativo',
          models: Array.isArray(p.models) ? p.models : []
        };
      });
      return valid.length ? valid : JSON.parse(JSON.stringify(DEFAULT_PERSONAS));
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        console.warn('Erro ao salvar estado no localStorage:', e);
        showToast('Aviso: limite de armazenamento atingido ao salvar fotos/dados.', 'warning');
      }
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && typeof parsed === 'object') {
            state.ceiling = Number(parsed.ceiling) > 0 ? Number(parsed.ceiling) : 1000.00;
            state.parts = Array.isArray(parsed.parts) && parsed.parts.length ? parsed.parts : JSON.parse(JSON.stringify(DEFAULT_PARTS));
            state.softwares = Array.isArray(parsed.softwares) && parsed.softwares.length ? parsed.softwares : JSON.parse(JSON.stringify(DEFAULT_SOFTWARES));
            state.orgMatrix = Array.isArray(parsed.orgMatrix) && parsed.orgMatrix.length ? parsed.orgMatrix : JSON.parse(JSON.stringify(DEFAULT_ORG_MATRIX));
            state.empresas = Array.isArray(parsed.empresas) && parsed.empresas.length ? parsed.empresas : DEFAULT_EMPRESAS.slice();
            state.marcas = Array.isArray(parsed.marcas) && parsed.marcas.length ? parsed.marcas : DEFAULT_MARCAS.slice();
            state.unidadesNegocio = Array.isArray(parsed.unidadesNegocio) && parsed.unidadesNegocio.length ? parsed.unidadesNegocio : DEFAULT_UNIDADES_NEGOCIO.slice();
            state.departamentos = Array.isArray(parsed.departamentos) && parsed.departamentos.length ? parsed.departamentos : DEFAULT_DEPARTAMENTOS.slice();
            state.projetos = Array.isArray(parsed.projetos) && parsed.projetos.length ? parsed.projetos : DEFAULT_PROJETOS.slice();
            state.statusOptions = Array.isArray(parsed.statusOptions) && parsed.statusOptions.length ? parsed.statusOptions : DEFAULT_STATUS_OPTIONS.slice();
            state.personas = normalizePersonasList(parsed.personas);
            state.notebooks = Array.isArray(parsed.notebooks) ? parsed.notebooks : JSON.parse(JSON.stringify(DEFAULT_NOTEBOOKS));
            state.freelas = Array.isArray(parsed.freelas) ? parsed.freelas : [];
          }
        }
      } catch (e) {
        console.warn('Falha ao carregar estado salvo, usando padrão:', e);
      }
      applySavedThemeBg();
    }

    // =========================================================================
    // REGRAS DE CÁLCULO (PEÇAS, STATUS TETO & SOFTWARES)
    // =========================================================================
    function getPartById(pid) {
      return (state.parts || []).find(function (p) { return p.id === pid; }) || null;
    }

    function calcNotebookCost(nb) {
      if (!nb || !Array.isArray(nb.parts)) return 0;
      return nb.parts.reduce(function (acc, pid) {
        const p = getPartById(pid);
        return acc + (p ? (Number(p.price) || 0) : 0);
      }, 0);
    }

    function getEffectiveStatusCategory(nb) {
      if (!nb || nb.decisao === 'Descartar') return 'descarte';
      if (nb.statusTeto === 'Aprovado') return 'aprovado';
      if (nb.statusTeto === 'Reprovado') return 'reprovado';
      const cost = calcNotebookCost(nb);
      return cost > state.ceiling ? 'reprovado' : 'aprovado';
    }

    // =========================================================================
    // STATUS EDITÁVEL (ALUGADO, NOVO, USADO, BACKUP, OBSOLETO, EM REPARO + CUSTOM)
    // =========================================================================
    function getAllStatusOptions(includeDevolvido) {
      const list = [];
      const seen = new Set();
      const add = function (val) {
        const clean = String(val || '').trim();
        if (!clean || clean === 'Ativo') return;
        const key = clean.toLowerCase();
        if (!seen.has(key)) {
          seen.add(key);
          list.push(clean);
        }
      };
      (Array.isArray(state.statusOptions) && state.statusOptions.length ? state.statusOptions : DEFAULT_STATUS_OPTIONS).forEach(add);
      (state.notebooks || []).forEach(function (nb) { add(nb.status); });
      (state.freelas || []).forEach(function (f) {
        if (f.status && f.status !== 'Devolvido') add(f.status);
      });
      if (includeDevolvido) add('Devolvido');
      return list;
    }

    function getEffectiveEquipStatus(nb) {
      if (!nb) return 'Usado';
      if (nb.status && String(nb.status).trim()) return String(nb.status).trim();
      if (nb.decisao === 'Descartar' || nb.area === 'Obsoleto') return 'Obsoleto';
      if (nb.decisao === 'Arrumar') return 'Em reparo';
      return 'Backup';
    }

    function getEffectiveFreelaStatus(f) {
      if (!f) return 'Alugado';
      if (!f.status || f.status === 'Ativo') return 'Alugado';
      return String(f.status).trim();
    }

    function getStatusColorClass(status) {
      const s = String(status || '').trim().toLowerCase();
      if (s === 'alugado') return 'bg-amber-50 border-amber-300 text-amber-900';
      if (s === 'novo') return 'bg-emerald-50 border-emerald-300 text-emerald-800';
      if (s === 'usado') return 'bg-sky-50 border-sky-300 text-sky-800';
      if (s === 'backup') return 'bg-teal-50 border-teal-300 text-teal-800';
      if (s === 'obsoleto') return 'bg-rose-50 border-rose-300 text-rose-800';
      if (s === 'em reparo') return 'bg-orange-50 border-orange-300 text-orange-800';
      if (s === 'devolvido') return 'bg-slate-200 border-slate-300 text-slate-700';
      return 'bg-indigo-50 border-indigo-300 text-indigo-800';
    }

    function populateStatusFilter() {
      const sel = document.getElementById('filter-status');
      if (!sel) return;
      const cur = sel.value;
      const opts = getAllStatusOptions(true);
      sel.innerHTML = '<option value="">Todos os Status</option>' +
        opts.map(function (st) {
          return '<option value="' + esc(st) + '"' + (st === cur ? ' selected' : '') + '>' + esc(st) + '</option>';
        }).join('');
    }

    function populateStatusSelect(prefix, selectedVal) {
      const sel = document.getElementById(prefix + '-status');
      const box = document.getElementById(prefix + '-new-status-box');
      if (!sel) return;
      const includeDevolvido = (prefix === 'fr');
      const opts = getAllStatusOptions(includeDevolvido);
      const val = selectedVal || (prefix === 'fr' ? 'Alugado' : 'Novo');
      if (val && opts.indexOf(val) === -1) opts.push(val);

      sel.innerHTML =
        opts.map(function (st) {
          return '<option value="' + esc(st) + '"' + (st === val ? ' selected' : '') + '>' + esc(st) + '</option>';
        }).join('') +
        '<option value="__custom__">+ Adicionar outro status...</option>';

      if (box) box.classList.add('hidden');
    }

    function onStatusSelectChange(prefix, val) {
      const box = document.getElementById(prefix + '-new-status-box');
      const inp = document.getElementById(prefix + '-new-status-input');
      if (val === '__custom__') {
        if (box) box.classList.remove('hidden');
        if (inp) { inp.value = ''; inp.focus(); }
      } else if (box) {
        box.classList.add('hidden');
      }
    }

    function saveCustomStatus(prefix) {
      const inp = document.getElementById(prefix + '-new-status-input');
      const nome = String((inp || {}).value || '').trim();
      if (!nome) {
        showToast('Digite o nome do novo status.', 'warning');
        return;
      }
      if (!Array.isArray(state.statusOptions)) state.statusOptions = DEFAULT_STATUS_OPTIONS.slice();
      const existing = state.statusOptions.find(function (s) { return s.toLowerCase() === nome.toLowerCase(); });
      const finalName = existing || nome;
      if (!existing) {
        state.statusOptions.push(finalName);
        saveState();
      }
      populateStatusSelect(prefix, finalName);
      populateStatusFilter();
      showToast('Status "' + finalName + '" selecionado!', 'success');
    }

    function updateNotebookStatusInline(uid, val) {
      if (!canEditRecords()) return;
      if (val === '__manage__') {
        renderAll();
        openStatusManagerModal();
        return;
      }
      const nb = state.notebooks.find(function (x) { return x.uid === uid; });
      if (!nb) return;
      nb.status = val;
      saveState();
      renderAll();
      showToast('Status de ' + nb.patrimonio + ' alterado para "' + val + '".', 'success');
    }

    function updateFreelaStatusInline(uid, val) {
      if (!canEditRecords()) return;
      if (val === '__manage__') {
        renderAll();
        openStatusManagerModal();
        return;
      }
      const f = (state.freelas || []).find(function (x) { return x.uid === uid; });
      if (!f) return;
      f.status = val;
      saveState();
      renderAll();
      showToast('Status do freela ' + f.nome + ' alterado para "' + val + '".', 'success');
    }

    function buildInlineStatusControl(recordType, uid, currentStatus) {
      const includeDevolvido = (recordType === 'freela');
      const opts = getAllStatusOptions(includeDevolvido);
      if (currentStatus && opts.indexOf(currentStatus) === -1) opts.push(currentStatus);
      const cls = getStatusColorClass(currentStatus);
      const handler = recordType === 'freela' ? 'updateFreelaStatusInline' : 'updateNotebookStatusInline';
      const editable = canEditRecords();

      return '<select onchange="' + handler + '(\'' + esc(uid) + '\', this.value)" ' + (!editable ? 'disabled' : '') + ' class="px-2 py-1 rounded-lg border text-[11px] font-extrabold ' + cls + '" title="Clique para alterar o Status">' +
        opts.map(function (st) {
          return '<option value="' + esc(st) + '"' + (st === currentStatus ? ' selected' : '') + '>' + esc(st) + '</option>';
        }).join('') +
        (editable ? '<option value="__manage__">✎ Editar opções de status...</option>' : '') +
      '</select>';
    }

    function openStatusManagerModal() {
      if (!canEditRecords()) {
        showToast('Sua camada não permite editar opções de status.', 'warning');
        return;
      }
      renderStatusManagerList();
      const modal = document.getElementById('status-manager-modal');
      if (!modal) return;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      refreshIcons();
    }

    function closeStatusManagerModal() {
      const modal = document.getElementById('status-manager-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function renderStatusManagerList() {
      const el = document.getElementById('sm-status-list');
      if (!el) return;
      if (!Array.isArray(state.statusOptions) || !state.statusOptions.length) {
        state.statusOptions = DEFAULT_STATUS_OPTIONS.slice();
      }
      const deletable = canDeleteRecords();
      el.innerHTML = state.statusOptions.map(function (st, idx) {
        return '<div class="flex items-center gap-2 p-2 rounded-xl bg-slate-50 border border-slate-200">' +
          '<span class="px-2 py-0.5 rounded-md border text-[10px] font-extrabold shrink-0 ' + getStatusColorClass(st) + '">Prévia</span>' +
          '<input type="text" value="' + esc(st) + '" onchange="renameStatusOption(' + idx + ', this.value)" class="flex-1 px-2.5 py-1.5 rounded-lg border border-slate-300 bg-white text-xs font-bold text-slate-900" />' +
          (deletable && state.statusOptions.length > 1
            ? '<button type="button" onclick="deleteStatusOption(' + idx + ')" class="px-2.5 py-1.5 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-[11px] font-bold">Excluir</button>'
            : '') +
        '</div>';
      }).join('');
    }

    function addStatusFromManager(e) {
      e.preventDefault();
      const inp = document.getElementById('sm-new-status-input');
      const val = String((inp || {}).value || '').trim();
      if (!val) return;
      if (!Array.isArray(state.statusOptions)) state.statusOptions = DEFAULT_STATUS_OPTIONS.slice();
      const exists = state.statusOptions.some(function (s) { return s.toLowerCase() === val.toLowerCase(); });
      if (exists) {
        showToast('Esse status já existe na lista.', 'warning');
        return;
      }
      state.statusOptions.push(val);
      saveState();
      inp.value = '';
      renderStatusManagerList();
      syncOpenStatusDropdowns();
      renderAll();
      showToast('Status "' + val + '" adicionado!', 'success');
    }

    function renameStatusOption(idx, newVal) {
      const clean = String(newVal || '').trim();
      const oldVal = state.statusOptions[idx];
      if (!clean || !oldVal || clean === oldVal) {
        renderStatusManagerList();
        return;
      }
      state.statusOptions[idx] = clean;
      state.notebooks.forEach(function (nb) {
        if (nb.status === oldVal) nb.status = clean;
      });
      (state.freelas || []).forEach(function (f) {
        if (f.status === oldVal) f.status = clean;
      });
      saveState();
      renderStatusManagerList();
      syncOpenStatusDropdowns();
      renderAll();
      showToast('Status "' + oldVal + '" renomeado para "' + clean + '".', 'success');
    }

    function deleteStatusOption(idx) {
      if (!canDeleteRecords() || state.statusOptions.length <= 1) return;
      const removed = state.statusOptions.splice(idx, 1)[0];
      saveState();
      renderStatusManagerList();
      syncOpenStatusDropdowns();
      renderAll();
      showToast('Status "' + removed + '" removido da lista.', 'info');
    }

    function syncOpenStatusDropdowns() {
      const edModal = document.getElementById('edit-modal');
      if (edModal && !edModal.classList.contains('hidden')) {
        const curEd = document.getElementById('ed-status').value;
        populateStatusSelect('ed', curEd === '__custom__' ? 'Novo' : curEd);
      }
      const frModal = document.getElementById('freela-modal');
      if (frModal && !frModal.classList.contains('hidden')) {
        const curFr = document.getElementById('fr-status').value;
        populateStatusSelect('fr', curFr === '__custom__' ? 'Alugado' : curFr);
      }
    }

    // =========================================================================
    // SOFTWARES & LICENÇAS (SELETOR INLINE + CATÁLOGO EDITÁVEL)
    // =========================================================================
    function getSoftwareById(sid) {
      return (state.softwares || []).find(function (s) { return s.id === sid; }) || null;
    }

    function calcSoftwaresCost(ids) {
      if (!Array.isArray(ids) || !ids.length) return 0;
      return ids.reduce(function (acc, sid) {
        const sw = getSoftwareById(sid);
        return acc + (sw ? (Number(sw.price) || 0) : 0);
      }, 0);
    }

    function renderSoftwareBadgesHtml(ids, showPrice) {
      if (!Array.isArray(ids) || !ids.length) return '';
      const valid = ids.map(getSoftwareById).filter(Boolean);
      if (!valid.length) return '';
      const total = valid.reduce(function (acc, s) { return acc + (Number(s.price) || 0); }, 0);
      return '<div class="flex flex-wrap items-center gap-1 mt-1.5">' +
        valid.map(function (s) {
          return '<span class="px-1.5 py-0.5 rounded bg-violet-100 text-violet-900 text-[10px] font-bold">' +
            esc(s.name) + (showPrice ? ' (' + fmtBRL(s.price) + ')' : '') +
          '</span>';
        }).join('') +
        (showPrice ? '<span class="text-[10px] font-extrabold text-violet-700 ml-0.5">= ' + fmtBRL(total) + '/mês</span>' : '') +
      '</div>';
    }

    function renderSoftwarePicker(prefix, selectedIds) {
      const listEl = document.getElementById(prefix + '-sw-list');
      if (!listEl) return;
      const selectedSet = new Set(Array.isArray(selectedIds) ? selectedIds : []);
      const editable = canEditRecords();

      listEl.innerHTML = (state.softwares || []).map(function (sw) {
        const checked = selectedSet.has(sw.id);
        return '<div class="flex items-center justify-between gap-2 p-2 rounded-xl bg-white border ' + (checked ? 'border-violet-400 ring-1 ring-violet-200' : 'border-violet-100') + '">' +
          '<label class="flex items-center gap-2 min-w-0 cursor-pointer flex-1">' +
            '<input type="checkbox" value="' + esc(sw.id) + '" ' + (checked ? 'checked' : '') + ' onchange="updateSoftwarePickerTotal(\'' + prefix + '\')" class="' + prefix + '-sw-check w-4 h-4 rounded text-violet-600 shrink-0" />' +
            '<div class="min-w-0">' +
              '<div class="text-[11px] font-bold text-slate-900 truncate" title="' + esc(sw.name) + '">' + esc(sw.name) + '</div>' +
              '<div class="text-[10px] text-slate-400 truncate">' + esc(sw.category || 'Licença') + '</div>' +
            '</div>' +
          '</label>' +
          '<div class="flex items-center gap-1 shrink-0">' +
            '<span class="text-[10px] text-slate-400 font-bold">R$</span>' +
            '<input type="number" step="0.01" value="' + (Number(sw.price) || 0) + '" ' + (!editable ? 'disabled' : '') + ' onchange="onInlineSoftwarePriceChange(\'' + esc(sw.id) + '\', this.value, \'' + prefix + '\')" class="w-16 px-1.5 py-1 rounded-lg border border-slate-300 text-[11px] font-bold text-right bg-slate-50 focus:bg-white" title="Editar valor mensal aproximado" />' +
          '</div>' +
        '</div>';
      }).join('');

      updateSoftwarePickerTotal(prefix);
    }

    function getCheckedSoftwareIds(prefix) {
      const checks = document.querySelectorAll('.' + prefix + '-sw-check:checked');
      return Array.from(checks).map(function (c) { return c.value; });
    }

    function updateSoftwarePickerTotal(prefix) {
      const totalEl = document.getElementById(prefix + '-sw-total');
      if (!totalEl) return;
      const checkedIds = getCheckedSoftwareIds(prefix);
      totalEl.textContent = fmtBRL(calcSoftwaresCost(checkedIds));
    }

    function onInlineSoftwarePriceChange(swId, rawVal, prefix) {
      const sw = getSoftwareById(swId);
      if (!sw) return;
      sw.price = Math.max(0, parseFloat(rawVal) || 0);
      saveState();
      updateSoftwarePickerTotal(prefix);
      renderAll();
    }

    function quickAddSoftwareInline(prefix) {
      if (!canEditRecords()) return;
      const nameInp = document.getElementById(prefix + '-sw-new-name');
      const priceInp = document.getElementById(prefix + '-sw-new-price');
      const name = String((nameInp || {}).value || '').trim();
      const price = Math.max(0, parseFloat((priceInp || {}).value) || 0);
      if (!name) {
        showToast('Digite o nome do software para incluir.', 'warning');
        return;
      }
      const checked = getCheckedSoftwareIds(prefix);
      const newSw = { id: 'SW' + Date.now(), name: name, category: 'Personalizado', price: price };
      state.softwares.push(newSw);
      checked.push(newSw.id);
      saveState();
      if (nameInp) nameInp.value = '';
      if (priceInp) priceInp.value = '';
      renderSoftwarePicker(prefix, checked);
      showToast('Software "' + name + '" adicionado e marcado!', 'success');
    }

    function openSoftwaresCatalogModal() {
      renderSoftwaresCatalogTable();
      const modal = document.getElementById('softwares-catalog-modal');
      if (!modal) return;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      refreshIcons();
    }

    function closeSoftwaresCatalogModal() {
      const modal = document.getElementById('softwares-catalog-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function renderSoftwaresCatalogTable() {
      const tbody = document.getElementById('tbody-softwares-catalog');
      const totalEl = document.getElementById('sw-catalog-total-monthly');
      if (!tbody) return;
      const deletable = canDeleteRecords();
      const editable = canEditRecords();
      const activeFreelas = (state.freelas || []).filter(function (f) { return f.status !== 'Devolvido'; });
      let grandTotal = 0;

      tbody.innerHTML = (state.softwares || []).map(function (sw, idx) {
        const nbCount = (state.notebooks || []).filter(function (nb) {
          return Array.isArray(nb.softwares) && nb.softwares.indexOf(sw.id) !== -1;
        }).length;
        const frCount = activeFreelas.filter(function (f) {
          return Array.isArray(f.softwares) && f.softwares.indexOf(sw.id) !== -1;
        }).length;
        const sub = (nbCount + frCount) * (Number(sw.price) || 0);
        grandTotal += sub;

        return '<tr class="hover:bg-slate-50">' +
          '<td class="py-2 px-3">' +
            '<input type="text" value="' + esc(sw.name) + '" ' + (!editable ? 'disabled' : '') + ' onchange="updateSoftwareCatalogField(' + idx + ', \'name\', this.value)" class="w-full px-2 py-1 rounded-lg border border-slate-300 font-bold text-slate-900" />' +
          '</td>' +
          '<td class="py-2 px-3">' +
            '<input type="text" value="' + esc(sw.category || '') + '" ' + (!editable ? 'disabled' : '') + ' onchange="updateSoftwareCatalogField(' + idx + ', \'category\', this.value)" class="w-full px-2 py-1 rounded-lg border border-slate-300 text-[11px]" />' +
          '</td>' +
          '<td class="py-2 px-3 text-right">' +
            '<input type="number" step="0.01" value="' + (Number(sw.price) || 0) + '" ' + (!editable ? 'disabled' : '') + ' onchange="updateSoftwareCatalogField(' + idx + ', \'price\', this.value)" class="w-24 px-2 py-1 rounded-lg border border-slate-300 text-right font-bold" />' +
          '</td>' +
          '<td class="py-2 px-3 text-center font-bold text-violet-700">' + nbCount + '</td>' +
          '<td class="py-2 px-3 text-center font-bold text-amber-700">' + frCount + '</td>' +
          '<td class="py-2 px-3 text-right font-extrabold text-slate-900">' + fmtBRL(sub) + '</td>' +
          '<td class="py-2 px-3 text-right">' +
            (deletable ? '<button type="button" onclick="deleteCatalogSoftware(\'' + esc(sw.id) + '\')" class="text-rose-600 hover:underline font-bold text-[11px]">Excluir</button>' : '<span class="text-slate-400 text-[10px]">—</span>') +
          '</td>' +
        '</tr>';
      }).join('');

      if (totalEl) totalEl.textContent = fmtBRL(grandTotal);
    }

    function updateSoftwareCatalogField(idx, field, val) {
      if (!canEditRecords() || !state.softwares[idx]) return;
      state.softwares[idx][field] = field === 'price' ? Math.max(0, parseFloat(val) || 0) : String(val || '').trim();
      saveState();
      renderSoftwaresCatalogTable();
      renderAll();
    }

    function addNewCatalogSoftware(e) {
      e.preventDefault();
      if (!canEditRecords()) return;
      const name = String(document.getElementById('nsw-name').value || '').trim();
      const cat = String(document.getElementById('nsw-cat').value || '').trim() || 'Geral';
      const price = Math.max(0, parseFloat(document.getElementById('nsw-price').value) || 0);
      if (!name) return;
      state.softwares.push({ id: 'SW' + Date.now(), name: name, category: cat, price: price });
      saveState();
      document.getElementById('nsw-name').value = '';
      document.getElementById('nsw-cat').value = '';
      document.getElementById('nsw-price').value = '';
      renderSoftwaresCatalogTable();
      renderAll();
      showToast('Software "' + name + '" cadastrado no catálogo!', 'success');
    }

    function deleteCatalogSoftware(sid) {
      if (!canDeleteRecords()) return;
      state.softwares = state.softwares.filter(function (s) { return s.id !== sid; });
      state.notebooks.forEach(function (nb) {
        if (Array.isArray(nb.softwares)) nb.softwares = nb.softwares.filter(function (x) { return x !== sid; });
      });
      (state.freelas || []).forEach(function (f) {
        if (Array.isArray(f.softwares)) f.softwares = f.softwares.filter(function (x) { return x !== sid; });
      });
      saveState();
      renderSoftwaresCatalogTable();
      renderAll();
      showToast('Software removido do catálogo.', 'info');
    }

    // =========================================================================
    // AUTENTICAÇÃO CORPORATIVA & 3 CAMADAS (ADMIN / ANALISTA / COMUM)
    // =========================================================================
    function isCorporateEmail(email) {
      const clean = String(email || '').trim().toLowerCase();
      if (!/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(clean)) return false;
      const domain = clean.split('@')[1] || '';
      return BLOCKED_PERSONAL_DOMAINS.indexOf(domain) === -1;
    }

    function getStoredUsers() {
      try {
        return JSON.parse(localStorage.getItem(AUTH_USERS_KEY) || '{}') || {};
      } catch (e) {
        return {};
      }
    }

    function saveStoredUsers(users) {
      try { localStorage.setItem(AUTH_USERS_KEY, JSON.stringify(users || {})); } catch (e) {}
    }

    function getRoleRules() {
      try {
        return JSON.parse(localStorage.getItem(AUTH_ROLES_KEY) || '{}') || {};
      } catch (e) {
        return {};
      }
    }

    function saveRoleRules(rules) {
      try { localStorage.setItem(AUTH_ROLES_KEY, JSON.stringify(rules || {})); } catch (e) {}
    }

    function resolveRoleForEmail(email) {
      const clean = String(email || '').trim().toLowerCase();
      if (clean === MASTER_EMAIL) return 'Admin';
      const rules = getRoleRules();
      if (rules[clean] === 'Admin' || rules[clean] === 'Analista' || rules[clean] === 'Comum') {
        return rules[clean];
      }
      return 'Comum';
    }

    function canEditRecords() {
      return activeViewRole === 'Admin' || activeViewRole === 'Analista';
    }

    function canDeleteRecords() {
      return activeViewRole === 'Admin';
    }

    function switchAuthTab(tab) {
      const loginForm = document.getElementById('form-auth-login');
      const regForm = document.getElementById('form-auth-register');
      const tabLogin = document.getElementById('auth-tab-login');
      const tabReg = document.getElementById('auth-tab-register');
      const loginErr = document.getElementById('login-error');
      const regErr = document.getElementById('reg-error');
      if (loginErr) loginErr.classList.add('hidden');
      if (regErr) regErr.classList.add('hidden');

      const isLogin = (tab !== 'register');
      if (loginForm) loginForm.classList.toggle('hidden', !isLogin);
      if (regForm) regForm.classList.toggle('hidden', isLogin);
      if (tabLogin) {
        tabLogin.className = isLogin
          ? 'py-2 rounded-lg text-xs font-bold bg-teal-600 text-white transition'
          : 'py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition';
      }
      if (tabReg) {
        tabReg.className = !isLogin
          ? 'py-2 rounded-lg text-xs font-bold bg-teal-600 text-white transition'
          : 'py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-white transition';
      }
    }

    function handleAuthLogin(e) {
      e.preventDefault();
      const email = String((document.getElementById('login-email') || {}).value || '').trim().toLowerCase();
      const pass = String((document.getElementById('login-password') || {}).value || '');
      const errEl = document.getElementById('login-error');

      const showErr = function (msg) {
        if (errEl) {
          errEl.textContent = msg;
          errEl.classList.remove('hidden');
        }
      };

      if (!isCorporateEmail(email)) {
        showErr('Use um e-mail corporativo válido (e-mails pessoais são bloqueados).');
        return;
      }

      if (email === MASTER_EMAIL && pass === MASTER_PASS) {
        masterUnlocked = true;
        enterAppWithSession(email);
        return;
      }

      const users = getStoredUsers();
      if (!users[email]) {
        showErr('E-mail ainda não cadastrado. Clique na aba "Primeiro Acesso" para criar sua senha.');
        return;
      }
      if (users[email].pass !== pass) {
        showErr('Senha incorreta. Tente novamente.');
        return;
      }

      masterUnlocked = false;
      enterAppWithSession(email);
    }

    function handleAuthRegister(e) {
      e.preventDefault();
      const email = String((document.getElementById('reg-email') || {}).value || '').trim().toLowerCase();
      const pass = String((document.getElementById('reg-password') || {}).value || '');
      const confirmPass = String((document.getElementById('reg-password-confirm') || {}).value || '');
      const errEl = document.getElementById('reg-error');

      const showErr = function (msg) {
        if (errEl) {
          errEl.textContent = msg;
          errEl.classList.remove('hidden');
        }
      };

      if (!isCorporateEmail(email)) {
        showErr('Apenas e-mails corporativos são permitidos (Gmail, Hotmail, Outlook, Yahoo e iCloud são bloqueados).');
        return;
      }
      if (email === MASTER_EMAIL) {
        showErr('O Acesso Mestre já possui credenciais configuradas. Use a aba "Entrar".');
        return;
      }
      if (pass.length < 6) {
        showErr('A senha deve ter no mínimo 6 caracteres.');
        return;
      }
      if (pass !== confirmPass) {
        showErr('As senhas digitadas não coincidem.');
        return;
      }

      const users = getStoredUsers();
      users[email] = { pass: pass, createdAt: new Date().toISOString() };
      saveStoredUsers(users);

      const rules = getRoleRules();
      if (!rules[email]) {
        rules[email] = 'Comum';
        saveRoleRules(rules);
      }

      masterUnlocked = false;
      enterAppWithSession(email);
      showToast('Acesso corporativo criado com sucesso!', 'success');
    }

    function enterAppWithSession(email) {
      currentSessionEmail = String(email || '').trim().toLowerCase();
      currentAccountRole = resolveRoleForEmail(currentSessionEmail);
      activeViewRole = currentAccountRole;
      if (currentSessionEmail === MASTER_EMAIL) masterUnlocked = true;
      simulatedComumEmail = currentSessionEmail;

      try { localStorage.setItem(AUTH_SESSION_KEY, currentSessionEmail); } catch (e) {}

      const gate = document.getElementById('auth-gate');
      const shell = document.getElementById('app-shell');
      if (gate) gate.classList.add('hidden');
      if (shell) shell.classList.remove('hidden');

      applyRoleUI();
      renderAll();
    }

    function logoutSession() {
      try { localStorage.removeItem(AUTH_SESSION_KEY); } catch (e) {}
      currentSessionEmail = '';
      currentAccountRole = 'Comum';
      activeViewRole = 'Comum';
      masterUnlocked = false;
      closeSettingsModal();
      closeFreelaNotifications();

      const gate = document.getElementById('auth-gate');
      const shell = document.getElementById('app-shell');
      if (shell) shell.classList.add('hidden');
      if (gate) gate.classList.remove('hidden');
      const pw = document.getElementById('login-password');
      if (pw) pw.value = '';
      switchAuthTab('login');
      refreshIcons();
    }

    function initAuthGate() {
      let savedEmail = '';
      try { savedEmail = String(localStorage.getItem(AUTH_SESSION_KEY) || '').trim().toLowerCase(); } catch (e) {}
      if (savedEmail && isCorporateEmail(savedEmail)) {
        enterAppWithSession(savedEmail);
        return;
      }
      const gate = document.getElementById('auth-gate');
      const shell = document.getElementById('app-shell');
      if (gate) gate.classList.remove('hidden');
      if (shell) shell.classList.add('hidden');
      switchAuthTab('login');
    }

    function setActiveViewRole(role) {
      if (currentAccountRole !== 'Admin' && !masterUnlocked) return;
      activeViewRole = role;
      if (role === 'Comum') {
        const linked = state.notebooks.map(function (nb) { return (nb.colab_email || '').trim().toLowerCase(); }).filter(Boolean);
        if (!simulatedComumEmail || (simulatedComumEmail === currentSessionEmail && linked.length > 0)) {
          simulatedComumEmail = linked[0] || currentSessionEmail;
        }
      }
      applyRoleUI();
      renderAll();
    }

    function onChangeSimulatedComumEmail(val) {
      simulatedComumEmail = String(val || '').trim().toLowerCase();
      renderComumPortal();
    }

    function applyRoleUI() {
      const isTech = (activeViewRole === 'Admin' || activeViewRole === 'Analista');
      const pill = document.getElementById('header-role-pill');
      const emailEl = document.getElementById('header-user-email');

      if (pill) {
        pill.textContent = activeViewRole;
        if (activeViewRole === 'Admin') {
          pill.className = 'px-2 py-0.5 rounded-md text-[10px] font-extrabold uppercase bg-amber-500/20 text-amber-300 border border-amber-500/30';
        } else if (activeViewRole === 'Analista') {
          pill.className = 'px-2 py-0.5 rounded-md text-[10px] font-extrabold uppercase bg-blue-500/20 text-blue-300 border border-blue-500/30';
        } else {
          pill.className = 'px-2 py-0.5 rounded-md text-[10px] font-extrabold uppercase bg-teal-500/20 text-teal-300 border border-teal-500/30';
        }
      }
      if (emailEl) emailEl.textContent = currentSessionEmail;

      const nav = document.getElementById('header-main-nav');
      const mobNav = document.getElementById('mobile-main-nav');
      if (nav) {
        nav.classList.toggle('hidden', !isTech);
        nav.classList.toggle('md:flex', isTech);
      }
      if (mobNav) mobNav.classList.toggle('hidden', !isTech);

      ['btn-header-add-nb', 'btn-header-add-item', 'btn-header-freelas', 'btn-header-termo'].forEach(function (id) {
        const el = document.getElementById(id);
        if (el) el.classList.toggle('hidden', !isTech);
      });

      // Banner de simulação de camada
      const isSimulating = (currentAccountRole === 'Admin' || masterUnlocked) && activeViewRole !== 'Admin';
      const simBanner = document.getElementById('simulation-banner');
      const simText = document.getElementById('simulation-banner-text');
      const simEmailBox = document.getElementById('comum-sim-email-box');
      const simSelect = document.getElementById('comum-sim-email-select');

      if (simBanner) simBanner.classList.toggle('hidden', !isSimulating);
      if (simText && isSimulating) {
        simText.textContent = 'Simulando camada: ' + activeViewRole;
      }
      if (simEmailBox && simSelect) {
        const showComumSim = isSimulating && activeViewRole === 'Comum';
        simEmailBox.classList.toggle('hidden', !showComumSim);
        if (showComumSim) {
          const emailSet = new Set([currentSessionEmail]);
          state.notebooks.forEach(function (nb) {
            if (nb.colab_email) emailSet.add(nb.colab_email.trim().toLowerCase());
          });
          simSelect.innerHTML = Array.from(emailSet).map(function (em) {
            return '<option value="' + esc(em) + '"' + (em === simulatedComumEmail ? ' selected' : '') + '>' + esc(em) + '</option>';
          }).join('');
        }
      }

      const viewComum = document.getElementById('view-comum');
      const viewResumo = document.getElementById('view-resumo');
      const viewEstoque = document.getElementById('view-estoque');
      const viewFreelas = document.getElementById('view-freelas');

      if (!isTech) {
        if (viewComum) viewComum.classList.remove('hidden');
        if (viewResumo) viewResumo.classList.add('hidden');
        if (viewEstoque) viewEstoque.classList.add('hidden');
        if (viewFreelas) viewFreelas.classList.add('hidden');
      } else {
        if (viewComum) viewComum.classList.add('hidden');
        switchMainTab(currentMainTab || 'resumo');
      }
    }

    function switchMainTab(tab) {
      if (activeViewRole === 'Comum') return;
      currentMainTab = tab;
      const views = {
        resumo: document.getElementById('view-resumo'),
        estoque: document.getElementById('view-estoque'),
        freelas: document.getElementById('view-freelas')
      };
      const btns = {
        resumo: document.getElementById('btn-tab-resumo'),
        estoque: document.getElementById('btn-tab-estoque'),
        freelas: document.getElementById('btn-tab-freelas')
      };

      Object.keys(views).forEach(function (k) {
        if (views[k]) views[k].classList.toggle('hidden', k !== tab);
      });
      Object.keys(btns).forEach(function (k) {
        if (!btns[k]) return;
        btns[k].className = k === tab
          ? 'px-3.5 py-1.5 rounded-lg text-xs font-bold bg-teal-600 text-white transition'
          : 'px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition';
      });
    }

    // =========================================================================
    // RENDERIZAÇÃO PRINCIPAL, PORTAL COMUM, RESUMO E GRÁFICOS
    // =========================================================================
    function renderAll() {
      const estBadge = document.getElementById('badge-count-estoque');
      const frBadge = document.getElementById('badge-count-freelas');
      if (estBadge) estBadge.textContent = String((state.notebooks || []).length);
      if (frBadge) frBadge.textContent = String((state.freelas || []).length);

      document.querySelectorAll('.ceiling-label').forEach(function (el) {
        el.textContent = fmtBRL(state.ceiling);
      });

      populatePersonaFilter();
      populateStatusFilter();
      populateOrgFilterDropdowns();
      populateProjetoSelects();

      if (activeViewRole === 'Comum') {
        renderComumPortal();
      } else {
        renderResumo();
        renderEstoqueTable();
        renderFreelasSection();
        renderFreelaNotifications();
      }
      refreshIcons();
    }

    function renderComumPortal() {
      const targetEmail = ((currentAccountRole === 'Admin' || masterUnlocked) && simulatedComumEmail)
        ? simulatedComumEmail
        : currentSessionEmail;

      const emailLabel = document.getElementById('comum-portal-email');
      if (emailLabel) emailLabel.textContent = targetEmail;

      const myItems = (state.notebooks || []).filter(function (nb) {
        return String(nb.colab_email || '').trim().toLowerCase() === targetEmail;
      });

      const nbCount = myItems.filter(function (x) { return (x.tipo || 'Notebook') === 'Notebook'; }).length;
      const perCount = myItems.filter(function (x) { return x.tipo === 'Periférico'; }).length;

      const kpiTotal = document.getElementById('comum-kpi-total');
      const kpiNb = document.getElementById('comum-kpi-nb');
      const kpiItem = document.getElementById('comum-kpi-item');
      if (kpiTotal) kpiTotal.textContent = String(myItems.length);
      if (kpiNb) kpiNb.textContent = String(nbCount);
      if (kpiItem) kpiItem.textContent = String(perCount);

      const grid = document.getElementById('comum-cards-grid');
      if (!grid) return;

      if (myItems.length === 0) {
        grid.innerHTML =
          '<div class="md:col-span-2 bg-white/95 rounded-2xl p-10 border border-slate-200 text-center space-y-2 shadow-sm">' +
            '<p class="text-sm font-extrabold text-slate-800">Nenhum equipamento vinculado a ' + esc(targetEmail) + '</p>' +
            '<p class="text-xs text-slate-500">Assim que o Suporte Tech vincular um notebook ou periférico ao seu e-mail corporativo, ele aparecerá automaticamente aqui.</p>' +
          '</div>';
        return;
      }

      grid.innerHTML = myItems.map(function (nb) {
        const photos = (nb.photos || []).filter(Boolean);
        const photosHtml = photos.length
          ? '<div class="flex items-center gap-2 pt-2 border-t border-slate-100">' +
              photos.map(function (src, idx) {
                return '<img src="' + src + '" onclick="openLightbox(\'' + src + '\', \'' + esc(nb.patrimonio + ' — Foto ' + (idx + 1)) + '\')" class="w-16 h-16 rounded-xl object-cover border border-slate-200 cursor-pointer hover:opacity-90" />';
              }).join('') +
            '</div>'
          : '';

        const orgLine = [nb.colab_empresa, nb.colab_marca, nb.colab_unidade, nb.colab_departamento].filter(Boolean).map(esc).join(' • ');
        const curStatus = getEffectiveEquipStatus(nb);

        return '<div class="bg-white/95 backdrop-blur rounded-2xl p-5 border border-slate-200/90 shadow-sm space-y-3">' +
          '<div class="flex items-start justify-between gap-2">' +
            '<div>' +
              '<div class="flex items-center gap-1.5 flex-wrap">' +
                '<span class="px-2 py-0.5 rounded-md ' + (nb.tipo === 'Periférico' ? 'bg-indigo-100 text-indigo-800' : 'bg-blue-100 text-blue-800') + ' text-[10px] font-extrabold uppercase">' + esc(nb.tipo || 'Notebook') + '</span>' +
                '<span class="px-2 py-0.5 rounded-md border text-[10px] font-extrabold ' + getStatusColorClass(curStatus) + '">' + esc(curStatus) + '</span>' +
              '</div>' +
              '<h3 class="text-base font-extrabold text-slate-900 mt-1">' + esc(nb.modelo) + '</h3>' +
              '<p class="text-xs text-slate-500">' + esc(nb.config || 'Configuração padrão') + '</p>' +
            '</div>' +
            '<div class="text-right">' +
              '<div class="text-xs font-extrabold text-slate-900">' + esc(nb.patrimonio) + '</div>' +
              (nb.id ? '<div class="text-[10px] font-bold text-slate-500">Tag: ' + esc(nb.id) + '</div>' : '') +
            '</div>' +
          '</div>' +
          '<div class="grid grid-cols-2 gap-2 text-[11px] bg-slate-50 p-3 rounded-xl border border-slate-200/70">' +
            '<div><span class="text-slate-400 font-semibold">Sistema:</span> <b class="text-slate-800">' + esc(nb.sistema || '—') + '</b></div>' +
            '<div><span class="text-slate-400 font-semibold">Área:</span> <b class="text-slate-800">' + esc(nb.area || '—') + '</b></div>' +
            '<div><span class="text-slate-400 font-semibold">Gestor:</span> <b class="text-slate-800">' + esc(nb.colab_gestor || '—') + '</b></div>' +
            '<div><span class="text-slate-400 font-semibold">Cargo:</span> <b class="text-slate-800">' + esc(nb.colab_cargo || '—') + '</b></div>' +
            (orgLine ? '<div class="col-span-2 text-[10px] text-slate-600 font-semibold pt-1 border-t border-slate-200/70">' + orgLine + '</div>' : '') +
          '</div>' +
          renderSoftwareBadgesHtml(nb.softwares, false) +
          photosHtml +
        '</div>';
      }).join('');
    }

    function renderResumo() {
      const list = state.notebooks || [];
      const nbCount = list.filter(function (x) { return (x.tipo || 'Notebook') === 'Notebook'; }).length;
      const itemCount = list.filter(function (x) { return x.tipo === 'Periférico'; }).length;

      const aprovados = list.filter(function (nb) { return getEffectiveStatusCategory(nb) === 'aprovado'; });
      const reprovados = list.filter(function (nb) { return getEffectiveStatusCategory(nb) === 'reprovado'; });
      const descarte = list.filter(function (nb) { return getEffectiveStatusCategory(nb) === 'descarte'; });

      const invTotal = aprovados.reduce(function (acc, nb) { return acc + calcNotebookCost(nb); }, 0);
      const ticket = aprovados.length ? (invTotal / aprovados.length) : 0;

      const elTotal = document.getElementById('kpi-total');
      const elTotalSub = document.getElementById('kpi-total-sub');
      const elAprov = document.getElementById('kpi-aprovados');
      const elInv = document.getElementById('kpi-investimento');
      const elTicket = document.getElementById('kpi-ticket');
      const elReprov = document.getElementById('kpi-reprovados');
      const elDesc = document.getElementById('kpi-descarte');

      if (elTotal) elTotal.textContent = String(list.length);
      if (elTotalSub) elTotalSub.textContent = nbCount + ' Note • ' + itemCount + ' Itens';
      if (elAprov) elAprov.textContent = String(aprovados.length);
      if (elInv) elInv.textContent = fmtBRL(invTotal);
      if (elTicket) elTicket.textContent = 'Média: ' + fmtBRL(ticket);
      if (elReprov) elReprov.textContent = String(reprovados.length);
      if (elDesc) elDesc.textContent = String(descarte.length);

      renderCharts(list);
      renderAprovacaoTable(list);
    }

    function renderCharts(list) {
      if (typeof Chart === 'undefined') return;

      const aprovados = list.filter(function (nb) { return getEffectiveStatusCategory(nb) === 'aprovado'; });
      const reprovados = list.filter(function (nb) { return getEffectiveStatusCategory(nb) === 'reprovado'; });
      const descarte = list.filter(function (nb) { return getEffectiveStatusCategory(nb) === 'descarte'; });

      // 1. Status Geral do Lote (Rosca)
      const cStatus = document.getElementById('chart-status');
      if (cStatus) {
        if (chartInstances.status) chartInstances.status.destroy();
        chartInstances.status = new Chart(cStatus, {
          type: 'doughnut',
          data: {
            labels: ['Aprovados / Viáveis', 'Acima Teto / Reprov.', 'Descarte / Doadores'],
            datasets: [{
              data: [aprovados.length, reprovados.length, descarte.length],
              backgroundColor: ['#10b981', '#f59e0b', '#f43f5e'],
              borderWidth: 2,
              borderColor: '#ffffff'
            }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            cutout: '62%',
            plugins: {
              legend: { position: 'bottom', labels: { boxWidth: 10, font: { size: 11, weight: '600' } } }
            }
          }
        });
      }

      // 2. Backups vs. Descarte por Área
      const areaSet = Array.from(new Set(list.map(function (nb) { return nb.area || 'Sem Área'; })));
      const backupsByArea = areaSet.map(function (ar) {
        return list.filter(function (nb) { return (nb.area || 'Sem Área') === ar && nb.decisao === 'Arrumar'; }).length;
      });
      const descByArea = areaSet.map(function (ar) {
        return list.filter(function (nb) { return (nb.area || 'Sem Área') === ar && nb.decisao === 'Descartar'; }).length;
      });

      const cAreas = document.getElementById('chart-areas');
      if (cAreas) {
        if (chartInstances.areas) chartInstances.areas.destroy();
        chartInstances.areas = new Chart(cAreas, {
          type: 'bar',
          data: {
            labels: areaSet,
            datasets: [
              { label: 'Backup (Arrumar)', data: backupsByArea, backgroundColor: '#0d9488', borderRadius: 5 },
              { label: 'Descarte', data: descByArea, backgroundColor: '#fb7185', borderRadius: 5 }
            ]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: { position: 'bottom', labels: { boxWidth: 10, font: { size: 10, weight: '600' } } }
            },
            scales: {
              y: { beginAtZero: true, ticks: { stepSize: 1 } },
              x: { ticks: { font: { size: 10 } } }
            }
          }
        });
      }

      // 3. Investimento por Área (R$)
      const invAreas = areaSet.filter(function (ar) {
        return list.some(function (nb) { return (nb.area || 'Sem Área') === ar && nb.decisao === 'Arrumar'; });
      });
      const invValues = invAreas.map(function (ar) {
        return list
          .filter(function (nb) { return (nb.area || 'Sem Área') === ar && nb.decisao === 'Arrumar'; })
          .reduce(function (acc, nb) { return acc + calcNotebookCost(nb); }, 0);
      });

      const cInv = document.getElementById('chart-investimento');
      if (cInv) {
        if (chartInstances.inv) chartInstances.inv.destroy();
        chartInstances.inv = new Chart(cInv, {
          type: 'bar',
          data: {
            labels: invAreas.length ? invAreas : ['Sem reparos'],
            datasets: [{
              label: 'Investimento (R$)',
              data: invValues.length ? invValues : [0],
              backgroundColor: '#2563eb',
              borderRadius: 6
            }]
          },
          options: {
            indexAxis: 'y',
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: { display: false },
              tooltip: {
                callbacks: {
                  label: function (ctx) { return ' ' + fmtBRL(ctx.parsed.x); }
                }
              }
            },
            scales: {
              x: { beginAtZero: true, ticks: { callback: function (v) { return fmtBRL(v); }, font: { size: 10 } } },
              y: { ticks: { font: { size: 10, weight: '600' } } }
            }
          }
        });
      }

      // Gráfico 4A e 4B: Softwares Utilizados & Gasto Mensal (Colaboradores vs. Freelas)
      renderSoftwaresChart(list);
    }

    function renderSingleSoftwareChart(opts) {
      const wrapper = document.getElementById(opts.wrapperId);
      const emptyEl = document.getElementById(opts.emptyId);
      const countEl = document.getElementById(opts.countId);
      const mensalEl = document.getElementById(opts.mensalId);
      const anualEl = document.getElementById(opts.anualId);
      const canvas = document.getElementById(opts.canvasId);
      if (!wrapper || !emptyEl || !canvas) return;

      const records = Array.isArray(opts.records) ? opts.records : [];
      const stats = [];
      let totalLicenses = 0;
      let totalMonthly = 0;

      (state.softwares || []).forEach(function (sw) {
        const uses = records.filter(function (rec) {
          return Array.isArray(rec.softwares) && rec.softwares.indexOf(sw.id) !== -1;
        }).length;
        if (uses > 0) {
          const unitPrice = Number(sw.price) || 0;
          const spend = uses * unitPrice;
          totalLicenses += uses;
          totalMonthly += spend;
          stats.push({
            name: sw.name,
            uses: uses,
            unitPrice: unitPrice,
            spend: spend
          });
        }
      });

      stats.sort(function (a, b) {
        if (b.spend !== a.spend) return b.spend - a.spend;
        return b.uses - a.uses;
      });

      if (countEl) countEl.textContent = String(totalLicenses);
      if (mensalEl) mensalEl.textContent = fmtBRL(totalMonthly);
      if (anualEl) anualEl.textContent = fmtBRL(totalMonthly * 12);

      if (chartInstances[opts.instanceKey]) {
        chartInstances[opts.instanceKey].destroy();
        chartInstances[opts.instanceKey] = null;
      }

      if (stats.length === 0) {
        wrapper.classList.add('hidden');
        emptyEl.classList.remove('hidden');
        return;
      }

      emptyEl.classList.add('hidden');
      wrapper.classList.remove('hidden');
      wrapper.style.height = Math.max(220, stats.length * 40 + 56) + 'px';

      chartInstances[opts.instanceKey] = new Chart(canvas, {
        type: 'bar',
        data: {
          labels: stats.map(function (s) { return s.name + ' (' + s.uses + 'x)'; }),
          datasets: [{
            label: 'Gasto Mensal (R$)',
            data: stats.map(function (s) { return s.spend; }),
            backgroundColor: opts.barColor,
            hoverBackgroundColor: opts.hoverColor,
            borderRadius: 6,
            barThickness: 20
          }]
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              callbacks: {
                label: function (ctx) {
                  const item = stats[ctx.dataIndex];
                  if (!item) return fmtBRL(ctx.parsed.x);
                  return [
                    ' Gasto mensal: ' + fmtBRL(item.spend),
                    ' Licenças (' + opts.audienceLabel + '): ' + item.uses,
                    ' Valor unitário: ' + fmtBRL(item.unitPrice) + '/mês'
                  ];
                }
              }
            }
          },
          scales: {
            x: {
              beginAtZero: true,
              ticks: {
                callback: function (value) { return fmtBRL(value); }
              }
            },
            y: {
              ticks: {
                font: { size: 11, weight: '600' }
              }
            }
          }
        }
      });
    }

    function renderSoftwaresChart(list) {
      const activeFreelas = (state.freelas || []).filter(function (f) { return f.status !== 'Devolvido'; });

      renderSingleSoftwareChart({
        instanceKey: 'softwaresColab',
        records: list || [],
        wrapperId: 'chart-softwares-colab-wrapper',
        emptyId: 'chart-softwares-colab-empty',
        countId: 'kpi-sw-colab-count',
        mensalId: 'kpi-sw-colab-mensal',
        anualId: 'kpi-sw-colab-anual',
        canvasId: 'chart-softwares-colab',
        barColor: '#7c3aed',
        hoverColor: '#6d28d9',
        audienceLabel: 'Colaboradores'
      });

      renderSingleSoftwareChart({
        instanceKey: 'softwaresFreela',
        records: activeFreelas,
        wrapperId: 'chart-softwares-freela-wrapper',
        emptyId: 'chart-softwares-freela-empty',
        countId: 'kpi-sw-freela-count',
        mensalId: 'kpi-sw-freela-mensal',
        anualId: 'kpi-sw-freela-anual',
        canvasId: 'chart-softwares-freela',
        barColor: '#d97706',
        hoverColor: '#b45309',
        audienceLabel: 'Freelas Ativos'
      });
    }

    // SELETOR OPCIONAL DE STATUS TETO (APROVADO / REPROVADO)
    function updateStatusTetoInline(uid, val) {
      if (!canEditRecords()) return;
      const nb = state.notebooks.find(function (x) { return x.uid === uid; });
      if (!nb) return;
      nb.statusTeto = val;
      saveState();
      renderAll();
      showToast('Status Teto atualizado para ' + (val || 'Automático'), 'success');
    }

    function buildStatusTetoControl(nb) {
      const cost = calcNotebookCost(nb);
      const autoHint = cost > state.ceiling ? 'Acima do teto' : 'Dentro do teto';
      const selColor = nb.statusTeto === 'Aprovado'
        ? 'bg-emerald-50 border-emerald-400 text-emerald-800'
        : nb.statusTeto === 'Reprovado'
          ? 'bg-rose-50 border-rose-400 text-rose-800'
          : 'bg-slate-50 border-slate-300 text-slate-700';

      return '<div class="flex flex-col items-center gap-1">' +
        '<select onchange="updateStatusTetoInline(\'' + esc(nb.uid) + '\', this.value)" ' + (!canEditRecords() ? 'disabled' : '') + ' class="px-2 py-1 rounded-lg border text-[11px] font-bold ' + selColor + '">' +
          '<option value=""' + (!nb.statusTeto ? ' selected' : '') + '>— Opcional —</option>' +
          '<option value="Aprovado"' + (nb.statusTeto === 'Aprovado' ? ' selected' : '') + '>Aprovado</option>' +
          '<option value="Reprovado"' + (nb.statusTeto === 'Reprovado' ? ' selected' : '') + '>Reprovado</option>' +
        '</select>' +
        '<span class="text-[10px] font-semibold ' + (cost > state.ceiling ? 'text-amber-600' : 'text-teal-600') + '">' + autoHint + '</span>' +
      '</div>';
    }

    // QUADRO DE APROVAÇÃO (RESUMO)
    function renderAprovacaoTable(list) {
      const tbody = document.getElementById('tbody-aprovacao');
      if (!tbody) return;
      const toFix = list.filter(function (nb) { return nb.decisao === 'Arrumar'; });
      if (toFix.length === 0) {
        tbody.innerHTML = '<tr><td colspan="7" class="py-6 text-center text-xs text-slate-500">Nenhum equipamento marcado para conserto.</td></tr>';
        return;
      }

      tbody.innerHTML = toFix.map(function (nb) {
        const cost = calcNotebookCost(nb);
        const partsBadges = (nb.parts || []).map(function (pid) {
          const p = getPartById(pid);
          if (!p) return '';
          if (p.url) {
            return '<a href="' + esc(p.url) + '" target="_blank" rel="noopener" class="inline-block mr-1 mb-1 px-2 py-0.5 rounded-md bg-indigo-50 hover:bg-indigo-100 text-indigo-800 border border-indigo-200 text-[10px] font-bold">' + esc(p.name) + ' (' + fmtBRL(p.price) + ') ↗</a>';
          }
          return '<span class="inline-block mr-1 mb-1 px-2 py-0.5 rounded-md bg-slate-100 text-slate-700 text-[10px] font-semibold">' + esc(p.name) + ' (' + fmtBRL(p.price) + ')</span>';
        }).join('');

        return '<tr class="hover:bg-slate-50/90">' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="font-extrabold text-slate-900">' + esc(nb.patrimonio) + '</div>' +
            (nb.id ? '<div class="text-[10px] font-bold text-slate-500">Tag: ' + esc(nb.id) + '</div>' : '') +
            (nb.pcLink ? '<a href="' + esc(nb.pcLink) + '" target="_blank" rel="noopener" class="inline-block mt-1 px-1.5 py-0.5 rounded bg-blue-50 text-blue-700 text-[10px] font-bold">PC / Pedido ↗</a>' : '') +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="font-bold text-slate-900">' + esc(nb.modelo) + '</div>' +
            '<div class="text-[11px] text-slate-500">' + esc(nb.config) + '</div>' +
            '<div class="text-[10px] text-rose-700 mt-0.5">' + esc(nb.problema) + '</div>' +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<span class="px-2 py-0.5 rounded-md bg-slate-100 text-slate-700 text-[10px] font-bold">' + esc(nb.area) + '</span>' +
            (nb.persona ? '<div class="mt-1 text-[10px] font-bold text-indigo-700">' + esc(nb.persona) + '</div>' : '') +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            (partsBadges || '<span class="text-slate-400 italic text-[11px]">Sem peças</span>') +
            (canEditRecords() ? '<div class="mt-1"><button type="button" onclick="openSelectPartsModal(\'' + esc(nb.uid) + '\')" class="text-[11px] font-bold text-indigo-700 hover:underline">+ Selecionar Peças</button></div>' : '') +
          '</td>' +
          '<td class="py-3 px-3 align-top text-right whitespace-nowrap font-extrabold ' + (cost > state.ceiling ? 'text-rose-700' : 'text-emerald-700') + '">' + fmtBRL(cost) + '</td>' +
          '<td class="py-3 px-3 align-top text-center">' + buildStatusTetoControl(nb) + '</td>' +
          '<td class="py-3 px-3 align-top text-right whitespace-nowrap no-print">' +
            '<div class="inline-flex items-center gap-1">' +
              '<button type="button" onclick="launchNotebookTermoByUid(\'' + esc(nb.uid) + '\')" class="px-2 py-1 rounded-lg bg-teal-50 hover:bg-teal-100 text-teal-800 text-[11px] font-bold">Termo ↗</button>' +
              (canEditRecords() ? '<button type="button" onclick="openEditModal(\'' + esc(nb.uid) + '\')" class="px-2 py-1 rounded-lg bg-blue-50 hover:bg-blue-100 text-blue-800 text-[11px] font-bold">Editar</button>' : '') +
            '</div>' +
          '</td>' +
        '</tr>';
      }).join('');
    }

    // TABELA COMPLETA DE ESTOQUE
    function populatePersonaFilter() {
      const sel = document.getElementById('filter-persona');
      if (!sel) return;
      const cur = sel.value;
      sel.innerHTML = '<option value="">Todas as Personas</option>' +
        state.personas.map(function (p) {
          return '<option value="' + esc(p.name) + '"' + (p.name === cur ? ' selected' : '') + '>' + esc(p.name) + '</option>';
        }).join('');
    }

    function renderEstoqueTable() {
      const tbody = document.getElementById('tbody-estoque');
      if (!tbody) return;

      const q = String((document.getElementById('filter-search') || {}).value || '').trim().toLowerCase();
      const fTipo = String((document.getElementById('filter-tipo') || {}).value || '');
      const fEmp = String((document.getElementById('filter-empresa') || {}).value || '');
      const fMarca = String((document.getElementById('filter-marca') || {}).value || '');
      const fStatus = String((document.getElementById('filter-status') || {}).value || '');
      const fPer = String((document.getElementById('filter-persona') || {}).value || '');
      const fFreela = String((document.getElementById('filter-freela') || {}).value || '');
      const fDec = String((document.getElementById('filter-decisao') || {}).value || '');
      const fArea = String((document.getElementById('filter-area') || {}).value || '');

      const filteredEstoque = (fFreela === 'somente') ? [] : state.notebooks.filter(function (nb) {
        const st = getEffectiveEquipStatus(nb);
        if (fTipo && (nb.tipo || 'Notebook') !== fTipo) return false;
        if (fEmp && (nb.colab_empresa || '') !== fEmp) return false;
        if (fMarca && (nb.colab_marca || '') !== fMarca) return false;
        if (fStatus && st !== fStatus) return false;
        if (fDec && nb.decisao !== fDec) return false;
        if (fArea && nb.area !== fArea) return false;
        if (fPer && nb.persona !== fPer) return false;
        if (q) {
          const hay = [nb.id, nb.patrimonio, nb.modelo, nb.config, nb.problema, st, nb.colab_nome, nb.colab_email, nb.colab_cargo, nb.colab_empresa, nb.colab_marca, nb.colab_unidade, nb.colab_departamento, nb.area, nb.persona].join(' ').toLowerCase();
          if (hay.indexOf(q) === -1) return false;
        }
        return true;
      });

      const filteredFreelas = (fFreela === 'estoque' || fPer || fDec) ? [] : (state.freelas || []).filter(function (f) {
        const st = getEffectiveFreelaStatus(f);
        if (fTipo && (f.equipTipo || 'Notebook') !== fTipo) return false;
        if (fEmp && (f.empresa || '') !== fEmp) return false;
        if (fMarca && (f.marca || '') !== fMarca) return false;
        if (fStatus && st !== fStatus) return false;
        if (fArea && (f.area || '') !== fArea) return false;
        if (q) {
          const hay = ['freela', f.tag, f.patrimonio, f.modelo, f.config, st, f.nome, f.email, f.cargo, f.gestor, f.empresa, f.marca, f.unidade, f.departamento, f.projeto, f.area, f.locadora, f.equipTipo].join(' ').toLowerCase();
          if (hay.indexOf(q) === -1) return false;
        }
        return true;
      });

      if (filteredEstoque.length === 0 && filteredFreelas.length === 0) {
        tbody.innerHTML = '<tr><td colspan="7" class="py-8 text-center text-xs text-slate-500">Nenhum equipamento encontrado com os filtros aplicados.</td></tr>';
        return;
      }

      const editable = canEditRecords();
      const deletable = canDeleteRecords();

      const estoqueRows = filteredEstoque.map(function (nb) {
        const cost = calcNotebookCost(nb);
        const photoCount = (nb.photos || []).filter(Boolean).length;
        const tipoBadge = nb.tipo === 'Periférico'
          ? '<span class="px-1.5 py-0.5 rounded bg-indigo-100 text-indigo-800 text-[10px] font-extrabold">Periférico</span>'
          : '<span class="px-1.5 py-0.5 rounded bg-blue-100 text-blue-800 text-[10px] font-extrabold">Notebook</span>';

        const orgMeta = [nb.colab_empresa, nb.colab_marca, nb.colab_unidade, nb.colab_departamento].filter(Boolean).map(esc).join(' • ');
        const partsHtml = (nb.parts || []).map(function (pid) {
          const p = getPartById(pid);
          if (!p) return '';
          return '<span class="inline-block mr-1 mb-1 px-1.5 py-0.5 rounded bg-slate-100 text-slate-700 text-[10px] font-semibold">' + esc(p.name) + '</span>';
        }).join('');

        return '<tr class="hover:bg-slate-50/90 transition">' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="flex items-center gap-1.5 mb-0.5">' + tipoBadge + '</div>' +
            '<div class="font-extrabold text-slate-900">' + esc(nb.patrimonio) + '</div>' +
            (nb.id ? '<div class="text-[10px] font-bold text-slate-500">Tag: ' + esc(nb.id) + '</div>' : '') +
            (nb.pcLink ? '<a href="' + esc(nb.pcLink) + '" target="_blank" rel="noopener" class="inline-block mt-1 px-1.5 py-0.5 rounded bg-blue-50 text-blue-700 text-[10px] font-bold">PC ↗</a>' : '') +
            (photoCount ? '<button type="button" onclick="openLightbox(\'' + (nb.photos || []).find(Boolean) + '\', \'' + esc(nb.patrimonio) + '\')" class="inline-block mt-1 ml-1 px-1.5 py-0.5 rounded bg-slate-100 text-slate-700 text-[10px] font-bold">' + photoCount + ' foto(s)</button>' : '') +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="font-bold text-slate-900">' + esc(nb.modelo) + '</div>' +
            '<div class="text-[11px] text-slate-500">' + esc(nb.config || '—') + ' • ' + esc(nb.sistema || '—') + '</div>' +
            '<div class="flex flex-wrap items-center gap-1 mt-1">' +
              '<span class="px-1.5 py-0.5 rounded bg-slate-100 text-slate-700 text-[10px] font-bold">' + esc(nb.area || 'Sem área') + '</span>' +
              (nb.persona ? '<span class="px-1.5 py-0.5 rounded bg-indigo-50 text-indigo-800 text-[10px] font-bold">' + esc(nb.persona) + '</span>' : '') +
            '</div>' +
            (nb.colab_nome || nb.colab_email
              ? '<div class="mt-1.5 text-[11px] text-teal-900 font-semibold">' + esc(nb.colab_nome || 'Sem nome') + (nb.colab_email ? ' <span class="text-slate-500 font-normal">(' + esc(nb.colab_email) + ')</span>' : '') + '</div>'
              : '') +
            (nb.colab_cargo ? '<div class="text-[10px] text-slate-600 font-semibold">' + esc(nb.colab_cargo) + '</div>' : '') +
            (orgMeta ? '<div class="text-[10px] text-slate-500">' + orgMeta + '</div>' : '') +
            renderSoftwareBadgesHtml(nb.softwares, true) +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="text-[11px] text-rose-700 font-semibold">' + esc(nb.problema || 'Sem defeito informado') + '</div>' +
            '<div class="text-[10px] text-slate-500 mt-0.5">' + esc(nb.estado || '—') + '</div>' +
            (nb.obs ? '<div class="text-[10px] text-slate-600 italic mt-1">' + esc(nb.obs) + '</div>' : '') +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            (partsHtml || '<span class="text-slate-400 italic text-[10px]">Nenhuma peça</span>') +
            (editable ? '<div class="mt-1"><button type="button" onclick="openSelectPartsModal(\'' + esc(nb.uid) + '\')" class="text-[10px] font-bold text-indigo-700 hover:underline">+ Peças</button></div>' : '') +
          '</td>' +
          '<td class="py-3 px-3 align-top text-right whitespace-nowrap font-extrabold ' + (cost > state.ceiling ? 'text-rose-700' : 'text-slate-900') + '">' + fmtBRL(cost) + '</td>' +
          '<td class="py-3 px-3 align-top text-center">' +
            buildInlineStatusControl('notebook', nb.uid, getEffectiveEquipStatus(nb)) +
          '</td>' +
          '<td class="py-3 px-3 align-top text-right whitespace-nowrap no-print">' +
            '<div class="inline-flex items-center gap-1">' +
              '<button type="button" onclick="launchNotebookTermoByUid(\'' + esc(nb.uid) + '\')" class="px-2 py-1 rounded-lg bg-teal-50 hover:bg-teal-100 text-teal-800 text-[11px] font-bold">Termo ↗</button>' +
              (editable ? '<button type="button" onclick="openEditModal(\'' + esc(nb.uid) + '\')" class="px-2 py-1 rounded-lg bg-blue-50 hover:bg-blue-100 text-blue-800 text-[11px] font-bold">Editar</button>' : '') +
              (deletable ? '<button type="button" onclick="deleteNotebook(\'' + esc(nb.uid) + '\')" class="px-2 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-[11px] font-bold">Excluir</button>' : '') +
            '</div>' +
          '</td>' +
        '</tr>';
      });

      const freelaRows = filteredFreelas.map(function (f) {
        const orgMeta = [f.empresa, f.marca, f.unidade, f.departamento].filter(Boolean).map(esc).join(' • ');
        const mensal = Number(f.valorMensal) || 0;
        const swCost = calcSoftwaresCost(f.softwares);

        return '<tr class="bg-amber-50/35 hover:bg-amber-50/70 transition">' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="flex items-center gap-1 flex-wrap mb-0.5">' +
              '<span class="px-1.5 py-0.5 rounded bg-amber-200 text-amber-950 text-[10px] font-extrabold">FREELA</span>' +
              '<span class="px-1.5 py-0.5 rounded bg-slate-200 text-slate-800 text-[10px] font-bold">' + esc(f.equipTipo || 'Notebook') + '</span>' +
            '</div>' +
            '<div class="font-extrabold text-slate-900">' + esc(f.patrimonio || '—') + '</div>' +
            (f.tag ? '<div class="text-[10px] font-bold text-slate-500">Tag: ' + esc(f.tag) + '</div>' : '') +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="font-bold text-slate-900">' + esc(f.modelo || '—') + '</div>' +
            '<div class="text-[11px] text-slate-500">' + esc(f.config || '—') + (f.locadora ? ' • Locadora: ' + esc(f.locadora) : '') + '</div>' +
            '<div class="flex flex-wrap items-center gap-1 mt-1">' +
              renderFreelaProjectBadge(f.projeto) +
              '<span class="px-1.5 py-0.5 rounded bg-slate-100 text-slate-700 text-[10px] font-bold">' + esc(f.area || 'Sem área') + '</span>' +
            '</div>' +
            '<div class="mt-1.5 text-[11px] text-amber-950 font-semibold">' + esc(f.nome || 'Sem nome') + (f.email ? ' <span class="text-slate-500 font-normal">(' + esc(f.email) + ')</span>' : '') + '</div>' +
            (f.cargo ? '<div class="text-[10px] text-slate-600 font-semibold">' + esc(f.cargo) + '</div>' : '') +
            (orgMeta ? '<div class="text-[10px] text-slate-500">' + orgMeta + '</div>' : '') +
            renderSoftwareBadgesHtml(f.softwares, true) +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="text-[11px] font-semibold text-slate-800">Gestor: ' + esc(f.gestor || '—') + '</div>' +
            '<div class="text-[10px] text-slate-500 mt-0.5">Início: ' + esc(formatDateBR(f.inicio)) + ' • Fim: ' + esc(formatDateBR(f.fim)) + '</div>' +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<span class="text-[10px] font-semibold text-amber-800">Equipamento alugado</span>' +
            (swCost > 0 ? '<div class="text-[10px] font-bold text-violet-700 mt-0.5">Licenças: ' + fmtBRL(swCost) + '/mês</div>' : '') +
          '</td>' +
          '<td class="py-3 px-3 align-top text-right whitespace-nowrap font-extrabold text-amber-800">' + fmtBRL(mensal) + '<div class="text-[10px] font-normal text-slate-500">/mês</div></td>' +
          '<td class="py-3 px-3 align-top text-center">' +
            buildInlineStatusControl('freela', f.uid, getEffectiveFreelaStatus(f)) +
          '</td>' +
          '<td class="py-3 px-3 align-top text-right whitespace-nowrap no-print">' +
            '<div class="inline-flex items-center gap-1">' +
              '<button type="button" onclick="launchFreelaTermoByUid(\'' + esc(f.uid) + '\')" class="px-2 py-1 rounded-lg bg-teal-50 hover:bg-teal-100 text-teal-800 text-[11px] font-bold">Termo ↗</button>' +
              (editable ? '<button type="button" onclick="openFreelaModal(\'' + esc(f.uid) + '\')" class="px-2 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-900 text-[11px] font-bold">Editar</button>' : '') +
              (deletable ? '<button type="button" onclick="deleteFreela(\'' + esc(f.uid) + '\')" class="px-2 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-[11px] font-bold">Excluir</button>' : '') +
            '</div>' +
          '</td>' +
        '</tr>';
      });

      tbody.innerHTML = estoqueRows.concat(freelaRows).join('');
    }

    // =========================================================================
    // PROJETOS (CCXP, GAMESCOM, CCXP MX, SFX + CADASTRO DE NOVOS PROJETOS)
    // =========================================================================
    function getAllProjetos() {
      const list = [];
      const seen = new Set();
      const add = function (val) {
        const clean = String(val || '').trim();
        if (!clean) return;
        const key = clean.toLowerCase();
        if (!seen.has(key)) {
          seen.add(key);
          list.push(clean);
        }
      };
      (Array.isArray(state.projetos) && state.projetos.length ? state.projetos : DEFAULT_PROJETOS).forEach(add);
      (state.freelas || []).forEach(function (f) { add(f.projeto); });
      return list;
    }

    function populateProjetoSelects(selectedModalVal) {
      const projetos = getAllProjetos();

      const filterSel = document.getElementById('filter-freela-projeto');
      if (filterSel) {
        const curFilter = filterSel.value;
        filterSel.innerHTML =
          '<option value="">Todos os Projetos</option>' +
          projetos.map(function (p) {
            return '<option value="' + esc(p) + '"' + (p === curFilter ? ' selected' : '') + '>' + esc(p) + '</option>';
          }).join('') +
          '<option value="__new_projeto__">+ Cadastrar novo projeto...</option>';
      }

      const modalSel = document.getElementById('fr-projeto');
      if (modalSel) {
        const curModal = (selectedModalVal !== undefined) ? selectedModalVal : modalSel.value;
        modalSel.innerHTML =
          '<option value="">— Selecionar Projeto —</option>' +
          projetos.map(function (p) {
            return '<option value="' + esc(p) + '"' + (p === curModal ? ' selected' : '') + '>' + esc(p) + '</option>';
          }).join('') +
          '<option value="__new_projeto__">+ Cadastrar novo projeto...</option>';
      }
    }

    function onFilterProjetoChange(val) {
      if (val === '__new_projeto__') {
        const sel = document.getElementById('filter-freela-projeto');
        if (sel) sel.value = '';
        toggleFilterNewProjetoBox(true);
        return;
      }
      renderFreelasSection();
    }

    function toggleFilterNewProjetoBox(forceState) {
      const box = document.getElementById('filter-new-projeto-box');
      const inp = document.getElementById('filter-new-projeto-input');
      if (!box) return;
      const shouldShow = (typeof forceState === 'boolean') ? forceState : box.classList.contains('hidden');
      box.classList.toggle('hidden', !shouldShow);
      if (shouldShow && inp) {
        inp.value = '';
        inp.focus();
      }
    }

    function onFreelaProjetoChange(val) {
      if (val === '__new_projeto__') {
        toggleModalNewProjetoBox(true);
      } else {
        toggleModalNewProjetoBox(false);
      }
    }

    function toggleModalNewProjetoBox(forceState) {
      const box = document.getElementById('fr-new-projeto-box');
      const inp = document.getElementById('fr-new-projeto-input');
      if (!box) return;
      const shouldShow = (typeof forceState === 'boolean') ? forceState : box.classList.contains('hidden');
      box.classList.toggle('hidden', !shouldShow);
      if (shouldShow && inp) {
        inp.value = '';
        inp.focus();
      }
    }

    function saveCustomProjeto(source) {
      if (!canEditRecords()) {
        showToast('Sua camada não permite cadastrar projetos.', 'warning');
        return;
      }
      const inp = document.getElementById(source === 'modal' ? 'fr-new-projeto-input' : 'filter-new-projeto-input');
      const nome = String((inp || {}).value || '').trim();
      if (!nome) {
        showToast('Digite o nome do projeto.', 'warning');
        return;
      }
      if (!Array.isArray(state.projetos)) state.projetos = DEFAULT_PROJETOS.slice();
      const existing = state.projetos.find(function (p) { return p.toLowerCase() === nome.toLowerCase(); });
      const finalName = existing || nome;
      if (!existing) {
        state.projetos.push(finalName);
        saveState();
      }
      populateProjetoSelects(source === 'modal' ? finalName : undefined);
      if (source === 'modal') {
        const modalSel = document.getElementById('fr-projeto');
        if (modalSel) modalSel.value = finalName;
        toggleModalNewProjetoBox(false);
      } else {
        const filterSel = document.getElementById('filter-freela-projeto');
        if (filterSel) filterSel.value = finalName;
        toggleFilterNewProjetoBox(false);
        renderFreelasSection();
      }
      showToast('Projeto "' + finalName + '" cadastrado!', 'success');
    }

    function renderFreelaProjectBadge(projeto) {
      const p = String(projeto || '').trim();
      if (!p) return '<span class="px-1.5 py-0.5 rounded bg-slate-100 text-slate-500 text-[10px] font-semibold">Sem projeto</span>';
      const up = p.toUpperCase();
      let cls = 'bg-sky-100 text-sky-900 border-sky-200';
      if (up === 'CCXP') cls = 'bg-amber-100 text-amber-950 border-amber-300';
      else if (up === 'GAMESCOM') cls = 'bg-violet-100 text-violet-900 border-violet-300';
      else if (up === 'CCXP MX') cls = 'bg-emerald-100 text-emerald-900 border-emerald-300';
      else if (up === 'SFX') cls = 'bg-rose-100 text-rose-900 border-rose-300';
      return '<span class="inline-block px-2 py-0.5 rounded-md border text-[10px] font-extrabold ' + cls + '">' + esc(p) + '</span>';
    }

    // =========================================================================
    // BASE ORGANIZACIONAL (LISTA DE FUNCIONÁRIOS V2) & AUTO-PREENCHIMENTO
    // =========================================================================
    function normalizeText(str) {
      return String(str || '')
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .toLowerCase()
        .trim();
    }

    function getAllOrgValues(field) {
      const set = new Set();
      const add = function (v) {
        const c = String(v || '').trim();
        if (c) set.add(c);
      };
      if (field === 'empresa') (state.empresas || DEFAULT_EMPRESAS).forEach(add);
      if (field === 'marca') (state.marcas || DEFAULT_MARCAS).forEach(add);
      if (field === 'unidade') (state.unidadesNegocio || DEFAULT_UNIDADES_NEGOCIO).forEach(add);
      if (field === 'departamento') (state.departamentos || DEFAULT_DEPARTAMENTOS).forEach(add);

      (state.orgMatrix || []).forEach(function (r) { add(r[field]); });
      (state.notebooks || []).forEach(function (nb) { add(nb['colab_' + field]); });
      (state.freelas || []).forEach(function (f) { add(f[field]); });

      return Array.from(set).sort(function (a, b) { return a.localeCompare(b, 'pt-BR'); });
    }

    function populateOrgFilterDropdowns() {
      const empresas = getAllOrgValues('empresa');
      const marcas = getAllOrgValues('marca');

      ['filter-empresa', 'filter-freela-empresa'].forEach(function (id) {
        const sel = document.getElementById(id);
        if (!sel) return;
        const cur = sel.value;
        sel.innerHTML = '<option value="">Todas as Empresas</option>' +
          empresas.map(function (v) {
            return '<option value="' + esc(v) + '"' + (v === cur ? ' selected' : '') + '>' + esc(v) + '</option>';
          }).join('');
      });

      ['filter-marca', 'filter-freela-marca'].forEach(function (id) {
        const sel = document.getElementById(id);
        if (!sel) return;
        const cur = sel.value;
        sel.innerHTML = '<option value="">Todas as Marcas</option>' +
          marcas.map(function (v) {
            return '<option value="' + esc(v) + '"' + (v === cur ? ' selected' : '') + '>' + esc(v) + '</option>';
          }).join('');
      });
    }

    function getOrgSelectId(prefix, field) {
      return prefix === 'ed' ? ('ed-colab-' + field) : ('fr-' + field);
    }

    function populateOrgSelects(prefix, currentVals) {
      const vals = currentVals || {};
      const labels = {
        empresa: '— Selecionar Empresa —',
        marca: '— Selecionar Marca —',
        unidade: '— Selecionar Unidade —',
        departamento: '— Selecionar Departamento —'
      };
      const addLabels = {
        empresa: '+ Adicionar outra empresa...',
        marca: '+ Adicionar outra marca...',
        unidade: '+ Adicionar outra unidade...',
        departamento: '+ Adicionar outro departamento...'
      };

      ['empresa', 'marca', 'unidade', 'departamento'].forEach(function (field) {
        const sel = document.getElementById(getOrgSelectId(prefix, field));
        const box = document.getElementById(prefix + '-new-' + field + '-box');
        if (!sel) return;
        const list = getAllOrgValues(field);
        const cur = (vals[field] !== undefined) ? String(vals[field] || '') : sel.value;
        if (cur && cur !== '__custom__' && list.indexOf(cur) === -1) list.push(cur);

        sel.innerHTML =
          '<option value="">' + labels[field] + '</option>' +
          list.map(function (item) {
            return '<option value="' + esc(item) + '"' + (item === cur ? ' selected' : '') + '>' + esc(item) + '</option>';
          }).join('') +
          '<option value="__custom__">' + addLabels[field] + '</option>';

        if (box) box.classList.add('hidden');
      });
    }

    function inferAreaFromDepartamento(dept) {
      const d = normalizeText(dept);
      if (!d) return '';
      if (d.indexOf('tech') !== -1 || d.indexOf('dados') !== -1 || d.indexOf('desenvolvimento') !== -1 || d.indexOf('suporte') !== -1) return 'TI';
      if (d.indexOf('financa') !== -1 || d.indexOf('controladoria') !== -1 || d.indexOf('compras') !== -1) return 'Financeiro';
      if (d.indexOf('marketing') !== -1 || d.indexOf('audiovisual') !== -1 || d.indexOf('criacao') !== -1 || d.indexOf('conteudo') !== -1 || d.indexOf('social') !== -1) return 'Marketing';
      if (d.indexOf('negocio') !== -1 || d.indexOf('vendas') !== -1 || d.indexOf('ceo') !== -1 || d.indexOf('gestao') !== -1) return 'Comercial / Liderança';
      return 'Administrativo';
    }

    function onCargoInput(prefix, showAllOnEmpty) {
      const inp = document.getElementById(prefix === 'ed' ? 'ed-colab-cargo' : 'fr-cargo');
      const sugBox = document.getElementById(prefix + '-cargo-suggestions');
      const matchesBox = document.getElementById(prefix + '-org-matches');
      if (!inp || !sugBox) return;

      const q = normalizeText(inp.value);
      const matrix = state.orgMatrix || [];

      const filtered = matrix.filter(function (row) {
        if (!q) return Boolean(showAllOnEmpty);
        const hay = normalizeText(row.cargo + ' ' + row.empresa + ' ' + row.marca + ' ' + row.departamento);
        return hay.indexOf(q) !== -1;
      });

      if (!filtered.length) {
        sugBox.classList.add('hidden');
        if (matchesBox) matchesBox.classList.add('hidden');
        return;
      }

      // Auto-preenche imediatamente se o cargo digitado bater exatamente
      const exactMatches = matrix.filter(function (row) { return normalizeText(row.cargo) === q; });
      if (exactMatches.length === 1 && q.length > 2) {
        applyOrgRecord(prefix, exactMatches[0]);
      } else if (exactMatches.length > 1) {
        renderOrgMatchPills(prefix, exactMatches);
      } else if (matchesBox) {
        matchesBox.classList.add('hidden');
      }

      const slice = filtered.slice(0, 18);
      sugBox.innerHTML = slice.map(function (row) {
        const idx = matrix.indexOf(row);
        return '<button type="button" onmousedown="event.preventDefault(); selectCargoSuggestion(\'' + prefix + '\', ' + idx + ')" class="w-full text-left px-3 py-2 hover:bg-teal-50 transition flex flex-col">' +
          '<span class="text-xs font-bold text-slate-900">' + esc(row.cargo) + '</span>' +
          '<span class="text-[10px] text-slate-500">' + esc(row.marca) + ' • ' + esc(row.unidade) + ' • ' + esc(row.departamento) + '</span>' +
        '</button>';
      }).join('');
      sugBox.classList.remove('hidden');
    }

    function selectCargoSuggestion(prefix, idx) {
      const rec = (state.orgMatrix || [])[idx];
      const sugBox = document.getElementById(prefix + '-cargo-suggestions');
      if (sugBox) sugBox.classList.add('hidden');
      if (!rec) return;

      const inp = document.getElementById(prefix === 'ed' ? 'ed-colab-cargo' : 'fr-cargo');
      if (inp) inp.value = rec.cargo;
      applyOrgRecord(prefix, rec);

      const sameCargo = (state.orgMatrix || []).filter(function (r) {
        return normalizeText(r.cargo) === normalizeText(rec.cargo);
      });
      if (sameCargo.length > 1) {
        renderOrgMatchPills(prefix, sameCargo);
      }
    }

    function applyOrgRecord(prefix, rec) {
      if (!rec) return;
      populateOrgSelects(prefix, {
        empresa: rec.empresa || '',
        marca: rec.marca || '',
        unidade: rec.unidade || '',
        departamento: rec.departamento || ''
      });
      const areaEl = document.getElementById(prefix === 'ed' ? 'ed-area' : 'fr-area');
      const suggestedArea = inferAreaFromDepartamento(rec.departamento);
      if (areaEl && suggestedArea) {
        const hasOpt = Array.from(areaEl.options).some(function (o) { return o.value === suggestedArea; });
        if (hasOpt) areaEl.value = suggestedArea;
      }
    }

    function renderOrgMatchPills(prefix, matches) {
      const box = document.getElementById(prefix + '-org-matches');
      if (!box) return;
      if (!matches || matches.length <= 1) {
        box.classList.add('hidden');
        return;
      }
      box.innerHTML =
        '<div class="text-[10px] font-bold text-slate-600">Este cargo existe em mais de uma estrutura — selecione a correta:</div>' +
        '<div class="flex flex-wrap gap-1.5">' +
        matches.map(function (m) {
          const idx = (state.orgMatrix || []).indexOf(m);
          return '<button type="button" onclick="selectCargoSuggestion(\'' + prefix + '\', ' + idx + ')" class="px-2 py-1 rounded-lg bg-teal-50 hover:bg-teal-100 border border-teal-200 text-[10px] font-bold text-teal-900">' +
            esc(m.marca) + ' • ' + esc(m.unidade) + ' • ' + esc(m.departamento) +
          '</button>';
        }).join('') +
        '</div>';
      box.classList.remove('hidden');
    }

    function onOrgMatrixFieldChange(prefix, field) {
      const sel = document.getElementById(getOrgSelectId(prefix, field));
      const box = document.getElementById(prefix + '-new-' + field + '-box');
      const inp = document.getElementById(prefix + '-new-' + field + '-input');
      if (!sel) return;

      if (sel.value === '__custom__') {
        if (box) box.classList.remove('hidden');
        if (inp) { inp.value = ''; inp.focus(); }
        return;
      }
      if (box) box.classList.add('hidden');

      const val = sel.value;
      if (!val) return;

      // Cascata inteligente: se Empresa ou Marca tem correspondência única, preenche campos vazios
      const matches = (state.orgMatrix || []).filter(function (r) { return r[field] === val; });
      if (!matches.length) return;

      const uniqueOf = function (f) {
        return Array.from(new Set(matches.map(function (m) { return m[f]; }).filter(Boolean)));
      };

      ['empresa', 'marca', 'unidade', 'departamento'].forEach(function (other) {
        if (other === field) return;
        const otherSel = document.getElementById(getOrgSelectId(prefix, other));
        if (!otherSel || otherSel.value) return;
        const uniq = uniqueOf(other);
        if (uniq.length === 1) {
          otherSel.value = uniq[0];
        }
      });

      if (field === 'departamento') {
        const areaEl = document.getElementById(prefix === 'ed' ? 'ed-area' : 'fr-area');
        const sugArea = inferAreaFromDepartamento(val);
        if (areaEl && sugArea) areaEl.value = sugArea;
      }
    }

    function saveCustomOrgField(prefix, field) {
      const inp = document.getElementById(prefix + '-new-' + field + '-input');
      const val = String((inp || {}).value || '').trim();
      if (!val) {
        showToast('Digite um valor antes de confirmar.', 'warning');
        return;
      }
      const keyMap = { empresa: 'empresas', marca: 'marcas', unidade: 'unidadesNegocio', departamento: 'departamentos' };
      const arrKey = keyMap[field];
      if (!Array.isArray(state[arrKey])) state[arrKey] = [];
      if (state[arrKey].indexOf(val) === -1) {
        state[arrKey].push(val);
        saveState();
      }
      const curVals = {};
      ['empresa', 'marca', 'unidade', 'departamento'].forEach(function (f) {
        const s = document.getElementById(getOrgSelectId(prefix, f));
        curVals[f] = (f === field) ? val : (s ? s.value : '');
      });
      populateOrgSelects(prefix, curVals);
      populateOrgFilterDropdowns();
      showToast('"' + val + '" adicionado com sucesso!', 'success');
    }

    function clearOrgFields(prefix) {
      const inp = document.getElementById(prefix === 'ed' ? 'ed-colab-cargo' : 'fr-cargo');
      if (inp) inp.value = '';
      populateOrgSelects(prefix, { empresa: '', marca: '', unidade: '', departamento: '' });
      const sug = document.getElementById(prefix + '-cargo-suggestions');
      const mat = document.getElementById(prefix + '-org-matches');
      if (sug) sug.classList.add('hidden');
      if (mat) mat.classList.add('hidden');
    }

    function updateSettingsOrgMatrixInfo() {
      const el = document.getElementById('settings-org-matrix-info');
      if (!el) return;
      const total = (state.orgMatrix || []).length;
      const cargos = new Set((state.orgMatrix || []).map(function (r) { return r.cargo; })).size;
      el.textContent = total + ' combinações carregadas • ' + cargos + ' cargos distintos disponíveis para auto-preenchimento.';
    }

    function handleImportOrgSpreadsheet(event) {
      const file = event && event.target && event.target.files && event.target.files[0];
      if (!file) return;
      if (typeof XLSX === 'undefined') {
        showToast('Biblioteca XLSX indisponível no momento.', 'error');
        return;
      }
      const reader = new FileReader();
      reader.onload = function (ev) {
        try {
          const data = new Uint8Array(ev.target.result);
          const wb = XLSX.read(data, { type: 'array' });
          const sheet = wb.Sheets[wb.SheetNames[0]];
          const rows = XLSX.utils.sheet_to_json(sheet, { defval: '' });
          const imported = [];
          const seen = new Set();

          rows.forEach(function (row) {
            const pick = function (keys) {
              const foundKey = Object.keys(row).find(function (k) {
                const nk = normalizeText(k);
                return keys.some(function (t) { return nk.indexOf(t) !== -1; });
              });
              return foundKey ? String(row[foundKey] || '').trim() : '';
            };
            const rec = {
              empresa: pick(['empresa']),
              cargo: pick(['cargo', 'funcao']),
              marca: pick(['marca']),
              unidade: pick(['unidade']),
              departamento: pick(['departamento', 'area'])
            };
            if (!rec.cargo && !rec.empresa) return;
            const sig = [rec.empresa, rec.cargo, rec.marca, rec.unidade, rec.departamento].join('|').toLowerCase();
            if (!seen.has(sig)) {
              seen.add(sig);
              imported.push(rec);
            }
          });

          if (!imported.length) {
            showToast('Nenhuma coluna válida (Empresa, Cargo, Marca, Unidade, Departamento) encontrada.', 'warning');
            return;
          }

          state.orgMatrix = imported;
          saveState();
          updateSettingsOrgMatrixInfo();
          populateOrgFilterDropdowns();
          showToast(imported.length + ' combinações importadas da planilha com sucesso!', 'success');
        } catch (err) {
          console.error(err);
          showToast('Erro ao ler a planilha. Verifique o formato .xlsx ou .csv.', 'error');
        }
      };
      reader.readAsArrayBuffer(file);
      event.target.value = '';
    }

    // =========================================================================
    // PERSONAS (AUTO-PREENCHIMENTO DE NOTEBOOKS HOMOLOGADOS)
    // =========================================================================
    function togglePersonaVisibility() {
      const tipoEl = document.getElementById('ed-tipo');
      const sec = document.getElementById('persona-section');
      if (!tipoEl || !sec) return;
      sec.classList.toggle('hidden', tipoEl.value !== 'Notebook');
    }

    function populatePersonaControls(selectedPersonaName) {
      const sel = document.getElementById('ed-persona');
      const pills = document.getElementById('persona-quick-pills');
      state.personas = normalizePersonasList(state.personas);
      const activeName = String(selectedPersonaName || '');

      if (sel) {
        sel.innerHTML = '<option value="">— Selecionar Persona (Opcional) —</option>' +
          state.personas.map(function (p) {
            return '<option value="' + esc(p.name) + '"' + (p.name === activeName ? ' selected' : '') + '>' + esc(p.name) + '</option>';
          }).join('');
      }

      if (pills) {
        pills.innerHTML = state.personas.map(function (p) {
          const isSelected = p.name === activeName;
          return '<button type="button" onclick="onPersonaChanged(\'' + esc(p.name) + '\')" class="px-2.5 py-1 rounded-lg text-[11px] font-bold border transition ' +
            (isSelected
              ? 'bg-indigo-600 text-white border-indigo-600 shadow-sm'
              : 'bg-white hover:bg-indigo-100 text-indigo-900 border-indigo-200') + '">' +
            esc(p.name) +
          '</button>';
        }).join('');
      }

      renderPersonaModels(activeName);
    }

    function onPersonaChanged(personaName) {
      const sel = document.getElementById('ed-persona');
      if (sel) sel.value = personaName || '';
      populatePersonaControls(personaName || '');
    }

    function renderPersonaModels(personaName) {
      const cont = document.getElementById('persona-models-container');
      const grid = document.getElementById('persona-models-grid');
      const form = document.getElementById('new-persona-model-form');
      if (!cont || !grid) return;

      const persona = state.personas.find(function (p) { return p.name === personaName; });
      if (!persona) {
        cont.classList.add('hidden');
        if (form) form.classList.add('hidden');
        return;
      }

      cont.classList.remove('hidden');
      grid.innerHTML = (persona.models || []).map(function (m, idx) {
        return '<button type="button" onclick="applyPersonaModel(\'' + esc(persona.name) + '\', ' + idx + ')" class="text-left p-3 rounded-xl bg-white hover:bg-indigo-100/70 border border-indigo-200 transition shadow-sm">' +
          '<div class="text-xs font-extrabold text-indigo-950">' + esc(m.modelo) + '</div>' +
          '<div class="text-[11px] text-slate-600 mt-0.5">' + esc(m.config) + '</div>' +
          '<div class="text-[10px] text-indigo-700 font-semibold mt-1">' + esc(m.sistema) + ' • ' + esc(m.garantia || 'Garantia padrão') + '</div>' +
        '</button>';
      }).join('') || '<div class="text-xs text-slate-500">Nenhum modelo cadastrado nesta persona ainda.</div>';
    }

    function applyPersonaModel(personaName, modelIdx) {
      const persona = state.personas.find(function (p) { return p.name === personaName; });
      if (!persona || !persona.models || !persona.models[modelIdx]) return;
      const m = persona.models[modelIdx];
      document.getElementById('ed-modelo').value = m.modelo || '';
      document.getElementById('ed-config').value = m.config || '';
      document.getElementById('ed-sistema').value = m.sistema || 'Windows';
      document.getElementById('ed-garantia').value = m.garantia || '';
      if (persona.area) {
        document.getElementById('ed-area').value = persona.area;
      }
      showToast('Modelo "' + m.modelo + '" aplicado pela Persona!', 'success');
    }

    function toggleNewPersonaModelForm() {
      const form = document.getElementById('new-persona-model-form');
      if (form) form.classList.toggle('hidden');
    }

    function saveNewPersonaModel() {
      const pName = document.getElementById('ed-persona').value;
      const persona = state.personas.find(function (p) { return p.name === pName; });
      if (!persona) return;
      const modelo = String(document.getElementById('npm-modelo').value || '').trim();
      const config = String(document.getElementById('npm-config').value || '').trim();
      const sistema = String(document.getElementById('npm-so').value || 'Windows');
      if (!modelo) {
        showToast('Informe a Marca / Modelo para salvar na Persona.', 'warning');
        return;
      }
      persona.models.push({ modelo: modelo, config: config || 'Configuração homologada', sistema: sistema, garantia: '36 meses' });
      saveState();
      document.getElementById('npm-modelo').value = '';
      document.getElementById('npm-config').value = '';
      toggleNewPersonaModelForm();
      renderPersonaModels(pName);
      showToast('Novo modelo adicionado à Persona "' + pName + '"!', 'success');
    }

    // =========================================================================
    // MODAL DE ADICIONAR / EDITAR NOTEBOOK OU ITEM
    // =========================================================================
    function openEditModal(uid, defaultTipo) {
      if (!canEditRecords()) {
        showToast('Sua camada não permite adicionar ou editar equipamentos.', 'warning');
        return;
      }
      const nb = uid ? state.notebooks.find(function (x) { return x.uid === uid; }) : null;
      const tipo = nb ? (nb.tipo || 'Notebook') : (defaultTipo || 'Notebook');

      document.getElementById('edit-modal-title').textContent = nb
        ? ('Editar ' + tipo + ' — ' + nb.patrimonio)
        : ('Adicionar ' + tipo);

      document.getElementById('ed-uid').value = nb ? nb.uid : '';
      document.getElementById('ed-tipo').value = tipo;
      document.getElementById('ed-tag').value = nb ? (nb.id || '') : '';
      document.getElementById('ed-patrimonio').value = nb ? (nb.patrimonio || '') : '';
      document.getElementById('ed-sistema').value = nb ? (nb.sistema || 'Windows') : (tipo === 'Periférico' ? 'N/A (Periférico)' : 'Windows');
      document.getElementById('ed-modelo').value = nb ? (nb.modelo || '') : '';
      document.getElementById('ed-config').value = nb ? (nb.config || '') : '';
      document.getElementById('ed-garantia').value = nb ? (nb.garantia || '') : '';
      document.getElementById('ed-problema').value = nb ? (nb.problema || '') : '';
      document.getElementById('ed-estado').value = nb ? (nb.estado || '') : '';
      document.getElementById('ed-area').value = nb ? (nb.area || 'Administrativo') : 'Administrativo';
      document.getElementById('ed-decisao').value = nb ? (nb.decisao || 'Arrumar') : 'Arrumar';
      document.getElementById('ed-status-teto').value = nb ? (nb.statusTeto || '') : '';
      document.getElementById('ed-pc-link').value = nb ? (nb.pcLink || '') : '';
      document.getElementById('ed-obs').value = nb ? (nb.obs || '') : '';

      document.getElementById('ed-colab-nome').value = nb ? (nb.colab_nome || '') : '';
      document.getElementById('ed-colab-email').value = nb ? (nb.colab_email || '') : '';
      document.getElementById('ed-colab-cargo').value = nb ? (nb.colab_cargo || '') : '';
      document.getElementById('ed-colab-doc').value = nb ? (nb.colab_doc || '') : '';
      document.getElementById('ed-colab-tel').value = nb ? (nb.colab_tel || '') : '';
      document.getElementById('ed-colab-gestor').value = nb ? (nb.colab_gestor || '') : '';

      populateStatusSelect('ed', nb ? getEffectiveEquipStatus(nb) : 'Novo');
      populateOrgSelects('ed', {
        empresa: nb ? (nb.colab_empresa || '') : '',
        marca: nb ? (nb.colab_marca || '') : '',
        unidade: nb ? (nb.colab_unidade || '') : '',
        departamento: nb ? (nb.colab_departamento || '') : ''
      });
      populatePersonaControls(nb ? (nb.persona || '') : '');
      togglePersonaVisibility();
      renderSoftwarePicker('ed', nb ? (nb.softwares || []) : []);

      editingPhotos = nb && Array.isArray(nb.photos) ? [nb.photos[0] || '', nb.photos[1] || '', nb.photos[2] || ''] : ['', '', ''];
      renderPhotoPreviews();

      const modal = document.getElementById('edit-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      refreshIcons();
    }

    function closeEditModal() {
      const modal = document.getElementById('edit-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      const sug = document.getElementById('ed-cargo-suggestions');
      if (sug) sug.classList.add('hidden');
    }

    function saveEditModal(e) {
      e.preventDefault();
      if (!canEditRecords()) return;

      const uid = document.getElementById('ed-uid').value;
      const existing = uid ? state.notebooks.find(function (x) { return x.uid === uid; }) : null;
      const statusSel = document.getElementById('ed-status').value;

      const record = {
        uid: existing ? existing.uid : ('nb-' + Date.now()),
        tipo: document.getElementById('ed-tipo').value || 'Notebook',
        id: String(document.getElementById('ed-tag').value || '').trim().toUpperCase(),
        patrimonio: String(document.getElementById('ed-patrimonio').value || '').trim(),
        sistema: document.getElementById('ed-sistema').value || 'Windows',
        modelo: String(document.getElementById('ed-modelo').value || '').trim(),
        config: String(document.getElementById('ed-config').value || '').trim(),
        garantia: String(document.getElementById('ed-garantia').value || '').trim(),
        problema: String(document.getElementById('ed-problema').value || '').trim(),
        estado: String(document.getElementById('ed-estado').value || '').trim(),
        status: (statusSel && statusSel !== '__custom__') ? statusSel : 'Novo',
        area: document.getElementById('ed-area').value || 'Administrativo',
        decisao: document.getElementById('ed-decisao').value || 'Arrumar',
        statusTeto: document.getElementById('ed-status-teto').value || '',
        pcLink: String(document.getElementById('ed-pc-link').value || '').trim(),
        persona: document.getElementById('ed-persona').value || '',
        obs: String(document.getElementById('ed-obs').value || '').trim(),
        colab_nome: String(document.getElementById('ed-colab-nome').value || '').trim(),
        colab_email: String(document.getElementById('ed-colab-email').value || '').trim().toLowerCase(),
        colab_cargo: String(document.getElementById('ed-colab-cargo').value || '').trim(),
        colab_empresa: document.getElementById('ed-colab-empresa').value === '__custom__' ? '' : document.getElementById('ed-colab-empresa').value,
        colab_marca: document.getElementById('ed-colab-marca').value === '__custom__' ? '' : document.getElementById('ed-colab-marca').value,
        colab_unidade: document.getElementById('ed-colab-unidade').value === '__custom__' ? '' : document.getElementById('ed-colab-unidade').value,
        colab_departamento: document.getElementById('ed-colab-departamento').value === '__custom__' ? '' : document.getElementById('ed-colab-departamento').value,
        colab_doc: String(document.getElementById('ed-colab-doc').value || '').trim(),
        colab_tel: String(document.getElementById('ed-colab-tel').value || '').trim(),
        colab_gestor: String(document.getElementById('ed-colab-gestor').value || '').trim(),
        softwares: getCheckedSoftwareIds('ed'),
        parts: existing && Array.isArray(existing.parts) ? existing.parts.slice() : [],
        photos: editingPhotos.slice(0, 3)
      };

      if (existing) {
        const idx = state.notebooks.findIndex(function (x) { return x.uid === existing.uid; });
        if (idx !== -1) state.notebooks[idx] = record;
      } else {
        state.notebooks.unshift(record);
      }

      saveState();
      closeEditModal();
      renderAll();
      showToast('Equipamento "' + record.patrimonio + '" salvo com sucesso!', 'success');
    }

    function deleteNotebook(uid) {
      if (!canDeleteRecords()) {
        showToast('Apenas Admin pode excluir equipamentos.', 'warning');
        return;
      }
      const nb = state.notebooks.find(function (x) { return x.uid === uid; });
      if (!nb) return;
      openConfirmModal(
        'Excluir Equipamento',
        'Deseja realmente excluir o registro "' + nb.patrimonio + ' (' + nb.modelo + ')"? Essa ação não pode ser desfeita.',
        function () {
          state.notebooks = state.notebooks.filter(function (x) { return x.uid !== uid; });
          saveState();
          renderAll();
          showToast('Equipamento excluído.', 'info');
        }
      );
    }

    function openPcLinkFromModal() {
      const url = String((document.getElementById('ed-pc-link') || {}).value || '').trim();
      if (!url) {
        showToast('Cole um link de Pedido de Compra (PC) primeiro.', 'warning');
        return;
      }
      window.open(url, '_blank', 'noopener');
    }

    function handlePhotoUpload(event, slotIdx) {
      const file = event && event.target && event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (ev) {
        const img = new Image();
        img.onload = function () {
          try {
            const canvas = document.createElement('canvas');
            const maxDim = 900;
            let w = img.width;
            let h = img.height;
            if (w > maxDim || h > maxDim) {
              if (w > h) { h = Math.round(h * (maxDim / w)); w = maxDim; }
              else { w = Math.round(w * (maxDim / h)); h = maxDim; }
            }
            canvas.width = w;
            canvas.height = h;
            canvas.getContext('2d').drawImage(img, 0, 0, w, h);
            editingPhotos[slotIdx] = canvas.toDataURL('image/jpeg', 0.72);
            renderPhotoPreviews();
          } catch (err) {
            console.warn(err);
          }
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    }

    function renderPhotoPreviews() {
      for (let i = 0; i < 3; i++) {
        const el = document.getElementById('preview-photo-' + i);
        if (!el) continue;
        if (editingPhotos[i]) {
          el.innerHTML =
            '<div class="relative w-full h-full group">' +
              '<img src="' + editingPhotos[i] + '" class="w-full h-full object-cover" />' +
              '<button type="button" onclick="clearPhotoSlot(' + i + ')" class="absolute top-1 right-1 px-1.5 py-0.5 rounded bg-rose-600 text-white text-[10px] font-bold">X</button>' +
            '</div>';
        } else {
          el.innerHTML = 'Sem foto';
        }
      }
    }

    function clearPhotoSlot(slotIdx) {
      editingPhotos[slotIdx] = '';
      renderPhotoPreviews();
    }

    // =========================================================================
    // FREELAS & SINO DE NOTIFICAÇÕES DE TÉRMINO DE CONTRATO
    // =========================================================================
    function formatDateBR(iso) {
      if (!iso) return '—';
      const parts = String(iso).split('-');
      if (parts.length !== 3) return iso;
      return parts[2] + '/' + parts[1] + '/' + parts[0];
    }

    function getFreelaContractAlert(f) {
      if (!f || f.status === 'Devolvido' || !f.fim) return null;
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      const end = new Date(f.fim + 'T00:00:00');
      if (isNaN(end.getTime())) return null;
      const diffDays = Math.round((end.getTime() - today.getTime()) / 86400000);
      if (diffDays < 0) {
        return { severity: 'expired', diffDays: diffDays, label: 'Encerrado há ' + Math.abs(diffDays) + ' dia(s)' };
      }
      if (diffDays === 0) {
        return { severity: 'today', diffDays: 0, label: 'Encerra HOJE' };
      }
      if (diffDays <= 7) {
        return { severity: 'soon', diffDays: diffDays, label: 'Vence em ' + diffDays + ' dia(s)' };
      }
      return null;
    }

    function renderFreelasSection() {
      const list = state.freelas || [];
      const active = list.filter(function (f) { return f.status !== 'Devolvido'; });
      const nbCount = list.filter(function (f) { return (f.equipTipo || 'Notebook') === 'Notebook'; }).length;
      const dkCount = list.filter(function (f) { return f.equipTipo === 'Desktop'; }).length;
      const celCount = list.filter(function (f) { return f.equipTipo === 'Celular'; }).length;
      const mensalAtivo = active.reduce(function (acc, f) { return acc + (Number(f.valorMensal) || 0); }, 0);

      const elTot = document.getElementById('freela-kpi-total');
      const elTip = document.getElementById('freela-kpi-tipos');
      const elAt = document.getElementById('freela-kpi-ativos');
      const elMen = document.getElementById('freela-kpi-mensal');
      if (elTot) elTot.textContent = String(list.length);
      if (elTip) elTip.textContent = nbCount + ' Note • ' + dkCount + ' Desk • ' + celCount + ' Cel';
      if (elAt) elAt.textContent = String(active.length);
      if (elMen) elMen.textContent = fmtBRL(mensalAtivo);

      const tbody = document.getElementById('tbody-freelas');
      if (!tbody) return;

      const q = String((document.getElementById('filter-freela-search') || {}).value || '').trim().toLowerCase();
      const fEmp = String((document.getElementById('filter-freela-empresa') || {}).value || '');
      const fMarca = String((document.getElementById('filter-freela-marca') || {}).value || '');
      const fProj = String((document.getElementById('filter-freela-projeto') || {}).value || '');
      const fEquip = String((document.getElementById('filter-freela-equip') || {}).value || '');

      const filtered = list.filter(function (f) {
        if (fEmp && (f.empresa || '') !== fEmp) return false;
        if (fMarca && (f.marca || '') !== fMarca) return false;
        if (fProj && fProj !== '__new_projeto__' && (f.projeto || '') !== fProj) return false;
        if (fEquip && (f.equipTipo || 'Notebook') !== fEquip) return false;
        if (q) {
          const hay = [f.nome, f.email, f.doc, f.cargo, f.gestor, f.projeto, f.empresa, f.marca, f.unidade, f.departamento, f.modelo, f.patrimonio, f.tag, f.locadora, f.area].join(' ').toLowerCase();
          if (hay.indexOf(q) === -1) return false;
        }
        return true;
      });

      if (!filtered.length) {
        tbody.innerHTML = '<tr><td colspan="6" class="py-8 text-center text-xs text-slate-500">Nenhum equipamento de freelancer cadastrado com os filtros atuais.</td></tr>';
        return;
      }

      const editable = canEditRecords();
      const deletable = canDeleteRecords();

      tbody.innerHTML = filtered.map(function (f) {
        const alertInfo = getFreelaContractAlert(f);
        const orgMeta = [f.empresa, f.marca, f.unidade, f.departamento].filter(Boolean).map(esc).join(' • ');
        const alertBadge = alertInfo
          ? '<div class="mt-1 inline-block px-2 py-0.5 rounded-md text-[10px] font-extrabold ' +
              (alertInfo.severity === 'soon' ? 'bg-amber-100 text-amber-900' : 'bg-rose-100 text-rose-800') + '">' + esc(alertInfo.label) + '</div>'
          : '';

        return '<tr class="hover:bg-slate-50/90 transition">' +
          '<td class="py-3 px-3 align-top">' +
            '<span class="px-1.5 py-0.5 rounded bg-amber-100 text-amber-950 text-[10px] font-extrabold">' + esc(f.equipTipo || 'Notebook') + '</span>' +
            '<div class="font-extrabold text-slate-900 mt-0.5">' + esc(f.modelo) + '</div>' +
            '<div class="text-[11px] text-slate-500">' + esc(f.patrimonio || '—') + (f.tag ? ' • Tag: ' + esc(f.tag) : '') + '</div>' +
            '<div class="text-[10px] text-slate-500">' + esc(f.config || '') + (f.locadora ? ' • ' + esc(f.locadora) : '') + '</div>' +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="font-bold text-slate-900">' + esc(f.nome) + '</div>' +
            (f.email ? '<div class="text-[11px] text-slate-500">' + esc(f.email) + '</div>' : '') +
            (f.doc || f.tel ? '<div class="text-[10px] text-slate-500">' + [f.doc, f.tel].filter(Boolean).map(esc).join(' • ') + '</div>' : '') +
            (f.cargo ? '<div class="text-[10px] font-semibold text-amber-900 mt-0.5">' + esc(f.cargo) + '</div>' : '') +
            (orgMeta ? '<div class="text-[10px] text-slate-500">' + orgMeta + '</div>' : '') +
            renderSoftwareBadgesHtml(f.softwares, true) +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="mb-1">' + renderFreelaProjectBadge(f.projeto) + '</div>' +
            '<div class="text-[11px] font-bold text-slate-800">Gestor: ' + esc(f.gestor || '—') + '</div>' +
            '<div class="text-[10px] text-slate-500">' + esc(f.area || '—') + '</div>' +
          '</td>' +
          '<td class="py-3 px-3 align-top">' +
            '<div class="mb-1">' + buildInlineStatusControl('freela', f.uid, getEffectiveFreelaStatus(f)) + '</div>' +
            '<div class="text-[11px] font-extrabold text-slate-900">' + fmtBRL(f.valorMensal) + '/mês</div>' +
            '<div class="text-[10px] text-slate-500">' + esc(formatDateBR(f.inicio)) + ' → ' + esc(formatDateBR(f.fim)) + '</div>' +
            alertBadge +
          '</td>' +
          '<td class="py-3 px-3 align-top text-center">' +
            '<button type="button" onclick="launchFreelaTermoByUid(\'' + esc(f.uid) + '\')" class="px-2.5 py-1.5 rounded-lg bg-teal-600 hover:bg-teal-700 text-white text-[11px] font-bold whitespace-nowrap">Gerar Termo ↗</button>' +
          '</td>' +
          '<td class="py-3 px-3 align-top text-right whitespace-nowrap no-print">' +
            '<div class="inline-flex items-center gap-1">' +
              (editable ? '<button type="button" onclick="openFreelaModal(\'' + esc(f.uid) + '\')" class="px-2 py-1 rounded-lg bg-blue-50 hover:bg-blue-100 text-blue-800 text-[11px] font-bold">Editar</button>' : '') +
              (deletable ? '<button type="button" onclick="deleteFreela(\'' + esc(f.uid) + '\')" class="px-2 py-1 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-[11px] font-bold">Excluir</button>' : '') +
            '</div>' +
          '</td>' +
        '</tr>';
      }).join('');
    }

    function renderFreelaNotifications() {
      const wrapper = document.getElementById('freela-notif-wrapper');
      const badge = document.getElementById('freela-bell-badge');
      const listEl = document.getElementById('freela-notif-list');
      const subEl = document.getElementById('freela-notif-subtitle');
      if (!wrapper || !badge || !listEl) return;

      const isTech = (activeViewRole === 'Admin' || activeViewRole === 'Analista');
      wrapper.classList.toggle('hidden', !isTech);
      if (!isTech) return;

      const alerts = (state.freelas || [])
        .map(function (f) { return { freela: f, info: getFreelaContractAlert(f) }; })
        .filter(function (x) { return Boolean(x.info); })
        .sort(function (a, b) { return a.info.diffDays - b.info.diffDays; });

      badge.textContent = String(alerts.length);
      badge.classList.toggle('hidden', alerts.length === 0);

      if (subEl) {
        subEl.textContent = alerts.length
          ? (alerts.length + ' contrato(s) vencido(s) ou vencendo em até 7 dias')
          : 'Nenhum contrato vencendo nos próximos 7 dias';
      }

      if (!alerts.length) {
        listEl.innerHTML = '<div class="p-5 text-center text-xs text-slate-500">Tudo em dia! Nenhum contrato de freela encerrando nos próximos 7 dias.</div>';
        return;
      }

      listEl.innerHTML = alerts.map(function (item) {
        const f = item.freela;
        const info = item.info;
        const pillCls = info.severity === 'soon' ? 'bg-amber-100 text-amber-900' : 'bg-rose-100 text-rose-800';
        return '<div class="p-3.5 space-y-2 hover:bg-slate-50">' +
          '<div class="flex items-start justify-between gap-2">' +
            '<div>' +
              '<div class="text-xs font-extrabold text-slate-900">' + esc(f.nome) + '</div>' +
              '<div class="text-[11px] text-slate-600">' + esc(f.equipTipo) + ' • ' + esc(f.modelo) + ' (' + esc(f.patrimonio) + ')</div>' +
              '<div class="flex items-center gap-1.5 mt-1">' +
                renderFreelaProjectBadge(f.projeto) +
                '<span class="text-[10px] text-slate-500">Gestor: ' + esc(f.gestor || '—') + '</span>' +
              '</div>' +
            '</div>' +
            '<span class="px-2 py-0.5 rounded-md text-[10px] font-extrabold shrink-0 ' + pillCls + '">' + esc(info.label) + '</span>' +
          '</div>' +
          '<div class="flex flex-wrap items-center gap-1.5 pt-1">' +
            '<button type="button" onclick="extendFreelaContract(\'' + esc(f.uid) + '\', 30)" class="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] font-bold">Prorrogar +30d</button>' +
            '<button type="button" onclick="terminateFreelaContract(\'' + esc(f.uid) + '\')" class="px-2.5 py-1 rounded-lg bg-rose-600 hover:bg-rose-700 text-white text-[11px] font-bold">Término Geral</button>' +
            '<button type="button" onclick="closeFreelaNotifications(); openFreelaModal(\'' + esc(f.uid) + '\')" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] font-bold">Detalhes</button>' +
          '</div>' +
        '</div>';
      }).join('');
    }

    function toggleFreelaNotifications(event) {
      if (event) event.stopPropagation();
      const pop = document.getElementById('freela-notif-popover');
      if (!pop) return;
      pop.classList.toggle('hidden');
      renderFreelaNotifications();
      refreshIcons();
    }

    function closeFreelaNotifications() {
      const pop = document.getElementById('freela-notif-popover');
      if (pop) pop.classList.add('hidden');
    }

    function extendFreelaContract(uid, days) {
      const f = (state.freelas || []).find(function (x) { return x.uid === uid; });
      if (!f) return;
      const baseDate = f.fim ? new Date(f.fim + 'T00:00:00') : new Date();
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      const startFrom = baseDate > today ? baseDate : today;
      startFrom.setDate(startFrom.getDate() + (Number(days) || 30));
      f.fim = startFrom.toISOString().slice(0, 10);
      saveState();
      renderAll();
      showToast('Contrato de ' + f.nome + ' prorrogado até ' + formatDateBR(f.fim) + '.', 'success');
    }

    function terminateFreelaContract(uid) {
      const f = (state.freelas || []).find(function (x) { return x.uid === uid; });
      if (!f) return;
      f.status = 'Devolvido';
      saveState();
      renderAll();
      showToast('Contrato de ' + f.nome + ' marcado como Devolvido (Término Geral).', 'info');
    }

    function openFreelaModal(uid) {
      if (!canEditRecords()) {
        showToast('Sua camada não permite cadastrar ou editar freelas.', 'warning');
        return;
      }
      const f = uid ? (state.freelas || []).find(function (x) { return x.uid === uid; }) : null;
      document.getElementById('freela-modal-title').textContent = f
        ? ('Editar Freela — ' + f.nome)
        : 'Cadastrar Equipamento Alugado — Freela';

      document.getElementById('fr-uid').value = f ? f.uid : '';
      document.getElementById('fr-equip-tipo').value = f ? (f.equipTipo || 'Notebook') : 'Notebook';
      document.getElementById('fr-tag').value = f ? (f.tag || '') : '';
      document.getElementById('fr-patrimonio').value = f ? (f.patrimonio || '') : '';
      document.getElementById('fr-modelo').value = f ? (f.modelo || '') : '';
      document.getElementById('fr-config').value = f ? (f.config || '') : '';
      document.getElementById('fr-locadora').value = f ? (f.locadora || '') : '';
      document.getElementById('fr-nome').value = f ? (f.nome || '') : '';
      document.getElementById('fr-email').value = f ? (f.email || '') : '';
      document.getElementById('fr-doc').value = f ? (f.doc || '') : '';
      document.getElementById('fr-tel').value = f ? (f.tel || '') : '';
      document.getElementById('fr-cargo').value = f ? (f.cargo || '') : '';
      document.getElementById('fr-gestor').value = f ? (f.gestor || '') : '';
      document.getElementById('fr-area').value = f ? (f.area || 'Marketing') : 'Marketing';
      document.getElementById('fr-valor-mensal').value = f ? (f.valorMensal || '') : '';
      document.getElementById('fr-inicio').value = f ? (f.inicio || '') : '';
      document.getElementById('fr-fim').value = f ? (f.fim || '') : '';
      document.getElementById('fr-termo-link').value = f ? (f.termoLink || TERMO_URL) : TERMO_URL;

      populateStatusSelect('fr', f ? getEffectiveFreelaStatus(f) : 'Alugado');
      populateProjetoSelects(f ? (f.projeto || '') : '');
      toggleModalNewProjetoBox(false);
      populateOrgSelects('fr', {
        empresa: f ? (f.empresa || '') : '',
        marca: f ? (f.marca || '') : '',
        unidade: f ? (f.unidade || '') : '',
        departamento: f ? (f.departamento || '') : ''
      });
      renderSoftwarePicker('fr', f ? (f.softwares || []) : []);

      const modal = document.getElementById('freela-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      refreshIcons();
    }

    function closeFreelaModal() {
      const modal = document.getElementById('freela-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      const sug = document.getElementById('fr-cargo-suggestions');
      if (sug) sug.classList.add('hidden');
    }

    function saveFreelaModal(e) {
      e.preventDefault();
      if (!canEditRecords()) return;

      const uid = document.getElementById('fr-uid').value;
      const existingIdx = uid ? (state.freelas || []).findIndex(function (x) { return x.uid === uid; }) : -1;
      const statusSel = document.getElementById('fr-status').value;
      const projSel = document.getElementById('fr-projeto').value;

      const record = {
        uid: existingIdx !== -1 ? state.freelas[existingIdx].uid : ('fr-' + Date.now()),
        equipTipo: document.getElementById('fr-equip-tipo').value || 'Notebook',
        tag: String(document.getElementById('fr-tag').value || '').trim().toUpperCase(),
        patrimonio: String(document.getElementById('fr-patrimonio').value || '').trim(),
        modelo: String(document.getElementById('fr-modelo').value || '').trim(),
        config: String(document.getElementById('fr-config').value || '').trim(),
        locadora: String(document.getElementById('fr-locadora').value || '').trim(),
        nome: String(document.getElementById('fr-nome').value || '').trim(),
        email: String(document.getElementById('fr-email').value || '').trim().toLowerCase(),
        doc: String(document.getElementById('fr-doc').value || '').trim(),
        tel: String(document.getElementById('fr-tel').value || '').trim(),
        cargo: String(document.getElementById('fr-cargo').value || '').trim(),
        empresa: document.getElementById('fr-empresa').value === '__custom__' ? '' : document.getElementById('fr-empresa').value,
        marca: document.getElementById('fr-marca').value === '__custom__' ? '' : document.getElementById('fr-marca').value,
        unidade: document.getElementById('fr-unidade').value === '__custom__' ? '' : document.getElementById('fr-unidade').value,
        departamento: document.getElementById('fr-departamento').value === '__custom__' ? '' : document.getElementById('fr-departamento').value,
        gestor: String(document.getElementById('fr-gestor').value || '').trim(),
        projeto: (projSel && projSel !== '__new_projeto__') ? projSel : '',
        area: document.getElementById('fr-area').value || 'Marketing',
        status: (statusSel && statusSel !== '__custom__') ? statusSel : 'Alugado',
        valorMensal: parseFloat(document.getElementById('fr-valor-mensal').value) || 0,
        inicio: document.getElementById('fr-inicio').value || '',
        fim: document.getElementById('fr-fim').value || '',
        softwares: getCheckedSoftwareIds('fr'),
        termoLink: String(document.getElementById('fr-termo-link').value || TERMO_URL).trim() || TERMO_URL
      };

      if (!Array.isArray(state.freelas)) state.freelas = [];
      if (existingIdx !== -1) state.freelas[existingIdx] = record;
      else state.freelas.unshift(record);

      saveState();
      closeFreelaModal();
      renderAll();
      showToast('Freela "' + record.nome + '" salvo com sucesso!', 'success');
    }

    function deleteFreela(uid) {
      if (!canDeleteRecords()) {
        showToast('Apenas Admin pode excluir registros de freelas.', 'warning');
        return;
      }
      const f = (state.freelas || []).find(function (x) { return x.uid === uid; });
      if (!f) return;
      openConfirmModal(
        'Excluir Registro de Freela',
        'Deseja excluir a locação de "' + f.nome + ' (' + f.modelo + ')"?',
        function () {
          state.freelas = (state.freelas || []).filter(function (x) { return x.uid !== uid; });
          saveState();
          renderAll();
          showToast('Registro de freela excluído.', 'info');
        }
      );
    }

    // =========================================================================
    // INTEGRAÇÃO DIRETA COM O LINK OFICIAL CRIACAO-TERMO
    // =========================================================================
    async function launchExternalTermoWithData(data, customUrl) {
      const targetUrl = String(customUrl || TERMO_URL).trim() || TERMO_URL;
      const params = new URLSearchParams();
      Object.keys(data || {}).forEach(function (k) {
        if (data[k]) params.set(k, String(data[k]));
      });
      const fullUrl = targetUrl + (targetUrl.indexOf('?') === -1 ? '?' : '&') + params.toString();

      try {
        const resp = await fetch(targetUrl, { mode: 'cors' });
        if (resp.ok) {
          const html = await resp.text();
          const win = window.open('', '_blank');
          if (win) {
            const baseTag = '<base href="' + targetUrl.replace(/\/?$/, '/') + '">';
            const payloadJson = JSON.stringify(data || {}).replace(/</g, '\\u003c');
            const injectCode =
              '<' + 'script>' +
              '(function(){' +
                'var d=' + payloadJson + ';' +
                'function setVal(el,val){if(!el||!val)return;el.value=val;el.dispatchEvent(new Event("input",{bubbles:true}));el.dispatchEvent(new Event("change",{bubbles:true}));}' +
                'function matchAndFill(){' +
                  'var fields=document.querySelectorAll("input,textarea,select");' +
                  'fields.forEach(function(el){' +
                    'var key=((el.id||"")+" "+(el.name||"")+" "+(el.placeholder||"")+" "+(el.getAttribute("aria-label")||"")).toLowerCase();' +
                    'if(!key)return;' +
                    'if((key.includes("nome")||key.includes("colab")||key.includes("usuario")||key.includes("colaborador"))&&!key.includes("gestor")&&!key.includes("empresa")) setVal(el,d.nome);' +
                    'else if(key.includes("email")||key.includes("e-mail")) setVal(el,d.email);' +
                    'else if(key.includes("cpf")||key.includes("cnpj")||key.includes("doc")) setVal(el,d.doc);' +
                    'else if(key.includes("tel")||key.includes("cel")||key.includes("fone")||key.includes("whats")) setVal(el,d.telefone);' +
                    'else if(key.includes("gestor")||key.includes("lider")) setVal(el,d.gestor);' +
                    'else if(key.includes("patrim")||key.includes("ativo")) setVal(el,d.patrimonio);' +
                    'else if(key.includes("tag")||key.includes("serial")||key.includes("serie")||key.includes("imei")) setVal(el,d.tag);' +
                    'else if(key.includes("modelo")||key.includes("equip")||key.includes("marca")) setVal(el,d.modelo);' +
                    'else if(key.includes("config")||key.includes("espec")||key.includes("processador")) setVal(el,d.config);' +
                    'else if(key.includes("empresa")) setVal(el,d.empresa);' +
                    'else if(key.includes("unidade")) setVal(el,d.unidade);' +
                    'else if(key.includes("depart")) setVal(el,d.departamento);' +
                    'else if(key.includes("cargo")) setVal(el,d.cargo);' +
                    'else if(key.includes("area")||key.includes("setor")) setVal(el,d.area);' +
                  '});' +
                '}' +
                'window.addEventListener("load",function(){setTimeout(matchAndFill,250);setTimeout(matchAndFill,900);});' +
              '})();' +
              '<' + '/script>';

            const patched = html
              .replace(/<head([^>]*)>/i, '<head$1>' + baseTag)
              .replace(/<\/body>/i, injectCode + '</body>');
            win.document.open();
            win.document.write(patched);
            win.document.close();
            showToast('Criacao-Termo aberto com dados pré-preenchidos!', 'success');
            return;
          }
        }
      } catch (e) {
        console.warn('Fallback URL para Criacao-Termo:', e);
      }

      window.open(fullUrl, '_blank', 'noopener');
      showToast('Abrindo Criacao-Termo com parâmetros preenchidos ↗', 'info');
    }

    function launchNotebookTermoByUid(uid) {
      const nb = state.notebooks.find(function (x) { return x.uid === uid; });
      if (!nb) return;
      launchExternalTermoWithData({
        nome: nb.colab_nome || '',
        email: nb.colab_email || '',
        doc: nb.colab_doc || '',
        telefone: nb.colab_tel || '',
        gestor: nb.colab_gestor || '',
        cargo: nb.colab_cargo || '',
        empresa: nb.colab_empresa || '',
        marca: nb.colab_marca || '',
        unidade: nb.colab_unidade || '',
        departamento: nb.colab_departamento || '',
        patrimonio: nb.patrimonio || '',
        tag: nb.id || '',
        modelo: nb.modelo || '',
        config: nb.config || '',
        area: nb.area || ''
      }, TERMO_URL);
    }

    function openTermoFromEditModal() {
      launchExternalTermoWithData({
        nome: document.getElementById('ed-colab-nome').value || '',
        email: document.getElementById('ed-colab-email').value || '',
        doc: document.getElementById('ed-colab-doc').value || '',
        telefone: document.getElementById('ed-colab-tel').value || '',
        gestor: document.getElementById('ed-colab-gestor').value || '',
        cargo: document.getElementById('ed-colab-cargo').value || '',
        empresa: document.getElementById('ed-colab-empresa').value || '',
        marca: document.getElementById('ed-colab-marca').value || '',
        unidade: document.getElementById('ed-colab-unidade').value || '',
        departamento: document.getElementById('ed-colab-departamento').value || '',
        patrimonio: document.getElementById('ed-patrimonio').value || '',
        tag: document.getElementById('ed-tag').value || '',
        modelo: document.getElementById('ed-modelo').value || '',
        config: document.getElementById('ed-config').value || '',
        area: document.getElementById('ed-area').value || ''
      }, TERMO_URL);
    }

    function launchFreelaTermoByUid(uid) {
      const f = (state.freelas || []).find(function (x) { return x.uid === uid; });
      if (!f) return;
      launchExternalTermoWithData({
        nome: f.nome || '',
        email: f.email || '',
        doc: f.doc || '',
        telefone: f.tel || '',
        gestor: f.gestor || '',
        cargo: f.cargo || '',
        empresa: f.empresa || '',
        marca: f.marca || '',
        unidade: f.unidade || '',
        departamento: f.departamento || '',
        projeto: f.projeto || '',
        patrimonio: f.patrimonio || '',
        tag: f.tag || '',
        modelo: (f.equipTipo ? f.equipTipo + ' - ' : '') + (f.modelo || ''),
        config: f.config || '',
        area: f.area || ''
      }, f.termoLink || TERMO_URL);
    }

    function openTermoFromFreelaModal() {
      const tipo = document.getElementById('fr-equip-tipo').value || '';
      const mod = document.getElementById('fr-modelo').value || '';
      const link = document.getElementById('fr-termo-link').value || TERMO_URL;
      launchExternalTermoWithData({
        nome: document.getElementById('fr-nome').value || '',
        email: document.getElementById('fr-email').value || '',
        doc: document.getElementById('fr-doc').value || '',
        telefone: document.getElementById('fr-tel').value || '',
        gestor: document.getElementById('fr-gestor').value || '',
        cargo: document.getElementById('fr-cargo').value || '',
        empresa: document.getElementById('fr-empresa').value || '',
        marca: document.getElementById('fr-marca').value || '',
        unidade: document.getElementById('fr-unidade').value || '',
        departamento: document.getElementById('fr-departamento').value || '',
        projeto: document.getElementById('fr-projeto').value || '',
        patrimonio: document.getElementById('fr-patrimonio').value || '',
        tag: document.getElementById('fr-tag').value || '',
        modelo: (tipo ? tipo + ' - ' : '') + mod,
        config: document.getElementById('fr-config').value || '',
        area: document.getElementById('fr-area').value || ''
      }, link);
    }

    function openTermoPickerModal() {
      const listEl = document.getElementById('termo-picker-list');
      const modal = document.getElementById('termo-picker-modal');
      if (!listEl || !modal) return;

      const nbItems = state.notebooks.map(function (nb) {
        return '<button type="button" onclick="closeTermoPickerModal(); launchNotebookTermoByUid(\'' + esc(nb.uid) + '\')" class="w-full text-left px-4 py-3 hover:bg-teal-50 transition flex items-center justify-between gap-2">' +
          '<div>' +
            '<div class="text-xs font-extrabold text-slate-900">' + esc(nb.patrimonio) + ' — ' + esc(nb.modelo) + '</div>' +
            '<div class="text-[11px] text-slate-500">' + esc(nb.colab_nome || 'Sem colaborador vinculado') + (nb.colab_email ? ' (' + esc(nb.colab_email) + ')' : '') + '</div>' +
          '</div>' +
          '<span class="px-2 py-1 rounded-lg bg-teal-100 text-teal-800 text-[10px] font-bold shrink-0">Gerar ↗</span>' +
        '</button>';
      });

      const frItems = (state.freelas || []).map(function (f) {
        return '<button type="button" onclick="closeTermoPickerModal(); launchFreelaTermoByUid(\'' + esc(f.uid) + '\')" class="w-full text-left px-4 py-3 hover:bg-amber-50 transition flex items-center justify-between gap-2">' +
          '<div>' +
            '<div class="text-xs font-extrabold text-amber-950">[FREELA] ' + esc(f.patrimonio) + ' — ' + esc(f.modelo) + '</div>' +
            '<div class="text-[11px] text-slate-500">' + esc(f.nome) + (f.projeto ? ' • ' + esc(f.projeto) : '') + '</div>' +
          '</div>' +
          '<span class="px-2 py-1 rounded-lg bg-amber-100 text-amber-900 text-[10px] font-bold shrink-0">Gerar ↗</span>' +
        '</button>';
      });

      listEl.innerHTML = nbItems.concat(frItems).join('') || '<div class="p-6 text-center text-xs text-slate-500">Nenhum equipamento disponível.</div>';
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      refreshIcons();
    }

    function closeTermoPickerModal() {
      const modal = document.getElementById('termo-picker-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =========================================================================
    // SELETOR E CATÁLOGO DE PEÇAS & LISTA DE COMPRAS
    // =========================================================================
    function openSelectPartsModal(uid) {
      if (!canEditRecords()) return;
      const nb = state.notebooks.find(function (x) { return x.uid === uid; });
      if (!nb) return;
      selectingPartsUid = uid;
      document.getElementById('sp-modal-title').textContent = 'Peças para ' + nb.patrimonio + ' (' + nb.modelo + ')';
      const selected = new Set(nb.parts || []);
      const listEl = document.getElementById('sp-parts-list');
      listEl.innerHTML = state.parts.map(function (p) {
        return '<label class="flex items-center justify-between gap-3 py-2.5 cursor-pointer hover:bg-slate-50 px-2 rounded-lg">' +
          '<div class="flex items-center gap-2.5">' +
            '<input type="checkbox" value="' + esc(p.id) + '" ' + (selected.has(p.id) ? 'checked' : '') + ' onchange="updateSelectedPartsPreview()" class="sp-part-check w-4 h-4 rounded text-teal-600" />' +
            '<div>' +
              '<div class="text-xs font-bold text-slate-900">' + esc(p.name) + '</div>' +
              (p.url ? '<a href="' + esc(p.url) + '" target="_blank" rel="noopener" onclick="event.stopPropagation()" class="text-[10px] font-bold text-indigo-600 hover:underline">Ver link de compra ↗</a>' : '') +
            '</div>' +
          '</div>' +
          '<span class="text-xs font-extrabold text-slate-800 whitespace-nowrap">' + fmtBRL(p.price) + '</span>' +
        '</label>';
      }).join('');

      updateSelectedPartsPreview();
      const modal = document.getElementById('select-parts-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeSelectPartsModal() {
      const modal = document.getElementById('select-parts-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      selectingPartsUid = null;
    }

    function updateSelectedPartsPreview() {
      const checks = document.querySelectorAll('.sp-part-check:checked');
      let sum = 0;
      checks.forEach(function (c) {
        const p = getPartById(c.value);
        if (p) sum += (Number(p.price) || 0);
      });
      const el = document.getElementById('sp-total-preview');
      if (el) el.textContent = fmtBRL(sum);
    }

    function saveSelectedParts() {
      const nb = state.notebooks.find(function (x) { return x.uid === selectingPartsUid; });
      if (!nb) return;
      nb.parts = Array.from(document.querySelectorAll('.sp-part-check:checked')).map(function (c) { return c.value; });
      saveState();
      closeSelectPartsModal();
      renderAll();
      showToast('Peças atualizadas para ' + nb.patrimonio + '.', 'success');
    }

    function openPartsCatalogModal() {
      renderPartsCatalogTable();
      const modal = document.getElementById('parts-catalog-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      refreshIcons();
    }

    function closePartsCatalogModal() {
      const modal = document.getElementById('parts-catalog-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function renderPartsCatalogTable() {
      const tbody = document.getElementById('tbody-parts-catalog');
      if (!tbody) return;
      const editable = canEditRecords();
      const deletable = canDeleteRecords();

      tbody.innerHTML = state.parts.map(function (p, idx) {
        const qty = state.notebooks.filter(function (nb) {
          return getEffectiveStatusCategory(nb) === 'aprovado' && Array.isArray(nb.parts) && nb.parts.indexOf(p.id) !== -1;
        }).length;
        const sub = qty * (Number(p.price) || 0);

        return '<tr class="hover:bg-slate-50">' +
          '<td class="py-2 px-3">' +
            '<input type="text" value="' + esc(p.name) + '" ' + (!editable ? 'disabled' : '') + ' onchange="updatePartCatalogField(' + idx + ', \'name\', this.value)" class="w-full px-2 py-1 rounded-lg border border-slate-300 font-bold text-slate-900" />' +
          '</td>' +
          '<td class="py-2 px-3 text-right">' +
            '<input type="number" step="0.01" value="' + (Number(p.price) || 0) + '" ' + (!editable ? 'disabled' : '') + ' onchange="updatePartCatalogField(' + idx + ', \'price\', this.value)" class="w-24 px-2 py-1 rounded-lg border border-slate-300 text-right font-bold" />' +
          '</td>' +
          '<td class="py-2 px-3">' +
            '<input type="url" value="' + esc(p.url || '') + '" ' + (!editable ? 'disabled' : '') + ' onchange="updatePartCatalogField(' + idx + ', \'url\', this.value)" placeholder="https://..." class="w-full px-2 py-1 rounded-lg border border-slate-300 text-[11px]" />' +
          '</td>' +
          '<td class="py-2 px-3 text-center font-extrabold text-indigo-700">' + qty + '</td>' +
          '<td class="py-2 px-3 text-right font-extrabold text-slate-900">' + fmtBRL(sub) + '</td>' +
          '<td class="py-2 px-3 text-right">' +
            (deletable ? '<button type="button" onclick="deleteCatalogPart(\'' + esc(p.id) + '\')" class="text-rose-600 hover:underline font-bold text-[11px]">Excluir</button>' : '—') +
          '</td>' +
        '</tr>';
      }).join('');
    }

    function updatePartCatalogField(idx, field, val) {
      if (!canEditRecords() || !state.parts[idx]) return;
      state.parts[idx][field] = field === 'price' ? Math.max(0, parseFloat(val) || 0) : String(val || '').trim();
      saveState();
      renderPartsCatalogTable();
      renderAll();
    }

    function addNewCatalogPart(e) {
      e.preventDefault();
      if (!canEditRecords()) return;
      const name = String(document.getElementById('np-name').value || '').trim();
      const price = Math.max(0, parseFloat(document.getElementById('np-price').value) || 0);
      const url = String(document.getElementById('np-url').value || '').trim();
      if (!name) return;
      state.parts.push({ id: 'P' + Date.now(), name: name, price: price, url: url });
      saveState();
      document.getElementById('np-name').value = '';
      document.getElementById('np-price').value = '';
      document.getElementById('np-url').value = '';
      renderPartsCatalogTable();
      renderAll();
      showToast('Peça "' + name + '" adicionada ao catálogo!', 'success');
    }

    function deleteCatalogPart(pid) {
      if (!canDeleteRecords()) return;
      state.parts = state.parts.filter(function (p) { return p.id !== pid; });
      state.notebooks.forEach(function (nb) {
        if (Array.isArray(nb.parts)) nb.parts = nb.parts.filter(function (x) { return x !== pid; });
      });
      saveState();
      renderPartsCatalogTable();
      renderAll();
      showToast('Peça removida do catálogo.', 'info');
    }

    // =========================================================================
    // ENGRENAGEM: CONFIGURAÇÕES, ACESSO MESTRE, TEMA E EXPORTAÇÕES
    // =========================================================================
    function openSettingsModal() {
      const isTech = (activeViewRole === 'Admin' || activeViewRole === 'Analista');
      const isAdminAccount = (currentAccountRole === 'Admin' || masterUnlocked);

      document.getElementById('settings-logged-info').textContent = currentSessionEmail + ' • Perfil: ' + activeViewRole;
      document.getElementById('settings-ceiling-input').value = state.ceiling;
      document.getElementById('settings-tech-tools').classList.toggle('hidden', !isTech);
      document.getElementById('settings-admin-reset-box').classList.toggle('hidden', !canDeleteRecords());
      document.getElementById('settings-layer-switcher').classList.toggle('hidden', !isAdminAccount);

      updateSettingsOrgMatrixInfo();
      updateMasterPanelUI();

      try {
        document.getElementById('settings-bg-url').value = localStorage.getItem(THEME_BG_KEY) || '';
      } catch (e) {}

      const modal = document.getElementById('settings-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      refreshIcons();
    }

    function closeSettingsModal() {
      const modal = document.getElementById('settings-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function updateCeilingFromSettings() {
      const val = parseFloat(document.getElementById('settings-ceiling-input').value);
      if (!(val > 0)) {
        showToast('Informe um valor de teto válido.', 'warning');
        return;
      }
      state.ceiling = val;
      saveState();
      renderAll();
      showToast('Teto máximo atualizado para ' + fmtBRL(val) + '.', 'success');
    }

    function updateMasterPanelUI() {
      const badge = document.getElementById('master-status-badge');
      const unlockForm = document.getElementById('master-unlock-form');
      const panel = document.getElementById('master-permissions-panel');
      if (!badge || !unlockForm || !panel) return;

      if (masterUnlocked) {
        badge.textContent = 'Desbloqueado';
        badge.className = 'px-2 py-0.5 rounded-md bg-emerald-500/20 text-emerald-300 text-[10px] font-bold border border-emerald-500/30';
        unlockForm.classList.add('hidden');
        panel.classList.remove('hidden');
        renderMasterUsersList();
      } else {
        badge.textContent = 'Bloqueado';
        badge.className = 'px-2 py-0.5 rounded-md bg-slate-800 text-slate-300 text-[10px] font-bold';
        unlockForm.classList.remove('hidden');
        panel.classList.add('hidden');
      }
    }

    function unlockMasterPanel(e) {
      e.preventDefault();
      const em = String(document.getElementById('master-email-input').value || '').trim().toLowerCase();
      const pw = String(document.getElementById('master-pass-input').value || '');
      if (em === MASTER_EMAIL && pw === MASTER_PASS) {
        masterUnlocked = true;
        document.getElementById('master-pass-input').value = '';
        updateMasterPanelUI();
        document.getElementById('settings-layer-switcher').classList.remove('hidden');
        showToast('Acesso Mestre desbloqueado!', 'success');
      } else {
        showToast('Credenciais do Acesso Mestre inválidas.', 'error');
      }
    }

    function renderMasterUsersList() {
      const box = document.getElementById('master-users-list');
      if (!box) return;
      const rules = getRoleRules();
      const users = getStoredUsers();
      const emails = Array.from(new Set(Object.keys(rules).concat(Object.keys(users)))).filter(function (em) {
        return em !== MASTER_EMAIL;
      }).sort();

      if (!emails.length) {
        box.innerHTML = '<div class="text-[11px] text-slate-400 py-2">Nenhum e-mail corporativo cadastrado ou pré-autorizado ainda.</div>';
        return;
      }

      box.innerHTML = emails.map(function (em) {
        const role = rules[em] || 'Comum';
        return '<div class="flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-slate-950 border border-slate-800">' +
          '<span class="text-xs text-slate-200 truncate">' + esc(em) + '</span>' +
          '<div class="flex items-center gap-1.5 shrink-0">' +
            '<select onchange="updateRoleForEmail(\'' + esc(em) + '\', this.value)" class="px-2 py-1 rounded-lg bg-slate-800 text-white text-[11px] font-bold border border-slate-700">' +
              '<option value="Admin"' + (role === 'Admin' ? ' selected' : '') + '>Admin</option>' +
              '<option value="Analista"' + (role === 'Analista' ? ' selected' : '') + '>Analista</option>' +
              '<option value="Comum"' + (role === 'Comum' ? ' selected' : '') + '>Comum</option>' +
            '</select>' +
            '<button type="button" onclick="removeRoleRule(\'' + esc(em) + '\')" class="px-2 py-1 rounded-lg bg-rose-950 hover:bg-rose-900 text-rose-300 text-[10px] font-bold">X</button>' +
          '</div>' +
        '</div>';
      }).join('');
    }

    function addOrUpdateRoleRule(e) {
      e.preventDefault();
      if (!masterUnlocked) return;
      const em = String(document.getElementById('perm-new-email').value || '').trim().toLowerCase();
      const role = document.getElementById('perm-new-role').value || 'Analista';
      if (!isCorporateEmail(em)) {
        showToast('Informe um e-mail corporativo válido.', 'warning');
        return;
      }
      const rules = getRoleRules();
      rules[em] = role;
      saveRoleRules(rules);
      document.getElementById('perm-new-email').value = '';
      renderMasterUsersList();
      if (em === currentSessionEmail) {
        currentAccountRole = resolveRoleForEmail(em);
        activeViewRole = currentAccountRole;
        applyRoleUI();
        renderAll();
      }
      showToast(em + ' autorizado como ' + role + '.', 'success');
    }

    function updateRoleForEmail(email, role) {
      if (!masterUnlocked) return;
      const rules = getRoleRules();
      rules[email] = role;
      saveRoleRules(rules);
      if (email === currentSessionEmail) {
        currentAccountRole = role;
        activeViewRole = role;
        applyRoleUI();
        renderAll();
      }
      showToast('Permissão de ' + email + ' alterada para ' + role + '.', 'success');
    }

    function removeRoleRule(email) {
      if (!masterUnlocked) return;
      const rules = getRoleRules();
      delete rules[email];
      saveRoleRules(rules);
      renderMasterUsersList();
      showToast('Regra removida para ' + email + ' (retornou para Comum).', 'info');
    }

    function applySavedThemeBg() {
      try {
        const url = localStorage.getItem(THEME_BG_KEY);
        if (url) {
          document.body.style.backgroundImage = 'linear-gradient(rgba(2,6,23,0.72), rgba(2,6,23,0.82)), url("' + url + '")';
        } else {
          document.body.style.backgroundImage = '';
        }
      } catch (e) {}
    }

    function applyCustomBgUrl() {
      const url = String(document.getElementById('settings-bg-url').value || '').trim();
      try {
        if (url) localStorage.setItem(THEME_BG_KEY, url);
        else localStorage.removeItem(THEME_BG_KEY);
      } catch (e) {}
      applySavedThemeBg();
      showToast('Plano de fundo atualizado!', 'success');
    }

    function resetThemeBg() {
      try { localStorage.removeItem(THEME_BG_KEY); } catch (e) {}
      const inp = document.getElementById('settings-bg-url');
      if (inp) inp.value = '';
      applySavedThemeBg();
      showToast('Plano de fundo restaurado para o padrão Tech.', 'info');
    }

    function confirmResetData() {
      if (!canDeleteRecords()) return;
      openConfirmModal(
        'Restaurar Dados Originais',
        'Isso restaurará os 23 notebooks originais da planilha O&CO e o catálogo padrão de peças. Deseja continuar?',
        function () {
          state.notebooks = JSON.parse(JSON.stringify(DEFAULT_NOTEBOOKS));
          state.parts = JSON.parse(JSON.stringify(DEFAULT_PARTS));
          state.ceiling = 1000.00;
          saveState();
          closeSettingsModal();
          renderAll();
          showToast('Dados originais restaurados!', 'success');
        }
      );
    }

    // =========================================================================
    // MODAL DE CONFIRMAÇÃO & LIGHTBOX
    // =========================================================================
    function openConfirmModal(title, msg, onConfirm) {
      document.getElementById('confirm-title').textContent = title || 'Confirmar Ação';
      document.getElementById('confirm-message').textContent = msg || '';
      confirmCallback = onConfirm || null;
      const okBtn = document.getElementById('confirm-ok-btn');
      if (okBtn) {
        okBtn.onclick = function () {
          const cb = confirmCallback;
          closeConfirmModal();
          if (typeof cb === 'function') cb();
        };
      }
      const modal = document.getElementById('confirm-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConfirmModal() {
      const modal = document.getElementById('confirm-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      confirmCallback = null;
    }

    function openLightbox(src, caption) {
      if (!src) return;
      document.getElementById('lightbox-img').src = src;
      document.getElementById('lightbox-caption').textContent = caption || '';
      const modal = document.getElementById('lightbox-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeLightbox() {
      const modal = document.getElementById('lightbox-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =========================================================================
    // EXPORTAÇÃO CSV & RELATÓRIO HTML PARA GESTÃO
    // =========================================================================
    function exportCSV() {
      const header = ['Tipo', 'Tag', 'Patrimonio', 'Modelo', 'Sistema', 'Configuracao', 'Status', 'Area', 'Persona', 'Decisao', 'StatusTeto', 'CustoReparo', 'Colaborador', 'Email', 'Cargo', 'Empresa', 'Marca', 'UnidadeNegocio', 'Departamento', 'Gestor', 'Softwares', 'PC_Link'];
      const rows = state.notebooks.map(function (nb) {
        const swNames = (nb.softwares || []).map(function (id) {
          const s = getSoftwareById(id);
          return s ? s.name : '';
        }).filter(Boolean).join('; ');
        return [
          nb.tipo || 'Notebook', nb.id || '', nb.patrimonio || '', nb.modelo || '', nb.sistema || '',
          nb.config || '', getEffectiveEquipStatus(nb), nb.area || '', nb.persona || '',
          nb.decisao || '', nb.statusTeto || '', calcNotebookCost(nb).toFixed(2),
          nb.colab_nome || '', nb.colab_email || '', nb.colab_cargo || '', nb.colab_empresa || '',
          nb.colab_marca || '', nb.colab_unidade || '', nb.colab_departamento || '',
          nb.colab_gestor || '', swNames, nb.pcLink || ''
        ];
      });

      const csvContent = '\uFEFF' + [header].concat(rows).map(function (r) {
        return r.map(function (cell) {
          return '"' + String(cell == null ? '' : cell).replace(/"/g, '""') + '"';
        }).join(';');
      }).join('\n');

      const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'suporte_tech_oco_inventario.csv';
      a.click();
      URL.revokeObjectURL(url);
      showToast('Planilha CSV exportada!', 'success');
    }

    function exportManagementHTML() {
      const dateStr = new Date().toLocaleDateString('pt-BR');
      const totalInv = state.notebooks
        .filter(function (nb) { return getEffectiveStatusCategory(nb) === 'aprovado'; })
        .reduce(function (acc, nb) { return acc + calcNotebookCost(nb); }, 0);

      const rowsHtml = state.notebooks.map(function (nb) {
        return '<tr>' +
          '<td><b>' + esc(nb.patrimonio) + '</b><br/><small>' + esc(nb.id || '') + '</small></td>' +
          '<td>' + esc(nb.modelo) + '<br/><small>' + esc(nb.config) + '</small></td>' +
          '<td>' + esc(getEffectiveEquipStatus(nb)) + '</td>' +
          '<td>' + esc(nb.area) + '</td>' +
          '<td>' + esc(nb.colab_nome || '—') + '<br/><small>' + esc(nb.colab_empresa || '') + '</small></td>' +
          '<td style="text-align:right;font-weight:bold">' + fmtBRL(calcNotebookCost(nb)) + '</td>' +
        '</tr>';
      }).join('');

      const docParts = [
        '<!DOCTYPE html><html lang="pt-BR"><' + 'head><meta charset="UTF-8"><title>Relatório Gestão — Suporte Tech O&CO</title>',
        '<style>body{font-family:Arial,sans-serif;padding:24px;color:#0f172a}h1{margin:0 0 6px}table{width:100%;border-collapse:collapse;margin-top:16px;font-size:12px}th,td{border:1px solid #cbd5e1;padding:8px;text-align:left}th{background:#0f172a;color:#fff}</style></' + 'head>',
        '<' + 'body><h1>Relatório Executivo — Suporte Tech O&amp;CO</h1>',
        '<p>Gerado em ' + esc(dateStr) + ' • Total de ativos: <b>' + state.notebooks.length + '</b> • Investimento aprovado em reparos: <b>' + fmtBRL(totalInv) + '</b></p>',
        '<table><thead><tr><th>Patrimônio</th><th>Equipamento</th><th>Status</th><th>Área</th><th>Colaborador</th><th>Custo</th></tr></thead><tbody>' + rowsHtml + '</tbody></table>',
        '</' + 'body></html>'
      ].join('');

      const blob = new Blob([docParts], { type: 'text/html;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'relatorio_gestao_suporte_tech_oco.html';
      a.click();
      URL.revokeObjectURL(url);
      showToast('Relatório HTML para Gestão baixado!', 'success');
    }

    // =========================================================================
    // EVENTOS GLOBAIS E INICIALIZAÇÃO
    // =========================================================================
    document.addEventListener('click', function (e) {
      const pop = document.getElementById('freela-notif-popover');
      const wrap = document.getElementById('freela-notif-wrapper');
      if (pop && wrap && !wrap.contains(e.target)) {
        pop.classList.add('hidden');
      }
      ['ed', 'fr'].forEach(function (prefix) {
        const sug = document.getElementById(prefix + '-cargo-suggestions');
        const inp = document.getElementById(prefix === 'ed' ? 'ed-colab-cargo' : 'fr-cargo');
        if (sug && inp && e.target !== inp && !sug.contains(e.target)) {
          sug.classList.add('hidden');
        }
      });
    });

    document.addEventListener('DOMContentLoaded', function () {
      try {
        loadState();
        initAuthGate();
        refreshIcons();
      } catch (err) {
        console.error('Erro na inicialização:', err);
      }
    });
  </script>
</body>
</html>
