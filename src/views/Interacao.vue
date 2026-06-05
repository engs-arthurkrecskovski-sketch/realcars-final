<template>
  <main>
    <div class="interacao-wrapper">

      <!-- Cabeçalho -->
      <div class="header-page">
        <div class="header-left">
          <i class="fas fa-comments header-icon"></i>
          <div>
            <h1>Interação com Cliente</h1>
            <p>Envie mensagens, registre feedbacks e acompanhe o atendimento</p>
          </div>
        </div>
        <div class="status-badge">
          <i class="fas fa-circle"></i> Atendimento Ativo
        </div>
      </div>

      <div class="interacao-grid">

        <!-- Coluna esquerda: selecionar cliente + histórico de mensagens -->
        <div class="coluna-chat">

          <!-- Seletor de cliente -->
          <div class="selector-cliente">
            <label><i class="fas fa-user"></i> Cliente em Atendimento</label>
            <select v-model="clienteSelecionado" @change="trocarCliente">
              <option value="" disabled>Selecione o cliente...</option>
              <option v-for="c in clientes" :key="c.nome" :value="c">
                {{ c.nome }} — {{ c.veiculo }}
              </option>
            </select>
          </div>

          <!-- Área de conversa -->
          <div class="chat-box" ref="chatBox">
            <div v-if="!clienteSelecionado" class="chat-vazio">
              <i class="fas fa-comment-slash"></i>
              <p>Selecione um cliente para iniciar o atendimento</p>
            </div>

            <template v-else>
              <div
                v-for="(msg, i) in mensagensAtivas"
                :key="i"
                class="msg-wrapper"
                :class="msg.tipo"
              >
                <div class="msg-bubble">
                  <span class="msg-autor">{{ msg.tipo === 'oficina' ? 'RealCars' : clienteSelecionado.nome }}</span>
                  <p>{{ msg.texto }}</p>
                  <span class="msg-hora">{{ msg.hora }}</span>
                </div>
                <div class="msg-avatar">
                  <i :class="msg.tipo === 'oficina' ? 'fas fa-tools' : 'fas fa-user'"></i>
                </div>
              </div>

              <div v-if="mensagensAtivas.length === 0" class="chat-vazio">
                <i class="fas fa-paper-plane"></i>
                <p>Nenhuma mensagem ainda. Inicie o atendimento!</p>
              </div>
            </template>
          </div>

          <!-- Campo de envio -->
          <div class="chat-input-area" :class="{ disabled: !clienteSelecionado }">
            <textarea
              v-model="novaMensagem"
              placeholder="Digite uma mensagem para o cliente..."
              :disabled="!clienteSelecionado"
              @keydown.enter.prevent="enviarMensagem"
              rows="2"
            ></textarea>
            <button class="btn-enviar" @click="enviarMensagem" :disabled="!clienteSelecionado || !novaMensagem.trim()">
              <i class="fas fa-paper-plane"></i>
            </button>
          </div>
        </div>

        <!-- Coluna direita: info do cliente + feedback -->
        <div class="coluna-info">

          <!-- Card do cliente -->
          <div class="card-cliente" :class="{ vazio: !clienteSelecionado }">
            <div v-if="!clienteSelecionado" class="card-placeholder">
              <i class="fas fa-user-circle"></i>
              <p>Nenhum cliente selecionado</p>
            </div>
            <div v-else>
              <div class="cliente-avatar">
                <i class="fas fa-user"></i>
              </div>
              <h3>{{ clienteSelecionado.nome }}</h3>
              <p class="veiculo-label"><i class="fas fa-car"></i> {{ clienteSelecionado.veiculo }}</p>
              <p class="telefone-label"><i class="fas fa-phone"></i> {{ clienteSelecionado.telefone }}</p>
              <div class="servico-ativo">
                <span class="badge-servico">{{ clienteSelecionado.servico }}</span>
              </div>
            </div>
          </div>

          <!-- Registro de feedback -->
          <div class="feedback-box">
            <div class="feedback-header">
              <i class="fas fa-star"></i>
              <h3>Registrar Feedback</h3>
            </div>

            <div class="estrelas">
              <span
                v-for="n in 5"
                :key="n"
                class="estrela"
                :class="{ ativa: n <= notaFeedback, hover: n <= hoverNota }"
                @click="notaFeedback = n"
                @mouseenter="hoverNota = n"
                @mouseleave="hoverNota = 0"
              >
                <i class="fas fa-star"></i>
              </span>
            </div>

            <textarea
              v-model="textoFeedback"
              placeholder="Observações sobre o atendimento..."
              rows="3"
              class="textarea-feedback"
            ></textarea>

            <button class="btn-feedback" @click="salvarFeedback" :disabled="!clienteSelecionado || notaFeedback === 0">
              <i class="fas fa-save"></i> Salvar Feedback
            </button>
          </div>

          <!-- Lista de feedbacks salvos -->
          <div class="feedbacks-salvos" v-if="feedbacks.length > 0">
            <h4><i class="fas fa-clipboard-list"></i> Feedbacks Recentes</h4>
            <div v-for="(fb, i) in feedbacks" :key="i" class="feedback-item">
              <div class="fb-topo">
                <strong>{{ fb.cliente }}</strong>
                <div class="fb-estrelas">
                  <i v-for="n in 5" :key="n" class="fas fa-star" :class="{ lit: n <= fb.nota }"></i>
                </div>
              </div>
              <p v-if="fb.texto">{{ fb.texto }}</p>
              <span class="fb-hora">{{ fb.hora }}</span>
            </div>
          </div>

        </div>
      </div>
    </div>

    <!-- Toast de confirmação -->
    <div class="toast" :class="{ show: toastVisivel }">
      <i class="fas fa-check-circle"></i> {{ toastMsg }}
    </div>
  </main>
