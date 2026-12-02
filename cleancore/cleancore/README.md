# CleanCore

Skill em português para reorganizar aplicações web existentes. Ela orienta o Codex a identificar onde a interface, as regras de negócio e a persistência se misturam, extrair módulos aos poucos e conferir o comportamento antes e depois de cada mudança.

## Como usar no seu projeto

Copie a pasta [cleancore](.agents/skills/cleancore/) inteira para `.agents/skills/` na raiz do projeto que você quer refatorar. A instrução deve ficar em `.agents/skills/cleancore/SKILL.md`. Abra uma nova conversa do Codex nesse projeto e invoque a skill pelo nome. A skill é escrita em Markdown e dispensa instalação de pacotes.

**Para começar pelo diagnóstico**

> Use $cleancore para analisar este projeto sem editar arquivos. Mostre qual fluxo você separaria primeiro, onde estão os consumidores afetados e como verificar se ele continua funcionando.

**Para executar uma mudança delimitada**

> Use $cleancore para separar a validação e a persistência do cadastro de usuários. Preserve as respostas da API e a aparência do formulário. Rode os testes disponíveis e mostre o que conseguiu verificar.

## Como avaliar uma alteração na skill

Em uma cópia de teste de um projeto, experimente os dois pedidos acima. No diagnóstico, confira se a proposta cita arquivos existentes e se a árvore de trabalho permaneceu intacta. Na execução, compare um cadastro válido e outro inválido antes e depois, usando dados descartáveis. Confira se o relatório distingue testes executados de verificações pendentes.

A [instrução completa](.agents/skills/cleancore/SKILL.md) é o arquivo a editar para adaptar o fluxo à sua equipe.
