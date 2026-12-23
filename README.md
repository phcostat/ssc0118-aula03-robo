# Aula 03 — Robô móvel

Projeto prático da disciplina **SSC0118 — Sistemas Digitais** (ICMC-USP), desenvolvido no Intel Quartus Prime para a placa DE0-CV (Cyclone V 5CEBA4F23C7).

## O que o circuito faz

Circuito de controle de um robô móvel com sensores de obstáculo à direita (D), esquerda (E) e frente (F) e comandos CD, CE e CF: sem obstáculo à frente, o robô segue em frente; com obstáculo à frente, desvia conforme a disponibilidade dos lados.

## Arquivos

- `aula03.bdf`
- `aula03.qpf`
- `aula03.qsf`
- `relatorio.txt`
- `README.md` — este arquivo
- `.gitignore` — ignora arquivos gerados pelo Quartus

O relatório completo da aula, com objetivo, lógica utilizada e mapeamento de pinos, está em [`relatorio.txt`](relatorio.txt).

## Como abrir

Abra o arquivo `.qpf` no Quartus Prime, compile o projeto e grave na placa DE0-CV. Os arquivos gerados de compilação (`db/`, `output_files/` etc.) não são versionados.

## Autor

Pedro Henrique Costa Teixeira — graduando em Ciências de Computação no ICMC-USP.
