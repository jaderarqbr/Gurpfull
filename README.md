# Gurpfull
Rpg ficha
Ficha GURPS Interativa
Uma aplicação web leve e funcional para gerenciamento de fichas de personagens do sistema GURPS, com mecânicas de RPG automatizadas, sistema de economia e registro de ações em tempo real.
🚀 Funcionalidades Implementadas
Gestão de Atributos e Perícias: Sistema de pontos com limites dinâmicos baseados no nível do personagem (Level Cap).
Painel Shopping: Compra de itens com atualização automática do saldo de moedas (💰).
Mecânica de Ações e Log: Botões para ações (Atacar, Defender, Fugir, etc.) que realizam testes automáticos de 3d6 e registram o sucesso ou falha com timestamp.
Sistema de Experiência (XP): Progressão de nível automática ao atingir marcos de experiência.
Barra de Vitalidade: Controle visual de HP e estados de dano (Escoriado, Ferido, Incapacitado).
Persistência de Dados: Uso de localStorage para salvar o estado da ficha, permitindo que o jogador recarregue a página sem perder o progresso.
Regeneração de Stamina: Mecânica de recuperação de energia em tempo real (1% por minuto).
🛠️ Tecnologias Utilizadas
HTML5: Estrutura semântica para tabelas de dados.
CSS3: Layout responsivo e estilização de barras de progresso e indicadores de pontos.
JavaScript (Vanilla): Lógica de jogo, manipulação de DOM e persistência local.
📂 Como Contribuir
Este projeto é de código aberto e aceita Pull Requests! Se você deseja ajudar a melhorar a ficha, aqui estão algumas sugestões de melhorias planejadas:
Integração do Portal em "Fugir": Implementar a lógica onde o uso da ação "Fugir" consome o item "Portal" do inventário para garantir 100% de sucesso.
Uso do Pergaminho: Automatizar o consumo do item "Pergaminho" para conceder o bônus de XP diretamente.
Lógica de Dados Visual: Adicionar uma animação ou representação gráfica mais detalhada para as rolagens de 3d6.
Melhoria de UI/UX: Tornar a tabela de perícias mais compacta para dispositivos móveis.
Passos para contribuir:
Faça um Fork do projeto.
Crie uma Branch para sua modificação (git checkout -b feature/nova-funcionalidade).
Faça o Commit de suas alterações (git commit -m 'Adiciona funcionalidade X').
Envie para o repositório (git push origin feature/nova-funcionalidade).
Abra um Pull Request.
📝 Autor
Desenvolvido por Jáder José Oliveira Vieira (Graphex Studio).
