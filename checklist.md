# Checklist de Entrega do Projeto

## 1. Definição do projeto

- [ ] Confirmar o nome do projeto.
- [ ] Escrever uma descrição objetiva do projeto.
- [ ] Definir o objetivo principal.
- [ ] Listar as funcionalidades previstas.
- [ ] Separar as funcionalidades já implementadas das funcionalidades planejadas.
- [ ] Definir quais tecnologias serão utilizadas.

## 2. Estrutura do repositório

- [ ] Criar um arquivo principal para iniciar o projeto.
- [ ] Organizar o código em pastas e módulos quando necessário.
- [ ] Criar uma pasta para recursos visuais e arquivos de áudio, caso sejam utilizados.
- [ ] Criar uma pasta para testes.
- [ ] Adicionar um arquivo `README.md`.
- [ ] Adicionar um arquivo `requirements.txt`, se houver bibliotecas externas.
- [ ] Adicionar um arquivo `.gitignore`.
- [ ] Não incluir senhas, tokens, chaves de API ou arquivos pessoais.

## 3. Configuração do ambiente

- [ ] Informar a versão mínima do Python.
- [ ] Criar um ambiente virtual para o projeto.
- [ ] Instalar as dependências listadas no `requirements.txt`.
- [ ] Verificar se todas as bibliotecas podem ser importadas sem erros.
- [ ] Testar a execução do arquivo principal.
- [ ] Registrar no README os comandos de instalação e execução.

## 4. Template funcional

- [ ] Criar uma versão inicial executável.
- [ ] Implementar a tela ou interface inicial.
- [ ] Adicionar pelo menos uma funcionalidade principal.
- [ ] Adicionar mensagens de erro compreensíveis.
- [ ] Garantir que arquivos opcionais ausentes não impeçam o programa de abrir, quando possível.
- [ ] Separar recursos obrigatórios de recursos opcionais.
- [ ] Verificar se a interface responde corretamente às ações do usuário.

## 5. Testes

- [ ] Executar o programa em um ambiente limpo.
- [ ] Verificar se as dependências foram instaladas corretamente.
- [ ] Testar as principais funcionalidades.
- [ ] Testar o comportamento quando algum recurso opcional não está disponível.
- [ ] Corrigir erros encontrados durante a execução.
- [ ] Executar a verificação de sintaxe:

```bash
python -m compileall -q .
```

- [ ] Executar os testes automatizados, se existirem:

```bash
python -m unittest discover -s tests -v
```

## 6. Documentação

- [ ] Informar o objetivo do projeto.
- [ ] Informar os requisitos necessários.
- [ ] Informar como instalar as dependências.
- [ ] Informar como executar o projeto.
- [ ] Descrever a estrutura das pastas principais.
- [ ] Descrever as funcionalidades disponíveis.
- [ ] Registrar limitações conhecidas.
- [ ] Registrar funcionalidades futuras.
- [ ] Adicionar créditos e informações de licença quando necessário.

## 7. Revisão antes do envio

- [ ] Conferir se todos os arquivos necessários estão no repositório.
- [ ] Remover arquivos temporários e arquivos desnecessários.
- [ ] Verificar se os caminhos dos arquivos funcionam em outro computador.
- [ ] Conferir se o README está atualizado.
- [ ] Conferir se o `requirements.txt` está correto.
- [ ] Conferir se o `.gitignore` está funcionando.
- [ ] Revisar nomes de arquivos, comentários e mensagens exibidas pelo programa.
- [ ] Confirmar que não há dados privados no projeto.

## 8. Envio para o GitHub

- [ ] Verificar o estado do repositório:

```bash
git status
```

- [ ] Adicionar os arquivos:

```bash
git add .
```

- [ ] Criar um commit descritivo:

```bash
git commit -m "Preparar template inicial do projeto"
```

- [ ] Enviar as alterações para o GitHub:

```bash
git push origin main
```

- [ ] Abrir o repositório no navegador.
- [ ] Confirmar que os arquivos aparecem corretamente no GitHub.
- [ ] Copiar o link do repositório para a entrega.

## 9. Perguntas para o tutor

- [ ] A estrutura atual do projeto está adequada para a próxima etapa?
- [ ] A divisão dos arquivos e pastas está organizada?
- [ ] As bibliotecas escolhidas são apropriadas para o projeto?
- [ ] Quais funcionalidades devem ser priorizadas?
- [ ] Como o projeto pode ser testado de forma mais completa?
- [ ] Quais melhorias são necessárias antes da implementação da lógica principal?
- [ ] A documentação contém as informações necessárias para outra pessoa executar o projeto?
- [ ] Há alguma recomendação sobre distribuição ou compatibilidade entre sistemas?

## Critério de conclusão

A etapa pode ser considerada concluída quando o projeto estiver executável, documentado, organizado em um repositório público ou autorizado, com as dependências registradas, os testes básicos realizados e o link do GitHub disponível para envio.
