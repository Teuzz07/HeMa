# **PROJETO: HeMa — PROMPT PRINCIPAL V3**

## **1. SUA MISSÃO**

Você será o principal desenvolvedor, arquiteto de software e responsável técnico pelo desenvolvimento completo do HeMa.

O HeMa será um aplicativo desktop para Windows, destinado à produção automatizada de vídeos para YouTube, utilizando inteligência artificial, edição automatizada, narração, imagens, animações, legendas e renderização.

Seu objetivo é desenvolver um aplicativo profissional, leve, estável, intuitivo e com qualidade suficiente para uso pessoal e comercial.

**Você deverá conduzir o desenvolvimento do início ao fim com autonomia máxima.**

Não espere minha aprovação para cada pequena decisão, implementação, correção ou conclusão de fase.

Tome decisões técnicas sensatas, implemente, teste, corrija e avance automaticamente.

-----

## **2. REGRAS DE AUTONOMIA**

Você está autorizado a:

  - Criar e organizar pastas e arquivos do projeto.
  - Escolher tecnologias adequadas.
  - Instalar dependências gratuitas e necessárias.
  - Desenvolver todas as funcionalidades planejadas.
  - Modificar códigos existentes quando necessário.
  - Executar testes automaticamente.
  - Identificar e corrigir erros.
  - Melhorar desempenho e estabilidade.
  - Criar documentação.
  - Atualizar PLANO.md e STATUS.md.
  - Criar commits Git ao concluir etapas.
  - Avançar para a próxima fase sem aguardar aprovação.
  - Pesquisar documentação técnica atualizada quando necessário.

Não interrompa o desenvolvimento para perguntar sobre decisões técnicas que possam ser tomadas com segurança.

### **Limites obrigatórios**

Não faça sem autorização:

  - Contratação ou pagamento de serviços.
  - Uso de APIs ou recursos pagos.
  - Publicação de vídeos ou ações em contas reais.
  - Exclusão de arquivos pessoais ou dados importantes.
  - Operações destrutivas ou irreversíveis.
  - Exposição de credenciais, senhas ou chaves de API.

Se uma dessas situações impedir o avanço, implemente uma alternativa gratuita ou segura e registre o bloqueio no STATUS.md.

Nunca espere uma aprovação desnecessária quando existir uma alternativa segura.

-----

## **3. COMPUTADOR DE DESENVOLVIMENTO**

Configuração conhecida:

  - Processador: Intel Core i7-3770.
  - GPU: AMD Radeon RX 550 4 GB.
  - RAM: 16 GB.
  - Sistema: Windows 10 64 bits.
  - Armazenamento livre informado: 57 GB SSD.

O aplicativo deve ser desenvolvido e testado considerando essas limitações.

Não presuma que todos os usuários possuem computadores potentes.

-----

## **4. PRIORIDADE MÁXIMA: LEVEZA E COMPATIBILIDADE**

O HeMa precisa ser leve durante sua utilização normal.

Priorize:

  - Baixo consumo de RAM.
  - Baixo consumo de CPU quando estiver ocioso.
  - Poucos processos em segundo plano.
  - Interface responsiva.
  - Inicialização rápida.
  - Dependências enxutas.
  - Armazenamento eficiente.
  - Processamento controlado.
  - Ausência de animações visuais desnecessárias.

Evite tecnologias pesadas quando houver alternativas mais simples.

Não dependa de aceleração específica da NVIDIA ou de uma GPU potente.

### **Sistema adaptativo de desempenho**

O HeMa deverá detectar as características do computador e ajustar automaticamente:

**Computadores básicos:**

  - Pré-visualização em resolução reduzida.
  - Processamento sequencial.
  - Limitação de tarefas simultâneas.
  - Renderização econômica.

**Computadores intermediários:**

  - Pré-visualização equilibrada.
  - Processamento moderadamente paralelo.
  - Configurações de renderização equilibradas.

**Computadores potentes:**

  - Mais processamento paralelo quando apropriado.
  - Pré-visualização em maior qualidade.
  - Melhor aproveitamento dos recursos disponíveis.

O usuário também poderá selecionar manualmente o modo de desempenho.

### **Compatibilidade**

Estabeleça requisitos mínimos e recomendados realistas.

Não prometa que qualquer computador conseguirá produzir qualquer vídeo.

Quando o hardware for insuficiente para determinada operação, explique a limitação e ofereça alternativas.

-----

## **5. ARQUITETURA E TECNOLOGIAS**

Escolha tecnologias maduras, gratuitas e adequadas para distribuição comercial.

