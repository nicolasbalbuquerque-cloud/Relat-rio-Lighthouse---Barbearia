# 💈 Barbearia VINTAGECLUB — Website Institucional

> Projeto acadêmico focado em engenharia de performance web, refatoração de código front-end e conformidade com as diretrizes de Core Web Vitals do Google Lighthouse.

---

## 🔍 1. Diagnóstico e Gargalos Identificados (Cenário Base)

Na auditoria inicial executada via Google Lighthouse (emulação mobile *Moto G Power* com limitação de rede *Slow 4G*), a aplicação obteve uma pontuação de **72/100**. A análise detalhada apontou os seguintes gargalos críticos na thread principal e no tráfego de rede:

### 🚨 Principais Problemas Estruturais:
1. **Payload de Rede Excessivo (Imagens Não Otimizadas):** A página inicial registrou uma carga total de **4.355 KiB (~4.4 MB)**, violando a auditoria *Avoid enormous network payloads*. Isso impactou diretamente o **Largest Contentful Paint (LCP)**, que atingiu **19.5 segundos**, devido ao uso de imagens pesadas nos formatos tradicionais (JPEG/PNG) sem compressão ou dimensionamento responsivo.
2. **Bloqueio Crítico de Renderização (Render-Blocking Resources):** O carregamento de folhas de estilo e bibliotecas de ícones de terceiros (Bootstrap Icons) inseridas de forma síncrona no `<head>` gerou uma retenção de processamento estimada em **1.370 ms**. Isso elevou o **First Contentful Paint (FCP)** para **2.3 segundos**, deixando o usuário diante de uma tela estática por mais de 2 segundos.
3. **Código Ocioso (Unused CSS):** Foi detectado o carregamento desnecessário de aproximadamente **30 KiB** em regras de estilo não utilizadas (*dead code*) provenientes do framework bruto.
4. **Saturação da Thread Principal:** Detecção de **5 tarefas longas (*Long Tasks*)** consecutivas que concorriam pelo hardware do dispositivo móvel durante a inicialização do DOM.

---

## 🛠️ 2. Melhorias e Soluções Aplicadas

Para mitigar os problemas e mover a aplicação em direção à zona de excelência em performance, aplicou-se um conjunto de boas práticas de otimização de performance (*W3C/Google Web Vitals*):

* **Pipeline de Imagens de Próxima Geração:** Conversão de todo o acervo de imagens matriciais (incluindo o banner principal) para o formato moderno **WebP** através da engine *Squoosh*, reduzindo as dimensões para o limite responsivo e aplicando compressão de 75% sem perda de fidelidade perceptiva.
* **Eliminação de Requisições Síncronas (SVG Inline):** Substituição completa da dependência externa do *Bootstrap Icons* (via `<link>`) por elementos de vetores **SVG nativos injetados diretamente no HTML**. Isso reduziu o número de requisições e eliminou o tempo de parsing da fonte.
* **Minificação e Expurgamento de CSS:** Limpeza de seletores não utilizados no arquivo local e compressão radical via minificadores de linha única (`custom.min.css`), reduzindo o tempo de download do arquivo de estilo customizado.
* **Asincronismo de Scripts e Carregamento Adiado:** Remanejamento dos scripts do Bootstrap para o rodapé definitivo da página (`</body>`) com a atribuição do modificador de execução assíncrona (`async`).
* **Implementação de Lazy Loading:** Inclusão do atributo nativo `loading="lazy"` nas imagens e seções secundárias localizadas abaixo da dobra inicial da página (*below-the-fold*).

---

## 📊 3. Comparativo Antes vs. Depois (Métricas Finais)

A tabela abaixo documenta a evolução quantitativa das métricas essenciais de carregamento após as rodadas de refatoração do código:

| Métrica Avaliada (Lighthouse Mobile) | Cenário Inicial (Com Gargalos) | Cenário Otimizado (Fase Final) | Impacto Real na Experiência do Cliente |
| :--- | :---: | :---: | :--- |
| **Pontuação Geral de Performance** | 72 / 100 | **81 / 100** | **Ganho de 9 pontos** de eficiência na arquitetura geral. |
| **First Contentful Paint (FCP)** | 2.3s | **1.5s** | **Redução de 35% na latência.** O esqueleto visual e os textos surgem na tela de forma muito mais imediata. |
| **Largest Contentful Paint (LCP)** | 19.5s | **5.2s** | 🎉 **Redução massiva de 14.3 segundos.** O banner principal carrega ~73% mais rápido no mobile. |
| **Cumulative Layout Shift (CLS)** | 0 | **0** | **Estabilidade visual absoluta.** Zero deslocamento de layout durante o carregamento de elementos. |
| **Auditorias Concluídas com Sucesso**| 17 | **20** | Conformidade técnica expandida junto aos critérios de validação web. |

### 📸 Evidências de Auditoria

#### Cenário Inicial (Score 72)
*Primeira análise evidenciando o atraso de carregamento provocado pelo payload de imagens e bloqueios no head.*
![Lighthouse Antes](prints/lighthouse-antes.png)

#### Cenário Otimizado (Score 81)
*Resultado obtido pós-refatoração, consolidando a aplicação na zona de alta eficiência e estabilização dos Web Vitals.*
![Lighthouse Depois](prints/lighthouse-depois.png)

---

## 💡 4. Conclusão Técnica e Defesa do Projeto

Os resultados demonstram de maneira empírica o sucesso das intervenções efetuadas no ecossistema front-end da **Barbearia VINTAGECLUB**. 

A redução drástica do LCP (de 19.5s para 5.2s) comprova que a substituição de mídias brutas por formatos compactos de próxima geração (WebP) é indispensável para a viabilidade de aplicações em redes de dados móveis restritas (Slow 4G). Complementarmente, a estratégia de injetar componentes visuais via SVG inline e minificar os arquivos CSS eliminou com eficiência os gargalos que travavam a renderização inicial da tela. O projeto atende plenamente aos requisitos de escalabilidade, velocidade e estabilidade exigidos pelo mercado atual.
