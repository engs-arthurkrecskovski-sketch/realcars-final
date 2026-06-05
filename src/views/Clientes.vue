<template>
  <main>
    <div class="form-container">
      <!-- Cabeçalho da página -->
      <div class="header-content">
        <i class="fas fa-user-plus header-icon"></i>
        <h1>Cadastrar Cliente</h1>
        <p>Preencha os dados para iniciar um novo atendimento premium</p>
      </div>

      <!-- Formulário de cadastro com v-model para reatividade -->
      <div class="box-cadastro">
        <div class="form-group">
          <label><i class="fas fa-user"></i> Nome Completo</label>
          <input
            v-model="form.nome"
            type="text"
            placeholder="Ex: João Silva"
            :class="{ 'input-erro': erros.nome }"
            @input="limparErro('nome')"
          />
          <!-- v-if para mostrar mensagem de erro apenas quando necessário -->
          <span v-if="erros.nome" class="msg-erro">{{ erros.nome }}</span>
        </div>

        <div class="form-group">
          <label><i class="fas fa-car"></i> Veículo e Placa</label>
          <input
            v-model="form.veiculo"
            type="text"
            placeholder="Ex: Corolla - ABC1234"
            :class="{ 'input-erro': erros.veiculo }"
            @input="limparErro('veiculo')"
          />
          <span v-if="erros.veiculo" class="msg-erro">{{ erros.veiculo }}</span>
        </div>

        <div class="form-group">
          <label><i class="fas fa-phone"></i> Telefone de Contato</label>
          <input
            v-model="form.telefone"
            type="text"
            placeholder="(42) 99999-9999"
            :class="{ 'input-erro': erros.telefone }"
            @input="limparErro('telefone')"
          />
          <span v-if="erros.telefone" class="msg-erro">{{ erros.telefone }}</span>
        </div>

        <!-- Botão de cadastro — dispara validação antes de salvar -->
        <button class="btn-salvar" @click="cadastrarCliente">
          CADASTRAR CLIENTE <i class="fas fa-user-check"></i>
        </button>
      </div>

      <!-- Modal de confirmação — exibido com v-if após cadastro bem-sucedido -->
      <div v-if="modalAberto" class="modal-overlay" @click.self="fecharModal">
        <div class="modal-box">
          <i class="fas fa-check-circle modal-icon"></i>
          <h2>Cliente Cadastrado!</h2>
          <p><strong>{{ ultimoCadastro.nome }}</strong> foi adicionado com sucesso.</p>
          <div class="modal-info">
            <span><i class="fas fa-car"></i> {{ ultimoCadastro.veiculo }}</span>
            <span><i class="fas fa-phone"></i> {{ ultimoCadastro.telefone }}</span>
          </div>
          <div class="modal-acoes">
            <button class="btn-modal-ok" @click="fecharModal">OK</button>
            <RouterLink to="/agendamento" class="btn-modal-agendar">
              <i class="fas fa-calendar-plus"></i> Agendar Serviço
            </RouterLink>
          </div>
        </div>
      </div>

      <!-- Lista de clientes cadastrados — só aparece quando há clientes (v-if) -->
      <div v-if="store.clientes.length > 0" class="lista-clientes">
        <div class="lista-header">
          <h3><i class="fas fa-users"></i> Clientes Cadastrados ({{ store.clientes.length }})</h3>
          <!-- Campo de busca com v-model -->
          <input
            v-model="busca"
            type="text"
            placeholder="Buscar cliente..."
            class="input-busca"
          />
        </div>

        <!-- v-for para renderizar lista filtrada de clientes -->
        <div
          v-for="(cliente, index) in clientesFiltrados"
          :key="index"
          class="cliente-item"
        >
          <div class="cliente-info">
            <strong>{{ cliente.nome }}</strong>
            <span>{{ cliente.veiculo }}</span>
            <span class="tel">{{ cliente.telefone }}</span>
          </div>
          <!-- Botão para remover cliente da lista -->
          <button class="btn-remover" @click="store.removerCliente(index)" title="Remover">
            <i class="fas fa-trash"></i>
          </button>
        </div>

        <!-- v-if para mensagem quando nenhum cliente é encontrado na busca -->
        <p v-if="clientesFiltrados.length === 0" class="sem-resultado">
          Nenhum cliente encontrado.
        </p>
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'
import { RouterLink } from 'vue-router'
import { store } from '../store/index.js'