</template>

<script setup>
import { ref, reactive, computed, nextTick } from 'vue'

const clientes = ref([
  { nome: 'João Silva',       veiculo: 'Honda Civic - PLK9090',   telefone: '(42) 99999-1111', servico: 'Troca de Suspensão' },
  { nome: 'Maria Oliveira',   veiculo: 'Chevrolet Onix - ABC1234', telefone: '(42) 99999-2222', servico: 'Alinhamento' },
  { nome: 'Murilo Grando',    veiculo: 'VW Fusca - AJI6154',       telefone: '(42) 99999-3333', servico: 'Sistema de Freio' },
  { nome: 'Dionatan Inhoato', veiculo: 'BMW X5 - CRFE4587',        telefone: '(42) 99999-4444', servico: 'Revisão Geral' },
  { nome: 'Arthur Luiz',      veiculo: 'Brasilia - AJI154',        telefone: '(42) 99999-5555', servico: 'Revisão' },
])

const clienteSelecionado = ref(null)
const novaMensagem = ref('')
const chatBox = ref(null)

const historicoMensagens = reactive({})

const mensagensAtivas = computed(() => {
  if (!clienteSelecionado.value) return []
  const chave = clienteSelecionado.value.nome
  return historicoMensagens[chave] || []
})

function trocarCliente() {
  const chave = clienteSelecionado.value?.nome
  if (chave && !historicoMensagens[chave]) {
    historicoMensagens[chave] = [
      {
        tipo: 'oficina',
        texto: `Olá, ${clienteSelecionado.value.nome}! Seu veículo está em análise. Entraremos em contato em breve.`,
        hora: horaAtual(),
      }
    ]
  }
  nextTick(rolarParaBaixo)
}

function enviarMensagem() {
  if (!clienteSelecionado.value || !novaMensagem.value.trim()) return
  const chave = clienteSelecionado.value.nome
  if (!historicoMensagens[chave]) historicoMensagens[chave] = []
  historicoMensagens[chave].push({
    tipo: 'oficina',
    texto: novaMensagem.value.trim(),
    hora: horaAtual(),
  })
  novaMensagem.value = ''
  nextTick(rolarParaBaixo)
}

function rolarParaBaixo() {
  if (chatBox.value) {
    chatBox.value.scrollTop = chatBox.value.scrollHeight
  }
}

const notaFeedback = ref(0)
const hoverNota = ref(0)
const textoFeedback = ref('')
const feedbacks = ref([])

const toastVisivel = ref(false)
const toastMsg = ref('')

function salvarFeedback() {
  if (!clienteSelecionado.value || notaFeedback.value === 0) return
  feedbacks.value.unshift({
    cliente: clienteSelecionado.value.nome,
    nota: notaFeedback.value,
    texto: textoFeedback.value.trim(),
    hora: horaAtual(),
  })
  notaFeedback.value = 0
  textoFeedback.value = ''
  mostrarToast('Feedback salvo com sucesso!')
}

function mostrarToast(msg) {
  toastMsg.value = msg
  toastVisivel.value = true
  setTimeout(() => { toastVisivel.value = false }, 3000)
}

