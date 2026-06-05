<template>
  <main>
    <!-- Cabeçalho do painel -->
    <div class="header-dashboard">
      <div class="logo-top-right">
        <img src="/logo.png" alt="Logo RealCars" />
      </div>
      <h1>Painel Geral</h1>
      <p>Resumo operacional da oficina hoje</p>
    </div>

    <!-- Cards de métricas — renderizados dinamicamente com v-for -->
    <div class="dashboard-cards">
      <div
        v-for="card in cards"
        :key="card.label"
        class="card"
        :class="card.colorClass"
      >
        <i :class="card.icon + ' card-icon'"></i>
        <h3>{{ card.label }}</h3>
        <span>{{ card.value }}</span>

        <!-- Tooltip com detalhes do card (v-if para exibir apenas quando há itens) -->
        <div v-if="card.tooltip.length" class="card-tooltip">
          <strong>{{ card.label.toUpperCase() }}</strong>
          <p v-for="item in card.tooltip" :key="item">• {{ item }}</p>
        </div>
      </div>
    </div>

    <!-- Grade inferior: serviços em destaque + ações rápidas -->
    <div class="dashboard-grid-bottom">

      <!-- Serviços em destaque -->
      <div class="content-box">
        <div class="box-header">
          <i class="fas fa-list-ul"></i>
          <h3>Serviços em Destaque</h3>
        </div>

        <!-- v-for para listar serviços dinamicamente -->
        <div
          v-for="servico in servicosDestaque"
          :key="servico.veiculo"
          class="fila-item"
        >
          <div class="info">
            <strong>{{ servico.veiculo }}</strong>
            <span>{{ servico.servico }}</span>
          </div>
          <span class="badge" :class="servico.badgeClass">{{ servico.status }}</span>
        </div>
      </div>

      <!-- Ações rápidas -->
      <div class="content-box box-small">
        <div class="box-header">
          <i class="fas fa-bolt"></i>
          <h3>Ações Rápidas</h3>
        </div>
        <div class="atalhos">
          <RouterLink to="/clientes" class="btn-atalho">
            <i class="fas fa-user-plus"></i> Novo Cliente
          </RouterLink>
          <RouterLink to="/agendamento" class="btn-atalho">
            <i class="fas fa-calendar-plus"></i> Agendar
          </RouterLink>

          <!-- Status da oficina -->
          <div class="status-oficina">
            <p><i class="fas fa-circle" style="color: #10b981;"></i> Oficina em Operação</p>
            <small>Capacidade: 85% ocupada</small>
          </div>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup>
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import { store } from '../store/index.js'

const cards = computed(() => [
  {
    label: 'Total Clientes',
    value: store.clientes.length > 0 ? String(store.clientes.length).padStart(2, '0') : '12',
    icon: 'fas fa-users',
    colorClass: 'card-azul',
    tooltip: store.clientes.length > 0
      ? store.clientes.slice(0, 3).map(c => c.nome)
      : ['João Silva', 'Maria Oliveira', 'Murilo Grando'],
  },
  {
    label: 'Pendentes',
    value: '04',
    icon: 'fas fa-clock',
    colorClass: 'card-amarelo',
    tooltip: ['Onix (Alinhamento)', 'Fusca (Freio)'],
  },
  {
    label: 'Concluídos',
    value: '28',
    icon: 'fas fa-check-circle',
    colorClass: 'card-verde',
    tooltip: ['Civic (Óleo)', 'Cayenne (Revisão)'],
  },
])

const servicosDestaque = computed(() =>
  store.agendamentos.slice(0, 3).map(ag => ({
    veiculo: store.clientes.find(c => c.nome === ag.cliente)?.veiculo ?? ag.cliente,
    servico: ag.servico,
    status:  ag.status === 'Confirmado' ? 'CONFIRMADO' : 'PENDENTE',
    badgeClass: ag.status === 'Confirmado' ? 'badge-verde' : 'badge-amarelo',
  }))
)
</script>

<style scoped>
.header-dashboard {
  margin-bottom: 40px;
  position: relative;
}

