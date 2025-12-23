# SisterAppPEC — Wiki Técnica (GFM)

Plataforma de **simulação eco-geomorfológica em C++** voltada à modelagem integrada de **Solo, Hidrologia e Vegetação**, com visualização científica interativa baseada em **Vulkan, SDL2 e ImGui**.

> Nota: o SisterAppPEC **não é uma game engine**.  
> Trata-se de um **motor científico** para experimentação, análise e visualização de paisagens ecofuncionais.

---

## 1. Objetivos do Projeto

O SisterAppPEC tem como objetivos principais:

- Simular a evolução eco-geomorfológica de **paisagens finitas**
- Integrar modelos acoplados de:
  - Solo (base SCORPAN)
  - Hidrologia (drenagem, runoff, erosão)
  - Vegetação campestre (estratos EI e ES)
- Oferecer um pipeline de visualização:
  - Interativo
  - Determinístico
  - Reprodutível
- Permitir análise científica e diagnóstica em tempo real

---

## 2. Visão Geral da Arquitetura

O sistema é organizado em camadas claramente separadas:

- Interface do usuário (UI)
- Núcleo da aplicação
- Sistemas de simulação ecológica
- Renderização gráfica

Fluxo conceitual:

Usuário  
→ Interface (ImGui)  
→ Application Core  
→ Sistemas de Paisagem (Solo, Hidro, Vegetação)  
→ Renderer (Vulkan)

Cada camada possui responsabilidades bem definidas, evitando acoplamento indevido entre visualização e ciência.

---

## 3. Geração do Terreno (Terrain Generation)

### 3.1 Finite World (Principal)

- Mundo finito baseado em heightmaps
- Resolução métrica configurável (Cell Size)
- Simulação determinística
- Suporte a mapas grandes (até 4096×4096)

Este é o modo padrão e cientificamente validado do sistema.

### 3.2 Voxel World (Legado)

- Mantido apenas por compatibilidade histórica
- Não é o foco das versões atuais (>= v3.8.4)
- Não recomendado para análises científicas

---

## 4. Modelo Integrado de Paisagem

A simulação opera sobre uma grade espacial composta por células independentes, mas funcionalmente acopladas.

### 4.1 Unidade Central: LandscapeCell

Cada célula da paisagem contém três conjuntos de estados:

- Estado do Solo (SoilState)
- Estado Hidrológico (HydrologicalState)
- Estado da Vegetação (VegetationState)

Os **processos ecológicos não pertencem à célula**, mas atuam sobre o grid como serviços de domínio.

---

## 5. Sistema de Solo — Modelo SCORPAN

O sistema de solo é baseado no framework conceitual SCORPAN, onde a distribuição e o estado do solo são inferidos pedometricamente.

Componentes considerados:

| Letra | Significado | Implementação |
|------|------------|---------------|
| S | Soil | Profundidade, textura, matéria orgânica |
| C | Climate | Chuva, sazonalidade |
| O | Organisms | Feedback da vegetação |
| R | Relief | Declividade e curvatura |
| P | Parent Material | Litologia e meteorização |
| A | Age | Evolução temporal |
| N | Space | Ruído e heterogeneidade espacial |

O sistema **não simula pedogênese geológica completa**, mas utiliza correlações topográficas e funcionais.

---

## 6. Sistema Hidrológico

A hidrologia funciona como a **infraestrutura funcional da paisagem**.

### 6.1 Componentes Principais

- Direção de fluxo baseada em D8
- Acumulação de fluxo
- Geração de runoff superficial
- Energia do fluxo (área de contribuição × declividade)
- Índices eco-hidrológicos (ex.: TWI)

### 6.2 Papel Ecofuncional

O sistema hidrológico:

- Organiza a rede de drenagem
- Controla a redistribuição de água e sedimentos
- Define zonas hidromórficas
- Afeta diretamente solo e vegetação

---

## 7. Vegetação Campestre

A vegetação é modelada como um sistema funcional simplificado, adequado a paisagens campestres.

### 7.1 Estratos Funcionais

| Estrato | Sigla | Função |
|------|------|--------|
| Estrato Inferior | EI | Gramíneas e herbáceas |
| Estrato Superior | ES | Arbustos e lenhosas baixas |

### 7.2 Estado da Vegetação por Célula

Cada célula possui:

- Coverage_EI
- Coverage_ES
- Vigor_EI
- Vigor_ES

Cobertura representa fração de área ocupada.  
Vigor representa estado fisiológico (não biomassa).

---

## 8. Distúrbios Ecológicos

O distúrbio é tratado como uma variável composta, definida pela combinação de:

- Magnitude
- Frequência ecológica
- Escala espacial

O distúrbio **modula a capacidade de suporte** dos estratos vegetais, ao invés de remover biomassa de forma direta e instantânea.

---

## 9. Feedback Ecofuncional Central

O sistema fecha um ciclo ecofuncional completo:

Chuva  
→ Runoff  
→ Erosão  
→ Redução da profundidade do solo  
→ Queda de vigor vegetal  
→ Menor proteção do solo  
→ Aumento de runoff

Esse ciclo é o núcleo conceitual do modelo integrado de paisagem.

---

## 10. Machine Learning (ML Service)

O Machine Learning atua como **modelo substituto (surrogate)** e acelerador, nunca como substituto da física.

### 10.1 Princípios

- Inferência rápida
- Treinamento assíncrono
- Ground truth gerado pela simulação física
- Inputs sempre normalizados

### 10.2 Modelos Ativos

| Modelo | Domínio | Saída |
|------|--------|------|
| soil_color | Pedologia | Assinatura visual do solo |
| hydro_runoff | Hidrologia | Coeficiente de runoff |
| fire_risk | Distúrbios | Probabilidade de ignição |
| biomass_growth | Vegetação | Delta de crescimento |

---

## 11. Rendering e Visualização

A visualização é científica e diagnóstica, não apenas estética.

Tecnologias:

- Vulkan (renderização)
- SDL2 (janela e eventos)
- ImGui (interface científica)

Funcionalidades:

- Heatmaps de variáveis ecológicas
- Inspeção local via Probe
- Visualização híbrida (física + ML)

---

## 12. Estrutura do Repositório

```text
src/
 ├── terrain/        # Geometria e análise topográfica
 ├── landscape/      # Solo, Hidrologia e Vegetação
 ├── graphics/       # Engine Vulkan e UI
 ├── ml/             # Machine Learning
docs/
 ├── manual_tecnico_modelos.md
 ├── DDD/
 └── validacoes/