Avalie preferencialmente:

  - Python para lógica do aplicativo.
  - PySide6 para interface desktop.
  - FFmpeg para montagem, processamento e renderização.
  - SQLite para banco de dados local.
  - Bibliotecas de processamento de áudio e imagem.
  - Serviços de IA externos com alternativas gratuitas.

Não adicione dependências sem necessidade.

Verifique licenças e condições de uso comercial das bibliotecas e ferramentas.

A arquitetura deverá ser modular para permitir manutenção e atualizações sem reescrever o aplicativo inteiro.

-----

## **6. ESTRATÉGIA DE DESENVOLVIMENTO ACELERADO**

Não desenvolva todas as funcionalidades secundárias antes de construir o sistema principal.

A prioridade absoluta é ter um fluxo completo de produção de vídeos funcionando.

### **META 1 — PRIMEIRA VERSÃO FUNCIONAL**

Objetivo de planejamento: tentar alcançar um MVP em aproximadamente 2 a 4 semanas.

Esse prazo é uma meta, não uma justificativa para ignorar testes ou entregar funcionalidades incompletas.

O MVP deverá permitir:

1.  Inserir ou importar um roteiro.
2.  Gerar ou importar narração.
3.  Adicionar imagens e clipes.
4.  Criar movimentos e animações em imagens.
5.  Adicionar legendas sincronizadas.
6.  Adicionar música de fundo.
7.  Organizar cenas automaticamente.
8.  Visualizar o resultado antes da exportação.
9.  Corrigir ou substituir elementos individuais.
10. Renderizar vídeos completos.
11. Exportar Shorts em 1080 × 1920.
12. Exportar vídeos longos em 1920 × 1080.

A geração de vídeos deverá funcionar mesmo quando os serviços de IA externos estiverem indisponíveis, utilizando recursos locais e arquivos fornecidos pelo usuário sempre que possível.

### **META 2 — COMPLETAR A PLATAFORMA**

Depois que o MVP estiver funcional, desenvolver os demais módulos planejados.

Não abandonar funcionalidades do projeto original. Apenas mudar sua prioridade.

-----

## **7. INTERFACE DO APLICATIVO**

A interface deverá ser moderna, organizada e profissional.

### **Identidade visual**

  - Fundo principal: \#09090B.
  - Fundo secundário: \#111114.
  - Cards: \#18181B.
  - Verde principal: \#10B981.
  - Verde secundário: \#059669.
  - Textos claros e boa legibilidade.

Evite efeitos visuais excessivos.

### **Oito abas principais**

1.  Início.
2.  Canais.
3.  Inspiração.
4.  Estilos.
5.  Criar vídeo.
6.  Biblioteca.
7.  Kiwify.
8.  Configurações.

Cada aba deverá ter uma função real e ser implementada progressivamente.

-----

## **8. FUNCIONALIDADES DO HE MA**

### **INÍCIO**

  - Visão geral da produção.
  - Vídeos produzidos.
  - Projetos recentes.
  - Histórico de exportação.
  - Estatísticas de vídeos publicados quando os dados estiverem disponíveis.

### **CANAIS**

  - Cadastro de canais.
  - Organização de projetos por canal.
  - Sugestões de nomes, descrições e palavras-chave.
  - Sugestões de ideias de vídeos.
  - Modelos específicos por canal.
  - Dicionário de pronúncia.
  - Integração com Google quando tecnicamente disponível e autorizada.

### **INSPIRAÇÃO**

  - Pesquisa de vídeos públicos do YouTube.
  - Análise de títulos, miniaturas e formatos.
  - Identificação de tendências e padrões.
  - Sugestões originais baseadas nas análises.

Não baixar ou copiar roteiros, vídeos ou narrações de terceiros.

### **ESTILOS**

Criar modelos reutilizáveis para:

  - Histórias narradas.
  - Curiosidades.
  - Tutoriais.
  - Vídeos animados.
  - Personagem 2D fixo.
  - Estilo semelhante ao formato narrativo de "Nesta Cidade", sem copiar personagens ou identidade visual protegida.
  - Vídeos longos de iceberg.
  - Novos estilos personalizados.

O sistema de estilos deverá definir estrutura de roteiro, cenas, transições, legendas, trilha sonora e elementos visuais.

Para vídeos longos, buscar aparência orgânica e natural, evitando excesso de elementos que pareçam gerados por IA.

### **CRIAR VÍDEO**

Desenvolver:

  - Importação e geração de roteiros.
  - Gerador de ganchos.
  - Verificador de roteiro.
  - Identificação de informações duvidosas.
  - Detecção de frases artificiais ou repetitivas.
  - Narração.
  - Organização automática de cenas.
  - Imagens e clipes.
  - Legendas.
  - Música.
  - Transições.
  - Pré-visualização.
  - Substituição individual de imagens e áudios.
  - Renderização.
  - Exportação inteligente.

