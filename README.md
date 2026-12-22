# KinemaLab — Simulador & Editor Cinemático 2D

Simulador web interativo de mecanismos mecânicos com cinemática rígida, inspirado no **PhET** e no **PMKS**.

🔗 **Demo online:** https://phylippus-source.github.io/kinemalab/

## Presets Analíticos Exatos

- **Pistão & Biela (Slider-Crank):** cilindro fixo na carcaça com marcações de PMS/PMI, validação $L > r$ e vetor de velocidade.
- **Grasshopper Beam (Oliver Evans):** fechamento isósceles exato ($\overline{O_2M} = \overline{BM} = \overline{MP} = R$) com trajetória retilínea horizontal perfeita na ponta **P**.
- **Ross Yoke (Garfo de Ross):** balancim real fixo resolvido por interseção círculo-círculo, gerando defasagem de ~90° entre os dois pistões paralelos.

## Modo Editor Livre (estilo PMKS)

- Ferramentas CAD: Mover (`V`), Barra (`L`), Mancal Fixo (`G`), Motor (`M`), Pino (`P`), Deslizador (`S`) e Excluir (`X`)
- Separação real entre modo **Edição** (com *snap* de grade) e **Simulação** (com *sub-stepping* automático)
- Cálculo de graus de liberdade (**Grübler-Kutzbach**) em tempo real
- Inspetor de propriedades (tipo de rolamento, ângulo da guia linear, rastro *locus* e acabamento das barras)
- Templates prontos: **4 Barras**, **Lambda de Chebyshev**, **Biela-Manivela** e **Motor V-Twin**
- Exportação e importação de projetos em **JSON**

## Recursos Gerais

- Telemetria de erro máximo de rigidez ($\Delta L \approx 0{,}000\text{ mm}$)
- Osciloscópio em tempo real de deslocamento e defasagem
- Renderização nítida em telas HiDPI/Retina
- Atalhos: `Espaço` (Play/Pause), `←`/`→` (Passo ±2°), `R` (Reset)

## Como executar localmente

Abra o arquivo `index.html` em qualquer navegador moderno.

---
Desenvolvido por [@phylippus-source](https://github.com/phylippus-source).