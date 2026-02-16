<script setup>
import { ref } from 'vue'

const seccion = ref(1)
const resultado = ref('')

// Inputs
const a = ref(0)
const b = ref(0)
const inicio = ref(1)
const fin = ref(5)
const x = ref(2)
const listaTexto = ref('1,2,3,4,5')

// 2.7 Lazy
let gen = null

// 2.1 Tipos de datos (inmutabilidad)
const demoTipos = () => {
  const persona = Object.freeze({ nombre: 'Ana', edad: 20 })
  const nuevaPersona = { ...persona, edad: 21 }

  resultado.value = JSON.stringify({ persona, nuevaPersona }, null, 2)
}

// 2.2 Funciones puras
const suma = (a, b) => a + b
const demoFunciones = () => {
  resultado.value = `Resultado: ${suma(a.value, b.value)}`
}

// 2.3 Intervalos
const rango = (i, f) =>
  Array.from({ length: f - i + 1 }, (_, idx) => i + idx)

const demoIntervalos = () => {
  resultado.value = JSON.stringify(rango(inicio.value, fin.value))
}

// 2.4 Operadores (composición)
const doble = x => x * 2
const cuadrado = x => x * x


const compose = (f, g) => v => f(g(v))



const demoOperadores = () => {
  const fn = compose(cuadrado, doble)
  resultado.value = `Resultado: ${fn(x.value)}`
}

// 2.5 Listas
const demoListas = () => {
  const nums = listaTexto.value.split(',').map(n => parseInt(n.trim()))
  const pares = nums.filter(n => n % 2 === 0)
  const cuadrados = nums.map(n => n * n)
  const sumaTotal = nums.reduce((acc, n) => acc + n, 0)

  resultado.value = JSON.stringify({ nums, pares, cuadrados, sumaTotal }, null, 2)
}

// 2.6 Árboles
const arbol = {
  valor: 1,
  izq: { valor: 2, izq: { valor: 4 }, der: { valor: 5 } },
  der: { valor: 3 }
}

const recorridoPreorden = n =>
  n ? [n.valor, ...recorridoPreorden(n.izq), ...recorridoPreorden(n.der)] : []

const recorridoInorden = n =>
  n ? [...recorridoInorden(n.izq), n.valor, ...recorridoInorden(n.der)] : []

const recorridoPostorden = n =>
  n ? [...recorridoPostorden(n.izq), ...recorridoPostorden(n.der), n.valor] : []

const tipoRecorrido = ref('preorden')

const menuItems = [
  'Tipos de datos',
  'Funciones',
  'Intervalos',
  'Operadores',
  'Listas',
  'Árboles',
  'Lazy'
]

const demoArboles = () => {
  const recorridos = {
    preorden: recorridoPreorden(arbol),
    inorden: recorridoInorden(arbol),
    postorden: recorridoPostorden(arbol)
  }
  resultado.value = JSON.stringify(recorridos[tipoRecorrido.value])
}

// 2.7 Evaluación perezosa
const demoLazy = () => {
  if (!gen) {
    gen = (function* () {
      let i = 1
      while (true) yield i++
    })()
  }
  resultado.value = `Siguiente valor: ${gen.next().value}`
}
</script>