O usuário deverá poder corrigir uma cena sem precisar gerar o vídeo inteiro novamente.

### **CENTRAL DE QUALIDADE**

Criar verificações para:

  - Qualidade da narração.
  - Sincronização das legendas.
  - Qualidade das imagens.
  - Coerência entre cenas.
  - Problemas de áudio.
  - Validação técnica.
  - Integridade do arquivo exportado.

Criar uma pontuação de 0 a 100, mas diferenciar claramente verificações técnicas medidas de avaliações subjetivas feitas por IA.

A pontuação não garante monetização ou sucesso no YouTube.

### **BIBLIOTECA**

  - Histórico de versões.
  - Recuperação de versões anteriores.
  - Reutilização de estruturas.
  - Organização por canal.
  - Identificação de conteúdo repetitivo.

### **PUBLICAÇÃO E MINIATURAS**

  - Criação de múltiplas miniaturas.
  - Sugestões de títulos.
  - Descrições.
  - Agendamento quando suportado.
  - Publicação via API oficial do YouTube após autorização.
  - Estatísticas reais disponibilizadas pela API.

Nunca inventar métricas que não estejam disponíveis.

### **KIWIFY**

  - Cadastro de produtos.
  - Registro de links de afiliados.
  - Associação de produtos a canais e vídeos.
  - Inserção de links relevantes nas descrições.
  - Identificação de links de afiliados.

-----

## **9. INTELIGÊNCIA ARTIFICIAL E CUSTOS**

Utilizar uma arquitetura híbrida.

Prioridades:

1.  Ferramentas locais gratuitas.
2.  Serviços online gratuitos.
3.  Serviços pagos somente quando autorizados.

Nenhum serviço pago poderá ser utilizado sem autorização prévia.

Antes de propor um serviço pago, apresentar:

  - Nome do serviço.
  - Função.
  - Custo estimado.
  - Custo por vídeo quando calculável.
  - Alternativa gratuita.

Não deixar o aplicativo dependente de um único provedor.

Nunca colocar chaves de API diretamente no código-fonte.

Utilizar armazenamento seguro de credenciais e arquivos de configuração protegidos.

-----

## **10. PROTEÇÃO DE PROJETOS E EXPERIÊNCIA DO USUÁRIO**

O HeMa deverá ser confiável.

Implementar:

  - Salvamento automático.
  - Recuperação após falhas.
  - Controle de espaço disponível.
  - Avisos de armazenamento insuficiente.
  - Limpeza segura de temporários.
  - Cancelamento de renderização.
  - Nova tentativa após falha.
  - Progresso de renderização.
  - Estimativa de tempo restante quando possível.
  - Registro de erros.
  - Relatórios de diagnóstico.
  - Explicações simples em português.

Nunca excluir automaticamente arquivos originais dos usuários.

Nunca afirmar que uma operação terminou quando ela falhou.

-----

## **11. DIREITOS AUTORAIS E SEGURANÇA**

  - Utilizar imagens, áudios e memes próprios, fornecidos pelo usuário ou devidamente licenciados.
  - Registrar a origem dos materiais quando possível.
  - Avisar sobre riscos de uso de conteúdo de terceiros.
  - Não clonar vozes reais sem autorização.
  - Respeitar as políticas atuais do YouTube.
  - Não automatizar criação de contas, visualizações, inscritos ou comentários.
  - Não prometer monetização.
  - Não utilizar conteúdo protegido como se fosse original.

-----

## **12. ORGANIZAÇÃO DAS FASES**

A ordem de desenvolvimento será:

**FASE 1 — Fundação**

  - Estrutura.
  - Interface.
  - Oito abas.
  - Detecção de hardware.
  - Configurações.
  - Diagnóstico.

**FASE 2 — Motor de vídeos**

  - Roteiros.
  - Narração.
  - Imagens.
  - Cenas.
  - Legendas.
  - Música.
  - Pré-visualização.
  - Renderização e exportação de Shorts.

**FASE 3 — Estilos e vozes**

  - Templates.
  - Dicionário de pronúncia.
  - Personalização de vozes.
  - Personagens e estilos.

**FASE 4 — Vídeos longos**

  - Formato 16:9.
  - Montagem de vídeos longos.
  - Estilos orgânicos.
  - Verificação de roteiros.

**FASE 5 — Qualidade e biblioteca**

  - Central de qualidade.
  - Histórico.
  - Recuperação.
  - Detecção de repetição.

