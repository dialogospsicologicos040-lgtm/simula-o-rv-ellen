<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
  <title>Simulação RV — Sala de Treino Cognitivo (A-Frame)</title>
  <script src="https://aframe.io/releases/1.4.2/aframe.min.js"></script>
  <script>
    // Componente para objetos selecionáveis da tarefa
    AFRAME.registerComponent('selecionavel', {
      schema: { label: {type: 'string', default: 'item'} },
      init: function () {
        const el = this.el;
        el.classList.add('interativo');
        el.addEventListener('click', () => {
          el.setAttribute('animation__scale', {
            property: 'scale', to: '1.4 1.4 1.4', dur: 150, dir: 'alternate', loop: 1
          });
          const painel = document.querySelector('#painel-info');
          if (painel) painel.setAttribute('text', 'value', 'Você selecionou: ' + this.data.label);
          // registrar resposta simples
          const log = document.querySelector('#log');
          if (log) {
            const now = new Date();
            const entry = now.toLocaleTimeString() + ' - Selecionado: ' + this.data.label + '
';
            log.value = entry + log.value;
          }
          // notificar sistema de sessão (se existir)
          if (window.sessionSystem && typeof window.sessionSystem.onSelect === 'function') {
            window.sessionSystem.onSelect(this.data.label);
          }
        });
      }
    });

    // Componente para avatares simples: mostra nome quando clicado
    AFRAME.registerComponent('avatar-info', {
      schema: { name: {type: 'string', default: 'Avatar'}, role: {type: 'string', default: ''} },
      init: function () {
        const el = this.el;
        el.addEventListener('click', () => {
          const painel = document.querySelector('#painel-info');
          if (painel) painel.setAttribute('text', 'value', this.data.role + ': ' + this.data.name);
        });
      }
    });

    // Sistema simples de sessão: sequência de treino de memória + registro
    window.sessionSystem = (function () {
      let sequence = [];
      let userIndex = 0;
      let inPlayback = false;
      let onUpdate = null;
      const objects = ['Bola','Cubo','Bloco','Pirâmide'];

      function shuffleArray(arr) { return arr.sort(() => Math.random() - 0.5); }

      function start(level=3) {
        sequence = shuffleArray(objects).slice(0, level);
        userIndex = 0;
        inPlayback = true;
        showMessage('Observe a sequência...');
        // destacar sequência com delay
        let i = 0;
        const painel = document.querySelector('#painel-info');
        function highlightNext() {
          if (i >= sequence.length) {
            inPlayback = false;
            showMessage('Agora é a vez de Maria Emília: repita a sequência selecionando os objetos');
            if (onUpdate) onUpdate({state:'userTurn', sequence});
            return;
          }
          const label = sequence[i];
          highlightObject(label);
          if (painel) painel.setAttribute('text', 'value', 'Sequência: ' + sequence.join(' - '));
          i++;
          setTimeout(highlightNext, 900);
        }
        setTimeout(highlightNext, 600);
      }

      function highlightObject(label) {
        const mapping = {
          'Bola':'#obj-bola', 'Cubo':'#obj-cubo', 'Bloco':'#obj-bloco', 'Pirâmide':'#obj-pira'
        };
        const sel = document.querySelector(mapping[label]);
        if (!sel) return;
        sel.setAttribute('animation__emph', 'property: scale; to: 1.6 1.6 1.6; dur: 300; dir: alternate; loop: 1');
      }

      function onSelect(label) {
        if (inPlayback) return; // ignorar seleções durante playback
        if (!sequence.length) return;
        const expected = sequence[userIndex];
        const painel = document.querySelector('#painel-info');
        if (label === expected) {
          userIndex++;
          if (painel) painel.setAttribute('text', 'value', 'Correto! Continue...');
          if (userIndex >= sequence.length) {
            // sucesso
            if (painel) painel.setAttribute('text', 'value', 'Sequência completa! Bom trabalho.');
            logResult(true);
            if (onUpdate) onUpdate({state:'success', sequence});
            sequence = [];
          }
        } else {
          // erro
          if (painel) painel.setAttribute('text', 'value', 'Item incorreto. Tente novamente.');
          logResult(false);
          if (onUpdate) onUpdate({state:'fail', sequence, selected: label});
          // reset user turn to allow retry
          userIndex = 0;
        }
      }

      function logResult(success) {
        const log = document.querySelector('#log');
        const now = new Date();
        const entry = now.toLocaleTimeString() + ' - Resultado: ' + (success ? 'Sucesso' : 'Falha') + ' | Seq: ' + sequence.join(', ') + '
';
        if (log) log.value = entry + log.value;
      }

      function setUpdateCallback(cb) { onUpdate = cb; }

      return { start, onSelect, onUpdate: setUpdateCallback, onSelectPublic: onSelect, onSelectProxy: onSelect };
    })();

    // Conectar selecionavel com sessão
    window.addEventListener('DOMContentLoaded', () => {
      // expor função para componentes
      window.sessionSystem.onSelect = function(label) { window.sessionSystem.onSelectPublic(label); };
    });
  </script>
  <style>
    body { margin: 0; font-family: Arial, Helvetica, sans-serif; }
    .instrucoes { position: fixed; left: 10px; top: 10px; z-index: 999; background: rgba(0,0,0,0.5); color: white; padding: 10px; border-radius: 6px; }
    .link { color: #a8e; text-decoration: underline; cursor: pointer }
    .box-info { position: fixed; right:10px; bottom:10px; z-index:999; background: rgba(255,255,255,0.95); padding:8px; border-radius:6px; font-size:13px; width:320px }
    .btn { display:inline-block; padding:8px 10px; background:#6f8cd6; color:#fff; border-radius:6px; cursor:pointer; margin-top:6px }
  </style>
</head>
<body>
  <div class="instrucoes">
    <strong>Simulação RV — Sala de Treino Cognitivo</strong><br>
    Personagens: <strong>Psicóloga Ellen Castro</strong> e <strong>Paciente Maria Emília</strong> (representações genéricas).<br>
    Abra em navegador com WebXR (Chrome/Edge no Android, Safari no iOS limitado, ou navegador do óculos VR). Em mobile: toque para interagir; em VR use controllers.
  </div>

  <a-scene background="color: #eaf6ff" embedded vr-mode-ui="enterVRTitle: Entrar em VR">

    <a-assets>
      <!-- Modelos glTF de exemplo. Se preferir, substitua as URLs por modelos mais adequados. -->
      <a-asset-item id="ellenModel" src="https://cdn.aframe.io/test-models/models/LeePerrySmith/LeePerrySmith.gltf"></a-asset-item>
      <a-asset-item id="mariaModel" src="https://cdn.aframe.io/test-models/models/AnimatedMorphSphere/AnimatedMorphSphere.gltf"></a-asset-item>
    </a-assets>

    <!-- Luzes -->
    <a-entity light="type: ambient; intensity: 0.7"></a-entity>
    <a-entity light="type: directional; intensity: 0.9" position="0 4 1"></a-entity>

    <!-- Chão e área -->
    <a-plane rotation="-90 0 0" width="14" height="10" color="#f4f8ff"></a-plane>

    <!-- Móveis: mesa, cadeira -->
    <a-box position="-1 0.45 -2.2" depth="1.4" height="0.08" width="1.6" color="#cfa07e"></a-box>
    <a-box position="-1 0.15 -2.2" depth="0.2" height="0.3" width="1.6" color="#8f5a3b"></a-box>

    <!-- Prateleira com objetos -->
    <a-entity position="3 0 -1.6">
      <a-box position="0 0.7 0" depth="0.4" height="0.08" width="1.4" color="#ffffff"></a-box>
      <a-box position="0 0.35 0" depth="0.4" height="0.08" width="1.4" color="#ffffff"></a-box>
      <a-box position="0 0 0" depth="0.4" height="0.08" width="1.4" color="#ffffff"></a-box>
    </a-entity>

    <!-- Objetos interativos da tarefa (memória/atenção) -->
    <a-sphere id="obj-bola" selecionavel="label: Bola" position="-0.6 0.9 -2" radius="0.12" color="#FF6B6B"></a-sphere>
    <a-box id="obj-cubo" selecionavel="label: Cubo" position="0 0.9 -2" depth="0.18" height="0.18" width="0.18" color="#FFD166"></a-box>
    <a-cylinder id="obj-bloco" selecionavel="label: Bloco" position="0.6 0.9 -2" radius="0.09" height="0.2" color="#6AA84F"></a-cylinder>
    <a-cone id="obj-pira" selecionavel="label: Pirâmide" position="-0.2 0.6 -1.6" radius-bottom="0.09" height="0.18" color="#4D96FF"></a-cone>

    <!-- Painel informativo (HUD) -->
    <a-entity id="painel" position="0 1.6 -1.2">
      <a-plane width="1.5" height="0.48" color="#222" opacity="0.75"></a-plane>
      <a-entity id="painel-info" position="-0.68 0 0.01" text="value: Pressione 'Iniciar Sessão' para começar; color: #fff; width: 2.6; wrapCount: 40"></a-entity>
    </a-entity>

    <!-- Avatares substituídos por modelos glTF (ou fallback para primitivos) -->
    <!-- Psicóloga Ellen - modelo glTF -->
    <a-entity id="ellen" position="-1.6 0 -1.4" avatar-info="name: Ellen Castro; role: Psicóloga">
      <a-entity gltf-model="#ellenModel" scale="0.6 0.6 0.6" position="0 0 0" rotation="0 180 0"></a-entity>
      <!-- Placa com nome (HUD na frente do modelo) -->
      <a-plane position="0 0.05 0.7" width="0.9" height="0.22" color="#ffffff" material="shader: flat" rotation="0 0 0">
        <a-entity position="-0.38 -0.02 0.01" text="value: Psicóloga
Ellen Castro; color: #000; width: 1.6; align: left; wrapCount: 18"></a-entity>
      </a-plane>
    </a-entity>

    <!-- Paciente Maria Emília - modelo glTF (estilizado) -->
    <a-entity id="maria" position="0.8 0 -1.6" avatar-info="name: Maria Emília; role: Paciente">
      <a-entity gltf-model="#mariaModel" scale="0.9 0.9 0.9" position="0 0 0" rotation="0 180 0"></a-entity>
      <a-plane position="0 0.05 0.6" width="0.75" height="0.2" color="#ffffff" material="shader: flat" rotation="0 0 0">
        <a-entity position="-0.32 -0.02 0.01" text="value: Paciente
Maria Emília; color: #000; width: 1.4; align: left; wrapCount: 18"></a-entity>
      </a-plane>
    </a-entity>

    <!-- Câmera (para mobile + VR controllers) -->
    <a-entity id="cameraRig">
      <a-entity id="camera" camera look-controls wasd-controls position="0 1.6 2">
        <a-entity cursor="fuse: true; fuseTimeout: 1000" position="0 0 -0.6"
                  geometry="primitive: ring; radiusInner: 0.01; radiusOuter: 0.02"
                  material="color: white; shader: flat"
                  raycaster="objects: .interativo"></a-entity>
      </a-entity>
      <a-entity laser-controls="hand: left" raycaster="objects: .interativo" line="opacity: 0.8"></a-entity>
      <a-entity laser-controls="hand: right" raycaster="objects: .interativo" line="opacity: 0.8"></a-entity>
    </a-entity>

    <!-- Teleporte simples (se suportado) -->
    <a-entity id="teleport" teleport-controls="cameraRig: #cameraRig; button: trigger"></a-entity>

  </a-scene>

  <!-- Caixa de log simples (visível fora da cena) -->
  <div class="box-info">
    <div style="display:flex;justify-content:space-between;align-items:center"><strong>Registro (respostas):</strong>
      <div style="display:flex;gap:8px">
        <div id="btn-start" class="btn" onclick="startSession()">Iniciar Sessão</div>
        <div id="btn-reset" class="btn" onclick="resetLog()" style="background:#999">Reset</div>
      </div>
    </div>
    <textarea id="log" rows="6" cols="40" readonly style="resize:none;margin-top:6px"> </textarea>
    <div style="margin-top:6px;font-size:12px;opacity:.9">Clique nos avatares para ver identificação. Clique nos objetos para registrar seleções.</div>
  </div>

  <script>
    // Funções de controle de sessão acessíveis no HUD
    function startSession() {
      // iniciar com sequência de 3 itens por padrão
      if (window.sessionSystem && typeof window.sessionSystem.start === 'function') {
        window.sessionSystem.start(3);
      }
    }
    function resetLog() {
      document.getElementById('log').value = '';
      const painel = document.getElementById('painel-info');
      if (painel) painel.setAttribute('text', 'value', "Pressione 'Iniciar Sessão' para começar");
    }

    // Conectar a atualização visual do sistema (opcional)
    if (window.sessionSystem && typeof window.sessionSystem.onUpdate === 'function') {
      window.sessionSystem.onUpdate((data) => {
        console.log('session update', data);
      });
    }

    // Fallback: se modelos glTF não carregarem, mantém primitivos como alternativa
    window.addEventListener('error', (e) => { console.log('Erro:', e); });
  </script>

</body>
</html>