// Estado reativo do formulário com v-model
const form = reactive({ nome: '', veiculo: '', telefone: '' })

// Objeto reativo para armazenar mensagens de erro de validação
const erros = reactive({ nome: '', veiculo: '', telefone: '' })

// Controle de exibição do modal e dados do último cadastro
const modalAberto    = ref(false)
const ultimoCadastro = ref({})

// Campo de busca para filtrar a lista de clientes
const busca = ref('')

// Computed — filtra clientes com base no texto de busca
const clientesFiltrados = computed(() => {
  const termo = busca.value.toLowerCase()
  return store.clientes.filter(c =>
    c.nome.toLowerCase().includes(termo) ||
    c.veiculo.toLowerCase().includes(termo)
  )
})

// Validação dos campos antes de salvar
function validar() {
  let valido = true

  if (!form.nome.trim()) {
    erros.nome = 'Nome é obrigatório.'
    valido = false
  } else if (form.nome.trim().length < 2) {
    erros.nome = 'Nome deve ter ao menos 2 caracteres.'
    valido = false
  }

  if (!form.veiculo.trim()) {
    erros.veiculo = 'Veículo e placa são obrigatórios.'
    valido = false
  }

  if (!form.telefone.trim()) {
    erros.telefone = 'Telefone é obrigatório.'
    valido = false
  } else if (!/^\(?\d{2}\)?\s?\d{4,5}-?\d{4}$/.test(form.telefone.trim())) {
    erros.telefone = 'Formato inválido. Ex: (42) 99999-9999'
    valido = false
  }

  return valido
}

// Limpa o erro de um campo ao começar a digitar
function limparErro(campo) {
  erros[campo] = ''
}

// Cadastra o cliente se a validação passar
function cadastrarCliente() {
  if (!validar()) return

  const novoCliente = { ...form }
  store.adicionarCliente(novoCliente)
  ultimoCadastro.value = novoCliente
  modalAberto.value = true

  // Limpa o formulário após salvar
  form.nome     = ''
  form.veiculo  = ''
  form.telefone = ''
}

// Fecha o modal de confirmação
function fecharModal() {
  modalAberto.value = false
}
</script>

<style scoped>
main {
  display: flex;
  justify-content: center;
  padding: 2rem;
  min-height: 100vh;
}

.form-container {
  width: 100%;
  max-width: 560px;
  animation: fadeIn 0.8s ease-in-out;
}

.header-content {
  text-align: center;
  margin-bottom: 2.5rem;
}

.header-icon {
  font-size: 3rem;
  color: #e63946;
  margin-bottom: 15px;
  filter: drop-shadow(0 0 10px rgba(230, 57, 70, 0.3));
}

