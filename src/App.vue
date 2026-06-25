<template>
  <div class="container">
    <img
      src="/Logo.jpg"
      alt="Logo Mambas"
      style="height: 85px; width: auto; margin: 0 auto 15px; display: block"
    />
    <h1>🏆 Quiniela Mundial 2026 🏆</h1>

    <!-- PANTALLA 1: INICIO DE SESIÓN / REGISTRO -->
    <div v-if="!user" class="login-box">
      <h2>{{ isLogin ? 'Iniciar Sesión' : 'Registrarse como Jugador' }}</h2>

      <!-- CAMPO EXTRA: Solo se pide al registrarse -->
      <input
        v-if="!isLogin"
        v-model="nombreReg"
        type="text"
        placeholder="Tu nombre o apodo (Ej. Carlos)"
      />

      <!-- selector de categoría agregado -->
      <select
        v-if="!isLogin"
        v-model="categoriaReg"
        style="
          padding: 10px;
          font-size: 15px;
          border-radius: 5px;
          border: 1px solid #ccc;
          background: white;
          width: 100%;
          margin-bottom: 5px;
        "
      >
        <option value="Adulto">👨‍💼 Adulto (Liga Mayor)</option>
        <option value="Hijo">👶 Hijo / Junior (Liga Infantil)</option>
      </select>

      <input v-model="email" type="email" placeholder="Correo electrónico" />
      <input v-model="password" type="password" placeholder="Contraseña" />

      <button @click="handleAuth">
        {{ isLogin ? 'Entrar a la Quiniela' : 'Crear mi Cuenta' }}
      </button>

      <p class="toggle-text" @click="isLogin = !isLogin">
        {{
          isLogin
            ? '¿Eres nuevo? Regístrate aquí'
            : '¿Ya tienes cuenta? Inicia sesión'
        }}
      </p>

      <p v-if="message" class="message" :class="{ error: isError }">
        {{ message }}
      </p>
    </div>

    <!-- PANTALLA 2: DASHBOARD -->
    <div v-else class="dashboard-box">
      <!-- LOGO OFICIAL DEL EQUIPO -->

      <div class="header-dashboard">
        <div>
          <h3>👋 ¡Hola, {{ miNombreVisual }}!</h3>
          <span
            @click="mostrarCambioPass = !mostrarCambioPass"
            style="
              font-size: 12px;
              color: #1565c0;
              cursor: pointer;
              text-decoration: underline;
              display: block;
              margin-top: -5px;
              margin-bottom: 10px;
            "
          >
            🔒
            {{
              mostrarCambioPass ? 'Cancelar cambio' : 'Cambiar mi contraseña'
            }}
          </span>

          <div
            v-if="mostrarCambioPass"
            style="
              background: #f5f5f5;
              padding: 10px;
              border-radius: 5px;
              margin-bottom: 15px;
              border: 1px solid #ddd;
              max-width: 250px;
            "
          >
            <input
              v-model="nuevaPasswordUser"
              type="password"
              placeholder="Nueva contraseña (mín. 6 letras)"
              style="
                padding: 6px;
                width: 90%;
                font-size: 13px;
                margin-bottom: 8px;
                border-radius: 4px;
                border: 1px solid #ccc;
              "
            />
            <button
              @click="cambiarContrasenaPropia"
              style="
                background-color: #2e7d32;
                color: white;
                padding: 6px 12px;
                font-size: 12px;
                border: none;
                border-radius: 4px;
                cursor: pointer;
              "
            >
              💾 Guardar Nueva
            </button>
          </div>
          <button
            v-if="user.email === 'ludylima2004@gmail.com'"
            class="btn-admin-toggle"
            @click="modoAdmin = !modoAdmin"
          >
            {{ modoAdmin ? '👁️ Ver como Jugador' : '⚙️ Modo Administrador' }}
          </button>
        </div>
        <button class="btn-logout" @click="handleLogout">Cerrar Sesión</button>
      </div>

      <!-- PANEL DE ADMINISTRADOR -->
      <div v-if="esAdmin" class="panel-administrador">
        <h3>🛠️ Gestión de Partidos (Modo Admin)</h3>

        <div
          v-for="partido in partidos"
          :key="partido.id"
          class="fila-admin-partido"
        >
          <div class="info-fase">
            <small
              ><strong>{{ partido.fase }}</strong> - Grupo
              {{ partido.grupo }}</small
            >
          </div>

          <!-- Si es fase final, permitimos que cambies los nombres de los equipos -->
          <div class="bloque-equipos">
            <input
              v-if="partido.fase !== 'Fase de Grupos'"
              v-model="partido.equipo_a"
              class="input-editable-equipo"
            />
            <span v-else>{{ partido.equipo_a }}</span>

            <span class="vs"> VS </span>

            <input
              v-if="partido.fase !== 'Fase de Grupos'"
              v-model="partido.equipo_b"
              class="input-editable-equipo"
            />
            <span v-else>{{ partido.equipo_b }}</span>
          </div>

          <!-- Controles de Estado y Marcadores oficiales -->
          <div class="controles-estado">
            <select v-model="partido.estado" class="selector-estado">
              <option value="pendiente">⏳ Pendiente (Abierto)</option>
              <option value="en_progreso">🚫 En Progreso (Bloqueado)</option>
              <option value="finalizado">✅ Finalizado (Calcular)</option>
            </select>

            <!-- Los marcadores solo se habilitan si el partido se va a finalizar -->
            <input
              type="number"
              v-model="adminResultados[partido.id + '_a']"
              :disabled="partido.estado !== 'finalizado'"
              placeholder="Goles A"
            />
            <input
              type="number"
              v-model="adminResultados[partido.id + '_b']"
              :disabled="partido.estado !== 'finalizado'"
              placeholder="Goles B"
            />

            <button
              @click="guardarCambiosAdmin(partido)"
              class="btn-guardar-admin"
            >
              💾 Actualizar
            </button>
          </div>
        </div>
      </div>

      <!-- CONTENIDO PRINCIPAL -->
      <div
        class="main-content"
        v-if="!modoAdmin || user.email !== 'ludylima2004@gmail.com'"
      >
        <!-- TABLA DE POSICIONES CON NOMBRES AMIGABLES -->
        <div class="card-quiniela">
          <h2>📊 Tabla de Posiciones</h2>

          <!-- Botones de Pestañas Paralelas -->
          <div class="tabs-categorias">
            <button
              :class="{ active: categoriaFiltro === 'Adulto' }"
              @click="categoriaFiltro = 'Adulto'"
            >
              👨‍💼 Adultos
            </button>
            <button
              :class="{ active: categoriaFiltro === 'Hijo' }"
              @click="categoriaFiltro = 'Hijo'"
            >
              👶 Juniors (Hijos)
            </button>
          </div>

          <!-- Renderizado de la tabla según la pestaña activa -->
          <table class="tabla-datos">
            <thead>
              <tr>
                <th>Pos</th>
                <th>Participante</th>
                <th>🎯 Exactos</th>
                <th>Pts</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(jugador, index) in categoriaFiltro === 'Adulto'
                  ? tablaAdultos
                  : tablaJuniors"
                :key="jugador.uid"
              >
                <td>{{ index + 1 }}°</td>
                <td>{{ jugador.nombre }}</td>
                <td>{{ jugador.exactos }}</td>
                <td>
                  <strong>{{ jugador.puntos }}</strong>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div
          v-if="miNombreVisual"
          class="historial-container"
          style="margin-top: 30px; padding: 20px; border-top: 2px solid #ddd"
        >
          <h2 style="color: #2c3e50; text-align: center">
            🔎 Historial de Pronósticos de la Comunidad
          </h2>
          <div
            class="tabs-categorias"
            style="
              margin-bottom: 20px;
              max-width: 450px;
              margin-left: auto;
              margin-right: auto;
            "
          >
            <button
              :class="{ active: filtroHistorialEstado === 'activos' }"
              @click="
                filtroHistorialEstado = 'activos';
                idPartidoSeleccionado = '';
                pronosticosCargados = [];
                errorPronosticos = '';
              "
            >
              ⏳ Juegos Activos / En Progreso
            </button>
            <button
              :class="{ active: filtroHistorialEstado === 'finalizados' }"
              @click="
                filtroHistorialEstado = 'finalizados';
                idPartidoSeleccionado = '';
                pronosticosCargados = [];
                errorPronosticos = '';
              "
            >
              ✅ Resultados Finales
            </button>
          </div>

          <div style="margin-bottom: 20px; text-align: center">
            <label style="color: #333333; font-weight: bold; margin-right: 10px"
              >Selecciona un partido:</label
            >
            <select
              @change="cargarPronosticosComunidad($event.target.value)"
              style="
                padding: 8px;
                border-radius: 5px;
                border: 1px solid #ccc;
                background-color: #fff;
                color: #333;
              "
            >
              <option value="">-- Elige un partido para auditar --</option>
              <option
                v-for="partido in partidosHistorialFiltrados"
                :key="partido.id"
                :value="partido.id"
              >
                {{ partido.equipo_a }} vs {{ partido.equipo_b }}
              </option>
            </select>
          </div>

          <div v-if="idPartidoSeleccionado && !errorPronosticos">
            <div
              style="
                display: flex;
                justify-content: center;
                gap: 10px;
                margin-bottom: 20px;
              "
            >
              <button
                :style="{
                  backgroundColor:
                    categoriaFiltroHistorial === 'Adulto'
                      ? '#ff9800'
                      : '#e0e0e0',
                  color:
                    categoriaFiltroHistorial === 'Adulto' ? '#fff' : '#333',
                  padding: '10px 20px',
                  border: 'none',
                  borderRadius: '5px',
                  cursor: 'pointer',
                  fontWeight: 'bold',
                }"
                @click="categoriaFiltroHistorial = 'Adulto'"
              >
                👨‍💼 Adultos (Q100)
              </button>
              <button
                :style="{
                  backgroundColor:
                    categoriaFiltroHistorial === 'Hijo' ? '#ff9800' : '#e0e0e0',
                  color: categoriaFiltroHistorial === 'Hijo' ? '#fff' : '#333',
                  padding: '10px 20px',
                  border: 'none',
                  borderRadius: '5px',
                  cursor: 'pointer',
                  fontWeight: 'bold',
                }"
                @click="categoriaFiltroHistorial = 'Hijo'"
              >
                ⚽ Juniors (Q50)
              </button>
            </div>

            <p
              v-if="cargandoPronosticos"
              style="color: #666; text-align: center"
            >
              Cargando pronósticos...
            </p>

            <table
              v-else-if="pronosticosFiltrados.length > 0"
              style="
                width: 100%;
                max-width: 500px;
                margin: 0 auto;
                color: #333;
                border-collapse: collapse;
                text-align: left;
              "
            >
              <thead>
                <tr style="border-bottom: 2px solid #2c3e50; color: #2c3e50">
                  <th style="padding: 10px; font-weight: bold">Participante</th>
                  <th
                    style="padding: 10px; text-align: center; font-weight: bold"
                  >
                    Pronóstico
                  </th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="(item, index) in pronosticosFiltrados"
                  :key="index"
                  style="border-bottom: 1px solid #eee"
                >
                  <td style="padding: 10px; color: #555">
                    {{ item.usuario_nombre }}
                  </td>
                  <td
                    style="
                      padding: 10px;
                      text-align: center;
                      font-weight: bold;
                      color: #2e7d32;
                    "
                  >
                    {{ item.prediccion_local }} -
                    {{ item.prediccion_visitante }}
                  </td>
                </tr>
              </tbody>
            </table>

            <p
              v-else
              style="color: #777; text-align: center; font-style: italic"
            >
              Nadie en esta categoría ha ingresado pronósticos aún.
            </p>
          </div>

          <div
            v-if="errorPronosticos"
            style="
              margin-top: 15px;
              padding: 12px;
              background-color: #fff3cd;
              color: #856404;
              border: 1px solid #ffeeba;
              border-radius: 6px;
              text-align: center;
              font-weight: 500;
              font-size: 14px;
            "
          >
            {{ errorPronosticos }}
          </div>
        </div>

        <!-- PRONÓSTICOS DEL JUGADOR -->
        <div class="card shadow">
          <h4>⚽ Mis Pronósticos</h4>
          <p class="subtitle">
            Ingresa tus marcadores antes de que cierren los juegos:
          </p>
          <div class="tabs-categorias" style="margin-bottom: 15px">
            <button
              :class="{ active: filtroEstado === 'activos' }"
              @click="filtroEstado = 'activos'"
            >
              ⚽ Juegos Activos
            </button>
            <button
              :class="{ active: filtroEstado === 'finalizados' }"
              @click="filtroEstado = 'finalizados'"
            >
              ✅ Resultados Finales
            </button>
          </div>
          <div v-if="partidos.length === 0" class="loading">
            Cargando partidos...
          </div>

          <div v-else class="partidos-list">
            <div
              v-if="partidosFiltrados.length === 0"
              style="
                text-align: center;
                color: #777;
                font-style: italic;
                padding: 20px;
              "
            >
              No tienes partidos disponibles en esta sección por el momento.
            </div>

            <div
              v-else
              v-for="partido in partidosFiltrados"
              :key="partido.id"
              class="partido-item"
            >
              <div class="partido-info">
                <span>📅 {{ partido.fecha }}</span> —
                <strong>{{ partido.grupo }}</strong>
                <span
                  v-if="partido.estado === 'finalizado'"
                  class="badge-finalizado"
                >
                  📝 Real: {{ partido.goles_a }} - {{ partido.goles_b }}
                </span>
              </div>

              <div class="partido-equipos">
                <span class="equipo text-left">{{ partido.equipo_a }}</span>
                <input
                  v-if="pronosticosInput[partido.id]"
                  v-model="pronosticosInput[partido.id].goles_a"
                  type="number"
                  min="0"
                  class="input-goles"
                  :disabled="partido.estado !== 'pendiente'"
                />
                <span class="vs">vs</span>
                <input
                  v-if="pronosticosInput[partido.id]"
                  v-model="pronosticosInput[partido.id].goles_b"
                  type="number"
                  min="0"
                  class="input-goles"
                  :disabled="partido.estado !== 'pendiente'"
                />
                <span class="equipo text-right">{{ partido.equipo_b }}</span>
              </div>

              <div class="partido-acciones">
                <button
                  class="btn-guardar"
                  @click="guardarMarcador(partido.id)"
                  :disabled="partido.estado !== 'pendiente'"
                  :class="{ deshabilitado: partido.estado !== 'pendiente' }"
                >
                  {{
                    partido.estado !== 'pendiente'
                      ? '🔒 Partido Cerrado'
                      : '💾 Guardar Pronóstico'
                  }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import { supabase } from './supabase.js';

// Variables UI/Auth
const email = ref('');
const password = ref('');
const nombreReg = ref(''); // Nuevo: almacena el nombre durante el registro
const categoriaReg = ref('Adulto'); // <-- AGREGAR ESTA LÍNEA (Valor inicial por defecto)
const miNombreVisual = ref(''); // Muestra el nombre del usuario actual en el saludo
const isLogin = ref(true);
// ==========================================
// VARIABLES Y LÓGICA PARA EL HISTORIAL DE LA JORNADA
// ==========================================

const idPartidoSeleccionado = ref('');
const pronosticosCargados = ref([]);
const cargandoPronosticos = ref(false);
const errorPronosticos = ref('');
// Cambiamos el nombre aquí para que no choque con la línea 151
const categoriaFiltroHistorial = ref('Adulto');
// === FILTRO PARA EL DROPDOWN DEL HISTORIAL DE LA COMUNIDAD ===
const filtroHistorialEstado = ref('activos'); // Estado inicial: muestra partidos activos para auditar

const partidosHistorialFiltrados = computed(() => {
  if (filtroHistorialEstado.value === 'activos') {
    // Retorna solo partidos 'pendiente' o 'en_progreso'
    return partidos.value.filter(
      (p) => p.estado === 'pendiente' || p.estado === 'en_progreso'
    );
  } else {
    // Retorna únicamente los partidos 'finalizado'
    return partidos.value.filter((p) => p.estado === 'finalizado');
  }
});

// ... (la función cargarPronosticosComunidad se queda exactamente igual) ...

// Función para ir a traer los datos a Supabase (Lazy Loading)
async function cargarPronosticosComunidad(idPartido) {
  if (!idPartido) {
    pronosticosCargados.value = [];
    idPartidoSeleccionado.value = '';
    return;
  }

  idPartidoSeleccionado.value = idPartido;
  cargandoPronosticos.value = true;
  errorPronosticos.value = '';

  // Llamamos a la función segura que creamos en el SQL Editor
  const { data, error } = await supabase.rpc('obtener_pronosticos_seguros', {
    id_partido_param: idPartido,
  });

  cargandoPronosticos.value = false;

  if (error) {
    // Si el partido no ha empezado, la base de datos frena la petición y da error
    errorPronosticos.value = error.message;
    pronosticosCargados.value = [];
  } else {
    pronosticosCargados.value = data;
  }
}

// Filtro reactivo mágico: Separa Adultos de Hijos al instante sin recargar la página
// Actualizamos también el filtro reactivo con el nuevo nombre:
const pronosticosFiltrados = computed(() => {
  return pronosticosCargados.value.filter(
    (p) => p.usuario_categoria === categoriaFiltroHistorial.value
  );
});
const message = ref('');
const isError = ref(false);
const user = ref(null);
const modoAdmin = ref(false);

// Control para el cambio de contraseña del usuario
const mostrarCambioPass = ref(false);
const nuevaPasswordUser = ref('');

// Criterio dinámico para saber si es el administrador activo
const esAdmin = computed(() => {
  return (
    user.value &&
    user.value.email === 'ludylima2004@gmail.com' &&
    modoAdmin.value
  );
});

// Datos
const partidos = ref([]);
// === FILTRO PARA LA SECCIÓN "MIS PRONÓSTICOS" ===
const filtroEstado = ref('activos'); // Estado inicial: muestra partidos por jugar

const partidosFiltrados = computed(() => {
  if (filtroEstado.value === 'activos') {
    // Filtra partidos que estén 'pendiente' o 'en_progreso'
    return partidos.value.filter(
      (p) => p.estado === 'pendiente' || p.estado === 'en_progreso'
    );
  } else {
    // Filtra solo los partidos que ya están calculados y 'finalizado'
    return partidos.value.filter((p) => p.estado === 'finalizado');
  }
});
const pronosticosInput = ref({});
const lideres = ref([]);
const adminResultados = ref({});

const partidoIdLocal = (id) => `${id}_a`;
const partidoIdVisitante = (id) => `${id}_b`;

const inicializarQuiniela = async () => {
  try {
    // 1. Cargar Partidos
    const { data: datosPartidos, error: errPartidos } = await supabase
      .from('partidos')
      .select('*')
      .order('id', { ascending: true });

    if (errPartidos) throw errPartidos;
    partidos.value = datosPartidos;

    datosPartidos.forEach((p) => {
      pronosticosInput.value[p.id] = { goles_a: '', goles_b: '' };
      adminResultados.value[partidoIdLocal(p.id)] =
        p.goles_a !== null ? p.goles_a : '';
      adminResultados.value[partidoIdVisitante(p.id)] =
        p.goles_b !== null ? p.goles_b : '';
    });

    // 2. Cargar mis pronósticos individuales
    const { data: datosPronosticos, error: errPronosticos } = await supabase
      .from('pronosticos')
      .select('*')
      .eq('user_id', user.value.id);

    if (errPronosticos) throw errPronosticos;
    datosPronosticos.forEach((pro) => {
      if (pronosticosInput.value[pro.partido_id]) {
        pronosticosInput.value[pro.partido_id].goles_a = pro.goles_a;
        pronosticosInput.value[pro.partido_id].goles_b = pro.goles_b;
      }
    });

    // 3. Cargar el diccionario global de Nombres (Perfiles de amigos)
    const { data: datosPerfiles, error: errPerfiles } = await supabase
      .from('perfiles')
      .select('*');

    // 🔍 ALERTA DE DIAGNÓSTICO: Si Supabase rechaza la lectura por algo, lo sabremos en pantalla
    if (errPerfiles) {
      alert('⚠️ Error de Supabase al leer perfiles: ' + errPerfiles.message);
    }

    const mapaPerfiles = {};
    if (datosPerfiles) {
      datosPerfiles.forEach((perfil) => {
        // Guardamos el objeto completo (nombre y categoría)
        mapaPerfiles[perfil.user_id] = {
          nombre: perfil.nombre,
          categoria: perfil.categoria || 'Adulto',
        };
      });
    }

    // Guardar el nombre del usuario logueado para el saludo superior
    miNombreVisual.value =
      mapaPerfiles[user.value.id]?.nombre || user.value.email.split('@')[0];

// 4. Cargar todos los pronósticos en bloques (rompe el límite de 1,000 del servidor)
    let todosPronosticos = [];
    let desde = 0;
    let hasta = 999;
    let descargarMas = true;

    while (descargarMas) {
      const { data: bloque, error: errBloque } = await supabase
        .from('pronosticos')
        .select('user_id, partido_id, goles_a, goles_b')
        .range(desde, hasta);

      if (errBloque) throw errBloque;

      if (bloque && bloque.length > 0) {
        todosPronosticos = [...todosPronosticos, ...bloque];
        desde += 1000;
        hasta += 1000;
      } else {
        descargarMas = false; // Se detiene cuando ya no hay más filas que leer
      }
    }

    procesarTablaPosiciones(datosPartidos, todosPronosticos, mapaPerfiles);
  } catch (error) {
    console.error('Error cargando datos:', error.message);
  }
};

const categoriaFiltro = ref('Adulto'); // Pestaña activa por defecto

// =====================================================================
// SCRIPT DE DIAGNÓSTICO GLOBAL: AUDITORÍA DE PARTIDOS
// =====================================================================
const procesarTablaPosiciones = (
  listaPartidos,
  listaPronosticos,
  mapaPerfiles
) => {
  const mapaPartidos = {};
  listaPartidos.forEach((p) => {
    mapaPartidos[p.id] = p;
  });

  const puntajes = {};

  // Objeto para rastrear estadísticamente cada partido
  const auditoriaPartidos = {};
  listaPartidos.forEach((p) => {
    auditoriaPartidos[p.id] = {
      ID_Partido: p.id,
      Estado_en_BD: p.estado,
      Marcador_Real: `${p.goles_a}-${p.goles_b}`,
      Pronosticos_Procesados: 0,
      Pronosticos_Ignorados: 0,
    };
  });

  // Inicializar usuarios
  Object.keys(mapaPerfiles).forEach((userId) => {
    const perfilUsuario = mapaPerfiles[userId] || {};
    puntajes[userId] = {
      uid: userId,
      nombre: perfilUsuario.nombre || 'Jugador ' + userId.substring(0, 4),
      categoria: perfilUsuario.categoria || 'Adulto',
      puntos: 0,
      exactos: 0,
      tendencias: 0,
    };
  });

listaPronosticos.forEach((pr) => {
    const partidoReal = mapaPartidos[pr.partido_id];

    // Si el pronóstico apunta a un partido que no existe en la lista de partidos
    if (!partidoReal) return;

    const estadoLimpio = partidoReal.estado
      ? String(partidoReal.estado).trim().toLowerCase()
      : '';

    // Validación de estado
    if (estadoLimpio !== 'finalizado' && estadoLimpio !== 'terminado') {
      if (auditoriaPartidos[pr.partido_id]) {
        auditoriaPartidos[pr.partido_id].Pronosticos_Ignorados++;
      }
      return;
    }

    if (!puntajes[pr.user_id]) {
      puntajes[pr.user_id] = {
        uid: pr.user_id,
        nombre: 'Jugador ' + pr.user_id.substring(0, 4),
        categoria: 'Adulto',
        puntos: 0,
        exactos: 0,
        tendencias: 0,
      };
    }

    // 🛡️ Helper interno blindado contra tipos, nulos y espacios vacíos
    const parsearGolesSeguro = (val) => {
      if (val === null || val === undefined || String(val).trim() === '') return null;
      const numero = Number(val);
      return isNaN(numero) ? null : numero;
    };

    // Conversión limpia y estricta a números auténticos
    const pA = parsearGolesSeguro(pr.goles_a);
    const pB = parsearGolesSeguro(pr.goles_b);
    const rA = parsearGolesSeguro(partidoReal.goles_a);
    const rB = parsearGolesSeguro(partidoReal.goles_b);

    // Validación estricta: si falta algún marcador o contiene texto no numérico, ignoramos el cálculo
    if (pA === null || pB === null || rA === null || rB === null) {
      if (auditoriaPartidos[pr.partido_id]) {
        auditoriaPartidos[pr.partido_id].Pronosticos_Ignorados++;
      }
      return;
    }

    // Si pasó los filtros, sumamos al contador de procesados para este partido
    if (auditoriaPartidos[pr.partido_id]) {
      auditoriaPartidos[pr.partido_id].Pronosticos_Procesados++;
    }

    // Lógica de puntajes estándar
    const acertoTendencia =
      (pA > pB && rA > rB) || (pA < pB && rA < rB) || (pA === pB && rA === rB);
    const acertoExacto = pA === rA && pB === rB;

    if (acertoExacto) {
      puntajes[pr.user_id].exactos += 1;
      puntajes[pr.user_id].puntos += 4;
    } else if (acertoTendencia) {
      puntajes[pr.user_id].tendencias += 1;
      puntajes[pr.user_id].puntos += 1;
    }
  });

  // 🔥 IMPRESIÓN DE AUDITORÍA EN LA CONSOLA
  console.log('=======================================================');
  console.log('📊 REPORTE GLOBAL DE PARTIDOS Y PRONÓSTICOS PROCESADOS');
  console.log('=======================================================');
  console.table(auditoriaPartidos); // Muestra una hermosa tabla ordenada en la consola
  console.log(`Total partidos leídos: ${listaPartidos.length}`);
  console.log(`Total pronósticos leídos: ${listaPronosticos.length}`);
  console.log('=======================================================');

  // Ordenar posiciones para la tabla visual de la app
  let ranking = Object.values(puntajes);
  ranking.sort((a, b) => {
    if (b.puntos !== a.puntos) return b.puntos - a.puntos;
    if (b.exactos !== a.exactos) return b.exactos - a.exactos;
    return b.tendencias - a.tendencias;
  });

  lideres.value = ranking;
};

// Listas dinámicas filtradas para las pestañas de la interfaz
const tablaAdultos = computed(() =>
  lideres.value.filter((j) => j.categoria === 'Adulto')
);
const tablaJuniors = computed(() =>
  lideres.value.filter((j) => j.categoria === 'Hijo')
);

const guardarCambiosAdmin = async (partido) => {
  try {
    const golesA = adminResultados.value[partido.id + '_a'];
    const golesb = adminResultados.value[partido.id + '_b'];

    const datosActualizados = {
      estado: partido.estado,
      equipo_a: partido.equipo_a, // Guarda el nombre real si lo editaste en llaves finales
      equipo_b: partido.equipo_b,
      goles_a: partido.estado === 'finalizado' ? parseInt(golesA) : null,
      goles_b: partido.estado === 'finalizado' ? parseInt(golesb) : null,
    };

    const { error } = await supabase
      .from('partidos')
      .update(datosActualizados)
      .eq('id', partido.id);

    if (error) throw error;
    alert(`Partido ${partido.id} actualizado con éxito.`);

    // Recargar datos para refrescar la tabla de posiciones en vivo
    inicializarQuiniela();
  } catch (error) {
    alert('Error al actualizar partido: ' + error.message);
  }
};

const publicarResultadoOficial = async (partidoId) => {
  const golA = adminResultados.value[partidoIdLocal(partidoId)];
  const golB = adminResultados.value[partidoIdVisitante(partidoId)];
  if (golA === '' || golB === '' || golA < 0 || golB < 0) {
    alert('Por favor ingresa un marcador válido.');
    return;
  }
  try {
    const { error } = await supabase
      .from('partidos')
      .update({
        goles_a: parseInt(golA),
        goles_b: parseInt(golB),
        estado: 'finalizado',
      })
      .eq('id', partidoId);
    if (error) throw error;
    alert('📢 ¡Resultado oficial publicado!');
    modoAdmin.value = false;
    inicializarQuiniela();
  } catch (error) {
    alert(error.message);
  }
};

onMounted(() => {
  supabase.auth.onAuthStateChange((event, session) => {
    modoAdmin.value = false;
    if (session) {
      user.value = session.user;
      message.value = '';
      inicializarQuiniela();
    } else {
      user.value = null;
      partidos.value = [];
      lideres.value = [];
      miNombreVisual.value = '';
    }
  });
});

const handleAuth = async () => {
  message.value = 'Procesando...';
  isError.value = false;
  if (!email.value || !password.value) {
    message.value = 'Campos vacíos.';
    isError.value = true;
    return;
  }

  try {
    if (isLogin.value) {
      const { error } = await supabase.auth.signInWithPassword({
        email: email.value,
        password: password.value,
      });
      if (error) throw error;
    } else {
      if (!nombreReg.value.trim()) {
        message.value = 'Por favor ingresa tu nombre para el grupo.';
        isError.value = true;
        return;
      }

      // Registrar usuario en autenticación
      const { data: authData, error: authError } = await supabase.auth.signUp({
        email: email.value,
        password: password.value,
      });
      if (authError) throw authError;

      if (authData?.user) {
        // Guardar su nombre real y su categoría en la tabla de perfiles de Supabase
        const { error: perfilError } = await supabase.from('perfiles').insert({
          user_id: authData.user.id,
          nombre: nombreReg.value.trim(),
          categoria: categoriaReg.value, // <-- Se agrega la categoría elegida
        });
        if (perfilError) throw perfilError;
      }

      message.value = '¡Registro exitoso! Ya puedes iniciar sesión.';
      isLogin.value = true;
      nombreReg.value = '';
      categoriaReg.value = 'Adulto';
      email.value = '';
      password.value = '';
    }
  } catch (error) {
    isError.value = true;
    message.value = `Error: ${error.message}`;
  }
};

const handleLogout = async () => {
  await supabase.auth.signOut();
};

// ⚽ ¡AQUÍ ESTÁ LA FUNCIÓN FALTANTE PARA TU BOTÓN!
const guardarMarcador = async (partidoId) => {
  try {
    // 🛡️ CANDADO DE SEGURIDAD: Buscar el partido y verificar que siga pendiente
    const partidoActual = partidos.value.find((p) => p.id === partidoId);
    if (partidoActual && partidoActual.estado !== 'pendiente') {
      alert(
        '🚫 Este partido ya comenzó o ha finalizado. No se permiten más modificaciones.'
      );
      return;
    }
    // Tomamos los goles que escribiste en la interfaz
    const golesA = pronosticosInput.value[partidoId]?.goles_a;
    const golesB = pronosticosInput.value[partidoId]?.goles_b;

    if (
      golesA === '' ||
      golesB === '' ||
      golesA === undefined ||
      golesB === undefined
    ) {
      alert('Por favor, ingresa ambos marcadores antes de guardar.');
      return;
    }

    // Guardamos o actualizamos directamente en Supabase
    const { error } = await supabase.from('pronosticos').upsert(
      {
        user_id: user.value.id,
        partido_id: partidoId,
        goles_a: parseInt(golesA),
        goles_b: parseInt(golesB),
      },
      { onConflict: 'user_id,partido_id' }
    ); // 👈 ¡ESTE ES EL CAMBIO LLAVE!

    if (error) throw error;

    alert('⚽ ¡Pronóstico guardado con éxito!');

    // Recargamos silenciosamente para asegurar que todo se sincronice
    inicializarQuiniela();
  } catch (error) {
    alert('Error al guardar el pronóstico: ' + error.message);
  }
};

// Colocamos correctamente la función de la contraseña dentro del script
const cambiarContrasenaPropia = async () => {
  try {
    if (nuevaPasswordUser.value.trim().length < 6) {
      alert('La contraseña debe tener al menos 6 caracteres.');
      return;
    }
    const { error } = await supabase.auth.updateUser({
      password: nuevaPasswordUser.value.trim(),
    });
    if (error) throw error;
    alert(
      '¡Contraseña actualizada con éxito! Úsala en tu próximo inicio de sesión.'
    );
    nuevaPasswordUser.value = '';
    mostrarCambioPass.value = false;
  } catch (error) {
    alert('Error al cambiar contraseña: ' + error.message);
  }
};
</script>

<style scoped>
.logo-mambas {
  max-width: 180px; /* Tamaño ideal para que luzca sin estorbar */
  height: auto;
  display: block;
  margin: 10px auto 20px auto; /* Centrado automático y separación abajo */
  mix-blend-mode: multiply; /* Truco web para disimular bordes blancos si los hubiera */
}
/* (Los estilos se mantienen idénticos al diseño anterior para conservar la responsividad y la interfaz intactas) */
.container {
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 20px;
  color: #333;
}
.login-box {
  margin: 0 auto;
  max-width: 320px;
  display: flex;
  flex-direction: column;
  gap: 15px;
  padding: 25px;
  border: 1px solid #ccc;
  border-radius: 10px;
  background-color: #f9f9f9;
}
input,
button {
  padding: 10px;
  font-size: 15px;
  border-radius: 5px;
  border: 1px solid #ccc;
}
button {
  background-color: #2e7d32;
  color: white;
  cursor: pointer;
  font-weight: bold;
  border: none;
}
button:hover {
  background-color: #1b5e20;
}
.toggle-text {
  font-size: 14px;
  color: #1565c0;
  cursor: pointer;
  text-decoration: underline;
}
.message {
  font-size: 14px;
  font-weight: bold;
  color: #2e7d32;
}
.message.error {
  color: #c62828;
}
.dashboard-box {
  margin: 0 auto;
  max-width: 950px;
  padding: 10px;
}
.header-dashboard {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 2px solid #2e7d32;
  padding-bottom: 10px;
  margin-bottom: 20px;
}
.header-dashboard h3 {
  margin: 0;
  color: #2e7d32;
  display: inline-block;
  margin-right: 15px;
}
.btn-logout {
  background-color: #e53935;
  padding: 6px 12px;
  font-size: 13px;
}
.btn-admin-toggle {
  background-color: #ff9800;
  color: white;
  font-size: 12px;
  padding: 5px 10px;
  margin-top: 5px;
}
.btn-admin-toggle:hover {
  background-color: #f57c00;
}
.admin-panel {
  background-color: #37474f !important;
  color: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 25px;
}
.admin-title {
  color: #ffb74d !important;
  margin-top: 0;
  border-bottom: 1px solid #546e7a;
  padding-bottom: 8px;
}
.text-white {
  color: #b0bec5;
}
.admin-partidos-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 15px;
}
.admin-partido-item {
  background: #455a64;
  padding: 12px;
  border-radius: 6px;
  border-left: 5px solid #ff9800;
}
.admin-partido-info {
  font-size: 11px;
  color: #b0bec5;
  display: block;
  margin-bottom: 6px;
  text-align: left;
}
.admin-inputs-row {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: bold;
}
.admin-equipo-name {
  flex: 2;
  font-size: 14px;
  text-align: left;
}
.input-admin-goles {
  width: 45px;
  padding: 5px;
  font-size: 15px;
  text-align: center;
  background: #263238;
  color: #fff;
  border: 1px solid #546e7a;
  border-radius: 4px;
}
.vs-admin {
  font-size: 12px;
  color: #ffb74d;
}
.btn-publicar {
  background-color: #4caf50;
  font-size: 12px;
  padding: 6px 12px;
  margin-left: 15px;
}
.btn-publicar:hover {
  background-color: #388e3c;
}
.main-content {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}
.card {
  flex: 1;
  min-width: 380px;
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 15px;
  background-color: #fcfcfc;
  text-align: left;
}
.shadow {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}
.card h4 {
  margin-top: 0;
  color: #1b5e20;
  border-bottom: 1px solid #eee;
  padding-bottom: 5px;
}
.subtitle {
  font-size: 13px;
  color: #666;
  margin-top: -5px;
  margin-bottom: 15px;
}
.loading {
  font-style: italic;
  color: #999;
}
.tabla-ranking {
  width: 100%;
  border-collapse: collapse;
}
.tabla-ranking th,
.tabla-ranking td {
  padding: 8px 10px;
  text-align: left;
  border-bottom: 1px solid #eee;
}
.tabla-ranking th {
  background-color: #f5f5f5;
  color: #666;
  font-size: 13px;
}
.mi_puesto {
  background-color: #e8f5e9;
  font-weight: bold;
}
.email-col {
  max-width: 150px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.badge-pts {
  background: #2e7d32;
  color: white;
  padding: 2px 7px;
  border-radius: 10px;
  font-size: 12px;
}
.partidos-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}
.partido-item {
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 12px;
}
.partido-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 11px;
  color: #777;
  margin-bottom: 8px;
}
.badge-finalizado {
  background: #e53935;
  color: white;
  padding: 2px 6px;
  border-radius: 4px;
  font-weight: bold;
}
.partido-equipos {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: bold;
  font-size: 14px;
  gap: 8px;
}
.text-left {
  text-align: left;
}
.text-right {
  text-align: right;
}
.equipo {
  flex: 2;
}
.input-goles {
  width: 40px;
  padding: 6px;
  font-size: 16px;
  text-align: center;
  font-weight: bold;
  border: 2px solid #bbb;
  border-radius: 5px;
}
.input-goles:disabled {
  background-color: #f5f5f5;
  color: #777;
  border-color: #ddd;
  cursor: not-allowed;
}
.vs {
  font-size: 11px;
  color: #e53935;
  font-style: italic;
  font-weight: normal;
}
.partido-acciones {
  margin-top: 10px;
  text-align: right;
}
.btn-guardar {
  background-color: #1565c0;
  font-size: 12px;
  padding: 6px 12px;
}
.btn-guardar:hover {
  background-color: #0d47a1;
}
.btn-guardar.deshabilitado {
  background-color: #9e9e9e;
  cursor: not-allowed;
}
.tabs-categorias {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}
.tabs-categorias button {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  background-color: #f5f5f5;
  color: #333333;
  cursor: pointer;
  border-radius: 5px;
  font-weight: bold;
}
.tabs-categorias button.active {
  background-color: #4caf50;
  color: white;
  border-color: #4caf50;
}
.input-editable-equipo {
  padding: 4px;
  border: 1px dashed #4caf50;
  border-radius: 4px;
  text-align: center;
  width: 130px;
}
</style>
// actualización