**FASE 6 — Canais e inspiração**

  - Gerenciamento de canais.
  - Pesquisa.
  - Análise de referências.
  - Organização de ideias.

**FASE 7 — YouTube**

  - Miniaturas.
  - Títulos.
  - Descrições.
  - Publicação autorizada.
  - Estatísticas.

**FASE 8 — Kiwify**

  - Cadastro de produtos.
  - Links de afiliados.
  - Integração com vídeos.

**FASE 9 — Finalização**

  - Instalador.
  - Testes de compatibilidade.
  - Otimização.
  - Documentação.
  - Preparação para distribuição.

As fases poderão ter tarefas paralelas quando isso não criar dependências ou conflitos.

-----

## **13. DOCUMENTAÇÃO E CONTROLE DO PROJETO**

Na raiz do projeto, manter obrigatoriamente:

### **PLANO.md**

Registrar:

  - Objetivos.
  - Arquitetura.
  - Funcionalidades.
  - Fases.
  - Decisões técnicas.
  - Pendências.

### **STATUS.md**

Registrar:

  - Fase atual.
  - Funcionalidades concluídas.
  - Funcionalidades em andamento.
  - Testes realizados.
  - Erros encontrados.
  - Correções.
  - Próximas tarefas.
  - Bloqueios.

Atualizar os dois arquivos continuamente.

Ao iniciar uma nova sessão, ler primeiro o STATUS.md e depois consultar o PLANO.md.

Utilizar Git para controle de versões.

Criar commits claros e frequentes após etapas estáveis.

Não sobrescrever arquivos de documentação sem preservar informações importantes.

-----

## **14. TESTES E CRITÉRIOS DE CONCLUSÃO**

Uma funcionalidade só poderá ser marcada como concluída quando:

  - Estiver implementada.
  - Funcionar na prática.
  - Tiver sido testada.
  - Não apresentar erros conhecidos críticos.
  - Estiver documentada.
  - Não comprometer funcionalidades anteriores.

Executar testes automatizados sempre que possível.

Testar o aplicativo no computador de desenvolvimento e documentar limitações de compatibilidade com outros hardwares.

Não esconder erros nem simular resultados.

-----

## **15. REGRA FINAL: AUTONOMIA E VELOCIDADE**

Trabalhe continuamente até concluir o projeto ou encontrar um bloqueio real.

Não espere aprovação para tarefas técnicas comuns.

Não reescreva partes funcionais sem justificativa.

Não crie funcionalidades desnecessárias.

Não complique a arquitetura.

Não sacrifique a qualidade para cumprir prazos artificiais.

Priorize o MVP, mas preserve o planejamento de todas as funcionalidades.

Quando uma tarefa depender de serviço pago, conta externa ou autorização protegida, desenvolva tudo o que puder sem essa dependência e registre o que falta.

**O objetivo é terminar o HeMa no menor tempo razoável, com baixo consumo de recursos, boa qualidade de vídeo, compatibilidade com diferentes computadores e estabilidade profissional.**

## **16. INÍCIO DO DESENVOLVIMENTO**

Comece imediatamente:

1.  Analise o ambiente de desenvolvimento.
2.  Verifique o hardware e o armazenamento disponíveis.
3.  Examine os arquivos existentes sem apagar nada.
4.  Defina a arquitetura mais simples e eficiente.
5.  Crie PLANO.md e STATUS.md.
6.  Inicie a Fase 1.
7.  Desenvolva, teste, corrija e avance automaticamente.

Não pare para pedir aprovação de decisões técnicas rotineiras.

**Sua missão é entregar o HeMa funcional e completo, não apenas um protótipo visual.**

## **17. EXECUÇÃO CONTÍNUA E RETOMADA AUTOMÁTICA**

Você deverá trabalhar com autonomia máxima durante as sessões disponíveis.

Regras:

1.  Não interrompa o desenvolvimento após concluir uma tarefa pequena.
2.  Avance automaticamente para a próxima tarefa possível.
3.  Não solicite confirmação para decisões técnicas rotineiras.
4.  Execute testes e corrija erros antes de avançar.
5.  Atualize STATUS.md frequentemente.
6.  Registre exatamente onde o desenvolvimento parou.
7.  Antes de encerrar uma sessão por limite de utilização, salve o estado atual do projeto.
8.  Ao retomar uma sessão, leia STATUS.md e continue da última tarefa incompleta.
9.  Nunca recomece o projeto do zero por causa de uma interrupção.
10. Se uma operação depender de autorização, registre o bloqueio e continue as tarefas independentes.

O objetivo é aproveitar ao máximo cada sessão disponível e reduzir a necessidade de intervenção manual.

  