.header-content h1 {
  color: white;
  font-size: 2.5rem;
  font-family: 'Michroma', sans-serif;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.header-content p { color: #aaa; font-weight: 300; font-size: 1.1rem; }

.box-cadastro {
  background: #1c1e21;
  padding: 3rem 2.5rem;
  border-radius: 24px;
  border-right: 4px solid #e63946;
  box-shadow: 0 20px 40px rgba(0,0,0,0.4);
}

.form-group { margin-bottom: 1.8rem; }

label {
  display: block;
  margin-bottom: 10px;
  color: #efefef;
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
}

input {
  width: 100%;
  padding: 14px;
  background: #25282c;
  border: 1px solid #3e4247;
  border-radius: 12px;
  color: white;
  font-family: 'Inter', sans-serif;
  font-size: 1rem;
  outline: none;
  transition: all 0.3s ease;
}

input:focus {
  border-color: #e63946;
  background: #2c2f33;
  box-shadow: 0 0 15px rgba(230, 57, 70, 0.1);
}

.input-erro { border-color: #e63946 !important; }

.msg-erro {
  color: #e63946;
  font-size: 0.78rem;
  margin-top: 6px;
  display: block;
}

.btn-salvar {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 1.2rem;
  background: linear-gradient(135deg, #e63946 0%, #c31520 100%);
  color: white;
  border: none;
  border-radius: 12px;
  font-weight: 400;
  font-family: 'Michroma', sans-serif;
  font-size: 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.4s ease;
  margin-top: 1rem;
}

.btn-salvar:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(230, 57, 70, 0.4);
  filter: brightness(1.1);
}

/* Modal */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  animation: fadeIn 0.3s ease;
}

.modal-box {
  background: #1c1e21;
  border-radius: 20px;
  padding: 2.5rem;
  max-width: 400px;
  width: 90%;
  text-align: center;
  border-top: 4px solid #10b981;
}

.modal-icon { font-size: 3rem; color: #10b981; margin-bottom: 1rem; }

.modal-box h2 { color: white; font-family: 'Michroma', sans-serif; margin-bottom: 0.5rem; }
.modal-box p  { color: #aaa; margin-bottom: 1rem; }

.modal-info {
  display: flex;
  flex-direction: column;
  gap: 8px;
  background: #25282c;
  padding: 1rem;
  border-radius: 12px;
  margin-bottom: 1.5rem;
  font-size: 0.9rem;
  color: #ccc;
}

.modal-acoes { display: flex; gap: 10px; justify-content: center; }

.btn-modal-ok {
  padding: 0.8rem 1.5rem;
  background: #2c2f33;
  color: white;
  border: 1px solid #3e4247;
  border-radius: 10px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: 0.3s;
}
.btn-modal-ok:hover { background: #3e4247; }

.btn-modal-agendar {
  padding: 0.8rem 1.5rem;
  background: #e63946;
  color: white;
  text-decoration: none;
  border-radius: 10px;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: 0.3s;
}
.btn-modal-agendar:hover { background: #c31520; }

/* Lista de clientes */
.lista-clientes {
  margin-top: 2rem;
  background: #1c1e21;
  border-radius: 20px;
  padding: 1.5rem;
  border: 1px solid #2c2f33;
  animation: fadeIn 0.5s ease;
}

.lista-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  flex-wrap: wrap;
  gap: 10px;
}

.lista-header h3 { color: white; font-size: 1rem; display: flex; align-items: center; gap: 8px; }
.lista-header h3 i { color: #e63946; }

.input-busca {
  width: auto;
  flex: 1;
  max-width: 200px;
  padding: 8px 12px;
  font-size: 0.85rem;
}

.cliente-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 15px;
  background: #25282c;
  border-radius: 12px;
  margin-bottom: 8px;
  transition: 0.2s;
}
.cliente-item:hover { background: #2c2f33; }

.cliente-info { display: flex; flex-direction: column; gap: 2px; }
.cliente-info strong { color: white; font-size: 0.9rem; }
.cliente-info span   { color: #888; font-size: 0.8rem; }
.cliente-info .tel   { color: #10b981; }

.btn-remover {
  background: transparent;
  border: 1px solid #3e4247;
  color: #888;
  padding: 8px 10px;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.3s;
}
.btn-remover:hover { background: rgba(230, 57, 70, 0.2); color: #e63946; border-color: #e63946; }

.sem-resultado { color: #888; text-align: center; font-size: 0.9rem; padding: 1rem; }

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

@media (max-width: 768px) {
  main { padding-top: 140px; }
  .box-cadastro {
    padding: 2rem 1.5rem;
    border-right: none;
    border-top: 4px solid #e63946;
  }
  .header-content h1 { font-size: 2rem; }
  .lista-header { flex-direction: column; align-items: flex-start; }
  .input-busca { max-width: 100%; width: 100%; }
}
</style>
