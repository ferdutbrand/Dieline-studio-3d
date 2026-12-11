# Dieline Studio 3D

Gerador paramétrico de **dielines (facas gráficas)** em 2D com visualização de **dobradura 3D articulada em tempo real**, posicionamento livre de arte na planta técnica e exportação em **PDF editável separado em camadas** e **SVG vetorial**.

---

## Principais Funcionalidades

- **Modelos Estruturais Paramétricos (mm):**
  - **Caixa Cartucho (Tuck End):** abas de cola, orelhas guarda-pó superiores/inferiores e linguetas de encaixe com compensação de espessura ($t$).
  - **Caixa Bandeja (Tray):** paredes laterais articuladas e orelhas de canto dobráveis.
  - **Caixa Cubo (Auto-Trava):** proporções cúbicas paramétricas prontas para produção.
- **Controle de Pré-Impressão & Sangria (Bleed):**
  - Ajuste em tempo real de **Comprimento ($L$)**, **Largura ($W$)**, **Altura ($H$)**, **Espessura do papel ($t$)** e **Sangria ($0\text{ mm}$ a $10\text{ mm}$)**.
  - Separação semântica padrão de pré-impressão:
    - **Corte / Trim:** `#E6007E`
    - **Vinco / Crease:** `#009FE3`
    - **Sangria / Bleed:** `#00A651`
- **Estúdio de Dobradura 3D (Three.js):**
  - Árvore hierárquica de pivôs (`THREE.Group`) que planifica a faca em `0%` com a face impressa voltada para cima e monta a embalagem até `100%` com a arte voltada para o exterior.
  - Presets de câmera (**Externa**, **Interior**, **Frente** e **Topo**) e animação automática (`0% ↔ 100%`).
  - Substratos PBR: **Triplex 300g**, **Papel Kraft**, **Couchê Brilho** e **Cartão Preto**.
- **Personalização na Planta Técnica:**
  - Upload de **imagem, SVG ou PDF/Artboard** com controle de **escala (`25%` a `220%`)** e **deslocamento (`X` e `Y` em mm)** sincronizados entre o canvas 2D e a malha 3D.
- **Exportação Profissional:**
  - **PDF Técnico em Camadas (OCG):** exporta `.pdf` com grupos editáveis (*Sangria*, *Dobra/Vinco*, *Corte*, *Arte Posicionada* e *Textos/Cotas Técnicas*) compatíveis com Adobe Illustrator, Affinity Designer e Acrobat.
  - **SVG Vetorial:** exporta `.svg` em milímetros reais com camadas `<g>` estruturadas.

---

## Estrutura do Projeto

```text
dieline-studio-3d/
├── index.html      # Aplicação completa (UI Tailwind + Motor Vetorial 2D + Three.js 3D + Exportador PDF/SVG)
├── README.md       # Documentação do projeto
├── LICENSE         # Licença MIT
└── .gitignore      # Arquivos ignorados pelo Git
```

---

## Como Executar Localmente

Nenhuma etapa de build ou instalação de dependências é necessária, pois o projeto roda diretamente no navegador:

1. Clone este repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/dieline-studio-3d.git
   ```
2. Abra o arquivo `index.html` diretamente no navegador ou sirva com qualquer servidor estático (ex.: VS Code Live Server, `npx serve` ou `python3 -m http.server`).

---

## Publicação no GitHub Pages

1. Acesse **Settings → Pages** no repositório do GitHub.
2. Em **Source**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/ (root)` e clique em **Save**.