TERMINAL PROTOCOL: THE LOST FORMULA
Descrição

Terminal Protocol: The Lost Formula é um jogo educativo interativo desenvolvido em HTML, CSS e JavaScript, focado em conteúdos de Química do 10.º ano. O utilizador assume o papel de um agente que deve recuperar uma “fórmula perdida” através da resolução de desafios distribuídos por vários módulos.

O jogo combina mecânicas de quiz, gestão de tempo e penalizações, criando uma experiência imersiva com temática de terminal/hacker.

Objetivo

Resolver corretamente todos os módulos antes que o tempo termine ou que o número de erros esgote as vidas disponíveis.

Estrutura do Jogo

O jogo é dividido em 4 módulos principais:

Módulo 1 — pH e Ácidos/Bases
Conceitos de pH
Classificação ácido/base
Identificação de substâncias
Módulo 2 — Equações e Estequiometria
Balanceamento de equações
Massa molar
Relações estequiométricas
Módulo 3 — Tabela Periódica e Redox
Grupos da tabela periódica
Reações de oxidação-redução
Eletrólise
Módulo 4 — Bomba Química
Desafio final baseado em neutralização
Escolha única correta (mecânica de "cortar fio")
Mecânicas Principais
Sistema de Tempo
Tempo inicial: 4 minutos
O tempo decresce continuamente
Penalizações reduzem o tempo
Sistema de Vidas
Total de vidas: 3
Cada erro remove uma vida
Ao perder todas as vidas, o jogo termina
Penalizações
Cada erro:
−60 segundos
Reinício do módulo atual
Pontuação
Pontos atribuídos por módulo concluído
Bónus baseado no tempo restante
Pontuação final exibida no ecrã de resultados
Funcionalidades Técnicas
Interface
Design estilo terminal/hacker
Animações CSS (glitch, pulse, fade)
Canvas com efeito "Matrix"
Interatividade
Manipulação do DOM com JavaScript
Sistema de navegação entre páginas
Validação de respostas em tempo real
QR Codes
Gerados com a biblioteca QRious
Links para recursos educativos externos
Atualização dinâmica conforme o módulo
Feedback ao Utilizador
Log em tempo real (console lateral)
Destaque visual de respostas corretas/incorretas
Efeitos visuais para erro e sucesso
Estrutura do Código
HTML
Organização por páginas (page-intro, page1, ..., page-result)
Componentes principais:
Sidebar
Área de jogo
Painel de log
CSS
Uso de variáveis CSS (:root)
Estilo temático consistente
Animações e efeitos visuais
JavaScript

Principais funções:

startGame() — inicia o jogo
validatePageX() — valida respostas de cada módulo
applyPenalty() — aplica penalizações
cutWire() — lógica do módulo final
triggerWin() / triggerGameOver() — estados finais
updateQR() — atualização de QR codes
Dependências
Google Fonts:
Share Tech Mono
VT323
Orbitron
Biblioteca externa:
QRious (geração de QR codes)
Como Executar
Guardar o ficheiro como .html
Abrir num navegador moderno (Chrome, Edge, Firefox)
Não requer servidor ou instalação adicional
Público-Alvo
Estudantes do ensino secundário (10.º ano)
Professores que pretendam uma ferramenta interativa
Utilizadores interessados em aprendizagem gamificada
Possíveis Melhorias
Adição de mais módulos
Sistema de níveis de dificuldade
Armazenamento de pontuações (localStorage ou backend)
Suporte para dispositivos móveis melhorado
Internacionalização