function horaAtual() {
  return new Date().toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' })
}
</script>

<style scoped>
main {
  padding: 2.5rem;
  min-height: 100vh;
}

.interacao-wrapper { max-width: 1400px; margin: 0 auto; }

/* Header */
.header-page {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 1.2rem;
}

.header-icon {
  font-size: 2.4rem;
  color: #e63946;
  filter: drop-shadow(0 0 12px rgba(230, 57, 70, 0.4));
}

.header-left h1 {
  font-family: 'Chakra Petch', sans-serif;
  font-size: 2rem;
  color: white;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.header-left p { color: #888; font-size: 0.9rem; margin-top: 4px; }

.status-badge {
  background: rgba(16, 185, 129, 0.12);
  color: #10b981;
  border: 1px solid rgba(16, 185, 129, 0.3);
  padding: 8px 18px;
  border-radius: 50px;
  font-size: 0.82rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 8px;
}
.status-badge i { font-size: 0.5rem; animation: piscar 1.5s infinite; }

@keyframes piscar {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.2; }
}

/* Grid principal */
.interacao-grid {
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 1.5rem;
  animation: entrar 0.7s ease;
}

@keyframes entrar {
  from { opacity: 0; transform: translateY(30px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Coluna chat */
.coluna-chat {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.selector-cliente label {
  display: block;
  color: #aaa;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 8px;
  font-weight: 600;
}
.selector-cliente label i { color: #e63946; margin-right: 6px; }

.selector-cliente select {
  width: 100%;
  padding: 13px 16px;
  background: #1c1e21;
  border: 1px solid #3e4247;
  border-radius: 12px;
  color: white;
  font-size: 0.95rem;
  outline: none;
  transition: 0.3s;
}
.selector-cliente select:focus { border-color: #e63946; }
.selector-cliente select option { background: #1c1e21; }

/* Chat box */
.chat-box {
  background: #1c1e21;
  border-radius: 16px;
  border: 1px solid #2c2f33;
  min-height: 420px;
  max-height: 420px;
  overflow-y: auto;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  scroll-behavior: smooth;
}

.chat-box::-webkit-scrollbar { width: 5px; }
.chat-box::-webkit-scrollbar-thumb { background: #3e4247; border-radius: 10px; }

.chat-vazio {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: #444;
  font-size: 0.9rem;
}
.chat-vazio i { font-size: 2.5rem; }

/* Mensagens */
.msg-wrapper {
  display: flex;
  align-items: flex-end;
  gap: 10px;
}

.msg-wrapper.oficina { flex-direction: row-reverse; }

.msg-avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: #2c2f33;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.85rem;
  flex-shrink: 0;
  color: #888;
}

.msg-wrapper.oficina .msg-avatar {
  background: rgba(230, 57, 70, 0.2);
  color: #e63946;
}

.msg-bubble {
  max-width: 70%;
  background: #25282c;
  border-radius: 16px 16px 16px 4px;
  padding: 12px 16px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.msg-wrapper.oficina .msg-bubble {
  background: rgba(230, 57, 70, 0.15);
  border-radius: 16px 16px 4px 16px;
  border: 1px solid rgba(230, 57, 70, 0.2);
}

.msg-autor {
  font-size: 0.7rem;
  font-weight: 700;
  color: #e63946;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.msg-bubble p {
  color: #e0e0e0;
  font-size: 0.9rem;
  line-height: 1.5;
}

.msg-hora {
  font-size: 0.7rem;
  color: #666;
  align-self: flex-end;
}

/* Input de mensagem */
.chat-input-area {
  display: flex;
  gap: 10px;
  align-items: flex-end;
  background: #1c1e21;
  border: 1px solid #3e4247;
  border-radius: 16px;
  padding: 12px;
  transition: 0.3s;
}

.chat-input-area:not(.disabled):focus-within {
  border-color: #e63946;
}

.chat-input-area.disabled { opacity: 0.4; }

.chat-input-area textarea {
  flex: 1;
  background: transparent;
  border: none;
  color: white;
  font-size: 0.92rem;
  resize: none;
  outline: none;
  font-family: 'Inter', sans-serif;
  line-height: 1.5;
}

.btn-enviar {
  width: 42px;
  height: 42px;
  border-radius: 10px;
  background: #e63946;
  border: none;
  color: white;
  font-size: 1rem;
  cursor: pointer;
  flex-shrink: 0;
  transition: 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
}
.btn-enviar:hover:not(:disabled) { background: #c31520; transform: scale(1.05); }
.btn-enviar:disabled { opacity: 0.4; cursor: default; }

/* Coluna info */
.coluna-info {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

/* Card cliente */
.card-cliente {
  background: #1c1e21;
  border-radius: 16px;
  border: 1px solid #2c2f33;
  padding: 1.8rem;
  text-align: center;
  transition: 0.3s;
}

.card-cliente.vazio { opacity: 0.5; }

.card-placeholder {
  color: #444;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}
.card-placeholder i { font-size: 3rem; }

.cliente-avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: rgba(230, 57, 70, 0.15);
  border: 2px solid rgba(230, 57, 70, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.6rem;
  color: #e63946;
  margin: 0 auto 1rem;
}

.card-cliente h3 {
  color: white;
  font-size: 1.2rem;
  font-family: 'Chakra Petch', sans-serif;
  margin-bottom: 0.5rem;
}

.veiculo-label, .telefone-label {
  color: #888;
  font-size: 0.85rem;
  margin-bottom: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.servico-ativo { margin-top: 1rem; }

.badge-servico {
  background: rgba(230, 57, 70, 0.15);
  color: #e63946;
  border: 1px solid rgba(230, 57, 70, 0.3);
  padding: 6px 14px;
  border-radius: 50px;
  font-size: 0.78rem;
  font-weight: 600;
}

/* Feedback */
.feedback-box {
  background: #1c1e21;
  border-radius: 16px;
  border: 1px solid #2c2f33;
  padding: 1.5rem;
}

.feedback-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 1.2rem;
  color: #f59e0b;
}
.feedback-header h3 { color: white; font-size: 0.95rem; }

.estrelas {
  display: flex;
  gap: 8px;
  margin-bottom: 1rem;
}

.estrela {
  font-size: 1.4rem;
  color: #3e4247;
  cursor: pointer;
  transition: 0.2s;
}
.estrela.ativa, .estrela.hover { color: #f59e0b; transform: scale(1.15); }

.textarea-feedback {
  width: 100%;
  background: #25282c;
  border: 1px solid #3e4247;
  border-radius: 10px;
  color: white;
  font-family: 'Inter', sans-serif;
  font-size: 0.88rem;
  padding: 12px;
  outline: none;
  resize: none;
  transition: 0.3s;
  margin-bottom: 1rem;
}
.textarea-feedback:focus { border-color: #e63946; }

.btn-feedback {
  width: 100%;
  padding: 12px;
  background: linear-gradient(135deg, #e63946, #c31520);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: 0.3s;
}
.btn-feedback:hover:not(:disabled) { filter: brightness(1.1); transform: translateY(-2px); }
.btn-feedback:disabled { opacity: 0.4; cursor: default; }

/* Feedbacks salvos */
.feedbacks-salvos {
  background: #1c1e21;
  border-radius: 16px;
  border: 1px solid #2c2f33;
  padding: 1.2rem;
}

.feedbacks-salvos h4 {
  color: #aaa;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 8px;
}
.feedbacks-salvos h4 i { color: #e63946; }

.feedback-item {
  padding: 12px;
  background: #25282c;
  border-radius: 10px;
  margin-bottom: 8px;
}

.fb-topo {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}

.fb-topo strong { color: white; font-size: 0.85rem; }

.fb-estrelas { display: flex; gap: 3px; }
.fb-estrelas i { font-size: 0.7rem; color: #3e4247; }
.fb-estrelas i.lit { color: #f59e0b; }

.feedback-item p { color: #aaa; font-size: 0.82rem; margin-bottom: 6px; }

.fb-hora { color: #555; font-size: 0.72rem; }

/* Toast */
.toast {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  background: #10b981;
  color: white;
  padding: 14px 20px;
  border-radius: 12px;
  font-size: 0.9rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 10px;
  transform: translateY(100px);
  opacity: 0;
  transition: all 0.4s cubic-bezier(0.22, 1, 0.36, 1);
  z-index: 9999;
  box-shadow: 0 10px 30px rgba(16, 185, 129, 0.3);
}
.toast.show { transform: translateY(0); opacity: 1; }

/* Responsivo */
@media (max-width: 1100px) {
  .interacao-grid { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  main { padding: 1.2rem; padding-top: 140px; }
  .header-left h1 { font-size: 1.5rem; }
  .chat-box { min-height: 300px; max-height: 300px; }
}
</style>
