---
name: implementar
description: Usar para escrever ou refatorar código em qualquer projeto.
---

# Implementar

1. Pegue uma única tarefa.
2. Siga a arquitetura, o estilo e os nomes que o projeto já usa. Se não houver padrão, proponha um e espere a aprovação.
3. Separe interface, regras de negócio e acesso a dados.
4. Antes de refatorar, registre o comportamento atual com um teste. Sem testes no projeto, descreva como conferir manualmente.
5. Valide dados externos e trate os erros.
6. Não adicione dependências sem pedir.
7. Nas mudanças maiores (as que pedem plano escrito na skill planejar), rode as verificações que o projeto tiver (tipos, lint, testes, build). Diga o que rodou, o resultado e o que não deu para rodar. Nas menores, não precisa rodar, mas avise que não rodou.
8. Use a skill revisar antes do commit.
