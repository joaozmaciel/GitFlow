# GitFlow
Pesquisa sobre o tema.

É um modelo de fluxo de trabalho para o Git que organiza como a equipe lida com o versionamento do código. Ele define uma estrutura de branches bem específica para separar o desenvolvimento diário, testes e versões que já estão em produção, evitando aquela bagunça de mexer direto na branch principal.

As branches principais:

main (ou master): Guarda o código que está rodando em produção (versão final, estável e pronta para o usuário).
develop: É a branch de integração. Onde fica o código mais recente com todas as novas features prontas para a próxima release.
As branches de suporte (onde o trabalho acontece):
feature/*: Criadas a partir da develop para desenvolver novas funcionalidades. Quando terminadas, fazem merge de volta para a develop.
release/*: Criadas a partir da develop quando estamos preparando uma nova versão para produção. Serve para ajustes finais, testes e correção de bugs antes de ir para a main.
hotfix/*: As únicas criadas diretamente a partir da main. Servem para corrigir bugs urgentes que já estão em produção, sendo mescladas tanto na main quanto na develop logo em seguida.
