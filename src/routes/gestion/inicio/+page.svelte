
<script lang="ts">
  const modules = [
    { name: 'Clientes', icon: '👥', desc: 'Registrar y consultar clientes' },
    { name: 'Presupuestos', icon: '📋', desc: 'Crear y controlar presupuestos' },
    { name: 'Trabajos', icon: '🔧', desc: 'Seguimiento de trabajos realizados' },
    { name: 'Cobros', icon: '💰', desc: 'Controlar pagos y pendientes' },
    { name: 'Gastos', icon: '🧾', desc: 'Registrar gastos del negocio' },
    { name: 'Ganancias', icon: '📊', desc: 'Consultar resultados del negocio' }
  ];
</script>

<svelte:head>
  <title>Renovando.uy | Gestión</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
</svelte:head>

<div class="min-h-screen bg-slate-950 text-white p-5">
  <header class="max-w-5xl mx-auto">
    <div class="flex justify-between items-center mb-8">
      <div>
        <h1 class="text-3xl font-bold">Renovando.uy</h1>
        <p class="text-slate-400">Sistema de gestión</p>
      </div>
      <span class="text-3xl">⚙️</span>
    </div>

    <div class="bg-slate-800 rounded-2xl p-6 mb-8">
      <p class="text-slate-400">Panel de administración</p>
      <h2 class="text-2xl font-semibold mt-2">¡Bienvenido!</h2>
      <p class="text-slate-300 mt-2">
        Gestioná tu negocio desde un solo lugar.
      </p>
    </div>

    <h2 class="text-xl font-bold mb-4">Módulos del negocio</h2>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
      {#each modules as item}
        <button
          class="text-left bg-slate-800 hover:bg-slate-700 border border-slate-700 rounded-xl p-5"
          disabled
        >
          <span class="text-3xl">{item.icon}</span>
          <h3 class="text-lg font-bold mt-3">{item.name}</h3>
          <p class="text-sm text-slate-400 mt-1">{item.desc}</p>
          <p class="text-xs text-blue-400 mt-3">Próximamente</p>
        </button>
      {/each}
    </div>

    <div class="mt-8 rounded-xl border border-amber-700 bg-amber-950/40 p-4">
      <p class="font-semibold text-amber-300">Configuración pendiente</p>
      <p class="text-sm text-slate-300 mt-2">
        La autenticación privada y la base de datos deberán configurarse
        antes de utilizar información real del negocio.
      </p>
    </div>
  </header>
</div>