.header-dashboard h1 {
  font-family: 'Chakra Petch', sans-serif;
  font-size: 2.8rem;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.header-dashboard p { color: #888; font-weight: 300; }

.logo-top-right { position: absolute; top: 0; right: 0; }
.logo-top-right img { width: 140px; height: auto; }

.dashboard-cards { display: flex; gap: 20px; flex-wrap: wrap; }

.card {
  background: #1c1e21;
  padding: 2rem 1.5rem;
  border-radius: 20px;
  flex: 1;
  min-width: 200px;
  text-align: center;
  position: relative;
  transition: 0.3s;
  border-bottom: 4px solid #3b82f6;
  cursor: help;
  opacity: 0;
  animation: cardsEntrada 0.8s cubic-bezier(0.22, 1, 0.36, 1) forwards;
}

.card:nth-child(1) { animation-delay: 0.2s; }
.card:nth-child(2) { animation-delay: 0.4s; }
.card:nth-child(3) { animation-delay: 0.6s; }

.card-tooltip {
  display: none;
  position: absolute;
  bottom: 115%;
  left: 50%;
  transform: translateX(-50%);
  background: #2c2f33;
  color: #fff;
  padding: 12px;
  border-radius: 10px;
  font-size: 0.8rem;
  text-align: left;
  border: 1px solid #e63946;
  z-index: 100;
  white-space: nowrap;
  pointer-events: none;
}
.card:hover .card-tooltip { display: block; }
.card-tooltip strong { display: block; margin-bottom: 4px; color: #e63946; }
.card-tooltip p { margin: 2px 0; font-size: 0.78rem; color: #ccc; }

.card-azul    { border-color: #3b82f6; }
.card-amarelo { border-color: #f59e0b; }
.card-verde   { border-color: #10b981; }

.card span {
  font-family: 'Chakra Petch', sans-serif;
  font-size: 3rem;
  font-weight: 700;
}

.dashboard-grid-bottom {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 25px;
  margin-top: 30px;
  opacity: 0;
  animation: conteudoEntrada 1s ease forwards;
  animation-delay: 0.8s;
}

.content-box {
  background: #1c1e21;
  border-radius: 20px;
  padding: 20px;
  border: 1px solid #2c2f33;
}

.box-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
  color: #e63946;
}
.box-header h3 { color: white; font-size: 1rem; }

.fila-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  background: #25282c;
  border-radius: 12px;
  margin-bottom: 10px;
}

.info { display: flex; flex-direction: column; }
.info strong { color: white; font-size: 0.9rem; }
.info span   { color: #888; font-size: 0.8rem; }

.badge { padding: 4px 10px; border-radius: 6px; font-size: 0.7rem; font-weight: 700; }
.badge-amarelo { background: rgba(245, 158, 11, 0.2); color: #f59e0b; }
.badge-azul    { background: rgba(59, 130, 246, 0.2); color: #3b82f6; }
.badge-verde   { background: rgba(16, 185, 129, 0.2); color: #10b981; }

.atalhos { display: flex; flex-direction: column; gap: 10px; }

.btn-atalho {
  background: #2c2f33;
  color: white;
  text-decoration: none;
  padding: 12px;
  border-radius: 10px;
  text-align: center;
  font-size: 0.9rem;
  border: 1px solid #3e4247;
  transition: 0.3s;
}
.btn-atalho:hover { background: #e63946; }

.status-oficina {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #2c2f33;
  font-size: 0.85rem;
}

@keyframes cardsEntrada {
  from { opacity: 0; transform: translateY(50px) rotateX(10deg); filter: blur(4px); }
  to   { opacity: 1; transform: translateY(0) rotateX(0); filter: blur(0); }
}

@keyframes conteudoEntrada {
  from { opacity: 0; transform: scale(0.95) translateY(40px); filter: blur(4px); }
  to   { opacity: 1; transform: scale(1) translateY(0); filter: blur(0); }
}

@media (max-width: 1100px) {
  .dashboard-grid-bottom { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  .header-dashboard { text-align: center; }
  .header-dashboard h1 { font-size: 2rem; }
  .logo-top-right { position: relative; display: block; margin: 0 auto 20px auto; text-align: center; }
  .dashboard-cards { flex-direction: column; }
  .card { width: 100%; }
  .card-tooltip { display: none !important; }
  .dashboard-grid-bottom { grid-template-columns: 1fr; }
}
</style>
