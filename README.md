# Minicurso Prático: Git & GitHub — Repositório de Prática

Este repositório é o ambiente de prática da aula síncrona "Git & GitHub na Prática", da disciplina Gerência de Configuração e Mudanças (Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas, IFRN).

Ele não contém nenhum projeto real, serve apenas para você exercitar, com segurança, oos comandos vistos na aula: `clone`, `commit`, `pull` e `push`.


## Antes de começar

1. Confirme com o professor que você já foi adicionado como colaborador deste repositório (ele precisa ter recebido o seu usuário do GitHub com antecedência).
2. Clone o repositório para a sua máquina:

   ```
   git clone https://github.com/elieziossn/minicurso-git-pratica.git
   ```

## Atividade individual

1. Dentro da pasta clonada, copie o arquivo [`turma/_modelo.md`](turma/_modelo.md) para `turma/seu-nome.md` (use seu primeiro nome, sem espaços e sem acentos) e preencha com uma frase curta sobre o que você aprendeu hoje.

2. Adicione e registre a mudança:

   ```
   git add turma/seu-nome.md
   git commit -m "Adiciona reflexão de <seu nome>"
   ```

3. Antes de enviar, traga as mudanças mais recentes do repositório — outros colegas podem ter enviado commits antes do seu:

   ```
   git pull origin main
   ```

4. Envie sua mudança:

   ```
   git push origin main
   ```

   Se aparecer um erro dizendo que o repositório remoto tem mudanças que você ainda não tem localmente, repita o passo 3 (`git pull origin main`) e tente o `push` de novo.

5. No site do GitHub, confirme que o seu arquivo aparece dentro da pasta `turma/`.
6. Envie o link do commit (ou um print da tela) pelo canal indicado pelo professor, até o prazo informado em aula.

## Critério de avaliação

- O commit aparece corretamente no repositório no GitHub (não basta ter commitado só localmente).
- O arquivo segue o caminho e o formato pedidos (`turma/seu-nome.md`).
- Entrega feita dentro do prazo combinado em aula.