<template>
  <div class="app">
    <div class="header">
      <div class="header-content">
        <h1 class="title">Programación Funcional</h1>
        <p class="subtitle">Conceptos fundamentales y demostraciones interactivas</p>
      </div>
    </div>

    <div class="container">
      <div class="menu">
        <button 
          v-for="(item, idx) in menuItems" 
          :key="idx"
          :class="{ active: seccion === idx + 1 }"
          @click="seccion = idx + 1"
          class="menu-btn"
        >
          {{ item }}
        </button>
      </div>

        <div v-if="seccion === 1" class="card">
        <div class="card-header">
          <h2>Tipos de Datos (Inmutabilidad)</h2>
          <p class="description">Exploramos cómo mantener la inmutabilidad en objetos usando Object.freeze y spread operator</p>
        </div>
        <div class="card-content">
          <button @click="demoTipos" class="btn-primary">Ejecutar Demo</button>
        </div>
      </div>

      <div v-if="seccion === 2" class="card">
        <div class="card-header">
          <h2>Funciones Puras</h2>
          <p class="description">Las funciones puras producen el mismo resultado con los mismos argumentos, sin efectos secundarios</p>
        </div>
        <div class="card-content">
          <div class="input-group">
            <label>Valor A:</label>
            <input v-model.number="a" type="number" class="input-field" />
          </div>
          <div class="input-group">
            <label>Valor B:</label>
            <input v-model.number="b" type="number" class="input-field" />
          </div>
          <button @click="demoFunciones" class="btn-primary">Sumar</button>
        </div>
      </div>

      <div v-if="seccion === 3" class="card">
        <div class="card-header">
          <h2>Intervalos</h2>
          <p class="description">Generamos arrays de números dentro de un rango especificado</p>
        </div>
        <div class="card-content">
          <div class="input-group">
            <label>Inicio:</label>
            <input v-model.number="inicio" type="number" class="input-field" />
          </div>
          <div class="input-group">
            <label>Fin:</label>
            <input v-model.number="fin" type="number" class="input-field" />
          </div>
          <button @click="demoIntervalos" class="btn-primary">Generar</button>
        </div>
      </div>

      <div v-if="seccion === 4" class="card">
        <div class="card-header">
          <h2>Operadores (Composición)</h2>
          <p class="description">Combinamos funciones pequeñas para crear funciones más complejas</p>
        </div>
        <div class="card-content">
          <div class="input-group">
            <label>Número:</label>
            <input v-model.number="x" type="number" class="input-field" />
          </div>
          <p class="formula">f(x) = (x × 2)² </p>
          <button @click="demoOperadores" class="btn-primary">Aplicar</button>
        </div>
      </div>

      <div v-if="seccion === 5" class="card">
        <div class="card-header">
          <h2>Listas</h2>
          <p class="description">Procesamos listas con map, filter y reduce</p>
        </div>
        <div class="card-content">
          <div class="input-group">
            <label>Números (separados por comas):</label>
            <input v-model="listaTexto" type="text" class="input-field" placeholder="1,2,3,4,5" />
          </div>
          <button @click="demoListas" class="btn-primary">Procesar</button>
        </div>
      </div>>

      <div v-if="seccion === 6" class="card">
        <div class="card-header">
          <h2>Árboles Binarios</h2>
          <p class="description">Diferentes formas de recorrer un árbol binario</p>
        </div>
        <div class="card-content">
          <div class="tree-controls">
            <label class="radio-label">
              <input type="radio" v-model="tipoRecorrido" value="preorden" />
              <span>Preorden (Raíz → Izq → Der)</span>
            </label>
            <label class="radio-label">
              <input type="radio" v-model="tipoRecorrido" value="inorden" />
              <span>Inorden (Izq → Raíz → Der)</span>
            </label>
            <label class="radio-label">
              <input type="radio" v-model="tipoRecorrido" value="postorden" />
              <span>Postorden (Izq → Der → Raíz)</span>
            </label>
          </div>
          <div class="tree-visual">
            <svg viewBox="0 0 400 300" class="tree-svg">
              <!-- Líneas -->
              <line x1="200" y1="40" x2="120" y2="100" stroke="#9333ea" stroke-width="3" />
              <line x1="200" y1="40" x2="280" y2="100" stroke="#9333ea" stroke-width="3" />
              <line x1="120" y1="100" x2="60" y2="160" stroke="#9333ea" stroke-width="3" />
              <line x1="120" y1="100" x2="180" y2="160" stroke="#9333ea" stroke-width="3" />
              
              <!-- Nodos -->
              <circle cx="200" cy="40" r="22" class="node node-root" />
              <text x="200" y="48" text-anchor="middle" class="node-text">1</text>
              
              <circle cx="120" cy="100" r="22" class="node node-left" />
              <text x="120" y="108" text-anchor="middle" class="node-text">2</text>
              
              <circle cx="280" cy="100" r="22" class="node node-right" />
              <text x="280" y="108" text-anchor="middle" class="node-text">3</text>
              
              <circle cx="60" cy="160" r="22" class="node node-left" />
              <text x="60" y="168" text-anchor="middle" class="node-text">4</text>
              
              <circle cx="180" cy="160" r="22" class="node node-left" />
              <text x="180" y="168" text-anchor="middle" class="node-text">5</text>
            </svg>
          </div>
          <button @click="demoArboles" class="btn-primary">Recorrer árbol</button>
        </div>
      </div>

      <div v-if="seccion === 7" class="card">
        <div class="card-header">
          <h2>Evaluación Perezosa (Lazy)</h2>
          <p class="description">Los generadores producen valores bajo demanda, sin calcular todo de antemano</p>
        </div>
        <div class="card-content">
          <button @click="demoLazy" class="btn-primary">Obtener Siguiente Valor</button>
        </div>
      </div>

      <div class="output-section">
        <div class="output-header">
          <h3>Resultado:</h3>
        </div>
        <pre class="output">{{ resultado }}</pre>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.app {
  background: linear-gradient(135deg, #f5f3ff 0%, #f0f9ff 100%);
  height: 100%;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}

.header {
  background: linear-gradient(135deg, #7c3aed 0%, #6366f1 100%);
  color: white;
  padding: 40px 20px 30px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(124, 58, 237, 0.2);
  flex-shrink: 0;
}

.header-content {
  max-width: 1000px;
  margin: 0 auto;
}

.title {
  font-size: 2.8rem;
  font-weight: 800;
  margin: 0 0 10px 0;
  letter-spacing: -1px;
}

.subtitle {
  font-size: 1rem;
  opacity: 0.95;
  margin: 0;
  font-weight: 300;
}

.container {
  width: 100%;
  max-width: 1200px;
  margin: -20px auto 0;
  padding: 0 20px 40px 20px;
  position: relative;
  z-index: 1;
  flex: 1;
}

.menu {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 30px;
  background: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  justify-content: center;
}

.menu-btn {
  padding: 12px 20px;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  background: white;
  color: #4b5563;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

.menu-btn:hover {
  border-color: #7c3aed;
  color: #7c3aed;
  transform: translateY(-2px);
}

.menu-btn.active {
  background: linear-gradient(135deg, #7c3aed 0%, #6366f1 100%);
  color: white;
  border-color: transparent;
  box-shadow: 0 4px 15px rgba(124, 58, 237, 0.3);
}

.card {
  background: white;
  border: none;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border-radius: 12px;
  margin-bottom: 24px;
  overflow: hidden;
  transition: all 0.3s ease;
}

.card:hover {
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
  transform: translateY(-2px);
}

.card-header {
  padding: 24px 24px 12px 24px;
  border-bottom: 1px solid #f0f0f0;
}

.card-header h2 {
  font-size: 1.8rem;
  margin: 0 0 8px 0;
  color: #1f2937;
  font-weight: 700;
}

.description {
  color: #6b7280;
  font-size: 0.95rem;
  margin: 0;
  line-height: 1.5;
}

.card-content {
  padding: 24px;
}

.input-group {
  margin-bottom: 16px;
}

.input-group label {
  display: block;
  margin-bottom: 8px;
  color: #374151;
  font-weight: 600;
  font-size: 0.9rem;
}

.input-field {
  width: 100%;
  padding: 10px 14px;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  font-size: 1rem;
  transition: all 0.3s ease;
  font-family: inherit;
}

.input-field:focus {
  outline: none;
  border-color: #7c3aed;
  box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.1);
}

.btn-primary {
  display: inline-block;
  padding: 12px 28px;
  background: linear-gradient(135deg, #7c3aed 0%, #6366f1 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(124, 58, 237, 0.3);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(124, 58, 237, 0.4);
}

.btn-primary:active {
  transform: translateY(0);
}

.formula {
  color: #6b7280;
  font-size: 1.1rem;
  margin: 16px 0;
  padding: 12px;
  background: #f9fafb;
  border-radius: 6px;
  text-align: center;
  font-family: 'Monaco', 'Courier New', monospace;
  font-weight: 500;
}

.tree-controls {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 20px;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  color: #374151;
  font-weight: 500;
  transition: all 0.2s ease;
}

.radio-label input[type="radio"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.radio-label:hover {
  color: #7c3aed;
}

.tree-visual {
  margin: 24px 0;
  display: flex;
  justify-content: center;
  width: 100%;
}

.tree-svg {
  width: 100%;
  max-width: 400px;
  height: 320px;
  background: linear-gradient(135deg, #f8f7ff 0%, #f0f9ff 100%);
  border-radius: 12px;
  border: 2px solid #e9d5ff;
  box-shadow: 0 4px 15px rgba(124, 58, 237, 0.1);
}

.node {
  cursor: pointer;
  transition: all 0.3s ease;
}

.node-root {
  fill: #7c3aed;
}

.node-left {
  fill: #6366f1;
}

.node-right {
  fill: #9333ea;
}

.node:hover {
  filter: drop-shadow(0 0 12px rgba(124, 58, 237, 0.6)) brightness(1.1);
}

.node-text {
  fill: white;
  font-size: 18px;
  font-weight: bold;
  pointer-events: none;
}

.output-section {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  overflow: hidden;
}

.output-header {
  padding: 20px 24px;
  background: linear-gradient(135deg, #7c3aed 0%, #6366f1 100%);
  color: white;
  border-bottom: 1px solid #6366f1;
}

.output-header h3 {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 700;
}

.output {
  background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
  color: #e0e7ff;
  padding: 24px;
  border-radius: 0;
  white-space: pre-wrap;
  font-family: 'Courier New', monospace;
  font-size: 0.95rem;
  line-height: 1.6;
  min-height: 150px;
  overflow-x: auto;
}

@media (max-width: 768px) {
  .title {
    font-size: 2.2rem;
  }

  .subtitle {
    font-size: 1rem;
  }

  .menu {
    gap: 8px;
  }

  .menu-btn {
    padding: 10px 16px;
    font-size: 0.85rem;
  }

  .card-header h2 {
    font-size: 1.4rem;
  }

  .tree-controls {
    flex-direction: column;
  }
}
</style>
